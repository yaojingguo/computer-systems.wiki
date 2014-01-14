## 1 Introduction
- millions of machines
- hundreds of datacenters
- trillions of database rows
## 2 Implementation
zonemaster, location proxy and spannservser are like tablet controller, router 
and storage unit in [PNUTS][].

### 2.1 Spanserver Software Stack
Paxos in Spanner is Multi-Paxos.

### 2.2 Directories and Placement
RSM re-configuration is not supported.
Witness is mentioned. My guess is that it has the similar usage as Harp and 
Cheap Paxos.

### 2.3 Data Model
## 3 TrueTime
## 4 Concurrency Control
### 4.1 Timestamp Management
#### 4.1.1 Paxos Leader Leases
#### 4.1.2 Assigning Timestamps to RW Transactions
#### 4.1.3 Serving Reads at a Timestamp
#### 4.1.4 Assigning Timestamps to RO Transactions
### 4.2 Details
#### 4.2.1 Read-Write Transactions
Spanner chooses timestamps at commit point as the time stamp for transactions.

#### 4.2.2 Read-Only Transactions
#### 4.2.3 Schema-Change Transactions
#### 4.4.4 Refinements
## 5 Evaluation
#### 5.1 Microbenchmarks

## References
* [OSDI12](https://www.usenix.org/conference/osdi12/elmo-building-globally-distributed-highly-available-database)
* [DSRG Post](http://pdos.csail.mit.edu/dsrg/blog/2013/05/30/spanner/)
* [6.824 Notes](http://pdos.csail.mit.edu/6.824/notes/l07.txt)
* [6.830 Notes](http://db.csail.mit.edu/6.830/lectures/lec21-notes.pdf)
* [PNUTS](http://www.brianfrankcooper.net/pubs/pnuts.pdf)
