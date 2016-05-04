In order to achieve fast and decoupled automatic ordering, Ascent doesn't catch mixed ordering circular dependencies.

Ascent will catch circular dependencies that are associated with access ordering.  
Syntax: `A<-B` A accesses B, which means B must run before A