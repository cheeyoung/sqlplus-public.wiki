### X$BH
|||
|-|-|
|indx||
|ts#||
|file#||
|dbarfil||
|dbablk||
|obj||
|tch||
### 
```
...
    42
    43  *** 2015-05-22 09:27:57.836
    44  BH (0x4abb48450) file#: 77 rdba: 0x13552a84 (77/1387140) class: 8 ba: 0x4a8808000
    45    set: 45 pool: 3 bsz: 8192 bsi: 0 sflg: 0 pwc: 0,25
    46    dbwrid: 0 obj: 123486 objn: -1 tsn: [0/8] afn: 77 hint: f
    47    hash: [0x733b74860,0x8edbb03a8] lru: [0x75fbc9700,0x5afb39628]
    48    ckptq: [NULL] fileq: [NULL]
    49    objq: [0x4f3b0fd28,0x743d064b0] objaq: [0x75fbc9738,0x5afb39660]
    50    st: XCURRENT md: NULL fpin: 'ktslwhh3: ktsla_rbk_ins_chunk' fscn: 0x746.2910706b tch: 125 le: 0x65bf72868
    51    flags:
    52    LRBA: [0x0.0.0] LSCN: [0x0.0] HSCN: [0xffff.ffffffff] HSUB: [65535]
    53  Dump of buffer cache at level 10 for pdb=0 tsn=8 rdba=324348548
    54  BH (0x4abb48450) file#: 77 rdba: 0x13552a84 (77/1387140) class: 8 ba: 0x4a8808000
    55    set: 45 pool: 3 bsz: 8192 bsi: 0 sflg: 0 pwc: 0,25
    56    dbwrid: 0 obj: 123486 objn: -1 tsn: [0/8] afn: 77 hint: f
    57    hash: [0x733b74860,0x8edbb03a8] lru: [0x75fbc9700,0x5afb39628]
    58    ckptq: [NULL] fileq: [NULL]
    59    objq: [0x4f3b0fd28,0x743d064b0] objaq: [0x75fbc9738,0x5afb39660]
    60    st: XCURRENT md: NULL fpin: 'ktslwhh3: ktsla_rbk_ins_chunk' fscn: 0x746.2910706b tch: 125 le: 0x65bf72868
    61    flags:
    62    LRBA: [0x0.0.0] LSCN: [0x0.0] HSCN: [0xffff.ffffffff] HSUB: [65535]
    63  GLOBAL CACHE ELEMENT DUMP (address: 0x65bf72868):
    64    id1: 0x152a84 id2: 0x4d pkey: OBJ#0,8,123486 block: (77/1387140)
    65    lock: X rls: 0x0 acq: 0x0 latch: 12 lms: 1
    66    flags: 0x20 fair: 0 recovery: 0
    67    bscn: 0x746.29100093 bctx: 0x0 scan: 0x0
    68    lcp: 0x0 lnk: [NULL] lch: [0x4abb48590,0x4abb48590]
    69    seq: 30216 hist: 67 143:0 85 16 352 197 48 121 67 143:0 85 16 352 197 48
...
```
### 
[8.115 V$CACHE](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/V-CACHE.html#GUID-B69CEB84-281E-4721-B1A2-AEC9E4231CCA)
> V$CACHE displays information from the block header of each block in the SGA of the current instance as related to particular database objects. This is an Oracle Real Application Clusters view.