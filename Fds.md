## Design Overview
### 2.1 Blobs and Tracts
- Two-level namepace: blob level and tract level
- Talk to raw disk interface
- Atomicity is guaranteed:
- Asynchronous programming API

Metadata server: 
- monitor tractservers
- TLT changes
- Reply with client requests for TLT

Client:
- Receive TLT from metadata server. TLT is cached for a long time. Will the 
  cache expire so the client contact metadata server for TLT again? If the cache 
  will never expire, the client can never get a updated TLT table if the client 
  does not access tractservers affected in configuration changes.

### 2.2 Deterministic data placement

### 3.2 Failure recovery

### 3.5 Consistency guarantees
Similar to GFS.

### Reference
- [FDS Paper, Slides, Video and Audio](https://www.usenix.org/conference/osdi12/technical-sessions/presentation/nightingale)
