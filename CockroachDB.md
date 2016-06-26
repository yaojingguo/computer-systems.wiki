./cockroach start --dev > roach.log 2>&1 &


## Docker
http://stackoverflow.com/questions/19234831/where-are-docker-images-stored-on-the-host-machine
http://blog.thoward37.me/articles/where-are-docker-images-stored/

- copy /var/lib/docker to another machine
- ui setup failed
- ./build/circle-local.sh failed.


Go:
- go gRpc API
- go net API

Cockroach:
- trace a single a single get and insert KV SQL.
 - How to lookup a row from the KV cluster
 - Who is the transaction coordinator?
 - Who is the split coordinator?

# Memo
- Review Raft paper and watch Raft video. Raft replicates ops one by one. Or tow ops can proceed in parallel?
- The following two paragraphs from design doc seems to conflict with each other:

Paragraph 1:
>  If a new range replica leader is elected, it sets the low water mark for the cache to the current wall time + ε (ε = 99th percentile clock skew).

Paragraph 2:
> This is accomplished by setting the low water mark of the timestamp cache to the expiration of the previous lease plus the maximum clock offset.

- What is the difference between clock skew and clock offset?
- Internals of MongoDB, VoltDB, CouchBase and Lucene index as illustrated in the diagram of `Read vs. Write Optimization Spectrum` section.
- `util/http.go` mentions ` ProtoEncoding includes application/x-protobuf and application/x-google-protobuf.`. But protorpc now uses `application/octet-stream` and `application/x-google-protobuf`.   

 - References: http://stackoverflow.com/a/1425984/431698


# Code

```
make test PKG=./sql TESTS="TestLogic" TESTFLAGS="-v -d testdata/txn"
make test PKG=./sql TESTS="TestLogic" TESTFLAGS="-d testdata/yao --alsologtostderr=FATAL --logtostderr=false"
```


# Spanner VS CockroachDB
- Spanner has fragments, directory, tablet and spanserver. CockroachDB has range and nodes.
- Spanner uses one Paxos group for one tablet. CockroachDB use one Raft group for one node (MultiRaft).
- Spanner many have multiple hierarchies. CockroachDB use one monolithic map for all tables.

# Go
## testing.
- a new line is not needed for logging a message Log and Logf
--- FAIL: Test3 (0.00s)
	my_test.go:18: a fatal number: 100

## log
- 2016/03/12 10:53:45 a log message: 100
- 2016/03/12 10:53:45 another log message: 100


https://github.com/cockroachdb/cockroach/issues/6465
Read cockroachlabs blogs. 

How railroad diagram is generated.
How https://www.cockroachlabs.com/docs/ is generated?
https://github.com/cockroachdb/cockroach/issues/4709

opentracing, Dapper
The the wiki page: Life of a transaction
https://github.com/cockroachdb/cockroach/wiki/Life%20of%20a%20transaction
range lookup. gossip

Merge https://github.com/yaojingguo/computer-systems/wiki/CockroachDB into this note

- cockroachdb top-k improvement


