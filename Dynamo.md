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

## 6. EXPERIENCE & LESSONS LEARNED
### Ensuring Uniform Load Distribution
The paper says:

>First, when a new node joins the system, it needs to “steal” its key ranges from 
>other nodes. However, the nodes handing the key ranges off to the new node have 
>to scan their local persistence store to retrieve the appropriate set of data 
>items.

Why? Take the scenario in Section 4.9 as an example. When node X joins, the 
following partition transfers happens:

1. (F, G] from node B to node X
2. (G, A] from node C to node X
3. (A, X] from node D to node X

If one partition is stored in one file, (F, G] and (G, A] can be simply copied. 
But there is no way to prepare (A, X] since X token is unkown beforehand.


# References
- http://docs.basho.com/riak/1.3.1/references/dynamo/
- http://vimeo.com/18450323
