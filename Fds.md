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
b(k;n, p)
<pre>
n = 1TB / 8MB = 125k  
p = 1/n = 1/1000
μ = np = 125
σ = sqrt(npq) = 11.2 
</pre>
Now use N(μ, σ) to approximate b(k;n, p). Based on 3σ rule, the tract number in a 
tractserver is [μ-3σ, μ-3σ] which is [91.4, 158.6]. Doing continuity correction 
results [91.4-0.5, 158.6+0.5] = [91.9, 159.1]. The paper says it is [92, 161].

### 3.2 Failure recovery

### 3.5 Consistency guarantees
Similar to GFS.

### Reference
- [FDS Paper, Slides, Video and Audio](https://www.usenix.org/conference/osdi12/technical-sessions/presentation/nightingale)
