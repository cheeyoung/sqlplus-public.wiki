### Wait Events
* control file sequential read
### Errors
* [Control file sequence number mismatch!](kccpb-sanity-check)
* ORA-227
### 
[C.3.21 control file parallel write](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/descriptions-of-wait-events.html#GUID-CA52131F-CC2A-40A8-9898-FED59CD0FFA1)  
[C.3.22 control file sequential read](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/descriptions-of-wait-events.html#GUID-67BE1FDC-582E-4D1B-A785-A0429AA43148)  
[C.3.23 control file single write](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/descriptions-of-wait-events.html#GUID-1435CC1C-5814-43C1-8768-D9B769108D5E)  
  
[71 ORA-00000 to ORA-00877](https://docs.oracle.com/en/database/oracle/oracle-database/21/errmg/ORA-00000.html#GUID-27437B7F-F0C3-4F1F-9C6E-6780706FB0F6)
> ORA-00202: control file: '<i>string</i>'  
> ORA-00227: corrupt block detected in control file: (block <i>string</i>, # blocks <i>string</i>)
  
[2.54 CONTROL_FILE_RECORD_KEEP_TIME](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/CONTROL_FILE_RECORD_KEEP_TIME.html#GUID-58479E43-2CE8-4FFD-BD1C-CE3F8C583A75)
|Property|Description|
|-|-|
|Default value|7 (days)|
|Range of values|0 to 365 (days)|
> In the event a new record must be added to a reusable section and the oldest record has not aged enough, the record section expands. If this parameter is set to 0, then reusable sections never expand, and records are reused as needed.  
> ...  
> Note:This parameter applies only to records in the control file that are circularly reusable (such as archive log records and various backup records). It does not apply to records such as data file, tablespace, and redo thread records, which are never reused unless the corresponding object is dropped from the tablespace.
  
[8.139 V$CONTROLFILE_RECORD_SECTION](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/V-CONTROLFILE_RECORD_SECTION.html#GUID-4554C1D1-452F-4C47-9562-9A0C45F91D7F)