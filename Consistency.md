### Strict Consistency
<pre>
Each instruction stamped with its start time (global time).
Rule 1: Each LD gets value of most recent previous ST to same address
Rule 2: Each machine executes instructions one at a time in order
Essentially as uniprocessor model, very intuitive consistency model.
</pre>