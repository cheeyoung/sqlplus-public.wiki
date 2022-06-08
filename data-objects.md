data objects
* partitions
* [Large Objects](Large-Objects) (LOBs)
* [index](https://github.com/cheeyoung/sqlplus-public/blob/main/query02.sql)(es) and [constraint](https://github.com/cheeyoung/sqlplus-public/blob/main/query4i.sql)(s)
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