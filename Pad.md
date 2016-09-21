# Paper summary
## High-Performance Concurrency Control Mechanisms for Main-Memory Databases
### Errata

#### 1

Table2

> 

`|200|Tx75|` since End filed already contains a transaction ID. How it can be Infinity?

#### 2
Section 2.6 says:

> If the state of transaction TE is Active or Preparing, V is the latest committed version but there is a later uncommitted version. This is a write-write conflict.

But section 3.1 says:
> Note
that speculative updates are allowed, that is, an uncommitted version can be updated but the transaction that created it must have completed normal processing.

#### 3
In the second paragraph of section 4.2.2, `WaitForList` should be `WaitingTxnList`.

### Summary

This paper proposes MVCC concurrency scheme for main memory database systems: MVCC optimistic (MV/O) and MVCC pessimistic (MV/L). Both ensure that transactions never block during normal processing. Instead, they create commit dependencies (make readers wait on writers). MV/O ensures serializability by checking read visibility and phantoms at preparation phase. And it let writer to abort readers. MV/L ensures serializability by using record locks and bucket locks to install wait-for dependencies where writers wait on readers.

A sever with 2 Xeon X5650 CPUs and 48G memory is for evaluating these concurrency schemes. A homogeneous workload and a heterogeneous workload are used for the evaluation. The evaluation shows both schemes perform better than single-locking except under low contention workloads.

Both MV/O and MV/L favors writes. 

## Speedy Transactions in Multicore In-Memory Databases
