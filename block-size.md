DB_BLOCK_SIZE
|value|||||
|-:|-:|-:|-:|-|
|32768|32K|12MB|128TB||
|8192|8K|7MB|32TB|default|
|4096|4K||||
|2048|2K||||
### Reference
[2.75 DB_BLOCK_SIZE](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/DB_BLOCK_SIZE.html#GUID-6DD6D804-D03D-4C57-A764-826EE0F3836B)
> The value of this parameter must be a multiple of the physical block size at the device level.
  
> For Oracle Real Application Clusters (Oracle RAC), this parameter affects the maximum value of the FREELISTS storage parameter for tables and indexes. Oracle uses one database block for each freelist group. Decision support system (DSS) and data warehouse database environments tend to benefit from larger block size values.