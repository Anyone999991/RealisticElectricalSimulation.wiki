# System overview
The current system relies on the use of custom scripts (functions), that each serve a specific purpose (depending on the appliance you are creating). The functions are made to be compatible with as many appliances as possible.  
The function output is _always_ a table containing all the important data it should return.
NOTE: This page is currently WIP

## Variables and their outputs
This block contains most of the variables the functions output and their info. Split into individual ones for convenience.  
Syntax: Var name (additional note) - Key name - Var description (as of now, all variables returned are _numbers_)

### Generators
* Voltage - "Volt" - The voltage being produced by the generator
* Current - "Curr" - The current (amps) being produced by the generator
* CurType - "CurrType" - The type of the produced current (see [Standards of power transfer](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Standards-of-power-transfer) for more information on this plus the two upcoming vars)
* Frequency (Alternators only) - "Freq" - The frequency of the output current
* PhaseCount (Alternators only) - "PhaseCount" - The output phase count
* RotorLoad - "Load" - The torque being created on the rotor (shaft) of the generator (Nm)
* ExcNegative - "ExcNegative" (Excitated generators only) - The negative terminal of the excitation power input (excitation current draw, called Negative because it's DC)

# Example of an alternator script usage

`ALT_DATA = alternator(...)` -Calling the function and gathering it's data in a var  
`Voltage = ALT_DATA["Volt", number]` -Assigning the produced voltage from the alternator to another var  
`Current = ALT_DATA["Curr", number]` -Assigning the produced current from the alternator to another var  
(Of course you can add more depending on how many vars you need)

It is really quite straight forward, the biggest mistake you can make is calling the function for every single var separately (like seriously, don't do that).

