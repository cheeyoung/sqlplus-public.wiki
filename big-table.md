|size||
|-|-|
|big||
|medium||
|small|not tracked|
### Views
[8.109 V$BT_SCAN_OBJ_TEMPS](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/V-BT_SCAN_OBJ_TEMPS.html)  
[8.108 V$BT_SCAN_CACHE](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/V-BT_SCAN_CACHE.html#GUID-E7789CE9-87E2-4A7F-88CF-461D22023E34)
### Parameters
[2.71 DB_BIG_TABLE_CACHE_PERCENT_TARGET](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/DB_BIG_TABLE_CACHE_PERCENT_TARGET.html)
> If a large table is about the size of the combined size of the big table cache of all instances, the table will be partitioned and cached or mostly cached on all instances. 
### Wait Events
[C.3.36 direct path read](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/descriptions-of-wait-events.html#GUID-D7E09A42-649E-4D95-A466-FCE4827D1D32)  
[C.3.38 direct path write](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/descriptions-of-wait-events.html#GUID-1CD14B84-BC88-4CA2-91C3-8886BE02FF1E)  
[C.3.37 direct path sync](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/descriptions-of-wait-events.html#GUID-DA0F34BD-7BAC-4B4C-8326-158DB36067A1)
### References
[8.3.1 Buffer Cache Usage in Parallel Execution](https://docs.oracle.com/en/database/oracle/oracle-database/21/vldbg/inmemory-parallel-exec.html#GUID-FB0685E7-3615-4F62-9490-3E0E8080087B)
> By default parallel execution does not use the SGA (buffer cache) to cache the scanned blocks unless the object is very small or is declared as CACHE.  
> In-Memory Parallel Execution, enabled by setting the parameter PARALLEL_DEGREE_POLICY is set to AUTO, enables parallel statements to leverage the SGA to cache object blocks. Oracle Database decides if an object that is accessed using parallel execution would benefit from being cached in the SGA. The decision to cache an object is based on a well-defined set of heuristics including the size of the object and frequency on which it is accessed. In an Oracle Real Applications Cluster (Oracle RAC) environment, Oracle Database maps pieces of the object into each of the buffer caches on the active instances. By creating this mapping, Oracle Database automatically knows which buffer cache to access to find different parts or pieces of the object. Using this information, Oracle Database prevents multiple instances from reading the same information from disk over and over again, thus maximizing the amount of memory that can cache objects. It does this by using PX servers on the instances where the blocks are cached.  
> If the size of the object is larger than a specific threshold value based on the total size of the buffer cache (single instance) or the size of the buffer cache multiplied by the number of active instances in an Oracle RAC cluster, then the object is read using direct-path reads and not cached in the SGA.
  
[8.3.2 Automatic Big Table Caching](https://docs.oracle.com/en/database/oracle/oracle-database/21/vldbg/inmemory-parallel-exec.html#GUID-A553169D-C6CD-443E-88C3-B746D5E32923)
  
[1.4 Automatic Big Table Caching](https://docs.oracle.com/database/121/NEWFT/chapter12102.htm#NEWFT500)
> This big table cache provides significant performance improvements for full table scans on tables that do not fit entirely into the buffer cache.
  
[1 Oracle Database 12c Release 1 (12.1.0.2) New Features](https://docs.oracle.com/database/121/NEWFT/chapter12102.htm#NEWFT003)