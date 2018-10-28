Exponential decay is a situation where the decay of a substance, or its transformation into something else, has an exponential form. This means if you were to plot the amount of the substance over time, the resulting line would take the shape of an exponential equation (one with an "e" to the power of some value). A well-known example is radioactive decay: radioactive elements decay with an exponential form.


This can be easily modeled in Capstone--it's even simpler than the Quick Start example. Start by creating a new model (CA>New Model). Leave the template option set to None, and for the number of states, horizontal grid size, and vertical grid size, input 2, 100, and 100. Then click Next Tab at the bottom.


For the next tab, State 1, pick a color (black usually works well). Then type in 10000 (no comma) for the starting number of agents. Everything else should be fine as it is, except for the last input field at the bottom. Input 0.1 for the field that says something like "probability of change to state 2, with 0 neighbors of state 2." Leave everything else as it is, and click Next Tab again.

Like last time, you don't need to change anything on this page, though if you want to, feel free to change the color. Everything else should be left as-is. You can now click the Confirm button.


At this point, everything is ready. Press the Start CA button, then Pause. The grid will initialize all black (or whatever color you chose on the first tab), and gradually change to white (or, again, whatever color you chose for the second tab).


You'll notice that the change happens very quickly at first, and then slower over time. If you'd inputted 0.01 or 0.001 or an even lower value, the speed difference would be even more severe. This is the "exponential decay" effect.