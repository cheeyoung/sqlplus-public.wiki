|block size||||
|-:|-:|-:|-|
|32K (32768)|12MB|128TB||
|8K (8192)|7MB|32TB||
|4K (4096)||||
|2K (2048)||||
  
||file(s)<br/>per ts|blocks<br/>per file|block#|
|-|-:|-:|-|
|bigfile|1|2<sup>32</sup>||
|smallfile|1022|2<sup>22</sup>|0, 1 to 4,194,303|
### Errors
* ORA-1144: File size (%s blocks) exceeds maximum of 4194303 blocks
### Reference
[72 ORA-00900 to ORA-01499](https://docs.oracle.com/en/database/oracle/oracle-database/21/errmg/ORA-00900.html#GUID-D9EBDFFA-88C6-4185-BD2C-E1B959A97274)
> ORA-01144: File size (<i>string</i> blocks) exceeds maximum of <i>string</i> blocks
  
[CREATE TABLESPACE](https://docs.oracle.com/en/database/oracle/oracle-database/21/sqlrf/CREATE-TABLESPACE.html#GUID-51F07BF5-EFAF-4910-9040-C473B86A8BF9) (Oracle Database Release 21)