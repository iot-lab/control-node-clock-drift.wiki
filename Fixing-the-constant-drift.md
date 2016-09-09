As seen in the clock drift statistics, the drift has two components: a constant one of around 120 ppm common to all the clocks and another drift between each M3-node clock with a spread of around 6 ppm.

The M3-nodes processors have a frequency of 72Mhz while the configured quartz has a frequency of 32678 Hz which means that the processor frequency is not a multiple of the quartz frequency. Hence, every time we make an integer divide with the two, a small error is made that creates the constant drift:

72 000 000 / 32678. = 2197.265625 (float computation)  
72 000 000 / 32678 = 2197 (integer computation)  
So in reality, the clock behaves as if it's frequency is:  
32768 * (72000000 / 32768.) / (72000000 / 32768) = 32771.96176604461  

This can be fixed with a "hack": divide the timer tick with 32772 instead of 31678. Once this is done, we get an error of 5 ppm instead of 120 ppm. We can further reduce the ppm by using a more precise approximation of 32771.96176604461

This is much better but still leaves us with a drift between the nodes that must be corrected with a synchronization protocol like PTP.