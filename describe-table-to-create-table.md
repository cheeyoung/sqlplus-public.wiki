### describe command and spool file (SQL*Plus)
```
SQL> spool desc01.out
SQL> desc (table name)
SQL> spool off
SQL> quit
```
For example,
```
SQL> spool desc01.out
SQL> desc PTLST_INFO
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 PROJ_NO                                   NOT NULL VARCHAR2(24)
...
 S_L_GB                                             VARCHAR2(1)

SQL> spool off
```