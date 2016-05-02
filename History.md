The History classes make it easy to handle time dependent computations, or to maintain a set number of previous variable steps.

In order to save time history, the push_back method must be used. An error will be produced if push_back is called when the simulation time hasn't progressed (this is enforced for time dependent algorithms, which would explode if the time difference were zero).

It is not recommended to use push_back in update() because some integration algorithms call update() multiple times for the same simulation time. Values can be pushed back in an `if(sample())` block within update(), but `if(sample())` causes push_back at the beginning of the time step and not the end. Keep this in mind.