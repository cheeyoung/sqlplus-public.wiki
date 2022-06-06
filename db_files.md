### Errors
* ORA-1131 
```
/* Number of database files excluding temps  */
```
### Reference
[2.83 DB_FILES](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/DB_FILES.html#GUID-DD8C2F18-F04D-43F7-A9C3-5EAAAB9E9DEE) (Oracle Database Release 21)
> DB_FILES specifies the maximum number of database files that can be opened for this database.
  
|Property|Description|
|-|-|
|Default value|200|
|Range of values|Minimum: the largest among the absolute file numbers of the datafiles in the database<br/><br/>Maximum: operating system-dependent|
  
[72 ORA-00900 to ORA-01499](https://docs.oracle.com/en/database/oracle/oracle-database/21/errmg/ORA-00900.html#GUID-D9EBDFFA-88C6-4185-BD2C-E1B959A97274)
> ORA-01131: DB_FILES system parameter value <i>string</i> exceeds limit of <i>string</i>