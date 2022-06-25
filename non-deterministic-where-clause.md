[86 ORA-29250 to ORA-32799](https://docs.oracle.com/en/database/oracle/oracle-database/21/errmg/ORA-29250.html#GUID-DCC3FD1C-7487-469D-99AC-074BD4EAED94)
> <b>ORA-30926: unable to get a stable set of rows in the source tables</b>  
> Cause: A stable set of rows could not be got because of large dml activity or a non-deterministic where clause.  
> Action: Remove any non-deterministic where clauses and reissue the dml.