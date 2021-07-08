**WIP**
This page covers the individual setup and usage of every script (function) currently available.  
Information about inputs and outputs can be viewed [here](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Coding-system-and-function-info#function-overview).

# Function list
**Note:**  
* All variable names are only reference. You can change them to your own liking.
* All numbers can and should be changed to your needs (for example NominaRPM).
* All varibles with * at the end are optional
* All variables with # at the end should not be defined in @persists if they are defined in @outputs
* All values with ~ before them can be substitued for an optional variable (for example if you want to have them in a config)

**Syntax:** 
* Inputs/Outputs
* Persists
* Pre-function code (if needed) 
* Function setup
* Function output data gathering
* Additional function code (if needed)

**List:**
* [Permanent magnet alternator](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Function-setup-and-usage#permanent-magnet-alternator)
* [Excitated alternator]()
* [Permanent magnet dynamo](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Function-setup-and-usage#permanent-magnet-dynamo)
* [Excitated dynamo](https://github.com/Anyone999991/RealisticElectricalSimulation/wiki/Function-setup-and-usage#excitated-dynamo)
* [DC brushed permanent electromotor]()
* [DC appliance]()
* [AC appliance]()


# Individual function setup info

## Permanent magnet alternator

_Inputs/Outputs:_  
`@inputs NEUTRAL GenRPM(only if this E2 does not include the mechanical power source for the dynamo)`  
`@outputs [PHASE ALTERNATOR_DATA*]:table  GenVoltage* GenCurrent* CurrType* Freq* PhaseCount* ResistiveTorque*`

_Persists:_  
`@persist [ALTERNATOR_DATA#]:table GenVoltage# GenCurrent# CurrType# Freq# PhaseCount# ResistiveTorque#`

_Function setup:_  
`ALTERNATOR_DATA = permAlternator(GenRPM, NEUTRAL, ~230, ~23, ~1, ~1, ~100)`

_Output data gathering:_  
`GenVoltage = ALTERNATOR_DATA["GenVoltage", number]`  
`GenCurrent = ALTERNATOR_DATA["GenCurrent", number]`  
`CurrType = ALTERNATOR_DATA["CurrType", number]`  
`Freq = ALTERNATOR_DATA["Freq", number]`  
`PhaseCount = ALTERNATOR_DATA["PhaseCount", number]`  
`ResistiveTorque = ALTERNATOR_DATA["Load", number]`


_Additional function code:_  
`PHASE["Volt", number] = GenVoltage`   
`PHASE["Curr", number] = GenCurrent`  
`PHASE["CurrType", number] = CurrType`  
`PHASE["Freq", number] = Freq`  
`PHASE["PhaseCount", number] = PhaseCount`  

## Permanent magnet dynamo

_Inputs/Outputs:_  
`@inputs NEGATIVE GenRPM(only if this E2 does not include the mechanical power source for the dynamo)`  
`@outputs [POSITIVE DYNAMO_DATA*]:table  GenVoltage* GenCurrent* CurrType* ResistiveTorque*`

_Persists:_  
`@persist [DYNAMO_DATA#]:table GenVoltage# GenCurrent# CurrType# ResistiveTorque#`

_Function setup:_  
`DYNAMO_DATA = permDynamo(GenRPM, ~1500, NEGATIVE, ~230, ~23, ~100)`

_Output data gathering:_  
`GenVoltage = DYNAMO_DATA["GenVoltage", number]`  
`GenCurrent = DYNAMO_DATA["GenCurrent", number]`  
`CurrType = DYNAMO_DATA["CurrType", number]`  
`ResistiveTorque = DYNAMO_DATA["Load", number]`

_Additional function code:_  
`POSITIVE["Volt", number] = GenVoltage`   
`POSITIVE["Curr", number] = GenCurrent`  
`POSITIVE["CurrType", number] = CurrType`

## Excitated dynamo

_Inputs/Outputs:_  
`@inputs NEGATIVE EXC_POSTIVE:table GenRPM(only if this E2 does not include the mechanical power source for the dynamo)`  
`@outputs [POSITIVE DYNAMO_DATA*]:table EXC_NEGATIVE  GenVoltage* GenCurrent* CurrType* ResistiveTorque*`

_Persists:_  
`@persist [DYNAMO_DATA#]:table GenVoltage# GenCurrent# CurrType# ResistiveTorque#`

_Function setup:_  
`DYNAMO_DATA = excitatedDynamo(GenRPM, ~1500, EXC_POSITIVE, ~24, ~48, NEGATIVE, ~230, ~23, ~100)`

_Output gathering:_  
`GenVoltage = DYNAMO_DATA["GenVoltage", number]`  
`GenCurrent = DYNAMO_DATA["GenCurrent", number]`  
`CurrType = DYNAMO_DATA["CurrType", number]`  
`ResistiveTorque = DYNAMO_DATA["Load", number]`

_Additional function code:_  
`POSITIVE["Volt", number] = GenVoltage`   
`POSITIVE["Curr", number] = GenCurrent`  
`POSITIVE["CurrType", number] = CurrType`