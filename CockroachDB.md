./cockroach start --dev > roach.log 2>&1 &

## Learning
- Compiler
- Algorithms
- Network System
- Computer Architecture

### Algorithm
- [Ukkonen's suffix tree algorithm in plain English?](http://stackoverflow.com/questions/9452701/ukkonens-suffix-tree-algorithm-in-plain-english)

### Concurrency
- The Art of Multiprocessor Programming

### Compiler
- [6.035: Computer Language Engineering](http://6.035.scripts.mit.edu/sp14/)
- SLR LALR LR comparison

## TODO
### Hacking
- review PL2 chapter 2

> Compile parses a regular expression and returns, if successful, a Regexp object that can be used to match against text.

> When matching against text, the regexp returns a match that begins as early as possible in the input (leftmost), and among those it chooses the one that a backtracking search would have found first. This so-called leftmost-first matching is the same semantics that Perl, Python, and other implementations use, although this package implements it without the expense of backtracking. For POSIX leftmost-longest matching, see CompilePOSIX.

What is the meaning of backtracking here?

- run transactions with different isolation levels together
- Knuth permutation
- How %s handles:

```
	expIsolations := [][]roachpb.IsolationType{
		{SSI, SSI, SSI},
		{SI, SSI, SSI},
		{SSI, SI, SSI},
		{SI, SI, SSI},
		{SSI, SSI, SI},
		{SI, SSI, SI},
		{SSI, SI, SI},
		{SI, SI, SI},
	}

```

### Code Reading
- How does Range Metadata merge/split? Read `Splitting / Merging Ranges`. Like B-Tree? How does BigTable/HBase do it?

> Clients cache both levels of range metadata, and we expect that data locality for individual clients will be high. Clients may end up with stale cache entries. 

- Internals of Range-Spanning Binary Tree. How LLRB is used in cockroachdb?
- snapshot vs READ COMMITTED vs REPEATABLE READ

## Memo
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

# Go
## testing.
a new line is not needed for logging a message Log and Logf
--- FAIL: Test3 (0.00s)
	my_test.go:18: a fatal number: 100

## log
2016/03/12 10:53:45 a log message: 100
2016/03/12 10:53:45 another log message: 100

