DLA can be simulated in Capstone by simply starting a new model (CA>New Model), then selecting the template "DLA." At this point everything is set up; you can change the grid size if you want, but you don't have to--there's a default size (101 x 101). It's worth noting that if you do change the size, an odd number is best, because an agent is placed in the center of the grid at the beginning (the number 3 has an obvious center point, but the number 4 doesn't).

The DLA process begins by placing a single agent in the center of the grid, then loops through the following process:

* If the last agent added is immobile, add a new agent near the edge of the grid.
* If not:
  * Perform random walk (move in one of 4 cardinal directions--there's an equal chance for each)
  * Check von Neumann neighborhood for immobile agents
  * If there are no neighboring immobile agents, restart loop
  * If there are neighboring immobile agents, stop and become immobile

The process above runs until the growth reaches the edge of the grid, or until you tell it to stop (either through a manual pause, or auto-reset/auto-pause).

Initially, the moving agents have to go to the very middle of the grid to "find" immobile agents to attach to. However, as time passes and the cluster grows larger, it becomes easier for roving mobile agents to reach the outer areas of the cluster. As a result, fractal "strands" will be formed.

See [the wikipedia page](https://wikipedia.org/wiki/Diffusion-limited_aggregation) for a slightly more detailed explanation.


It may seem intuitive, but it's worth pointing out: this simulation takes a very long time. An agent starts near the edge of the grid and must travel to the center where immobile agents reside. Because it's a random walk with an equal chance of going away from or towards the center, this takes a long time (the exact time is broadly determined by the distance from the center or nearest immobile agent--see [not yet added page on statistics] for a more in-depth explanation). The positive side of this is that as the cluster grows outwards, the time for any individual agent to be created, roam around, and then hit the cluster grows shorter.