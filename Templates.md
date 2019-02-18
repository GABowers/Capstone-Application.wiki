The template system in Capstone is designed for two situations:

 * making some complex models easier to work with by removing user options
 * allowing techniques for which no user configuration option exists.

An example of the former is the random walk template. This can easily be done "by hand" in Capstone by choosing a mobile agent type, and adjusting the movement parameters. The template automates this for maximum simplicity.

An example of the latter is diffusion limited aggregation. Certain specific behaviors of the model, such as the creation of a new agent upon the last agent's attachment to the structure in the center of the grid and the invisible "ring" around the grid (which defines where new agents appear, and when the simulation pauses) are really a bit too complex to support user control for.