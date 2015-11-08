## Understand CockroachDB Transaction
- [Life of a transaction](https://github.com/cockroachdb/cockroach/wiki/Life-of-a-transaction)

## TODO
- Review Raft paper and watch Raft video. Raft replicates ops one by one. Or tow ops can proceed in parallel?
- The following two paragraphs from design doc seems to conflict with each other:

Paragraph 1:
>  If a new range replica leader is elected, it sets the low water mark for the cache to the current wall time + ε (ε = 99th percentile clock skew).

Paragraph 2:
> This is accomplished by setting the low water mark of the timestamp cache to the expiration of the previous lease plus the maximum clock offset.

- What is the difference between clock skew and clock offset?
- Learn [Van Emde Boas tree](https://en.wikipedia.org/wiki/Van_Emde_Boas_tree) in CLRS.
- Internals of MongoDB, VoltDB, CouchBase and Lucene index as illustrated in the diagram of `Read vs. Write Optimization Spectrum` section.
- `util/http.go` mentions ` ProtoEncoding includes application/x-protobuf and application/x-google-protobuf.`. But protorpc now uses `application/octet-stream` and `application/x-google-protobuf`.   

 - References: http://stackoverflow.com/a/1425984/431698

- `/tmp/.agnc` permission problem
- protobuf for Decimal, Cockroach's go driver does not support for now. Work on it? Check grpc.io for references.
- protobuf code generation for go

## Code

```
DIR=$(mktemp -d /tmp/dbXXXXXX)
./cockroach cert create-ca
./cockroach cert create-node 172.17.0.10 localhost $(hostname)
./cockroach cert create-client root
./cockroach init --stores=ssd=$DIR
./cockroach start --stores=ssd="$DIR" >ck.log 2>&1 --gossip=self= &

./cockroach sql --addr 172.17.0.10:26257
```

```
git push fork --delete
```

## Spanner VS CockroachDB
- Spanner has fragments, directory, tablet and spanserver. CockroachDB has range and nodes.
- Spanner uses one Paxos group for one tablet. CockroachDB use one Raft group for one node (MultiRaft).
- Spanner many have multiple hierarchies. CockroachDB use one monolithic map for all tables.