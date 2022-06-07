### 
|||
|-:|-:|
|1000||
|255||
### Reference
[A.3 Logical Database Limits](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/logical-database-limits.html#GUID-685230CF-63F5-4C5A-B8B0-037C566BDA76)
|Item|Type of Limit|Limit Value|
|-|-|-|
|Columns|Maximum per table|1000|
  
[A.1 Datatype Limits](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/datatype-limits.html#GUID-963C79C9-9303-49FE-8F2D-C8AAF04D3095)
> The absolute maximum number of columns in a table is 1000. However, when you create an object table (or a relational table with columns of object, nested table, varray, or REF type), Oracle maps the columns of the user-defined types to relational columns, creating in effect hidden columns that count toward the 1000-column limit. For details on how Oracle calculates the total number of columns in such a table, refer to [Oracle Database Administrator’s Guide](https://docs.oracle.com/pls/topic/lookup?ctx=en/database/oracle/oracle-database/21/refrn&id=ADMIN11632).
  
[19.2.17 Restrictions to Consider When Creating Tables](https://docs.oracle.com/en/database/oracle/oracle-database/21/admin/managing-tables.html#GUID-66B37910-379C-4FB1-81B1-D2671FDCDE46)