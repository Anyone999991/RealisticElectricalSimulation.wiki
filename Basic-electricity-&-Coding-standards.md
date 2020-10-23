# Electrical system basics
## Power transfer

For transfering power data (i.e. Voltage & Current) to an appliance, a table is used with these keys: Name **"Volt"** (MUST be a string) - **Voltage**, Name **"Cur"** (Same applies here) - **Current**.


Additionally, it is currently being planned to add three more keys to these tables (names are not specified yet). First one is current type - AC or DC.
Second is AC frequency (in Hz). Third is phase count (1 - 3 phase wires). We don't know what we will do with the 3 phase wiring yet, as there are both non-neutral and neutral cable types.

## Current draw

Obviously you can't just supply current without some sort of feedback from the appliance (because how do you know how much current it needs?), so this is how it's done. The appliance has an output named something like _CurrentDraw_, which will output how many amperes the appliance requires. The power source will then try to output as many amperes as this value (of course still being limited by it's own capabilities).

# Coding practices

This block contains some general things you should do to keep things consistent while coding.

1. Make sure to use _@trigger none_ in the head of the script (it will make sure the E2 code doesn't get executed when an input changes)
2. Use an interval of 100ms (this is for two reasons, A: it makes smooth holo movement possible, B: it's easier to do mathematical operations with)
3. When using scripts, it's better to call them in an if statement that gets triggered with the interval (`if(clk("clk")){ ... }` for example). Script usage will be covered on a different page in more detail.

