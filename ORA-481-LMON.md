### 
```
Detected an inconsistent instance membership by instance 1
...
Received an instance abort message from instance 1
Please check instance 1 alert and LMON trace files for detail.
LMD0 (ospid: 36962428): terminating the instance due to error 481
```
```
...
 62559  Sun Nov 13 05:43:26 2016
 62560  LMS1 started with pid=14, OS id=22282292 at elevated priority
...
113601  Mon Feb 27 01:00:48 2017
113602  Detected an inconsistent instance membership by instance 1
113603  Mon Feb 27 01:00:55 2017
113604  IPC Send timeout detected. Sender: ospid 22282292 [...@... (LMS1)]
113605  Receiver: inst 1 binc 2144215182 ospid 22544594
113606  IPC Send timeout to 1.2 inc 12 for msg type 65518 from opid 14
113607  Mon Feb 27 01:01:48 2017
113608  Received an instance abort message from instance 1
113609  Mon Feb 27 01:01:48 2017
113610  Received an instance abort message from instance 1
113611  Please check instance 1 alert and LMON trace files for detail.
113612  Please check instance 1 alert and LMON trace files for detail.
113613  LMD0 (ospid: 36962428): terminating the instance due to error 481
113614  Mon Feb 27 01:01:48 2017
113615  System state dump requested by (instance=2, osid=36962428 (LMD0)), summary=[abnormal
 instance termination].
113616  System State dumped to trace file .../diag/rdbms/.../.../trace/..._diag_34930702_20170227010148.trc
113617  Instance terminated by LMD0, pid = 36962428
113618  Mon Feb 27 01:57:35 2017
113619  Starting ORACLE instance (normal)
...
```
### 
[71 ORA-00000 to ORA-00877](https://docs.oracle.com/en/database/oracle/oracle-database/21/errmg/ORA-00000.html#GUID-27437B7F-F0C3-4F1F-9C6E-6780706FB0F6)
> ORA-00481: LMON process terminated with error