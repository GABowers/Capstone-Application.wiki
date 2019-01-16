Welcome to the Capstone-Application wiki!

This is your source for all documentation on the project. Any information needed to run the program, as well as explanations for what all the options do, resides here.

## Quick Test

If you want to see the program in action without getting into the nitty-gritty of what each option does just yet, follow the steps below:

* Open the program.
* From the toolbar at the top of the page, navigate to and select this option: CA>New Model.
* Leave the template box at "None." Just to start out, choose 2 states, and then select grid sizes of 100 (hori) and 100 (vert), and press "Next Tab" at the bottom of the window.
* Select the color box (with the "Click Here" text). A color selection dialog will appear. Select black (or really, any color you want), pressing "Okay" to confirm your selection.
* For the "starting number of agents" box, enter 10000.
* Leave the next few dropdown options the way they are.
* Enter 0.01 for the second text field, leaving the first one as 0 (if for some reason it's not 0, correct it).
* Press "Next Tab" again. We won't change any of these options for our example, but it works largely the same as the previous tab.
* Press "Confirm."
* Back on the main window, press "Start" on the left side of the second toolbar.
* Before we watch the simulation, click the "Run Settings" button on the top toolbar. Once there, _only_ select the checkbox in the top-right corner that says "Data." At this point you can close the new window (with the standard red X)
* Start the simulation by pressing "Pause."

Then, simply watch it play out. If you want to see it again after it goes to completion (the grid turns completely from black to white), first press "Pause, then "Reset," "Start," then "Pause" again.

A few quick notes on what occurred:

The number you entered, 0.01, is the probability of one of your state 1 cells changing to state 2. Every iteration of time, a random number generator "fires" using that probability and checks if there was a state change. Based on the final state (state 1 or 2), at the end of that iteration the visual appearance of the grid is updated (meaning that cells changing from state 1 to 2 change from black to white in our example).

You may have noticed that the number of cells changing color at a given time dropped dramatically as time went on, with the final black-to-white change taking several hundred iterations. This is because at the start, there are a lot more cells which can change state, while at the end there are only a few. Think of it this way: if there's a 10% chance of a cell changing state, and you have 10 black cells, you have a higher _overall_ chance for change than if you only have 1 black cell. This phenomena in action is called an "exponential decay." If you were to plot the number of cells changing state in some way (such as the fraction of black cells remaining), you'd see a plot similar to those you can see in places like Wikipedia. In fact, we can do it right now.

From the top toolbar, select Save>Data. Pick an appropriate location, and filename. Following this, your data should be saved there, and you can open it in Excel or some equivalent software. Once that's done, plot the first two columns from where the numbering begins. This should show you a downward sloped plot like you might see elsewhere.

When you're ready to go into greater detail, look at the options on the right side of the page and choose what you're most interested in.