||MySQL|PG|Oracle|
|-|:-:|:-:|:-:|
||N|Y|Y|
||Y|Y|Y|
  
### References
[24.4 Partition Pruning](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/partitioning-pruning.html) (MySQL 8.0 Reference Manual)
> The optimizer can perform pruning whenever a WHERE condition can be reduced to either one of the following two cases:
> * partition_column = constant
> * partition_column IN (constant1, constant2, ..., constantN)
  
[5.11.4. Partition Pruning](https://www.postgresql.org/docs/15/ddl-partitioning.html#DDL-PARTITION-PRUNING) (PostgreSQL 15)
> Partition pruning can be performed not only during the planning of a given query, but also during its execution. This is useful as it can allow more partitions to be pruned when clauses contain expressions whose values are not known at query planning time, for example, parameters defined in a PREPARE statement, using a value obtained from a subquery, or using a parameterized value on the inner side of a nested loop join. Partition pruning during execution can be performed at any of the following times:  
> * During initialization of the query plan. ...
> * During actual execution of the query plan. ...
>  
> Partition pruning can be disabled using the [enable_partition_pruning](https://www.postgresql.org/docs/15/runtime-config-query.html#GUC-ENABLE-PARTITION-PRUNING) setting.
  
[3.1.4 Static Partition Pruning](https://docs.oracle.com/en/database/oracle/oracle-database/21/vldbg/partition-pruning.html#GUID-9BDD910C-CD99-4470-B269-59A8020C95E6) (VLDB and Partitioning Guide, 21c)
> Oracle determines when to use static pruning primarily based on static predicates.
>  
> For many cases, Oracle determines the partitions to be accessed at compile time. Static partition pruning occurs if you use static predicates, except for the following cases:
  
[3.1.5.1 Dynamic Pruning with Bind Variables](https://docs.oracle.com/en/database/oracle/oracle-database/21/vldbg/partition-pruning.html#GUID-07025249-EA81-44E7-A1C2-F56386248FA0)

