Ascent allows variables to be easily tracked and output to a file or retrieved.

Tracking in Ascent is intended for variable history used in post-processing and not intended for internal simulation computations. For simulation computations using variable history, see the documentation on [History](../wiki/History).

A tracked variable's states are recorded after report() has been called for all modules in the simulator. This ensures that data is recorded at the end of every integration step and even computations that occur in report() are saved.

Because tracking is tied to external access, the variable to be tracked must be specified by its associated string name.

#### To setup a variable for tracking within a Module:  
Using macro: `ascVar(x);` (sets variable x to have associated string: "x")  
_Important: Only setup variables for tracking within the module that instantiates them!_