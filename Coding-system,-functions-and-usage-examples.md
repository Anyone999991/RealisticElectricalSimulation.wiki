# System overview
THIS PAGE IS CURRENTLY WIP

The current system relies on the use of custom scripts (functions), that each serve a specific purpose (depending on the machine you are creating). The functions are made to be compatible with as many appliances as possible.  
The function output is _always_ a table containing all the important data it should return.  
_Important:_ All E2s should run at **100 ms** intervals, as that is the interval that allows both smooth holo operation and makes math very easy. If you do run an E2 at higher or lower intervals, don't yell at me for the script not performing how it should.

# Function overview
This block contains all the available functions, their inputs and their outputs. Inputs are always per function, outputs are per funtion "group", as many functions can have the same outputs.

## Function list and inputs
List of all currently available functions and their input data.  
Info syntax: Var name - Var pos - Info  
**Jump to function list:**
* [Permanent magnet alternator](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system,-functions-and-usage-examples#permanent-magnet-alternator)
* [Excitated alternator](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system,-functions-and-usage-examples#excitated-alternator)
* [Permanent magnet dynamo](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system%2C-functions-and-usage-examples/_edit#permanent-magnet-dynamo)
* [Excitated dynamo](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system%2C-functions-and-usage-examples/_edit#excitated-dynamo)

### Permanent magnet alternator
_Name & Inputs:_ `permAlternator(GenRPM, RunningFreq, NEUTRAL, WindingNominalVoltage, WindingResistance, PolePairCount, StatorPhaseCount, MaxResTorque)`

_Input info:_
* GenRPM - 1 - The alternator rotor RPM (coming from some sort of engine)
* RunningFreq - 2 - The frequency of the output current at nominal RPM
* NEUTRAL - 3 - The neutral terminal of the alternator (see [Standards of power transfer](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Standards-of-power-transfer) for more info)
* WindingNominalVoltage - 4 - Nominal induced voltage of the stator winding at nominal rotor RPM
* WindingResistance - 5 - Resistance of the winding, determines maximum current output (I = U/R, note that this is resistance PER phase)
* PolePairCount - 6 - The amount of pole-pairs in the stator (per phase). This, together with the running frequency, sets the nominal rotor RPM, according to the formula   
`n = (f * 60) / p`, where n = RPM, f = frequency and p = pole-pair count
* StatorPhaseCount - The amount of phases of the alternator (1 or 3, 2 is forbidden)
* MaxResTorque - 7 - Maximum resistive torque that can be produced on the rotor at nominal load (keep in mind that the torque WILL go over this value if extreme loads are present)

### Excitated alternator
_Name & Inputs:_ `excitatedAlternator(GenRPM, EXC_POSITIVE:table, ExcWindVolt, ExcWindRes, RunningFreq, NEUTRAL, WindingNominalVoltage, WindingResistance, PolePairCount, StatorPhaseCount, MaxResTorque)`  

_Input info:_
* GenRPM - 1 - Same as the permAlternator one
* EXC_POSITIVE - 2 - The power input of the excitation coil (DC ONLY)
* ExcWindVolt - 3 - Nominal voltage of the excitation coil winding
* ExcWindRes - 4 - Excitation coil winding resistance (determines the operating current of the excitation coil)
* All the other inputs are the same as that of the perm. magnet alternator

### Permanent magnet dynamo
_Name & Inputs:_ `permDynamo(GenRPM, NominalRPM, NEGATIVE, WindingNominalVoltage, WindingResistance, MaxResTorque)`

_Input info:_
* GenRPM - 1 - Same as before, the RPM of the rotor
* NominalRPM - 2 - The nominal running RPM of the dynamo (god damn it why do I have to use a var for this instead of something more realistic)
* NEGATIVE - 3 - Negative terminal of the dynamo (see [Standards of power transfer](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Standards-of-power-transfer) for more info)
* All other inputs are identical to that of the alternator

### Excitated dynamo
_Name & Inputs:_ `excitatedDynamo(GenRPM, NominalRPM, EXC_POSITIVE:table, ExcWindVolt, ExcWindRes, NEGATIVE, WindingNominalVoltage, WindingResistance, MaxResTorque)`

_Input info:_
* Excitation related inputs match those of the excitated alternator
* All other inputs match those of the permanent magnet dynamo

## Function outputs
Information about the function outputs. Split into function groups, as described in [Function overview].  
Syntax: Var name (additional info) - Key name - Var description (as of now, all variables returned are _numbers_)

### Generators
* Voltage - "Volt" - The voltage being produced by the generator
* Current - "Curr" - The current (amps) being produced by the generator
* CurType - "CurrType" - The type of the produced current (see [Standards of power transfer](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Standards-of-power-transfer) for more information on this plus the two upcoming vars)
* Frequency (Alternators only) - "Freq" - The frequency of the output current
* PhaseCount (Alternators only) - "PhaseCount" - The output phase count
* RotorLoad - "Load" - The torque being created on the rotor (shaft) of the generator (Nm)
* ExcNegative - "ExcNegative" (Excitated generators only) - The negative terminal of the excitation power input (excitation current draw, called Negative because it's DC)

### Appliances (The "do all" script)
* NEGATIVE (DC only) - "NEGATIVE" - The negative terminal of the appliance (current draw for DC circuits)
* NEUTRAL (AC only) - "NEUTRAL" - The neutral terminal of the appliance (current draw for AC circuits)
* Work - "Work" - The work being done by the appliance (ranges from 0 - 1, where 1 is the appliance running at optimal "speed")
* DamageChange - "DmgChng" - Determines how much damage is added to the appliance every clk (`Damage += DmgChng`). The threshold at which the appliance should die is 100 damage (`if(Damage >= 100){ Dead = 1 }`)

# Example of an alternator script usage

`ALT_DATA = alternator(...)` -Calling the function and gathering it's data in a var  
`Voltage = ALT_DATA["Volt", number]` -Assigning the produced voltage from the alternator to another var  
`Current = ALT_DATA["Curr", number]` -Assigning the produced current from the alternator to another var  
(Of course you can add more depending on how many vars you need)

It is really quite straight forward, the biggest mistake you can make is calling the function for every single var separately (like seriously, don't do that).

