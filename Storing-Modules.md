Since all modules in Ascent derive from `asc::Module`, any collection of modules can be stored in a std container (e.g. `std::vector` or `std::map`).
To get the specific module out of the container you only need to perform a simply cast.  
_Note that the std container should contain Link containers of modules and not the modules themselves._

``` C++
   std::vector<asc::Link<asc::Module>> modules;
   asc::Link<Spring> spring(0);
   asc::Link<Damper> damper(0);
   modules.emplace_back(spring);
   modules.emplace_back(damper);
```

``` C++
   // Retrieving Spring:
   asc::Link<Spring> spring = static_cast<asc::Link<Spring>>(modules.front());
```
We could access by reference, but even though this is copying the container, internally `Link` maintains a shared pointer to the module, so the copy will still access the original module.