An Example of Hybrid Histogram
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
### 
[11.8 Hybrid Histograms](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html#GUID-59C57EDF-E763-436A-9CB2-B59A536A10F7)
> The height-based histogram sometimes produces inaccurate estimates for values that are almost popular.  
> For example, a value that occurs as an endpoint value of only one bucket but almost occupies two buckets is not considered popular.  
> To solve this problem, a hybrid histogram distributes values so that no value occupies more than one bucket, and then stores the endpoint repeat count value, which is the number of times the endpoint value is repeated, for each endpoint (bucket) in the histogram. By using the repeat count, the optimizer can obtain accurate estimates for almost popular values.