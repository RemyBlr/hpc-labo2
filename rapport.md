# Rapport labo2

Je met juste les commandes que j'ai pu faire sur les machines avant d'avoir une erreur "unsupported processor".

## Commandes

`likwid-topology`

```
--------------------------------------------------------------------------------
CPU name:   Intel(R) Core(TM) i5-14500
CPU type:   Unknown Intel Processor
CPU stepping:     2
********************************************************************************
Hardware Thread Topology
********************************************************************************
Sockets:          1
Cores per socket: 14
Threads per core: 2
--------------------------------------------------------------------------------
HWThread    Thread            Core        Socket            Available
0           0           0           0           *
1           1           0           0           *
2           0           1           0           *
3           1           1           0           *
4           0           2           0           *
5           1           2           0           *
6           0           3           0           *
7           1           3           0           *
8           0           4           0           *
9           1           4           0           *
10          0           5           0           *
11          1           5           0           *
12          0           6           0           *
13          0           7           0           *
14          0           8           0           *
15          0           9           0           *
16          0           10          0           *
17          0           11          0           *
18          0           12          0           *
19          0           13          0           *
--------------------------------------------------------------------------------
Socket 0:         ( 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 )
--------------------------------------------------------------------------------
********************************************************************************
Cache Topology
********************************************************************************
Level:                  1
Size:             48 kB
Cache groups:           ( 0 1 ) ( 2 3 ) ( 4 5 ) ( 6 7 ) ( 8 9 ) ( 10 11 ) ( 12 13 ) ( 14 15 ) ( 16 17 ) ( 18 19 )
--------------------------------------------------------------------------------
Level:                  2
Size:             1 MB
Cache groups:           ( 0 1 ) ( 2 3 ) ( 4 5 ) ( 6 7 ) ( 8 9 ) ( 10 11 ) ( 12 13 ) ( 14 15 ) ( 16 17 ) ( 18 19 )
--------------------------------------------------------------------------------
Level:                  3
Size:             24 MB
Cache groups:           ( 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 )
--------------------------------------------------------------------------------
********************************************************************************
NUMA Topology
********************************************************************************
NUMA domains:           1
--------------------------------------------------------------------------------
Domain:                 0
Processors:       ( 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 )
Distances:        10
Free memory:            11511.4 MB
Total memory:           15674.5 MB
--------------------------------------------------------------------------------
```

---

`likwid-bench -t peakflops -W N:20kB:1`

```
Allocate: Process running on core 0 (Domain N) - Vector length 2500/20000 Offset 0 Alignment 512
--------------------------------------------------------------------------------
LIKWID MICRO BENCHMARK
Test: peakflops
--------------------------------------------------------------------------------
Using 1 work groups
Using 1 threads
--------------------------------------------------------------------------------
Running without Marker API. Activate Marker API with -m on commandline.
--------------------------------------------------------------------------------
Group: 0 Thread 0 Global Thread 0 running on core 0 - Vector length 2500 Offset 0
--------------------------------------------------------------------------------
Cycles:                 2633476114
CPU Clock:        2610847592
Cycle Clock:            2610847592
Time:             1.008667e+00 sec
Iterations:       16384
Iterations per thread:  16384
Inner loop executions:  2500
Size (Byte):            20000
Size per thread:  20000
Number of Flops:  327680000
MFlops/s:         324.86
Data volume (Byte):     327680000
MByte/s:          324.86
Cycles per update:      64.293850
Cycles per cacheline:   514.350804
Loads per update: 4294967295
Stores per update:      4294967295
--------------------------------------------------------------------------------
```

---

`likwid-bench -t peakflops -W N:20kB:1`

