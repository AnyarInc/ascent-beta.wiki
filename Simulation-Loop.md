Understanding Ascent's simulation phases is vital to building complex models and realizing the architecture's full potential..

![](../wiki/images/SimulationLoop.PNG)

### Minimum Phase Based Integration:
Integration is run in a phase based manner by implementing no more than six methods:
- init()
- update()
- postcalc()
- check()
- report()
- reset()

These methods set limits to simulation design and are the minimum number of phases for the design features allowed.
Phases are not meant for computational ordering, but rather to support other simulation complexities.
Ordering is handled within phases, so there is no need for an update0(), update1(), update2(), and so on to order computations.

### Module/Simulation Phases:

#### init
The initialization phase is only called once per module, even if a simulation stops and then runs again.

Ordering: init() is automatically run when a module is accessed, so module parameters can only be accessed after initialization.

Use: To initialize modules, variables, linking order, etc.

#### update
Called every internal step (e.g. called four times for a 4th order Runge Kutta integrator) and before the integrator has propagated variable states.

Ordering: By default update() will be called like init(), enforcing post evaluation access.
However, if the runBefore() method is applied to any other modules, then pre evaluation access is enforced with respect to those modules.

Use: Its foremost use in integration is to handle derivative computations. Discrete parameters can be set within an `if (sample())` block.

#### postcalc
Runs once per full integration step and after states have been propagated by the integrator.

Ordering: Ordering is handled the same as update(), so runBefore() applies to both update() and postcalc().

Use: For computations based on updated and propagated states.

#### check
Called at the end of every full time step before report() in order to check whether the simulation should be stopped.

Ordering: Enforces post evaluation access.

Use: Set stoppers here so that the next report() is the final report().

#### report
Runs at the end of every full time step (e.g. for a 4th order Runge Kutta, report() is called once after four update() calls).

Ordering: Enforces post evaluation access.

Use: Print or output end of step states. Rarely should calculations be performed here.

#### reset
Called at the end of every internal integration pass (kpass).

Ordering: Enforces post evaluation access.

Use: Reset module variables in order to support multiple drivers affecting the same variable.

#### Tracking
A tracked variable's states are recorded after report() has been called for all modules in the simulator. This ensures that data is recorded at the end of every integration step and even computations that occur in report() are saved.