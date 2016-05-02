Integrators are easily changed by setting the integrator type and the simulator that it is to be applied to:
``` C++
asc::Module::integrator<asc::RKMM>(0);
```
Note that once states are added to the integrator (the addIntegrator(x, xd) is called in a module), the integrator can no longer be changed for the simulator.

The best integration method to be employed is primarily dependent upon desired integration tolerance and how finely the user wants to sample data (full step data).

If a low pass integration method (speaking of the number of internal passes in a step) can achieve the desired accuracy at the desired sampling rate, then a low pass method will run the fastest.

However, as accuracy becomes more essential, high pass integration methods will run much faster if the desired sampling rate isn't choking the method.

- If we want a finer sampling rate than is necessary for stable integration then the RTAM4 integrator is a good choice, because it is only a 2-pass integrator but has a 4th order error term.

- If we want coarser sampling (i.e. bigger step size) then the RKMM integrator is a good choice, because it performs 5 evaluations.

Use DOPRI87 (Dormand Prince 87) for high accuracy or large time steps. Even with 13 evaluations it can run much faster than RK4 (Runge Kutta 4th order) if fine sampling rates aren't required.

Highly discontinuous problems are best solved with constant time step integration schemes that do not rely on past state information. i.e. RK4, MM, or DOPRI87 with constant time stepping.

For very large systems that can be discontinuous it is best to start with a constant step size algorithm that is not a predictor-corrector.
Use the highest order algorithm unless you want a smaller sampling rate and still a fast run time.
A DOPRI87 integrator will allow a small integration step, it just might provide more accuracy than is needed.

##### Adaptive time stepping:
The DOPRI87 and DOPRI45 integrators allow adaptive time stepping, which is ideal if a tolerance is desired, but the user doesn't have a requirment for the output sampling rate.

**Integration tolerances can be set on a state by state basis.**

##### Note Concerning General Numerical Integration:
Integrators can see invalid states (e.g. perhaps negative states are known to be nonsense) during evaluation of intermediate steps even if the final solution never shows these states.
So, discontinuous activity for invalid regions may not show up when the solution is graphed, but may be invisibly corrupting the simulation.
In other words, do not assume your simulation ran correctly simply because the final result exists within a valid region. Variables need to be checked if boundaries are critical.