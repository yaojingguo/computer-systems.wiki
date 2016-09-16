## Staring into the Abyss: An Evaluation of Concurrency Control with One Thousand Cores

This paper investigate the scalibility of 7 concurrency schemes when they are scaled to 1024 cores. The experiments show that all these concurrency schemes have bottlenecks when being scaled to such a large number of cores. To solve these bottlenecks, a hardware support is needed. 

In the experiments, YCSB and TPC-C benchmarks are used. A lightweight main memory DBMS is developed for these experiments. Some optimizations are implemented to improve the scalibility.

TIMESTAMP and MVCC schemes are like the eager validation version of OCC scheme. If an partition scheme optimized for access patterns is present, the scalibility is the best.

2PL schemes:
 - 2PL with DL_DETECT: do the detection and abort transaction only when the deadlock is about to happen.
 - 2PL with NO_WAIT:   more eager deadlock detection and transaction abort.
 - 2PL with WAIT_DIE:  wait some time and then abort if older and abort if younger. 
T/O:
 - Basic T/O: copy for read.
 - MVCC:
 - OCC: copy for read/write in read phase.

