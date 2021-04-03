# Electrical system basics
## Power transfer

For transfering power data (i.e. Voltage, Current, etc.) to an appliance, a table is used with these keys (all names are the string var type): **"Volt"** = **Voltage**, **"Curr"** = **Current**. Both use standard units (Volts and Amperes, no kV or kA, etc.). 

For telling the machine what type of current is being supplied, a key with the name **"CurrType"** is used. The value in it is a **number** ranging from 0 to 1, where 0 indicates DC and 1 indicates AC. 

Circuits that run on AC have two additional keys on top of the three "main" ones, named **"Freq"** and **"PhaseCount"**. As the names suggest, the first one indicates the frequency of the AC source in Hz, and the second one indactes phase count (1 - 3, if you use 2 you're weird lol).

Note that power table names (as in the variable) should ideally reflect the current type they output (i.e. for a DC source it should be called something like NEGATIVE, for AC it shoud be called for example PHASE or PHASES (multi-phase systems)).

## Current draw

**a) For DC circuits**

Because DC systems don't consist of multiple phases but only of a positive and negative terminal, the current draw is the negative terminal. To ensure consistency, the name should be NEGATIVE (of course additional info can be added, such as NEGATIVE_COMBINED).

**b) For AC circuits**

For single-phase AC circuits, it's basically the same as DC, only with a different name. For three-phase circuits, however, the current draw is the _sum of all thre phases_ instead of current draw per phase, otherwise it's the same. As AC circuits usually use live and neutral wires, the name should be NEUTRAL (again, additional info is allowed).