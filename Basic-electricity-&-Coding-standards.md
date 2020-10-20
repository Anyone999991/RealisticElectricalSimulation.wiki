# Electrical system
## Input/Output
a) Input into an appliance

-This consists of a table with 2 keys - first is the input **voltage**, second is the input **current**.

b) Output from a power source

-Same rules apply to this one as to that of the input. First key is the voltage, second is the current.

## Current draw
a) Current draw coming from an appliance

-Obviously you can't just supply current without some sort of feedback from the appliance, so this is how it's done. The appliance has an output labeled something like _CurrentDraw_, which will output how many amps the appliance requires. The power source will then try to output at many amps as this value (of course still being limited by it's own capabilities).

b) Current draw coming into a power source

-As mentioned above, the current draw coming from an appliance will dictate how many amps a power source should output.

NOTE: Voltage in all of these cases tells both the power source and the appliance how many amps it CAN supply/use. For example, if you are powering a 230V 80W light bulb, then the max current it can use is 0.348A (80W / 230V). If your voltage drops to, say 115V, then the current will also drop by the percentage relative to the voltage drop (because current is directly proportional to the voltage flowing through a conductor). In this case the current draw would drop to 0.174A (50% drop). (You may notice that we cannot use the formula now, to get the "correct" formula, we need to divide the MAX voltage (230V) by the current (0.348A) at that voltage, which is around 660.9 ohms. Then, we can use the classical I = U/R formula to calculate current.)
