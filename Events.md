### Sampling
See [Discrete Sampling](http://anyarinc.github.io/ascent/discrete-sampling.html) example.

### Events
The event method is used similarly to the sample() method. However, it is for single events rather than sampling.  
Example: The event time will be exactly stepped to, even if it is not in sync with the sampling rate.
``` C++
if (event(1.2))
{
   // Do stuff...
}
```