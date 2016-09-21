# Paper summary

## High-Performance Concurrency Control Mechanisms for Main-Memory Databases

## Errata

### 1

Table2

> 

`|200|Tx75|` since End filed already contains a transaction ID. How it can be Infinity?

### 2
Section 2.6 says:

> If the state of transaction TE is Active or Preparing, V is the latest committed version but there is a later uncommitted version. This is a write-write conflict.

But section 3.1 says:
> Note
that speculative updates are allowed, that is, an uncommitted version can be updated but the transaction that created it must have completed normal processing.

### 3
In the second paragraph of section 4.2.2, `WaitForList` should be `WaitingTxnList`. 
