## Interface

Don't comply with POSIX.
Supported oprations: create, delete, open, close, read, write, snapshot and record append.

## Architecture
Figure 1 in the Paper.

Data never move through the master.

Metadata: 
* The file and chunk namespaces (persistent on master)
* The mapping from files to chunks (persistent on master)
* The locations of each chunk's replicas (reported by slaves)

## References
* [Google File System](http://research.google.com/archive/gfs-sosp2003.pdf)
* [GFS: Evolution on Fast-forward](http://queue.acm.org/detail.cfm?id=1594206)