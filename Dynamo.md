## 4. system architecture
### 4.4 Data Versioning
Bayou use logical clocks. Dynamo doesn't. In Bayou, it is possible to know that 
(A, 3) precedes (B, 2).

### 4.5 Execution of get () and put () operations
put does not handle version confliction resolving. get handles it.

What happens if a put has a version conflicting with the version on the node?  
For example, the version specified in the put is [(Sx, 1), (Sy, 4)]. But the 
version on the node is [(Sx, 2),(Sy, 2)].
