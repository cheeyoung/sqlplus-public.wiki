### Example: kdsgrp1-1
```
file# 488 block# 58656 slot 6 not found
```
```
row 0x7a00e520.6 continuation
 at 0x7a00e520.6 not found
```
|row|file#|block#|slot|
|-:|-:|-:|-:|
|0x7a00e520.6|488|58656|6|
```
...
    23
    24  * kdsgrp1-1: *************************************************
    25              row 0x7a00e520.6 continuation at
    26              0x7a00e520.6 file# 488 block# 58656 slot 6 not found
...
   334  Dump of buffer cache at level 4 for tsn=347 rdba=2046879008
   335  BH (0x7000005df233ed0) file#: 488 rdba: 0x7a00e520 (488/58656) class: 1 ba: 0x7000005d2368000
...
   343  Block dump from disk:
   344  buffer tsn: 347 rdba: 0x7a00e520 (488/58656)
   345  scn: 0x0d6e.84958c20 seq: 0x01 flg: 0x06 tail: 0x8c200601
   346  frmt: 0x02 chkval: 0x91d0 type: 0x06=trans data
...
```