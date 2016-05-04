In order to achieve fast and decoupled automatic ordering, Ascent doesn't catch mixed ordering circular dependencies.

Ascent will catch circular dependencies that are associated with access ordering.  

Syntax: `A <- B` A accesses B, which means B must run before A  

Example:
`A <- B <- C <- A`  
This kind of circular dependency is caught by Ascent, because the chain specifies that C must run before A, but then C accesses A, which would demand C running before A.  