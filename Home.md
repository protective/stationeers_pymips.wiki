# Requirements

* Python3.6 https://www.python.org/downloads/
* Lark-parser https://lark-parser.readthedocs.io/en/latest/

# Usage

`python pymips_main.py -i script.py [--debug]
`

`python pymips_main.py -i myscripts_dir/ [--debug]
`
## NIX Only
`cat script.py | python pymips_main.py [--debug]
`

# Examples

## Temperature control
```
On = label(d0, 'OnButton')
Dial = label(d1, 'TemperatureDial')
Batteries = label(d2, 'Batteries_Average_reader')
Sensor = label(d3, 'Sensor')
Heaters = label(d4, 'HeaterBatchWriter')
Coolers = label(d5, 'CoolersBatchWriter')

while True:
    cool_on = False
    heat_on = False
    if Batteries.Ratio > 10 and On.Setting:
        temperature = Sensor.Temperature - 273.15
        target_temperature = Dial.Setting
        if temperature < target_temperature - 1:
            heat_on = True
        elif temperature > target_temperature + 1:
            cool_on = True

    Coolers.On = cool_on
    Heaters.On = heat_on
    yield_tick

```
### Mips
```
alias OnButton d0
alias TemperatureDial d1
alias Batteries_Average_reader d2
alias Sensor d3
alias HeaterBatchWriter d4
alias CoolersBatchWriter d5
j 31
bne 1 0 9
j 32
move r0 0
move r1 0
l r2 d2 Ratio
sgt r2 r2 10
l r3 d0 Setting
and r2 r2 r3
beq r2 0 28
l r2 d3 Temperature
sub r2 r2 273.15
l r3 d1 Setting
sub r6 r3 1
slt r4 r2 r6
beq r4 0 24
move r1 1
j 28
add r6 r3 1
sgt r4 r2 r6
beq r4 0 28
move r0 1
s d5 On r0
s d4 On r1
yield
j 7
```

## Turn on light if all slots that are occupied are ready for harvest

```
Hydroponic = label(d0, 'Hydroponic')
Lamp = label(d1, 'Lamp')

while True:
    lamp_on = True
    found_one = False

    a = 0
    while a < 4:  # TODO add for a in range
        if Hydroponic.Occupied[a]:
            found_one = True
            if Hydroponic.Growth[a] < 4:
                lamp_on = False
        a = a + 1
    Lamp.On = lamp_on and found_one
    yield_tick
```
### MIPS

```
alias Hydroponic d0
alias Lamp d1
j 24
bne 1 0 5
j 25
move r0 1
move r1 0
move r2 0
j 20
slt r3 r2 4
bne r3 0 12
j 21
ls r3 d0 r2 Occupied
beq r3 0 19
move r1 1
ls r3 d0 r2 Growth
slt r3 r3 4
beq r3 0 19
move r0 0
add r2 r2 1
j 9
and r3 r0 r1
s d1 On r3
yield
j 3
```

## Simple Ore request example using reagent

```
autolate = label(d0, "Autolate")
storage = label(d1, "Storage")

while True:
    if autolate.On:
        if autolate.Reagent_Required_Copper:
            storage.RequestHash = -404336834
        elif autolate.Reagent_Required_Silicon:
            storage.RequestHash = -290196476
        storage.ClearMemory = True
    yield_tick

```
### MIPS

```
alias Autolate d0
alias Storage d1
j 16
bne 1 0 5
j 17
l r0 d0 On
beq r0 0 15
lr r0 d0 Required Copper
beq r0 0 11
s d1 RequestHash -404336834
j 14
lr r0 d0 Required Silicon
beq r0 0 14
s d1 RequestHash -290196476
s d1 ClearMemory 1
yield
j 3
```
