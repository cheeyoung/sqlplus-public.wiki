### Example of Hybrid Histogram
```
...  
NUM_DISTINCT NUM_BUCKETS HISTOGRAM  
------------ ----------- ---------------  
    21309440         254 HYBRID  
...  
-----------------------------------------  
ENDPOINT_NUMBER ENDPOINT_VALUE  
--------------- --------------  
           4275     2459008.88  
...  
           4296     2459009.03  
...  
           4318     2459009.16  
.  
.  
.
           4209     2459008.37  
...  
           4231     2459008.61  
...  
           4253     2459008.73  

254 rows selected.  
```
### References
[4.105 ALL_TAB_COL_STATISTICS](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/ALL_TAB_COL_STATISTICS.html) and [4.110 ALL_TAB_HISTOGRAMS](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/ALL_TAB_HISTOGRAMS.html) 21c
```
HYBRID  
FREQUENCY 
TOP FREQUENCY
HEIGHT BALANCED 
NONE
```
[11 Histograms](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html) 21c  
[11.1 Purpose of Histograms](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html#GUID-8C41E2C8-5097-4D1A-97B2-4338F1B168B7)
> By default the optimizer assumes a uniform distribution of rows across the distinct values in a column.
  
11.2  
11.3  
11.4  
[11.4.1 Endpoint Numbers and Values](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html)  
11.5 Frequency Histogram  
11.6 Top Frequency Histogram  
11.7 Height Balanced Histogram  
11.8 Hybrid Histogram  
Frequency + Height Balanced  

[Cumulative histogram](https://en.wikipedia.org/wiki/Histogram#Cumulative_histogram)