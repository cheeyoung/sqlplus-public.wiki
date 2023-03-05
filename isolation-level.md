|isolation level|Oracle|PostgreSQL||
|:-|:-:|:-:|:-|
|READ UNCOMMITTED|X|X|treated as READ COMMITTED in PostgreSQL|
|READ COMMITTED|default|default||
|REPEATABLE READ|X|O||
|SERIALIZABLE|O|O||
### Reference
[SET TRANSACTION](https://docs.oracle.com/en/database/oracle/oracle-database/21/sqlrf/SET-TRANSACTION.html#GUID-F11E1E30-5871-48D1-8266-F80A1DF126A1) (21)
> <b>ISOLATION LEVEL Clause</b>
>  
[SET TRANSACTION](https://www.postgresql.org/docs/15/sql-set-transaction.html) (15)
> ... In PostgreSQL READ UNCOMMITTED is treated as READ COMMITTED.