# System overview
THIS PAGE IS CURRENTLY WIP

The current system relies on the use of custom scripts (functions), that each serve a specific purpose (depending on the machine you are creating). The functions are made to be compatible with as many appliances as possible.  
The function output is _always_ a table containing all the important data it should return.  
_Important:_ All E2s should run at **100 ms** intervals, as that is the interval that allows both smooth holo operation and makes math very easy. If you do run an E2 at higher or lower intervals, don't yell at me for the script not performing how it should.

# Function overview
This block contains all the available functions, basic info about them, their inputs and their outputs. Inputs are always per function, outputs are per funtion "group", as many functions can have the same outputs.

## Function list and inputs
List of all currently available functions and their input data.  
Input info syntax: Var name - Var pos - Info  
**Jump to function:**
* [Permanent magnet alternator](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#permanent-magnet-alternator)
* [Excitated alternator](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#excitated-alternator)
* [Permanent magnet dynamo](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#permanent-magnet-dynamo)
* [Excitated dynamo](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#excitated-dynamo)
* [DC brushed permanent magnet electromotor](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#dc-brushed-permanent-magnet-electromotor)
* [Induction electromotor](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#induction-electromotor)
* [DC Appliance](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#dc-appliance)
* [AC Appliance](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#ac-appliance)
* [Full bridge rectifier](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#full-bridge-rectifier-single-phase)


### Permanent magnet alternator
_Overview:_ An alternator (a generator that produces AC current) with permanent magnets in the rotor (the magnets produce constant magnetic fields, therefor voltage is induced into the winding without the need of any external source (excluding the rotational force of course)).

_Name & Inputs:_ `permAlternator(GenRPM, NEUTRAL:table, WindingNominalVoltage, WindingResistance, PolePairCount, StatorPhaseCount, MaxResTorque, CurTemp, AmbTemp, Dead)`

_Input info:_
* GenRPM - 1 - The alternator rotor RPM (coming from some sort of rotational power source)
* NEUTRAL - 2 - The neutral terminal of the alternator (see [Standards of power transfer](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Standards-of-power-transfer) for more info)
* WindingNominalVoltage - 3 - Nominal induced voltage of the stator winding at nominal rotor RPM
* WindingResistance - 4 - Resistance of the winding, determines maximum current output (I = U/R, note that this is resistance PER phase)
* PolePairCount - 5 - The amount of pole-pairs in the stator (per phase). This, together with the running frequency, sets the nominal rotor RPM, according to the formula   
`n = (50 * 60) / p`, where n = RPM, f = frequency and p = pole-pair count
* StatorPhaseCount - 6 - The amount of phases of the alternator (1 or 3, 2 is "forbidden")
* MaxResTorque - 7 - Max torque created on the rotor at nominal load (scales linearly with current, will exceed this value if current exceeds nominal levels)
* CurTemp - 8 - Current temperature of the stator winding, used for temperature calculations within the script
* AmbTemp - 9 - Sets the ambient temperature of the alternator
* Dead - 10 - Tells the alternator if it has failed beyond operation


### Excitated alternator
_Overview:_ An alternator (a generator that produces AC current) with a coil in the rotor (requires external power to produce magnetic fields which induce voltage into the stator winding, also known as "excitation").

_Name & Inputs:_ `excitatedAlternator(GenRPM, EXC_POSITIVE:table, ExcWindingVolt, ExcWindingRes, NEUTRAL:table, WindingNominalVoltage, WindingResistance, PolePairCount, StatorPhaseCount, MaxResTorque, CurTemp, AmbTemp, Dead)`  

_Input info:_
* GenRPM - 1 - Same as the permAlternator one
* EXC_POSITIVE - 2 - The power input of the excitation coil (DC ONLY)
* ExcWindingVolt - 3 - Nominal voltage of the excitation coil winding
* ExcWindingRes- 4 - Excitation coil winding resistance (determines the operating current of the excitation coil)
* All the other inputs are the same as that of the [perm. magnet alternator](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#permanent-magnet-alternator)


### Permanent magnet dynamo
_Overview:_ A dynamo (a generator that produces DC current) with permanent magnets in the rotor.

_Name & Inputs:_ `permDynamo(GenRPM, NominalRPM, NEGATIVE:table, WindingNominalVoltage, WindingResistance, MaxResTorque, CurTemp, AmbTemp, Dead)`

_Input info:_
* GenRPM - 1 - Same as before, the RPM of the rotor produced by some sort of motor
* NominalRPM - 2 - The nominal running RPM of the dynamo (god damn it why do I have to use a var for this instead of something more realistic)
* NEGATIVE - 3 - Negative terminal of the dynamo (see [Standards of power transfer](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Standards-of-power-transfer) for more info)
* All other inputs are identical to that of the [perm. magnet alternator](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#permanent-magnet-alternator)


### Excitated dynamo
_Overview:_ A dynamo (a generator that produces DC current) with a coil in the rotor (see [Excitated alternator](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#excitated-alternator) for more info).

_Name & Inputs:_ `excitatedDynamo(GenRPM, NominalRPM, EXC_POSITIVE:table, ExcWindingVolt, ExcWindingRes, NEGATIVE:table, WindingNominalVoltage, WindingResistance, MaxResTorque, CurTemp, AmbTemp, Dead)`

_Input info:_
* Excitation related inputs match those of the [excitated alternator](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#excitated-alternator)
* All other inputs match those of the [permanent magnet dynamo](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#permanent-magnet-dynamo)


### DC Brushed permanent magnet electromotor
_Overview:_ An electromotor that runs on DC (brushed) with a pair of permanent magnets in the stator.

_Name & Inputs:_ `permMotorDC(POSITIVE:table, WindingVolt, WindingResistance, MaxRPM, MaxTorque, LoadTorque, RotorWeight, CurRPM, CurTemp, AmbTemp, Dead)`

_Input info:_
* POSITIVE - 1 - Power input for the electromotor (labeled POSITIVE because it's for a DC power system)
* WindingVolt - 2 - The nominal voltage of the motor winding
* WindingResistance - 3 - Resistance of the winding coil
* MaxRPM - 4 - Maximum running RPM of the motor
* MaxTorque - 5 - Maximum produced torque from the motor (in Nm)
* LoadTorque - 6 - Opposing torque produced on the motor shaft (Use this to load the motor. Note: it WILL reverse the rotor rotation if it is kept at a constant value)
* RotorWeight - 7 - Sets the "weight" of the rotor. Ranges from 0.01 - 0.99, the higher the weight, the slower the RPM gain but also the slower the RPM drop
* CurRPM - 8 - Current RPM of the motor. See [Function usage](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Function-setup-and-usage) for more info
* CurTemp - 9 - Current temperature of the motor winding. Again, see [Function usage](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Function-setup-and-usage) for more info
* AmbTemp - 10 - Current ambient temperature around the motor (the winding's temperature will attempt to reach this temperature when idle)
* Dead - 11 - Tells the motor if it died


### Induction electromotor
_Overview:_ An electromotor that runs on AC with a squirrel cage as the rotor.

_Name & Inputs:_ `permInductionMotor(PHASE:table, WindingVolt, WindingResistance, RunningFreq, PolePairCount, PhaseCount, MaxTorque, LoadTorque, RotorWeight, CurRPM, CurTemp, AmbTemp, Dead)`

_Input info:_
* PHASE - 1 - Power input for the electromotor (labeled PHASE because it's for an AC power system)
* WindingVolt - 2 - Nominal voltage of the stator winding
* WindingResistance - 3 - Resistance of the stator winding
* RunningFreq - 4 - Operating frequency of the electromotor (sets at which frequency the nominal RPM are reached)
* PolePairCount - 5 - Sets the amount of pole-pairs in the stator winding. Together with the running frequency, this sets the nominal RPM according to the formula  
`n = (f * 60) / p`, where n = nominal RPM, f = frequency, p = pole-pair count
* PhaseCount - 6 - Amount of stator winding phases
* The rest of the inputs are identical to that of the DC brushed electromotor


### DC Appliance
_Overview:_ An appliance is a basic script which allows you to turn the power from this system into a value ranging from 0 to 1. Use it to power anything that doesn't need a motor or any of the fancier scripts (for example a display).

_Name & Inputs:_ `applianceDC(POSITIVE:table, ApplianceVoltage, ApplianceResistance, CurTemp, AmbTemp, Dead)`

_Input info:_
* POWER_IN - 1 - The power input of the appliance
* ApplianceVoltage - 2 - The nominal running voltage of the appliance
* ApplianceResistance - 3 - The appliance nominal resistance (sets the current draw)
* CurTemp - 4 - The current temperature of the appliance
* AmbTemp - 5 - The current ambient temperature around the appliance
* Dead - 6 - Tells the script if the appliance is operational or not


### AC Appliance
_Overview:_ An appliance that runs only on AC, otherwise it is identical to the DC one.

_Name & Inputs:_ `applianceAC(PHASE:table, ApplianceVoltage, ApplianceResistance, RunningFreq, PhaseCount, CurTemp, AmbTemp, Dead)`

_Input info:_
* First three inputs are "identical" to the DC appliance
* RunningFreq - 4 - The running frequency of the appliance (Hz)
* PhaseCount - 5 - Amount of phases the appliance runs on
* Last two inputs are also the same as DC


### Full Bridge Rectifier (Single-phase)
_Overview:_ "Hi, I'd like to make a FULL BRIDGE RECTIFIER" - Memes aside, a rectifier is a device that changes AC current into DC current (rectifies it). The full bridge rectifier is the greatest of them all, because it rectifies both waves of the AC cycle, therefor the output DC voltage (and by extension power) is much more stable.

_Name & Inputs:_ `fullBridgeRectifier(PHASE:table, NEGATIVE_LOAD:table, InternalResistance)`

_Input info:_
* PHASE - 1 - The AC current input into the rectifier
* NEGATIVE_LOAD - 2 - The DC current draw from the rectifier's output
* InternalResistance - 3 - The internal resistance of the rectifier (causes losses)




## Function outputs
Information about the function outputs. Split into function groups, as noted in [Function overview](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#function-overview).  
Syntax: Var name (additional info) - Key name - Var description (as of now, all variables returned are _numbers_)

### Generators
* Voltage - "Volt" - The voltage being produced by the generator
* Current - "Curr" - The current (amps) being produced by the generator
* Current Type - "CurrType" - The type of the produced current (see [Standards of power transfer](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Standards-of-power-transfer) for more information on this plus the two upcoming vars)
* Frequency (Alternators only) - "Freq" - The frequency of the output current
* Phase Count (Alternators only) - "PhaseCount" - The output phase count
* Temperature Change - "TempChng" - Defines the temperature change per tick
* Rotor Load - "Load" - The torque being created on the rotor (shaft) of the generator (Nm)
* Excitation Negative - "ExcNegative" (Excitated generators only) - The negative terminal of the excitation power input (excitation current draw, called Negative because it's DC)


### Appliances
* NEGATIVE (DC only) - "NEGATIVE" - The negative terminal of the appliance (current draw for DC circuits)
* NEUTRAL (AC only) - "NEUTRAL" - The neutral terminal of the appliance (current draw for AC circuits)
* Work - "Work" - The work being done by the appliance (ranges from 0 - 1, where 1 is the appliance running at optimal "speed")
* Temperature Change - "TempChng" - Determines the change in appliance temperature per tick. The maximum temperature of an appliance at *nominal* current is `AmbientT + 60`. As for the temperature limit, set it to something like 95 °C (you can adjust this to your liking).


### Electromotors
* NEGATIVE (DC only, table) - "NEGATIVE" - Negative terminal of the motor (DC current draw)
* NEUTRAL (AC only, table) - "NEUTRAL" - Neutral terminal of the motor (AC current draw)
* RPM Change - "RPMChng" - Value for the change of the motor RPM. More info on the function usage page
* Torque - "Torque" - Currently produced torque from the motor on the rotor (in Nm)
* Power - "Power" - MECHANICAL power produced from the motor (in kW)
* Temperature Change - "TempChng" - Value for the change of the winding temperature per tick. Maximum temperature of the winding at *nominal* current is `AmbientT + 110`. The temperature limit should be somewhere around 105 °C.

_Additional outputs:_
* Slip (AC only) - "Slip" - Percentage between the RPM of the rotor and the stator field "RPM" (how much slower the rotor is spinning compared to the frequency of the input current)
* Maximum RPM (AC only) - "MaxRPM" - The maximum nominal RPM of the electromotor
* Stator Field RPM (AC only) - "SF_RPM" - The "RPM" of the magnetic field in the stator


### Rectifiers
* NEUTRAL - "NEUTRAL" - The neutral terminal of the rectifier (AC current draw)
* Voltage - "Volt" - Produced voltage by the rectifier
* Current - "Curr" - Produced current by the rectifier
* Current type - "CurrType" - A static value (for now) that returns 0, identifying that the output current is DC
