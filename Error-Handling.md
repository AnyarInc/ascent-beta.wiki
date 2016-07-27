Ascent throws `std::runtime_error` objects that can easily be handled with try-catch blocks.

``` c++
asc::Link<System> system(0);

try
{
   system->run(0.1, 10.0);
}
catch(std::exception& e)
{
   std::cerr << e.what() << '\n';
}
```

This is useful for handling errors and production versions of code. At times only a single Simulator instance may throw an error. If try-catch blocks are used on separate run calls, then other simulators may still continue to run.

For debugging purposes leaving out the try-catch block will result in an uncaught exception, which will allow you to break and examine the call stack in Visual Studio.