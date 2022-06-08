data objects
|SEGMENT_TYPE||
|-|-|
|LOBSEGMENT|[Large Objects](Large-Objects) (LOBs)|
|TABLE||
### Errors
* [OBJD MISMATCH](https://github.com/cheeyoung/sqlplus-public/wiki/OBJD-MISMATCH)
### DATA_OBJECT_ID
```
...
   +15
   +16  OWNER
   +17  ------------------------------
   +18  OBJECT_NAME
   +19  --------------------------------------------------------------------------------
   +20  SUBOBJECT_NAME                  OBJECT_ID DATA_OBJECT_ID OBJECT_TYPE
   +21  ------------------------------ ---------- -------------- -------------------
   +22  CREATED             LAST_DDL_TIME       TIMESTAMP           STATUS  T G S
   +23  ------------------- ------------------- ------------------- ------- - - -
   +24   NAMESPACE EDITION_NAME
   +25  ---------- ------------------------------
   +26  SY
   +27  NCZM20M20
   +28                                      71787         103524 TABLE
   +29  2017-03-15 15:38:21 2017-03-20 16:33:09 2017-03-15:15:38:21 VALID   N N N
   +30           1
   +31
...
```
### References
[6.355 DBA_SEGMENTS](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/DBA_SEGMENTS.html#GUID-7BF4F8C7-1917-4532-B048-C044E17A1754)