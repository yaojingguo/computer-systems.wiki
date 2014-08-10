## 4. system architecture
### 4.2 Paritioning Algorithm
hash space: the largest hash value wraps around to the smallest hash value.
### 4.4 Data Versioning
Bayou use logical clocks. Dynamo doesn't. In Bayou, it is possible to know that 
(A, 3) precedes (B, 2).

### 4.5 Execution of get () and put () operations
put does not handle version confliction resolving. get handles it.

What happens if a put has a version conflicting with the version on the node?  
Take Figure 3 as an example. If R is 1, a client get D3([Sx,2],[Sy,1]) and send 
a put to Sz which has D4([Sx,2],[Sz,1]).

### 4.6 Handing Failures: Hinted Handoff
Sloppy quorum is similar to using witness in Harp.

# References
- http://docs.basho.com/riak/1.3.1/references/dynamo/
- http://vimeo.com/18450323
