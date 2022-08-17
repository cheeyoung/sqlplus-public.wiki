```
...
   305  *** 2019-10-25 21:10:46.440
   306  ksedmp: internal or fatal error
   307  ORA-00600: internal error code, arguments: [kcbnew_3], [0], [578], [4294967295], [], [], [], []
   308  Current SQL statement for this session:
   309  DELETE FROM ...
   310   WHERE 1=1
   311  ----- Call Stack Trace -----
...
   351  ktugnb()+1472        call     $cold_kcbnew()       C0000003D9CDB3E8 ?
   352                                                     000000001 ? 000000180 ?
   353                                                     60000000000BA808 ?
   354                                                     C0000000000011AA ?
   355                                                     4000000002CB2230 ?
   356                                                     000023E73 ?
...
  1095  C0000003D9CDB3E0 00540000 00000000 00000001 00806721  [.T............g!]
  1096  C0000003D9CDB3F0 FFFFFFFF 00000000 00000003 00001FE8  [................]
  1097  C0000003D9CDB400 FFFFFFFF 00000242 00000000 00000000  [.......B........]
  1098  C0000003D9CDB410 00000000 00000000 00000000 00000000  [................]
  1099  C0000003D9CDB420 00000000 00000000 00000004 00000000  [................]
  1100  C0000003D9CDB430 00000000 00000000 00000000 00000000  [................]
  1101          Repeat 4 times
...
  2997       fname=/.../...
  2998       fno=102 lblksz=8192 fsiz=128000
  2999      (FOB) flags=2 fib=c0000003d90ed488 incno=0 pending i/o cnt=0
  3000       fname=/.../...
  3001       fno=108 lblksz=8192 fsiz=512000
...
  3013      last wait for 'db file sequential read' wait_time=0.002969 sec, seconds since wait started=2
  3014                  file#=66, block#=2fad, blocks=1
  3015                  blocking sess=0x0000000000000000 seq=16882
  3016      Dumping Session Wait History
  3017       for 'db file sequential read' count=1 wait_time=0.002969 sec
  3018                  file#=66, block#=2fad, blocks=1
  3019       for 'db file sequential read' count=1 wait_time=0.003947 sec
  3020                  file#=6c, block#=10c5a, blocks=1
...
```