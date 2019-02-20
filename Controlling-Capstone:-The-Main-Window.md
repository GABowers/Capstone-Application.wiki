The image below is of the main window for Capstone. We'll go through each of the available options.

![Capstone main window](https://github.com/GABowers/Capstone-Application/blob/master/Documenation%20Images/Capstone%20Application_2019-02-18_17-51-07.png)

File - Make program-wide changes. Largely unused for now, but will allow you to save or load specific simulation configurations, and edit program-wide settings.

CA - Create a new CA simulation, or edit one already in place. This receives its own page on the wiki below this one.

Save - Save various outputs related to the CA, including an image of the current grid, the path of any mobile agents, various data related to agents (total amount in each state, transitions between states, and a connectivity + clustering metric), and a visual trace/heatmap of mobile agents.

Analysis - Perform more expensive analysis techniques. Largely unsupported for now.

Window - Access all currently open windows of Capstone. At present this can include the main window, the "new CA" window (which will always force focus), and two others.

Help - Get general program help ("About" window, a link to this documentation, etc.).

Run Settings - Adjust numerous settings related to saving information from a simulation. This receives its own page on the wiki below this one.

Start - Once you've created a new CA model, this initializes all information and prepares the program to run.

Pause - Pause or unpause the simulation (which must have been previously initialized with "Start").

Reset - Revert the current grid back to the initial starting conditions of the simulation. Randomized elements (such as the location of agents on the grid) are **not** preserved between runs.

Edit Grid - Add or remove individual agents from the grid. Clicking this option brings up a second window, which allows you to choose which agent state you want to change. Then, right-clicking on the grid below adds an agent of the current type, while left-clicking removes an agent at that location.

Run - This merely shows how many runs have occurred. No interaction.

Iteration - This shows how many iterations of the current run have passed. If the simulation is paused, you can move incrementally by clicking the +1 button.

Speed - Set the speed of the simulation, in iterations per second. You can set directly with the input field, or use the - and + buttons to do the same. The input field will always show the true value, meaning it changes if you use the adjoining buttons.

Picture Box - This is the grid itself used for simulations. Grey and blank until you initialize a simulation.