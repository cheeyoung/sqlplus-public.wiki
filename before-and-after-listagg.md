```
SQL> connect scott/tiger
SQL> ed select11.sql
set pagesize 40
set linesize 80

SELECT    d.dname
,    e.ename
FROM    dept d
INNER JOIN    emp e
USING (deptno)
/

SELECT    d.dname
,    LISTAGG(e.ename, ', ') WITHIN GROUP (ORDER BY e.ename)
FROM    dept d
INNER JOIN    emp e
USING (deptno)
GROUP BY    d.dname
/
:wq
SQL> @select11

DNAME          ENAME
-------------- ----------
ACCOUNTING     CLARK
ACCOUNTING     KING
ACCOUNTING     MILLER
RESEARCH       JONES
RESEARCH       FORD
RESEARCH       ADAMS
RESEARCH       SMITH
RESEARCH       SCOTT
SALES          WARD
SALES          TURNER
SALES          ALLEN
SALES          JAMES
SALES          BLAKE
SALES          MARTIN

14 rows selected.


DNAME
--------------
LISTAGG(E.ENAME,',')WITHINGROUP(ORDERBYE.ENAME)
--------------------------------------------------------------------------------
ACCOUNTING
CLARK, KING, MILLER

RESEARCH
ADAMS, FORD, JONES, SCOTT, SMITH

SALES
ALLEN, BLAKE, JAMES, MARTIN, TURNER, WARD


SQL> 
```
### References
[20.3.2 LISTAGG Function](https://docs.oracle.com/en/database/oracle/oracle-database/21/dwhsg/sql-analysis-reporting-data-warehouses.html#GUID-EDBADEC3-4DC5-4A3A-85EF-B64C45910B1D)
> The LISTAGG function orders data within each group based on the ORDER BY clause and then concatenates the values of the measure column.
  
```
LISTAGG ( [ALL] [DISTINCT] <measure_column> [,<delimiter>] [ON OVERFLOW TRUNCATE [truncate_literal] | ON OVERFLOW ERROR  [WITH | WITHOUT COUNT]]) 
	WITHIN GROUP (ORDER BY <oby_expression_list>)
```
[LISTAGG](https://docs.oracle.com/en/database/oracle/oracle-database/21/sqlrf/LISTAGG.html) 21c