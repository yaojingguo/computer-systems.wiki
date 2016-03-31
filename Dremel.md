## Dremel vs Drill
|  | Dremel | Drill | Comment |
|---|--------|-------|---------|
| query rewriting | happens at root server and intermediate servers. PROS:
parallize and pipeline query rewriting, CONS: complexities. | happens at Forman.
PROS: simple, CONS: foreman is a possible bottleneck. | I think that Drill approach is reasonable if the Drill cluster is not extremely large| 



