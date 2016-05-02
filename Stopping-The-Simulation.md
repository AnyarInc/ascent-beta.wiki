_All methods referred to below belong to asc::Module._
#### Stopping due to an error:
Example: `error("Divide by zero in Body module.");`

Using `error()` will end the simulation loop as soon as possible, the error will be saved along with any other errors that occur before the simulation ends. A list of errors can be retrieved using the `error()` method. The method `error()` always returns false.

#### Stopping the simulation cleanly:
Use the method `stopSimulation()` to cause the simulation to be stopped at the end of the current time step. This sill produce a properly solved final state.

#### Complex simulation stopping:
Any module in Ascent can be used as a stopper for its simulator. This allows complex simulation stopping via the `addStopper()` method.

Example:
EXAMPLE TO BE ADDED

