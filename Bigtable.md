# Data Model
A Bigtable is a sparse, distributed, persistent, multi-dimensional sorted map.

# Building Blocks
SSTable: a persistent, ordered immutable map from keys to values (indexed). To locate a key,
two binary searches are needed. One is for locating the block. Another is for locating the
key in the block.

Lock service:
- Ensure that there is at most one active master at any time
- Store the bootstrap location of Bigtable data
- Discover tablet servers and finalize tablet server deaths
- Store schema
- Store access control lists

# 5 Implementation
Master
- Assigning tablets to tablet servers
- Detecting the addition and expiration of tablet servers
- Balancing the tablet-server load
- Garbage collection of files in GFS

Master keep the following data in its memory:
- All tablets 
- All tablet servers
- The assignments from tablets to tablet servsers

Tablet server
- Handle reads and writes
- Tablet split
# 5.1 Tablet Locations
Tablet location is a three-level hierarchy analogous to a B+tree index in a database system

<pre>
row_key = table_name + end_row_key. 

Capacity computation:
- rows_per_tablet = 128M / 1K = 2^17
- tablet_count = 2^17 * 2^ = 2^34
- byte_count = 2^34 * 128M = 2^34 * 2^27 = 2^61
</pre>

## Cache
Tablet location caching is similar to B+tree index caching in a database. 
- 3 round-trips if cache is empty
 - Fetch Chubby File
 - Fetch Root tablet
 - Fetch METADATA tablet
- 6 round-trips if cache is stale
 - Read from UserTablet (miss)
 - Read from METADATA tablet (miss)
 - Read from Root tablet (miss)
 - Fetch Chubby File
 - Fetch Root tablet
 - Fetch METADATA tablet

METADATA tablets are prefetched.

## 5.2 Tablet Assignment
Conditions to serving data for a tablet server:
- The tablet server's server file exists
- Holding the exclusive lock on the server file

<pre>
Why will a tablet server attempt to reacquire an exclusive lock on its file as 
long as the file exist? 
  Let the tablet server has a chance to compete with the master to acquire the 
  exclusive lock. If the tablet server wins the lock, it can resume its 
  functionality. It is better not to re-assign the tablets.
</pre>

The tablet server needs to storage the information of tablets on durable 
storage. Otherwise, how can it commit a split?


## 5.3 Tablet Serving
Common log stores redo log records. Undo log records are unneeded since only
single-row transactions are provided. For the same reason, Bigtable provides
strict serializability.

## Questions
- Why duplicated log entries are generated during log switching?

Duplicates is possible GFS record append even w/o log switching. The tablet 
server will also cause duplicated log entries.A GFS primary finishes the record 
append. And it is sending response to the tablet server. But the tablet server 
thinks that the GFS primary is responding too slow. So the tablet server 
switches to the other GFS server which hosts the other commit log.

There do exist some consistency problem if the tablet server performs some GFS 
operations concurrently:

1. Concurrent writes to the commit log.
1. Concurrent writes to the SSTable.  

But as far as I can imagine, such kind of usages are meaningless to Bigtable. So 
they are not a problem. 
  
- How does Bigtable ensure not to read stale GFS data?
One tablet is owned by one tablet server. If anything GFS writes, the tablet 
server will be informed. w/o a write failure, even a GFS replica is partitioned. 
The tablet server is also guaranteed to see updated data.

## Reference
- [Bigtable Paper](http://research.google.com/archive/bigtable-osdi06.pdf)