```
Allocate: Process running on core 0 (Domain N) - Vector length 2500/20000 Offset 0 Alignment 512
--------------------------------------------------------------------------------
LIKWID MICRO BENCHMARK
Test: peakflops
--------------------------------------------------------------------------------
Using 1 work groups
Using 1 threads
--------------------------------------------------------------------------------
Running without Marker API. Activate Marker API with -m on commandline.
--------------------------------------------------------------------------------
Group: 0 Thread 0 Global Thread 0 running on core 0 - Vector length 2500 Offset 0
--------------------------------------------------------------------------------
Cycles:                 2633476114
CPU Clock:        2610847592
Cycle Clock:            2610847592
Time:             1.008667e+00 sec
Iterations:       16384
Iterations per thread:  16384
Inner loop executions:  2500
Size (Byte):            20000
Size per thread:  20000
Number of Flops:  327680000
MFlops/s:         324.86
Data volume (Byte):     327680000
MByte/s:          324.86
Cycles per update:      64.293850
Cycles per cacheline:   514.350804
Loads per update: 4294967295
Stores per update:      4294967295
--------------------------------------------------------------------------------
```

---

`likwid-perfctr -e | grep -E "FP_ARITH|CAS_COUNT|PMC|MBOX"`

```
PMC0, Core-local general purpose counters, EDGEDETECT|THRESHOLD|INVERT|KERNEL|IN_TRANSACTION
PMC1, Core-local general purpose counters, EDGEDETECT|THRESHOLD|INVERT|KERNEL|IN_TRANSACTION
PMC2, Core-local general purpose counters, EDGEDETECT|THRESHOLD|INVERT|KERNEL|IN_TRANSACTION|IN_TRANSACTION_ABORTED
PMC3, Core-local general purpose counters, EDGEDETECT|THRESHOLD|INVERT|KERNEL|IN_TRANSACTION
PMC4, Core-local general purpose counters, EDGEDETECT|THRESHOLD|INVERT|KERNEL|IN_TRANSACTION
PMC5, Core-local general purpose counters, EDGEDETECT|THRESHOLD|INVERT|KERNEL|IN_TRANSACTION
...
MEM_LOAD_L3_HIT_RETIRED_XSNP_NONE, 0xD2, 0x8, PMC
BACLEARS_ANY, 0xE6, 0x1, PMC
CPU_CLOCK_UNHALTED_DISTRIBUTED, 0xEC, 0x2, PMC
L2_TRANS_DEMAND_DATA_RD, 0xF0, 0x1, PMC
L2_TRANS_RFO, 0xF0, 0x2, PMC
L2_TRANS_CODE_RD, 0xF0, 0x4, PMC
L2_TRANS_ALL_PF, 0xF0, 0x8, PMC
L2_TRANS_L1D_WB, 0xF0, 0x10, PMC
L2_TRANS_L2_FILL, 0xF0, 0x20, PMC
L2_TRANS_L2_WB, 0xF0, 0x40, PMC
L2_TRANS_ALL_REQUESTS, 0xF0, 0x80, PMC
L2_LINES_IN_ALL, 0xF1, 0x1F, PMC
L2_LINES_OUT_SILENT, 0xF2, 0x1, PMC
L2_LINES_OUT_NON_SILENT, 0xF2, 0x2, PMC
SQ_MISC, 0xF4, 0x4, PMC
GENERIC_EVENT, 0x0, 0x0, TMP0|PWR0|PWR1|PWR2|PWR3|PWR4|VTG0|FIXC0|FIXC1|FIXC2|FIXC3|TMA0|TMA1|TMA2|TMA3|PMC, CONFIG=0x0|UMASK=0x0
```

---

`ls (dirname(dirname (which likwid-perfctr))/../share/likwid/perfgroups/`

```
arm64fx  arm8_tx2   broadwellD   core2     haswellEP  interlagos   k10     knl        nvidia_gpu_cc_ge_7  phi     RKL          sandybridgeEP  skylakeX  westmereEX  zen3
arm8     atom       broadwellEP  goldmont  ICL        ivybridge    k8      nehalem    nvidia_gpu_cc_lt_7  power8  RPL          silvermont     TGL       zen
arm8_n1  broadwell  CLX          haswell   ICX        ivybridgeEP  kabini  nehalemEX  pentiumm            power9  sandybridge  skylake        westmere  zen2
```
