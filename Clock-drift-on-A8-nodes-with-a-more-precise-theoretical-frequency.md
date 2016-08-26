[[/Images/Theoretical_frequency.png|alt=clock_drift]]

Here we have the clock drift on A8 nodes after we use the more accurate theoretical frequency of 32771.962 Hz
The mean drift is now -4.25 ppm which is better than -5.61 ppm obtained by using the rounded frequency of 32772 Hz. However, the mean drift is still high: the next step is to compute a practical frequency which puts this mean drift nearer to zero.

Clock drift microseconds / second:

theoretical_frequency/a8-54-ci.oml: -3.90657439446  
theoretical_frequency/a8-61-ci.oml: -2.66789667897  
theoretical_frequency/a8-53-ci.oml: -2.98867924528  
theoretical_frequency/a8-60-ci.oml: -5.32046332046  
theoretical_frequency/a8-62-ci.oml: -5.49134948097  
theoretical_frequency/a8-56-ci.oml: -3.67924528302  
theoretical_frequency/a8-59-ci.oml: -5.75138121547  
theoretical_frequency/a8-50-ci.oml: -4.25868725869  

Mean: -4.25803460967  
Std: 3.07867307384  
Spread: -72.3026784904%  
