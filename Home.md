Welcome to the sqlplus-public wiki!

### workload capture
* SQL [text](https://github.com/cheeyoung/sqlplus-public/blob/main/query2a.sql), (execution) [plan](https://github.com/cheeyoung/sqlplus-public/blob/main/query3d.sql), (optimizer) [statistics](https://github.com/cheeyoung/sqlplus-public/blob/main/query58.sql), and [bind variable(s)](https://github.com/cheeyoung/sqlplus-public/blob/main/query59.sql) ([Bind capture](https://github.com/cheeyoung/sqlplus-public/wiki/bind-capture))
* memory components: [SGA](https://github.com/cheeyoung/sqlplus-public/blob/main/query3r.sql) and [PGA](https://github.com/cheeyoung/sqlplus-public/blob/main/query43.sql)

### undo
* [transaction](https://github.com/cheeyoung/sqlplus-public/blob/main/query09.sql) (recovery)

### redo
* [v$archived_log](https://github.com/cheeyoung/sqlplus-public/blob/main/query0c.sql) on primary database
* [v$archive_gap, v$dataguard_stats](https://github.com/cheeyoung/sqlplus-public/blob/main/query68.sql) and [v$managed_standby](https://github.com/cheeyoung/sqlplus-public/blob/main/query5a.sql) on physical standby

### real application cluster (RAC)
* gc blocks lost

### parallel execution (PX)
* [px_ and PX%](https://github.com/cheeyoung/sqlplus-public/blob/main/query54.sql)

### optimizer statistics
column group statistics (extended statistics)  
* USER_STAT_EXTENSIONS view

column statistics  
* [histograms](https://github.com/cheeyoung/sqlplus-public/wiki/histogram)

### data objects
* [Large Objects](https://github.com/cheeyoung/sqlplus-public/wiki/Large-Objects) (LOBs)
* [index](https://github.com/cheeyoung/sqlplus-public/blob/main/query02.sql)(es) and [constraint](https://github.com/cheeyoung/sqlplus-public/blob/main/query4i.sql)(s)

### database dictionary
* [source code](https://github.com/cheeyoung/sqlplus-public/wiki/source-code)
* [object dependency](https://github.com/cheeyoung/sqlplus-public/wiki/object-dependency)
* [java objects](https://github.com/cheeyoung/sqlplus-public/blob/main/query4x.sql)
* [unicode support](https://github.com/cheeyoung/sqlplus-public/wiki/unicode-support)

### cursor (SQL)
* SQL ID and [text](https://github.com/cheeyoung/sqlplus-public/blob/main/query5s.sql) from [v$sqlarea](https://github.com/cheeyoung/sqlplus-public/blob/main/query2a.sql) or [v$sql](https://github.com/cheeyoung/sqlplus-public/blob/main/query69.sql)

### component registry
* [database feature usage statistics](https://github.com/cheeyoung/sqlplus-public/blob/main/query0e.sql)

### ASM
* [disks, diskgroups](https://github.com/cheeyoung/sqlplus-public/blob/main/query3y.sql), [operations and statistics](https://github.com/cheeyoung/sqlplus-public/blob/main/query3v.sql)