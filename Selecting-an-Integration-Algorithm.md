### Available Integrators
- **Euler** - Simple euler integration. Not recommended except for testing/comparisons.
- **RK2** - Runge Kutta 2nd Order
- **RK4** - Runge Kutta 4th Order
- **RKMM** - Runge Kutta Merson's Method 4th Order (5 pass)
- **DOPRI45** - Dormand Prince 4th/5th Order (6 pass), Adaptive, First Same As Last (FSAL)
- **DOPRI87** - Dormand Prince 8th/7th Order (13 pass), Adaptive
- **RTAM2** - Real Time Adam's Moulton 2nd Order Predictor Corrector (2 pass)
- **RTAM3** - Real Time Adam's Moulton 3rd Order Predictor Corrector (2 pass)
- **RTAM4** - Real Time Adam's Moulton 4th Order Predictor Corrector (2 pass)
- **PC233** - Real Time Predictor Corrector 3rd Order (3 pass)  

Paper for Real Time integration algorithms:  
[R.M. Howe. A new family of real-time predictor-corrector integration algorithms. The University of Michigan. September 1991.](../wiki/documents/A new family of real-time predictor-corrector integration algorithms.pdf)  

### Setting The Integrator
Integrators are easily changed by setting the integrator type and the simulator that it is to be applied to. Each simulator has its own integrator.
``` C++
asc::integrator<asc::RKMM>(0);
```
Note that once states are added to the integrator (addIntegrator(x, xd) is called in a module), the integrator can no longer be changed for the simulator.

### Considerations For Integrator Selection
The best integration method to be employed is primarily dependent upon the desired integration tolerance and how finely the user wants to sample data (full step data).

If a low pass integration method (speaking of the number of internal passes in a step) can achieve the desired accuracy at the desired sampling rate, then a low pass method will run the fastest.

However, as accuracy becomes more essential, high pass integration methods will run much faster if the desired sampling rate isn't choking the method.

- If we want a finer sampling rate than is necessary for stable integration then the RTAM4 integrator is a good choice, because it is only a 2-pass integrator but has a 4th order error term.

- If we want coarser sampling (i.e. bigger step size) then the RKMM integrator is a good choice, because it performs 5 evaluations.

Use DOPRI87 (Dormand Prince 87) for high accuracy or large time steps. Even with 13 evaluations it can run much faster than RK4 (Runge Kutta 4th order) if fine sampling rates aren't required.

### Highly Discontinuous Problems
Highly discontinuous problems are best solved with constant time step integration schemes that do not rely on past state information. For example, RK4 (Runge Kutta 4th Order), RKMM (Runge Kutta Merson's Method), or DOPRI87 (Dormand Prince 87) with constant time stepping.

### Adaptive Time Stepping
The DOPRI87 and DOPRI45 integrators allow adaptive time stepping, which is ideal if a tolerance is desired, but the user doesn't have a requirement for the output sampling rate.

**Integration tolerances can be set on a state by state basis.**  
Example:  
`addIntegrator(position, velocity, 1.0e-4);`
- This integration tolerance 1.0e-4 will only be applied to the integration of velocity to position.

To set the integration tolerance for an entire simulator/integrator call:
`asc::integrationTolerance(0, 1.0e-4);`

***

#### Note concerning numerical integration in general
Integrators can see invalid states (e.g. perhaps negative states are known to be nonsense) during evaluation of intermediate steps even if the final solution never shows these states.
So, discontinuous activity for invalid regions may not show up when the solution is graphed, but may be invisibly corrupting the simulation.
In other words, do not assume your simulation ran correctly simply because the final result exists within a valid region. Variables need to be checked if boundaries are critical.