### 1. describe command and spool file (SQL*Plus)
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
### 2. Remove ...
For example,
```
$ vi desc01.out
     1  SQL> desc PTLST_INFO
     2   Name                                      Null?    Type
     3   ----------------------------------------- -------- ----------------------------
     4   PROJ_NO                                   NOT NULL VARCHAR2(24)
...
   451   S_L_GB                                             VARCHAR2(1)
   452
   453  SQL> spool off
:1,451w vi.out.1
:q
$ ls
desc01.out
vi.out.1
```
### 3. Run awk
```
awk -F' ' '{ if ($2 == "NOT" && $3 == "NULL") printf(",\t%s %s %s %s\n",$1,$4,$2,$3); else printf(",\t%s\t%s\n",$1,$2); }'
```
For example,
```
$ awk -F' ' '{ if ($2 == "NOT" && $3 == "NULL") printf(",\t%s %s %s %s\n",$1,$4,$2,$3); else printf(",\t%s\t%s\n",$1,$2); }' vi.out.1 > table_PTLST_INFO.sql
```