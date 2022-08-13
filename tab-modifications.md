```
DBMS_STATS.FLUSH_DATABASE_MONITORING_INFO ;
```
[query02.sql](https://github.com/cheeyoung/sqlplus-public/blob/main/query02.sql)
### 
[4.112 ALL_TAB_MODIFICATIONS](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/ALL_TAB_MODIFICATIONS.html#GUID-97603337-F3D8-4FC4-ADE0-E49200F6EE4E)
> ... describes tables accessible to the current user that have been modified since the last time statistics were gathered on the tables.
  
[178.7.46 FLUSH_DATABASE_MONITORING_INFO Procedure](https://docs.oracle.com/en/database/oracle/oracle-database/21/arpls/DBMS_STATS.html#GUID-CA79C291-B7B4-4B35-8507-454366D83A03)
> This procedure saves monitoring information for all tables in the dictionary. The database immediately updates corresponding entries in the *_TAB_MODIFICATIONS, *_TAB_STATISTICS and *_IND_STATISTICS views.  
> <b>Syntax</b>
```
DBMS_STATS.FLUSH_DATABASE_MONITORING_INFO; 
```