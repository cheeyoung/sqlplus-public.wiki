column group statistics (extended statistics)  
* USER_STAT_EXTENSIONS view

column statistics  
* [histograms](histogram)
  
### Gathering
[GATHER_OPTIMIZER_STATISTICS Hint](https://docs.oracle.com/en/database/oracle/oracle-database/21/sqlrf/Comments.html#GUID-6624DB8F-F071-4FA5-8B40-BDDBB4FC7214)  
[10.3.3 Online Statistics Gathering](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/optimizer-statistics-concepts.html#GUID-FEEF0915-FE19-4C10-BED0-EB8ED90529A4)
### 
[14.1 Managing Column Group Statistics](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/managing-extended-statistics.html#GUID-CE34B506-94B6-4346-8AB6-6B17BC52B782)  
[14.2 Managing Expression Statistics](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/managing-extended-statistics.html#GUID-FC50E35E-AF6A-4ECD-919D-8E020011DAB6)  
[14 Managing Extended Statistics](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/managing-extended-statistics.html) (21c)
> DBMS_STATS enables you to collect extended statistics, which are statistics that can improve cardinality estimates when multiple predicates exist on different columns of a table, or when predicates use expressions.  
> An extension is either a column group or an expression. Column group statistics can improve cardinality estimates when multiple columns from the same table occur together in a SQL statement. Expression statistics improves optimizer estimates when predicates use expressions, for example, built-in or user-defined functions.