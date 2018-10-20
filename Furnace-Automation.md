# Dual IC circuit for automatic furnace alloys

Setup furnace with chutes, pumps and vents.
Require
* 1 Sealed furnace room that handle vacuum conditions
* 2 IC10 with housing
* 1 Activation Button
* 1 Hash selector
* 1 Furnace
* 2 Active vents
* 1 Pasive vent outside base
* 1 PressureRegulator
* 1 Volume Pump
* n Chutes to connect Furnace outside room
* Pipe Connection to 66% H2 O2 mix at ~-100c


Input the correct ratio of ores for the desired alloy. Select the Alloy hash on the AlloyHash device. Hit Button to initialize cycle then wait.

fuel_pressure in Co IC may need adjusting depending on the fuel temp

## Main IC PyMips
```
furnace = label(d0, "Furnace")  # Furnace
furnace_co_1 = label(d1, "CoIC")  # IC hosing for CoProcesser
furnace_pump = label(d2, "OutPump")  # Volume pump to empty furnace outpipe to outside
outpipe_vent = label(d3, "OutVent")  # Active vent to vent Furnace outpipe into furnace room set outward (used to completely empty outpipe)
room_vent = label(d4, "RoomVent")  # Active vent to vacuum furnace room set inward
online = label(d5, "Switch")  # Button switch to Activate. Can also Deactivate cycle in state 1

# Reset
state = 0
furnace_pump.On = False
outpipe_vent.On = False

# Main Loop
while True:
    db.Setting = state
    room_vent_on = True
    if state == 0:
        # Idle state
        room_vent_on = False
        if online.Setting:
            state = 1
    elif state == 1 or state == 11:
        # Cleaning Phase
        if online.Setting:  # Allow abort while in cleaning phase
            state = 11
        # Check vent
        furnace_pump.Setting = 100
        out_1_on = True
        vent_1_on = False
        if furnace.Pressure < 1:
            vent_1_on = True
            if furnace.Pressure == 0:
                out_1_on = False
                vent_1_on = False
                state += 1
        furnace_pump.On = out_1_on
        outpipe_vent.On = vent_1_on

    elif state == 2:
        # Prime furnace
        # Wait for coprocessor to change state
        yield_tick
        tmp = furnace_co_1.Setting
        if tmp:
            state = tmp
    elif state == 3:
        furnace.Activate = True
        yield_tick # Wait a bit for the fuel to ignite
        yield_tick
        yield_tick
        state = 4
    elif state == 4:
        # Process Input
        if not furnace.Occupied[0]:
            yield_tick
            if not furnace.Occupied[0]:
                state = 5
        elif furnace.Temperature < 900:
            # Presmelt failed reprime
            state = 1

    elif state == 5:
        # Process Furnance content
        # Wait for coprocessor to change state
        yield_tick
        tmp = furnace_co_1.Setting
        if tmp:
            state = tmp
    elif state == 12:
        state = 0

    room_vent.On = room_vent_on
    yield_tick

```

## Main IC MIPS
```
alias Furnace d0
alias CoIC d1
alias OutPump d2
alias OutVent d3
alias RoomVent d4
alias Switch d5
move r0 0
s d2 On 0
s d3 On 0
j 80
bne 1 0 12
j 81
s db Setting r0
move r1 1
bne r0 0 20 
move r1 0
l r2 d5 Setting
beq r2 0 19
move r0 1
j 78
seq r2 r0 1
seq r3 r0 11
or r2 r2 r3
beq r2 0 42
l r2 d5 Setting
beq r2 0 27
move r0 11
s d2 Setting 100
move r2 1
move r3 0
l r4 d0 Pressure
slt r4 r4 1
beq r4 0 39
move r3 1
l r4 d0 Pressure
bne r4 0 39 
move r2 0
move r3 0
add r0 r0 1
s d2 On r2
s d3 On r3
j 78
bne r0 2 48 
yield
l r4 d1 Setting
beq r4 0 47
move r0 r4
j 78
bne r0 3 55 
s d0 Activate 1
yield
yield
yield
move r0 4
j 78
bne r0 4 70 
ls r5 d0 0 Occupied
xor r5 r5 1
beq r5 0 65
yield
ls r5 d0 0 Occupied
xor r5 r5 1
beq r5 0 64
move r0 5
j 69
l r5 d0 Temperature
slt r5 r5 900
beq r5 0 69
move r0 1
j 78
bne r0 5 76 
yield
l r4 d1 Setting
beq r4 0 75
move r0 r4
j 78
bne r0 12 78 
move r0 0
s d4 On r1
yield
j 10
```

