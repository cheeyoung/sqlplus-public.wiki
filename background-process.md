[F Background Processes](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/background-processes.html#GUID-86184690-5531-405F-AA05-BB935F57B76D)
> <b><i>Table F-1 Background Processes</i></b>
  
|Name|Expanded Name|Short Description|Long Description|External Properties|
|-|-|-|-|-|
|MMNL|Manageability Monitor Lite Process|Performs tasks relating to manageability, including active session history sampling and metrics computation|MMNL performs many tasks relating to manageability, including session history capture and metrics computation.|Database instances, Oracle ASM instances|
|MMON|Manageability Monitor Process|Performs or schedules many manageability tasks|MMON performs many tasks related to manageability, including taking Automatic Workload Repository snapshots and performing Automatic Database Diagnostic Monitor analysis.|Database instances, Oracle ASM instances|
|Mnnn|Shared MMON Slave Process|Performs manageability tasks on behalf of MMON|<p>The Mnnn processes are a pool of slave processes that can be shared by multiple MZnn processes.</p><p>See the <b>Long Description</b> for MZnn in this table for more information about the MZnn processes.</p>|Database instances, Oracle ASM instances|
