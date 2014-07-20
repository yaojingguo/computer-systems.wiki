## Development
Developed by 3 developers in 1 year.

##
Features seem to be useful but absent from GFS paper.
- Client cache.

## 1. INTRODUCTION
- Component failures are the norm rather than the exception
- Files are huge by traditional standards
 - For offline data processing, files are huge. But for online transaction 
   processing, the files are still small.
- Most files are mutated by appending new data rather than overwriting existing 
  data
- Co-designing the applications and the file system API benefits the overall 
  system by increasing our flexibility

## 2. DESIGN OVERVIEW
### 2.2 Interface

Not comply with POSIX.
Supported oprations: create, delete, open, close, read, write, snapshot and 
record append. For example, POSIX write can write a data of an arbitrary size in 
a single operation. However, GFS write must beak a write straddling a chunk 
boundary must be broken down into multiple write operations. read operation 
specified chunk handle and byte range. And unlie, read and write operations 
specifies offset. They are more like POSIX pread and pwrite.
<pre>
type range: offset(offset inside the chunk), count(count of bytes needed be read or written)
create(filename)
delete(filename)
open(file name, chunk index)
read(chunk handle, byte range)
write(chunk handle, byte range)
append(chunk hanle, count)
</pre>
An open is needed before a read or write on a chunk.

### 2.3 Architecture
![GFS Architecture](https://raw.github.com/yaojingguo/data-mining/master/images/google-file-system.png)

Data never move through the master.  
The client caches metadta not data. The arugment is that the file data is huge
for targeted applications. But if hot spots exist, data caching is needed.

### 2.4 Single Master
Read interaction:

1. Client translates the file name and byte offset into chunk index.
1. Client send the file name and chunk index to the master.
1. Master replies with the chunk handle and replica locations.
1. Client caches the chunk handle and the replica locations.
1. Client send a request (chunk handle and byte range) to one of the replicas.
1. Client reads data from replica.

Client cache: `(filename, chunkindex): (chunkhandle, locations of the 
replicas)`.

### 2.5 Chunk Size
To cache 1-TB file's metadata, the memory is needed:
<pre>
\#blocks = 1TB/64MB = 16M
key-size = 64 (file name) + 8 (chunkindex) = 72 bytes
val-size = 8 (chunkhandle) + 2 (2^16=65536 chunk servers) = 10 bytes
entry-size = key-size + val-size = 82
cache-size = \#blocks * entry-size = 16M * 82 = 1312 M
</pre>
For hot spots situation, the author suggests to transfer data between clients. 
This suggests client cache. Facebook is now using BitTorrent to distribute 
executables to servers.

### 2.6 Metadata
Metadata (Essential an ext3 inode structure on multiple machines): 
* The file and chunk namespaces (persistent on master)
* The mapping from files to chunks (persistent on master)
* The locations of each chunk's replicas (reported by slaves)

Maps:
* (filename: [chunk...])
* (chunk: locations)

Data structures on master: in-memory state (fsimage in Hadoop term) and operation log ().

| GFS             | HDFS       |
|:-----------|------------:|
| in-memory state | fsimage    |
| operation log   | commit log |

The single-master and memory-only approach is a problem for usage cases of a lot 
of small files. 


Why not keep chunk locations on master?
- Too mach of informations need to be sent to the master frequently.
- Chunkservers are the owner of chunk locations. Master are a client for this 
  information. 

Commit group is used for operation log. Operation log is is a REDO log. Database 
logging and recovery techniques are used for operation log.

### 2.7 Consistency Model
* _consistent_: A file region is consistent if all clients will always see the 
  same data, regardless of which replicas they read from.
* _defined_: A region is defined after a file data mutation if it is consistent 
  and clients will see what the mutation writes in its entirety.

_define_ resemble undefined behaviour in C++. C++ trade the programming easiness 
for high efficiency. Java disallows such kind of undefined behaviour.

<table>
<th><td>Write</td><td>Record Append</td></th>
<tr><td>Serial success</td><td>_defined_</td><td rowspan="2">_defined_ 
interspersed with inconsistent</td></tr>
<tr><td>Concurrent success</td><td>_consistent_ but _undefined_ </td></tr>
<tr><td>Failure</td><td colspan="2">_inconsistent_</td></tr>
<table>

Record append
  Semantics: _atomically at least once_ 

How to ensure _defined_:

* applying mutations to a chunk in the same order on all its replicas
* using chunk version numbers to detect any replica that has become stale 
  because it has missed mutations while its chunkserver was down.

Stale read is possible. Cache refreshes when 1) cache entry is timed out or 2) 
file is re-opened.

Checksums are used against data corruption. 

Two usage cases are described:
- Writing all data and renaming or checkpointing
- Record append. Checksum can be used to discard extra padding and record 
  fragments. For duplicated records, unique identifiers can be used.

## 3. SYSTEM INTERACTIONS

### 3.1 Leases and Mutation Order
The global mutation order is defined first by the lease grant order chosen by the
master, and within a lease by the serial numbers assigned by the primary.

<pre>
                        |--            60s           --|
Master         ------+--+--------------------------------->
                   /     \
                 /         \ 
Chuckserver    -+------------+---------------------------->
                |--             60s               --|
</pre>

Assume that the clocks at master and chunkserve progress at the same speed. But the
time on master and chunkserver is not synchronized. From the diagram, it can be seen
that there is some interval when lease is not granted to any chunkservers. This interval
can be shortened if time on master and chunkservers are synchronized and time on master
is piggybacked to chunkserver.

