Welcome to the sqlplus-public wiki!

### workload capture
* SQL [text](sql-text), (execution) [plan](https://github.com/cheeyoung/sqlplus-public/blob/main/query3d.sql), (optimizer) [statistics](https://github.com/cheeyoung/sqlplus-public/blob/main/query58.sql), and [bind variable(s)](https://github.com/cheeyoung/sqlplus-public/blob/main/query59.sql) ([Bind capture](bind-capture))
* memory components: [SGA](https://github.com/cheeyoung/sqlplus-public/blob/main/query3r.sql) and [PGA](https://github.com/cheeyoung/sqlplus-public/blob/main/query43.sql)

### undo
* [transaction](https://github.com/cheeyoung/sqlplus-public/blob/main/query09.sql) (recovery)
* [statistics](https://github.com/cheeyoung/sqlplus-public/blob/main/query17.sql) by 10 minutes for 4 days

### redo
* [v$archived_log](https://github.com/cheeyoung/sqlplus-public/blob/main/query0c.sql) on primary database
* [v$archive_gap, v$dataguard_stats](https://github.com/cheeyoung/sqlplus-public/blob/main/query68.sql) and [v$managed_standby](https://github.com/cheeyoung/sqlplus-public/blob/main/query5a.sql) on physical standby

### real application cluster (RAC)
* gc blocks lost

### parallel execution (PX)
* [px_ and PX%](https://github.com/cheeyoung/sqlplus-public/blob/main/query54.sql)

### [optimizer statistics](optimizer-statistics)

### [flashback](flashback)

### data objects
* [Large Objects](Large-Objects) (LOBs)
* [index](https://github.com/cheeyoung/sqlplus-public/blob/main/query02.sql)(es) and [constraint](https://github.com/cheeyoung/sqlplus-public/blob/main/query4i.sql)(s)

### [database objects](database-objects) (by types)

### database dictionary
* [source code](source-code)
* [object dependency](object-dependency)
* [database objects](https://github.com/cheeyoung/sqlplus-public/blob/main/query2h.sql)
* [unicode support](unicode-support)

### cursor (SQL)
* SQL ID and [text](sql-text) (parent cursor)
* (child cursors)

### component registry
* [database feature usage statistics](https://github.com/cheeyoung/sqlplus-public/blob/main/query0e.sql)

### ASM
* [disks, diskgroups](https://github.com/cheeyoung/sqlplus-public/blob/main/query3y.sql), [operations and statistics](https://github.com/cheeyoung/sqlplus-public/blob/main/query3v.sql)