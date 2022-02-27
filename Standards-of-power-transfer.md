***
This page covers how RES appliances share information regarding power transfer. This is the most frequently changed part of this project, because we are constantly evolving the system to achieve a more and more realistic simulation, so just keep that in mind.
***

# Power transfer (from source to load)

Transferring power data to loads from sources is done using a table with predefined keys (all of which are string names).  
The two most important values are voltage and current, which boast these key names: `["Volt"]` and `["Curr"]`.

Following these is a value that defines the "type" of the voltage/current: `["CurrType"]`. Currently, only two types are defined, those being DC and AC current (0 and 1 respectively).

Circuits that run on AC have two additional keys on top of the three "main" ones, named `["Freq"]` and `["PhaseCount"]`. As the names suggest, the first one dictates the frequency of the AC source in Hertz, and the second one indicates phase count (ranging from 1 to anything really).
> A thing to keep in mind is that multi-phase appliances _can_ run on electrical systems which have less phases than however many that appliance needs. Of course, provided you decide to do something like this, you will be greeted with the appliance not running at nominal efficiency in the better case, and a bomb in the worse case.

Note that power table names (as in the variable name) should ideally reflect the current type they refer to (i.e. for a DC source it should be called something like `POSITIVE`, for AC it should be called for example `PHASE`).


# Load power feedback

Both AC and DC systems use an identical set of values for telling the power source how much current to output. They are defined in a table and their key names are the following: `["Resistance"]` and `["BackEMF"]`.

**Resistance** is the total resistance of the appliance circuit (including any circuit that could be connected to it in series/parallel). Because of the fact that this value is the entire circuit resistance, it allows us to simulate important features such as voltage drop across resistors and parallel circuitry.

**Back EMF** is electromotive force (or voltage) produced by the appliance that is opposing the voltage of the power source. As the BackEMF rises, the _total voltage_ in the circuit drops, therefor the flowing current also drops. This is most common for electric motors and batteries, as both of them lower the input current based on their specific parameters (for instance RPM/charge level).

Again, just like with the power source, the names of the variables for current draw should reflect the type of current that system uses, i.e. a DC appliance should have the current draw var named something like 'NEGATIVE', and for AC 'NEUTRAL'.