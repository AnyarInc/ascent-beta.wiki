**If you are confused about module ordering or contained vs uncontained modules, then just use the `Link` container to contain all module instances.  
Nearly all simulation design can be accomplished with contained modules.**

A contained module: `Link<Spring> spring(0);`  
`Spring` is the type, `spring` is the instance, and `0` indicates the simulator number.

An uncontained module: `Spring spring(0);`

`Link` always ensures proper ordering upon access, unlike uncontained modules.  
However, uncontained modules can be properly ordered in two ways:
   1. If the uncontained module is owned by a contained module, the contained module can directly call the uncontained module's phase methods, thus defining ordering.  
i.e. `ContainedModule::update()` can call `SingleInstance::update()`.
   2. The `runBefore()` method works with uncontained modules, thus defining ordering of phase computations, but not of variable access.

Most of the time `Link` should be used, unless you are absolutely sure that a module won't be shared and that its ordering doesn't matter with respect to the module that owns it (up until a contained class encapsulation).

Another way of looking at ordering is that the dot operator (`.`) does not ensure proper ordering, but the overloaded pointer access operator (`->`) ensures proper ordering with Link.
Uncontained modules are dangerous by themselves, they should really only be used within modules that are to be contained.
One reason is because when a contained module is destroyed (i.e. the last container containing that module is destroyed) the actual destruction of the module is delayed until the proper simulation point.
However, uncontained modules do not have delayed deletion unless they are instantiated within a contained module so that they are destroyed when the contained module is destroyed.