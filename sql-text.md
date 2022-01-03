[sql_fulltext](https://github.com/cheeyoung/sqlplus-public/blob/main/query2a.sql) column in V$SQLAREA view  
Example of Query:
```
set long 10000

SELECT sql_id
, sql_fulltext
FROM v$sqlarea
WHERE sql_id = :vc_sql_id
/
```
[sql_text](https://github.com/cheeyoung/sqlplus-public/blob/main/query5s.sql) column in V$SQLTEXT view  
Example of Query Result:
```
...
----------------------------------------------------------------  
VERSION           STARTUP_TIME        PAR    THREAD#  
----------------- ------------------- --- ---------- 
...
11.1.0.7.0        2017-02-06 02:49:04 NO           1  


         0 select   LOW_OPTIMAL_SIZE,           HIGH_OPTIMAL_SIZE,  
         1   OPTIMAL_EXECUTIONS,           ONEPASS_EXECUTIONS,           MU  
         2 LTIPASSES_EXECUTIONS,           TOTAL_EXECUTIONS    from   GV$SQ  
         3 L_WORKAREA_HISTOGRAM    where  INST_ID = USERENV('Instance')  
... 
```
### References
[10.71 V$SQLAREA](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/V-SQLAREA.html) 21c  
[10.46 V$SQL](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/V-SQL.html) 21c  
[10.78 V$SQLTEXT](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/V-SQLTEXT.html) 21c  