Lease timeout is 60s. 

Conditions for lease migration:
- Master revokes in order to perform some operation such as snapshot
- Lease expires if something is wrong with the primary

Components involved in chunk lease management:
- Master:   assigner and revoker
- Replicas: holder
- Client:   caching lease

#### Write
A write is a per-chunk operation.See Figure 2. 7 steps for a write. Steps 4-7 is 
similar to the steps specified by a replicated state machine .pipelined data 
flow.

![write](https://raw.github.com/yaojingguo/data-mining/master/images/write.png)

In step-4, the primary must ensure that step-4 and step-5 are finished before its 
lease expires. Otherwise, consistent semantics are broken. Assume replica A 
start step-4 before its lease expires. After step-4 is finished, its
lease expires. Another write begins at this time. And the master grants the 
lease to replica B. B finishes step-4 before step-5 of the previous write begins. 
The following picture shows the chunk state:

<pre>
 A   B   C
 A_  B   C
 A_ _B   C
</pre>

A has the mutation for the previous write. B has the mutation for the next 
write. No failure occurs. But the consistent semantics are broken.

- Question: what is the commit point of a write and a record append?
When the master reply success to clients.
- Why not to automatically handle erros during 7-step flow?
For simplicity.
- Why to restart from step-3 instead of step-4?
To start from step-3 is to start from the scratch. If data is available on all 
the replicas, there is not need to push the data again. The authors may think 
that restart is rare. So a simple and reliable approach is employed.
- Why not let to the client combine 3 and 4 in one network transfer to avoid the 
  ACK of data transfer?
Image the first data flow as described in Section 3.2
<pre>
client --> Replica A --> Replica B --> Replica C
</pre>
Replica A is closest to client. So the data flow pipe line will start at 
Replica A. If Replica A is the primary, combining 3 and 4 is fine. If Replica B 
or Replica C is the primary, they can't know the point when the data flow is 
successfully finished.

## 3.3 Atomic Record Appends
Append is similar to write. The complicated part is step 4.

Check if the records fits. If yes, proceed. Otherwise, pad the last chunk and ask the client retry.

### 3.4 Snapshot
* Invalidate all the involved leases.
* Log the snapshot operation.
* Apply the snapshot operation by duplicating the metadata of the sources.

Copy-on-write is used. 

## 4. MASTER OPERATION
1. Namespace operations.
1. Chunk replicas management.

### 4.1 Namespace Management and Locking
Concurrency control:
- Read-write locks
- Hierarchial locking
- Lazy lock allocation
- Lock ordering is used to prevent deadlocks.

Namespace:
- No per-directory data
- A lookup table from full pathnames to metadata
  - Originally an inode structure is used. But is ineffecient for accessing 
    files in a large directory. No binary search is used to look up files inside 
    a directory. A possible optimization is name lookup caches.
- Prefix compression is used. 


### 4.5 Stale Deplica Detection
Detection: increase chunk version number whenever granting a chunk lease.  

Safeguards:
1 Client: Include chunk version number when informing clients of lease holder.  
  Although not mentioned in the paper, I think that chunk version number is also 
  sent to client by the master during a read.
2 Chunkserver: be informed of chunk version number when copying.

I don't think that these safeguards are necessary. For safeguard 1, the reason 
is that the chunkservers given by the master must have the up-to-date replicas 
at the moment when the master responds to the client. So when the client contact 
these chunkservers, "V-master (chunk version number given by the master) > 
V-chunkserver (chunk version number given the contacted chunkserver)" is 
impossible. One possibility is that V-chunkserver is increased before the client 
contacts the chunk server. In such a case, V-chunkserver > M-master. The 
argument applies to the safeguard 2.

Does the master wait for replicas to acknowledge the receive of chunk version 
numbers?  
Such an acknowledge delays the master's response to client.

## 6. MEASUREMENTS

The paper says "The write rate for one client is 6.3MB/s, about half of the 
limit." If multicast can be used, the write rate should be doubled.

Metadata at chunkservers:
- Checksumschunk version number for each 64KB block
- Chunk version number for each chunk

Metadata at master:
- File level:
  - File name
  - File ownership and permissions
  - Mapping from files to chunks
- Chunk level:
  - Chunk version number
  - Replica location
  - Reference count

## Evolution of GFS

### Intended Use Case at the Beginning
- multi-gigabyte files
- terabytes of information
- millions of objects

### Improvements
- Simple master -> Multi-cell (like HDFS federation) 
- Small files? 
  - Pack a bound of files together (like HDFS HAR)
  - Multi masters.
- Use Bigtable to store metadata
- Master failover. Google can do it in tens of seconds.
- Supporting user-facing, latency-sensitive applications on top of a system
  initially designed for batch-system throughput.
  - Two logging threads
  - Colossus
- Consistency
  - A single writer per file?


### Colossus
- Automatically sharded metadata layer
- Data typically written using Reed-Solomon (1.5x)
- Client-driven replication, encoding and replication
- Metadata space has enabled availability analyses

## References
* [Google File System](http://research.google.com/archive/gfs-sosp2003.pdf)
* [GFS: Evolution on Fast-forward](http://queue.acm.org/detail.cfm?id=1594206)
* http://www.quora.com/HDFS/Is-HDFS-way-behind-GFS-If-yes-how-so
* [Google's Colossus Makes Search Real-Time By Dumping MapReduce](http://highscalability.com/blog/2010/9/11/googles-colossus-makes-search-real-time-by-dumping-mapreduce.html)
