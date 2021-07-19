# Electrical system basics
## Power transfer

For transferring power data (i.e. Voltage, Current, etc.) to an appliance, a table is used with these keys (all names are the string var type): **"Volt"** = **Voltage**, **"Curr"** = **Current**. Both use standard units (Volts and Amperes, no kV or kA, etc.). 

For telling the appliance what type of current is being supplied, a key with the name **"CurrType"** is used. The value in it is a **number** ranging from 0 to 1, where 0 indicates DC and 1 indicates AC. 

Circuits that run on AC have two additional keys on top of the three "main" ones, named **"Freq"** and **"PhaseCount"**. As the names suggest, the first one indicates the frequency of the AC source in Hz, and the second one indicates phase count (1 - 3, if you use 2 you're weird lol).

Note that power table names (as in the variable name) should ideally reflect the current type they refer to (i.e. for a DC source it should be called something like 'POSITIVE', for AC it should be called for example 'PHASE' or 'PHASES' (multi-phase systems)).

## Current draw

Both AC and DC appliances use an identical system for telling the power source how much current to output. This system consists of a table containing two keys (at least for now): **"Resistance"** = **Total load resistance** and **"BackEMF"** = **Back electromotive force**.  

_Total load resistance_ is the resistance of all of the appliances in a single circuit. This allows for the simulation of voltage drop across loads connected in series (and, subsequently, current splits in parallel connections). This shall be covered more in-depth on a different page.  

_Back EMF_ is electromotive force (or voltage) produced by the appliance that is opposing that of the power source. The difference between these two creates a total voltage on the output, which (as back EMF rises) lowers the output current flowing through the appliance(s).

Again, just like with the power source, the names of the variables for current draw should reflect the type of current that system uses, i.e. a DC appliance should have the current draw var named something like 'NEGATIVE', and for AC 'NEUTRAL'.