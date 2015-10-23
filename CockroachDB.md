## Understand CockroachDB Transaction
- [How CockroachDB Does Distributed, Atomic Transactions](http://www.cockroachlabs.com/blog/how-cockroachdb-distributes-atomic-transactions/)
- [https://github.com/cockroachdb/cockroach/wiki/Life-of-a-transaction](https://github.com/cockroachdb/cockroach/wiki/Life-of-a-transaction)

## Hacking on Raft
- [Scaling Raft](http://www.cockroachlabs.com/blog/scaling-raft/)
- [Raft-related issues](https://github.com/cockroachdb/cockroach/issues?q=raft+is%3Aopen)


## TODO
- Review Raft paper and watch Raft video. Raft replicates ops one by one. Or tow ops can proceed in parallel?


## Spanner VS CockroachDB
- Spanner has fragments, directory, tablet and spanserver. CockroachDB has range and nodes.
- Spanner uses one Paxos group for one tablet. CockroachDB use one Raft group for one node (MultiRaft).
- Spanner many have multiple hierarchies. CockroachDB use one monolithic map for all tables.