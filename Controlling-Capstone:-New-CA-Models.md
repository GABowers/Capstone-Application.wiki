As before, we'll go through all of the options available, this time when you select CA>New Model Dialog in the main window.

![New Model Dialog main tab](https://github.com/GABowers/Capstone-Application/blob/master/Documenation%20Images/Capstone%20Application_2019-02-18_18-33-40.png)

Template - Select a template to use. For more information, see the [Templates](https://github.com/GABowers/Capstone-Application/wiki/Templates) page. Leaving this as None will follow the path below.

Number of states - Select how many states there are in the simulation.

Grid Size (Horizontal) - Set how many columns the grid has.

Grid Size (Vertical) - Set how many rows the grid has.

After setting the above information and clicking Next Tab, the following page appears:

![New Model Dialog state tab](https://github.com/GABowers/Capstone-Application/blob/master/Documenation%20Images/Capstone%20Application_2019-02-18_18-34-40.png)

Most of these are already descriptive, but some more specific details will be outlined in a few cases.

Starting number - When the grid is initialized, it is populated with this number of agents of the given state in random locations. This means that if you press Reset > Start in quick succession, you'll see new grids pop up as they're randomly generated.

Mobility/Neighborhood/Advanced/Mobile neighborhood - these settings introduce further customization to the simulation. Selecting the more restrictive option (such as "immobile" and "No neighborhood") will hide the following related input fields.

Advanced settings - This group of settings is currently unimplemented, but will involve advanced features like a "container" system for agent states (such as "food"), along with defined behavioral interactions with those container objects.

Sticking probability - This defines what happens when a mobile agent interacts with another agent of a given state. Each (subsequent) iteration this value is used to determine the agent's ability to once again start moving, as opposed to remaining attached to that other agent.

Note: The input fields in the image above use "probability," not "percentage." A probability of 0.90 means that roughly 90% of the time, the agent will act in a given manner.