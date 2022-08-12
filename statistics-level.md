|STATISTICS_LEVEL|BASIC|TYPICAL|ALL|
|-|:-:|:-:|:-:|
|DB_CACHE_ADVICE|OFF|ON|ON|
  
### 
[2.352 STATISTICS_LEVEL](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/STATISTICS_LEVEL.html#GUID-16B23F95-8644-407A-A6C8-E85CADFA61FF)
|Property|Description|
|-|-|
|Syntax|STATISTICS_LEVEL = { ALL | TYPICAL | BASIC }|
|Default value|TYPICAL|
> When the STATISTICS_LEVEL parameter is set to ALL, additional statistics are added to the set of statistics collected with the TYPICAL setting. The additional statistics are timed operating system statistics and plan execution statistics.
  
[2.76 DB_CACHE_ADVICE](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/DB_CACHE_ADVICE.html#GUID-8AC2B346-7EA5-4768-8096-C2FF38CB5FE5)
|Property|Description|
|-|-|
|Default value|If STATISTICS_LEVEL is set to TYPICAL or ALL, then ON<br/>If STATISTICS_LEVEL is set to BASIC, then OFF|