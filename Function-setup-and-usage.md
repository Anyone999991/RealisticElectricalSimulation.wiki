This page covers the usage and setup of every function (or script if you will) in RES.  

***WIP***

# E2 Code structure
Here I will describe how you *can* set up your E2 to work with the RES scripts (of course you can do it your own way, but this is how I usually do it not just for RES E2s).


## Header and initialization
When using specific initialization code blocks, you may run into an issue where one of the functions errors out upon duping the chip, saying it is undefined. This only occurs when you are using an initialization block of this type:
```
if(first()|dupefinished()){
    <code init>
}
```
It is quite apparent why it is the case; the E2 is technically running before the dupefinished function fires, therefor it could attempt to try running the script without it being defined. There is a way to fix this however. You can either switch the function `dupefinished()` for `duped()`, but this may cause other issues.  
There is another way to get around this:
1. In the header of the E2, define a persist called something like 'Run' (it is also a good idea to put `@trigger none` in there, unless you absolutely require not having it)
2. Above the `if(first()|dupefinished())` block, create another block of code like this:
```
if(first()|duped()){
    Run = 0
}
```

3. Put a _timer_ with the name "run" set to 500ms (this can be probably lower) into the initialization block
4. Write another block of code below the initialization part as follows:
```
if(clk("run")){
    Run = 1
}
if(Run){
    timer("clk", 100)
}
```

As you already may be able to guess, this prolongs the start of the E2's clock timer (or interval). It is worth noting that all of this will not work if you place the functions outside of an `if(clk("clk"))` code block. In that case it would be better to use the first method I described. One of the downsides of this method is that there's a slight delay during every dupe of the E2, but personally it is not that big of an issue.


## Script usage
As noted before, scripts should always be ran in an `if(clk("clk"))` code block (especially when using the delay method). Not only does it prevent them from being called "randomly" (assuming you omitted `@trigger none` in the header), but it also prevents them from erroring out. It also causes them to run precisely at the intervals set by the timer, which is a necessity for precision functions like these.  

Here's an example:
```
if(clk("clk")){
    #Some code here

    DATA = function(A, B, C, D)

    #Some more code
}
```

Again, these are not rules, rather only recommendations. So long as you know what you're doing, you can do it any way you'd like, I won't yell at you for the way you code, but enough rambling, let's get into the interesting stuff.

***

# Function usage
Here's an explanation on how to use every single one of the scripts currently available for the RES lads.  
I will put similar (or identical) scripts into groups, so that my fingers don't fall off writing this.

And here they are:
* [Permanent magnet generators]()
* [Excitated generators]()
* [DC electric motors]()
* [AC induction motors]()
* [Appliances]()
* [Batteries]()
* [Switches and Contactors]()
* [Miscellaneous]()


## Syntax
All of the listed groups follow a similar syntax for ease of reading:
* Definitions - A list of necessary and optional variables to be defined before using the specific script
* Prefix - Code needed before the function call part, as some functions require it
* Function block - The block of code where the function gets called and it's data is received
* Suffix - Additional code past the Function block, as some functions require it





