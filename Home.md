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
j 33
bne 1 0 9
j 34
move r0 0
move r1 0
l r2 d2 Ratio
sgt r2 r2 10
l r3 d0 Setting
and r2 r2 r3
bne r2 0 17
j 30
l r2 d3 Temperature
sub r2 r2 273.15
l r3 d1 Setting
sub r5 r3 1
slt r4 r2 r5
bne r4 0 29
add r5 r3 1
sgt r4 r2 r5
bne r4 0 27
j 30
move r0 1
j 30
move r1 1
s d5 On r0
s d4 On r1
yield
j 7
```

## Test if any slot is ready for harvest

```
Hydroponic = label(d0, 'Hydroponic')
Lamp = label(d1, 'Lamp')

while True:
    Lamp.On = False
    a = 0
    while a < 3:  # TODO add for a in range
        if Hydroponic.Growth[a] >= 1:
            Lamp.On = True
        a = a + 1
    yield_tick
```
### MIPS

```
alias Hydroponic d0
alias Lamp d1
j 20
bne 1 0 5
j 21
s d1 On 0
move r0 0
j 18
slt r1 r0 3
bne r1 0 11
j 19
ls r1 d0 r0 Growth
sge r1 r1 1
bne r1 0 15
j 16
s d1 On 1
add r1 r0 1
move r0 r1
j 8
yield
j 3
```
