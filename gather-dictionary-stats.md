```
SQL> execute dbms_stats.gather_dictionary_stats ;
```
or
```
SQL> execute dbms_stats.set_global_prefs('AUTOSTATS_TARGET' , 'ORACLE') ;
```
### 
202284808.1
  
[178.7.115 SET_GLOBAL_PREFS Procedure](https://docs.oracle.com/en/database/oracle/oracle-database/21/arpls/DBMS_STATS.html#GUID-A17C466D-1DC0-422E-9E63-063CBAFFBC13)
> <b><i>Table 178-123 SET_GLOBAL_PREFS Procedure Parameters</i></b>
  
|Parameter|Description|
|-|-|
|pname|...<br/>AUTOSTATS_TARGET<br/>...|
> <b><i>Table 178-124 Global Statistics Preferences</i></b>
  
|Preference|Description|
|-|-|
|AUTOSTATS_TARGET|...<br/>'ORACLE' - Statistics collected for all Oracle owned objects<br/>...<br/>This preference is applicable only for automatic statistics collection.|