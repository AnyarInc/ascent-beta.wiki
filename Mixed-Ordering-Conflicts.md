In order to achieve fast and decoupled automatic ordering, Ascent doesn't catch mixed ordering constraint conflicts.

Ascent does catch circular dependencies that are associated with access level ordering.  

Syntax: `A <- B` A accesses B, which means B must run before A  

#### Example 1: Circular Dependency
`A <- B <- C <- A`  
This kind of circular dependency is caught by Ascent, because the chain specifies that C must run before A, but then C accesses A, which would demand C running before A.  

To fix Example 1:  
add `C->runBefore(A)`  
resultant ordering `C, B, A`

#### Example 2: Mixed Ordering Constraint Conflicts
`A <- B <- C`  
`A->runBefore(C)`  
resultant ordering `B, A, C`  
**Constraint conflicts aren't caught!**

Here's the problem: our access ordering specified that B must run before A and after C, but then we added another condition that said A must run before C.  
`A, B, C` fails because B must run before A  
`B, A, C` fails because B must run after C  
We can't satisfy all the conditions.

Yet, this convoluted ordering still runs. :grimacing:

#### So what's the takeaway?
Be careful when using runBefore. The concept of driving modules using runBefore is really powerful, but not as safe as just allowing Ascent to order everything via how modules are accessed (access level ordering).