## Interface

Don't comply with POSIX.
Supported oprations: create, delete, open, close, read, write, snapshot and record append.

## Architecture
Figure 1 in the Paper.

Data never move through the master.

Client interaction:

1. Client translates the file name and byte offset into chunk index.
1. Client send the file name and chunk index to the master.
1. Master replies with the chunk handle and replica locations.
1. Client caches the chunk handle and the replica locations.
1. Client send a request (chunk handle and byte range) to one of the replicas.
1. Client reads data from replica.

Metadata (The first 2 parts are like ext3 inode): 
* The file and chunk namespaces (persistent on master)
* The mapping from files to chunks (persistent on master)
* The locations of each chunk's replicas (reported by slaves)

Data structures on master: fsimage (in Hadoop term) and operation log.

## Consistency Model

<table>
<tr><td></td><td>Write</td><td>Record Append</td></tr>
<tr><td>Serial success</td><td>_defined_</td><td rowspan="2">_defined_ interspersed with inconsistent</td></tr>
<tr><td>Concurrent success</td><td>_consistent_ but _undefined_ </td></tr>
<tr><td>Failure</td><td colspan="2">_inconsistent_</td></tr>
<table>

## References
* [Google File System](http://research.google.com/archive/gfs-sosp2003.pdf)
* [GFS: Evolution on Fast-forward](http://queue.acm.org/detail.cfm?id=1594206)