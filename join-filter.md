|id|Operation|Name||
|-:|-|-|-|
||JOIN FILTER CREATE|:BF||
||JOIN FILTER USE||SYS_OP_BLOOM_FILTER|
  
```
 - access(...)
   filter(SYS_OP_BLOOM_FILTER(:BF...,"..."."..."))
```
### 
* _bloom_filter_enabled
### 
[9.4.1 Bloom Filters](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/joins.html#GUID-C9E0663B-822E-4733-8016-E56A73D903F3)  
[9.4.1.4 Bloom Filter Metadata](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/joins.html#GUID-BB21BC10-031D-4E43-9774-92764BF84FA4)
> in the Predicate Information section of the plan, filters that contain functions beginning with the string SYS_OP_BLOOM_FILTER indicate use of a Bloom filter.