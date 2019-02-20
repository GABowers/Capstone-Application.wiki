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