## Co IC PyMips
```
furnace_main_processor = label(d0, "MainIC")  # IC housing of main processor
furnace = label(d2, "Furnace")  # Furnace
selector = label(d3, "AlloyHash")  # Alloy selector. Hash Memory or other device with Setting
fuel_regulator = label(d4, "FuelReg")  # Pressure regulator. Connected to furnace Inpipe 66 % H2 at -100C
furnace_pump = label(d5, "OutPump")  # Volume pump to empty furnace outpipe to outside

# Reset
state = 0
db.Setting = state

# Main Loop
while True:
    state = furnace_main_processor.Setting
    selector_id = selector.Setting

    if state == 2:
        # Prime the furnace with fuel
        fuel_pressure = 0
        if selector_id == -654790771 or selector_id == -82508479: # Steel Solder
            fuel_pressure = 15
        elif selector_id == 502280180:  # Electrum
            fuel_pressure = 30
        elif selector_id == -297990285:  # Invar
            fuel_pressure = 140
        elif selector_id == 1058547521:  # Constantan
            fuel_pressure = 35

        fuel_regulator.Setting = fuel_pressure + 1

        fuel_regulator_on = True
        if furnace.Pressure >= fuel_pressure:
            fuel_regulator_on = False
            db.Setting = 3
        fuel_regulator.On = fuel_regulator_on

    elif state == 5:
        # Burn state. Wait for smelt is ready
        pressure = furnace.Pressure
        temp = furnace.Temperature

        max_pressure = 99999
        max_temp = 99999
        out_1_on = False

        if selector_id == -654790771:  # Steel
            min_pressure = 100
            min_temp = 100
        elif selector_id == 502280180:  # Electrum
            min_pressure = 800
            max_pressure = 2400
            min_temp = 700
            max_temp = 10000
        elif selector_id == -82508479:  # Solder
            min_pressure = 300
            max_pressure = 3500
            min_temp = 300
            max_temp = 2000
        elif selector_id == -297990285:  # Invar
            min_pressure = 6000
            max_pressure = 7000
            min_temp = 1200
            max_temp = 2000
        elif selector_id == 1058547521:  # Constantan
            min_pressure = 100
            max_pressure = 10000
            min_temp = 1000
            max_temp = 1500

        if pressure > max_pressure:
            # Furnace out pump On lower pressure
            furnace_pump.Setting = 1
            out_1_on = True
        elif temp > max_temp:
            # Wait for cool
            yield_tick
        elif pressure > min_pressure and temp > min_temp:
            # Target condition
            furnace.Open = True
            yield_tick
            furnace.Open = False
            # State Empty and shutdown
            db.Setting = 11
        else:
            # Unable to smelt. Maybe we had to many ores and temp fall to fast
            # Retry
            db.Setting = 1

        furnace_pump.On = out_1_on
    else:
        # Inactive Ensure fuelpump is off
        fuel_regulator.On = False
        db.Setting = 0

    yield_tick
```

## Co IC MIPS
```
alias MainIC d0
alias Furnace d2
alias AlloyHash d3
alias FuelReg d4
alias OutPump d5
move r0 0
s db Setting r0
j 95
bne 1 0 10
j 96
l r0 d0 Setting
l r1 d3 Setting
bne r0 2 38 
move r2 0
seq r3 r1 -654790771
seq r4 r1 -82508479
or r3 r3 r4
beq r3 0 20
move r2 15
j 28
bne r1 502280180 23 
move r2 30
j 28
bne r1 -297990285 26 
move r2 140
j 28
bne r1 1058547521 28 
move r2 35
add r3 r2 1
s d4 Setting r3
move r3 1
l r4 d2 Pressure
sge r4 r4 r2
beq r4 0 36
move r3 0
s db Setting 3
s d4 On r3
j 94
bne r0 5 92 
l r4 d2 Pressure
l r5 d2 Temperature
move r6 99999
move r7 99999
move r8 0
bne r1 -654790771 48 
move r9 100
move r10 100
j 71
bne r1 502280180 54 
move r9 800
move r6 2400
move r10 700
move r7 10000
j 71
bne r1 -82508479 60 
move r9 300
move r6 3500
move r10 300
move r7 2000
j 71
bne r1 -297990285 66 
move r9 6000
move r6 7000
move r10 1200
move r7 2000
j 71
bne r1 1058547521 71 
move r9 100
move r6 10000
move r10 1000
move r7 1500
sgt r11 r4 r6
beq r11 0 76
s d5 Setting 1
move r8 1
j 90
sgt r11 r5 r7
beq r11 0 80
yield
j 90
sgt r11 r4 r9
sgt r12 r5 r10
and r11 r11 r12
beq r11 0 89
s d2 Open 1
yield
s d2 Open 0
s db Setting 11
j 90
s db Setting 1
s d5 On r8
j 94
s d4 On 0
s db Setting 0
yield
j 8
```