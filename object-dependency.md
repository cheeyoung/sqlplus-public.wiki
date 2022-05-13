### objects loaded in a cache
* v$object_dependency view

### objects in a database
* [dba_dependencies](https://github.com/cheeyoung/sqlplus-public/blob/main/query10.sql) view  
* [deptree table](https://github.com/cheeyoung/sqlplus-public/blob/main/query1b.sql) in rdbms/admin/utldtree.sql script
* get_dependency procedure (in dbms_utility package) was deprecated in 12.2  
  
### References
[9.95 V$OBJECT_DEPENDENCY](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/V-OBJECT_DEPENDENCY.html) 21c
  
[3.117 ALL_DEPENDENCIES](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/ALL_DEPENDENCIES.html#GUID-F9EA7DFB-5471-4B07-BDEF-FDE5DF57D1F4) 21c  
[B.2 Creating Additional Data Dictionary Structures](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/creating-additional-data-dictionary-structures.html#GUID-571DA1D1-5274-4763-99B4-B1FF60E79F9F) 21c  
[179.1 DBMS_UTILITY Deprecated Subprograms](https://docs.oracle.com/en/database/oracle/oracle-database/12.2/arpls/DBMS_UTILITY.html#GUID-DAEC4F5B-2743-4292-9A41-35200AD09B35) 12.2  