Capstone provides the ability to save data, through the interface below:

![Save Dialog Window](https://github.com/GABowers/Capstone-Application/blob/master/Documenation%20Images/Capstone%20Application_2019-02-18_18-36-50.png)

The top Save and Load buttons are **currently nonfunctional** but will allow one to store and retrieve a configuration of "save settings."

The "this space left blank" text is **currently nonfunctional** but will show messages related to the current save options.

There are four main boxes here. The top-left shows the various bits of data you can save. The top right has specifics on saving those bits of data like the path, and how frequently you want to save. The two bottom boxes show options for telling the simulation to automatically pause or automatically reset when a threshold is reached.

There are several types of data which can be saved:
* the amount of agents of each state
* the total number of transitions between agents
* the "C" index (a combination of graph theory's clustering and connectivity metrics)
* an image of the grid
* the location of a mobile agent

Most of these options store the information described **for an entire run**, meaning that if you save at the end of a run, it will output data for every iteration. The **image save** is the one exception: because the size of an image can be pretty large, these images are never stored, only saved for the current iteration. Thus, if you want to store _every_ image, you'll need to tell the program to save every single one (in a separate setting we'll get to in a moment). This may change in the future.

The top-right box has settings specific to saving each data type. The first option lets you input a path at which to save data of the specified type (there will also be a button nearby to select a folder through a dialog). The second input box defines your "increment" for saving. As alluded to before, for most of the data types it's easiest to just tell it to save at the end of the run, by putting -1 here. For images, however, you should put whatever value you want to make images increment by. A value of 50 here means that every 50 iterations, a new image will be saved. You can save individual images at this level, though it's often easier to work on a larger scale.

The two lower boxes are very similar to one another. The first input box allows you to define a certain iteration at which you pause or reset the grid. It's possible to enter more than one option here; for a grid reset that's not very valuable, but for pausing the grid you can tell it to pause at multiple subsequent iterations and it will do so. For the "Auto-Pause" box in particular one can also tell the model to stop when a given run is reached (do note: this will activate at the beginning of the run _following_ the number you use--that way inputting "10" gives you 10 full runs of data). In both boxes, the area below the input box is automatically generated based on the number of agent states in your model. There you can give an "agent amount" threshold, above which your model will pause or reset. The reset option here is great for automating a large number of runs.

All of these options are saved automatically. When you close and re-open the window, they'll still be there.