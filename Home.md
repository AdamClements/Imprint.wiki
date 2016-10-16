# Getting started
You should create a commander following the prompts on screen, and choosing a green tile in which to place your commander when prompted. Your commander is your only point of influence on the game and is your only (direct) method of creating units and broadcasting messages. When it's destroyed, you're out of the game.

# Creating units
Hit the `+` Symbol in the toolbar. This will show the program editor pane and a number of toggles for whether your created unit will have wheels, a radio, a proximity scanner, etc. It will also show green squares around your commander - clicking one of these will build the unit you have designed in that location.

* [[Programming Language | Programming]]
* [[Bot Examples | Examples]]

If your program successfully compiles, your unit will appear. If there was a compile error in your program, that error will be displayed above the editor pane.

# Debugging
If your newly created unit sets on fire, that means it has stopped running, probably due to a runtime error, select it to view the debug pane which will show you the compiled program and any errors as well as the current state of the stack. There is currently no way to tweak a unit which is currently crashed, so you'll need to live with it and fix the error in the next unit you create.

You can debug a non-crashed bot by selecting it and hitting the pause button in the toolbar. This will give you the same info as the crashed bot, except you have the option of hitting step through or play to allow the bot to continue. You can also insert a `BreakPoint` instruction, which will halt execution at that point in the program as if you'd hit pause.