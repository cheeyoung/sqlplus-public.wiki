```
...
   887
   888  Rows (1st) Rows (avg) Rows (max)  Row Source Operation
   889  ---------- ---------- ----------  ---------------------------------------------------
   890           1          1          1  SORT AGGREGATE (cr=0 pr=0 pw=0 time=213285969 us)
   891           1          1          1   NESTED LOOPS  (cr=0 pr=0 pw=0 time=213285947 us cost=0 size=66 card=1)
   892           1          1          1    NESTED LOOPS  (cr=0 pr=0 pw=0 time=213285931 us cost=0 size=62 card=1)
   893   156030622  156030622  156030622     MERGE JOIN CARTESIAN (cr=0 pr=0 pw=0 time=44439384 us cost=0 size=1677 card=39)
   894      133817     133817     133817      FIXED TABLE FULL X$KGLCURSOR_CHILD_SQLID (cr=0 pr=0 pw=0 time=2602184 us cost=0 size=34 card=1)
   895   156030622  156030622  156030622      BUFFER SORT (cr=0 pr=0 pw=0 time=16698830 us cost=0 size=6975 card=775)
   896        1166       1166       1166       FIXED TABLE FULL X$KSLWT (cr=0 pr=0 pw=0 time=1053 us cost=0 size=6975 card=775)
   897           1          1          1     FIXED TABLE FIXED INDEX X$KSUSE (ind:1) (cr=0 pr=0 pw=0 time=164558549 us cost=0 size=19 card=1)
   898           1          1          1    FIXED TABLE FIXED INDEX X$KSLED (ind:2) (cr=0 pr=0 pw=0 time=11 us cost=0 size=4 card=1)
...
```
### 
```
ALTER SESSION SET "_optimizer_cartesian_enabled" = FALSE
/
```
### 
* 2032840.1