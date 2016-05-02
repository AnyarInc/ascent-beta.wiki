#### Ascent Architecture Design Goals/Requirements:
- **Straightforward**: software is easy to implement with few common classes.
- **Readable**: readability in the code is more important than reducing lines of code.
- **Small classes**: less than 500 lines of code per class.
- **Fast running**: insofar as to not sacrifice dynamic behavior.
- **Generic**: templated where possible.
- **Modular**: modules are easily reused and extensible.
- Supports multi-threading at multiple levels of simulation.
- **Dynamic**: must support dynamic simulation with respect to module additions, deletions, linking, and ordering. And, dynamic behavior must behave properly with numerical integration.
- **Hides simulation design assistance**: the main focus is to add improvements that do not require user implementation (or reduce user coding), and not extending tools, which add complexity.
- For algorithms, include them in a manner that interfaces best with the Ascent architecture and which are as generic as possible. Specific application algorithms should be in separate Ascent libraries.


#### Elimination of Non-Implemented Virtual Methods:
With all phase methods as virtual, looping through calls to non-implemented functions becomes costly.
Ascent is designed to automatically remove all non-implemented virtual methods to improve efficiency in looping through phases.

#### Why no topological ordering?
Because graph theory cannot be applied without knowing all edges between vertices (i.e. connections between modules).
If the ordering is to be fully dynamic then the edges are discovered and not known. Using a dynamic loop that discovers edges makes it possible for the simulation designer to create highly complex systems without needing to know all module connections at all phases. This allows simulations to be run that would otherwise be impractical for the implementer to define.

#### Tracking and External Variable Access:
Variable tracking for output and external access ought to be coupled (to reduce code and be more straightforward). 
If a variable is set for external access then the Ascent module code should not limit manipulation of that parameter.
We will define locking a variable as allowing access to the variable, but not allowing it to be manipulated.
Variables should not be locked within module design, because modules should be designed to be as versatile and extensible as possible.
Rather, implementation of locked variables should be handled at the application interface level.

#### Why have both check() and postcalc() methods?
The need for check() comes from the fact that links in postcalc() may alter another module's parameters after another module's postcalc phase has been run, which invalidates proper checking for stopping the simulation.
The check() function garuntees that all access is from other modules whose check() functions have already been run.

#### Why is there a need for postcalc()?
Given that discrete variables can be handled in an `if (sample())` block within update(), it may seem that postcalc() is unnecessary. However, if accumulated values must be handled post integration, then discrete computations within the update() method won't work, because reset() has been called. Another reason for postcalc() is to allow post integration computations that should end the situation, thus allowing check() to be called at the proper time step and not a step late.

#### Coding Guidelines and Tips:

##### cmt Namespace:
All Ascent classes should be in the asc:: namespace.

##### Shared Pointers:
std::shared_ptr should be passed by reference because copies cause an increment and decrement (i.e. when looping), which are the most expensive operations for shared pointers.

##### Raw Pointers:
Should be avoided as much as possible, unless used for low level optimizations where speed is absolutely essential. Pass by reference where possible.

##### Erasing and Iterators:
An element can be erased in the standard library containers if erase(it++) is used. However, this only works for removing the current iterator.
If using it++->function_call() has the potential to remove other elements from the std:: container, a more dynamic means of erasing is required.
This is why Ascent has its own DynamicMap, which delays erasing modoules until a separate erase() method is called after looping.

##### Why History, PID, and other helper classes don't use pointers or references to variables:
Classes like History and PID shouldn't have pointers or references to the variables that they are to be associated with, and they shouldn't inherit from Module for automatic storage.
First, pointers and references are bad because modules can be destroyed, so the user of these classes should explicitly use push_back to store data.
Secondly, automatic storage is dangerous and limiting, because the data might not be stored right after variables have been updated and operations could be performed before push_back was automatically called.
Hence, these classes are meant to have variable information pushed back manually within a Ascent module's phases.

##### Eigen Library
Don't use the auto keyword with Eigen types (see Eigen documentation), unless you really know what you're doing.