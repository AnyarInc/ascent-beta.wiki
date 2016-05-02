#### C++ Model Developer
[C++ Model Developer Manual](../wiki/documents/CMD Manual.pdf)

Ascent was originally started as an extension of the open source C++ Model Developer environment: a simple architecture successfully applied to the U.S. Army Compact Kinetic Energy Missile Program. However, Ascent was entirely rewritten to be a far more advanced, versatile, and easier to use architecture.

No code from the original C++ Model Developer is used in Ascent, yet some of the simulation design theory from the original C++ Model Developer was instrumental in the design of Ascent. Specifically, phase-based solving of differential equations with asynchronous sampling and event scheduling.

The following C++ Model Developer documentation is useful in understanding some of the simulation theory behind Ascent. Yet, keep in mind that the C++ Model Developer architecture is severely limited compared to Ascent's capabilities (e.g. using modules as drivers, inter phase algorithmic ordering, automatic module ordering, dynamic behavior, pre and post computation handling, variable tracking, and so on).

#### Integration:
##### Real time predictor-corrector integration algorithms:
[R.M. Howe. A new family of real-time predictor-corrector integration algorithms. The University of Michigan. September 1991.](../wiki/documents/A new family of real-time predictor-corrector integration algorithms.pdf)  
Ascent integrators adapted from paper:
- Real Time Adams Moulton: asc::RTAM2, asc::RTAM3, asc::RTAM4
- P-2/PC-3/C-3: asc::PC233 _(same error coefficient as P-3/PC-3/C-3 predictor corrector, but it more stable)_