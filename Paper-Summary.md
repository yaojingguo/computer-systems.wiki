# Paper Summary

## A Critique of Snapshot Isolation

## Concurrency Control Chapter Handbook of Database Technology

> The reason the three Phenomena did not give Snapshot Isolation any trouble is
> that the assumption the Phenomena took was that if a Read by T1 follows a Write
> by T2, T1 will read T2's output. No thought seemed to be given to versioned
> histories, a surprising lack given that the intent was to apply to concurrency
> methods other than Locking. Versioned concurrency methods have been known for
> quite some time (see [BHG], Chapter 5).

This is a good insight. Let's think about how REPEATABLE READ prevents H2 from
`A Critique of ANSI SQL Isolation Levels`.

```
H2: r1[x] r2[x] w2[x] r2[y] w2[y] c2 r1[y] c1
```

In a single-valued (SV) syste, H2 is executed as:

```
H2: r1[x=50]r2[x=50]w2[x=10]r2[y=50]w2[y=90]c2r1[y=90]c1
```

Since transaction 1 sees transaction 2's update to y, Read Skew
happens.

In a multi-version (MV), H2 is executed as:

```
H2: r1[x=50]r2[x=50]w2[x=10]r2[y=50]w2[y=90]c2r1[y=50]c1
```

Since transaction 1 sees transaction 2' update to y, Read Skew does not happen.


## A Critique of ANSI SQL Isolation Levels

> Definition (2.2) is a much broader interpretation of P1
> than (2.1), since it prohibits all four possible commit-abort
> pairs by transactions T1 and T2, while (2.1) only prohibits
> two of the four.

It should be "while (2.1) only prohibits one of the four". There are 4 pairs and
8 orders in total:

```
c1 c2
c1 a2
a1 c2
a1 a2
c2 c1
c2 a1
a2 c1
a2 a1
```

> In comparing isolation levels we differentiate them only in
> terms of the non-serializable histories that can occur in
> one but not the other. Two isolation levels can also differ
> in terms of the serializable histories they permit

For a given isolation, all schedules are divided as follows:

- Non-permitted schedules
- Permitted schedules
  - Permitted serializable schedules
  - Permitted non-serializable schedules

```

H1: r1[x=50] w1[x=10] r2[x=10] r2[y=50] c2 r1[y=50] w1[y=90] c1
A1: w1[x]...r2[x]...(a1 and c2 in either order)        (Dirty Read)

H2: r1[x=50] r2[x=50] w2[x=10] r2[y=50] w2[y=90] c2 r1[y=90] c1
A2: r1[x]...w2[x]...c2...r1[x]...c1                    (Fuzzy or Non-Repeatable Read)

H3: r1[P] w2[insert y to P] r2[z] w2[z] c2 r1[z] c1
A3: r1[P]...w2[y in P]...c2...r1[P]...c1               (Phantom)

A5A: r1[x]...w2[x]...w2[y]...c2...r1[y]...(c1 or a1)   (Read Skew)
H5: r1[x=50] r1[y=50] r2[x=50] r2[y=50] w1[y=-40] w2[x=-40] c1 c2
A5B: r1[x]...r2[y]...w1[y]...w2[x]...(c1 and c2 occur) (Write Skew)

P0: w1[x]...w2[x]...(c1 or a1)                  (Dirty Write)
P1: w1[x]...r2[x]...(c1 or a1)                  (Dirty Read)
P2: r1[x]...w2[x]...(c1 or a1)                  (Fuzzy or Non-Repeatable Read)
P3: r1[P]...w2[y in P]...(c1 or a1)             (Phantom)

H4: r1[x=100] r2[x=100] w2[x=120] c2 w1[x=130] c1
P4:  r1[x]...w2[x]...r1[x]...c1  (Lost Update)
P4C: rc1[x]...w2[x]...w1[x]...c1 (Lost Update)
```

H2 is also a Read Skew.

H1.SI.SV is a serializable SV history which is view equivalent with H1.SI.

```
H1.SI: r1[x0=50] w1[x1=10] r2[x0=50] r2[y0=50] c2 r1[y0=50] w1[y1=90] c1
H1.SI.SV: r1[x=50] r1[y=50] r2[x=50] r2[y=50] c2 w1[x=10] w1[y=90] c1
```

But a better way is to give a serial history which is view equivalent with
H1.SI.

```
H6: r2[x=50] r2[y=50] c2 r1[x=50] r1[y=50]  w1[x=10] w1[y=90] c1
```

Think about the following phenomenon, T2 aborts. But if T2 perform an action
outside database based on r2[x] and this action is not rollbacked outside the
databse, this phenomenon is an anomaly.

```
 w1[x]...r2[x]...(a1 and a2 in either order) 
```

To prove that REPEATABLE READ >><< Isolation Snapshot, the paper talks about the
following non-serializable schedules.

non-serializable schedules disallowed by REPEATABLE READ:

```
P0 P1 H5
```

non-serializable schedules disallowed by Snapshot Isolation:
```
P0 P1 A3
```

It should be mentioned that Snapshot Isolation also disallows A5A which is
allowed by REPEATABLE READ. Snapshot Isolation's first-committer-wins rule
disallows P4.

Start-Timestamp must be before R1 (the first read in this transaction).

```
BEGIN      R1    R2    R3
 |---------|-----|-----|--------|
```

> Of course, update transactions with very old
> timestamps would abort if they tried to update any data
> item that had been updated by more recent transactions.

`[` means Start-Timestamp. `]' means Commit-Timestamp.
T1, T2, and T3 all writes the same date item. If the T1's Start-Timestamp is
chosed to long before its first read `R`. T1 will be aborted by T2.

```
                            R
T1 [------------------------|-----------------------]
T2      [---] 
```

If T1's Start-Timestamp is chosed to the timestamp for `R`. T1 can commit.

```
                            R
T1                          [-----------------------]
T2      [---] 
```

Oracle Read Consistency means [Statement-Level Read
Consistency](http://docs.oracle.com/cd/E11882_01/server.112/e40540/consist.htm#CNCPT221).

Oracle Read Consistency:
- Disallow P4C: first-writer-win
- Allow P3:
- Allow P4:
- Allow A5A (Read Skew):

Snapshot Isolation disallow P4 since the execution intervals for T1 and T2
overlap each other. And both T1 and T2 write to x.



## Calvin
## CHECKPOINTING
The checkpoint does not have consistency which is provided by a snapshot read in
Spanner.

## FAB
FAB provides linearizability which is a strong consistency model. It uses
replicated state machine for read/write operation and Paxos for reconfiguration.
So it has a solid theory foundation.

Petal provides a rather weak consistency. It can't handle a lot of corner cases
well.

## A case for redundant arrays of inexpensive disks
The paper is classic. But it is hard to read since it introduce new ideas
abruptly.

For RAID 4, small write is D/2G. The reason is that the read-modify-cycle of a
wrtei must atomic. For a write to unit 0, steps are:
0.1 Read 0 and Check
0.2 Write 0 and Check

For a write to unit 1, steps are;
1.1 Read 1 and Check
1.2 Write 1 and Check

If the schedule are 0.1 1.1 1.2 0.2. The write of Check in 1.2 is lost.

<pre>
 0   1   2   3   Check
+-+ +-+ +-+ +-+ ^-^
+-+ +-+ +-+ +-+ ^-^
</pre>

## Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency read lease and write lease?
The analytic model is over-simplified. It ignores the interaction between R and
S. Generally speaking, if R increase, S increases.
A lot of conclusions made by the authro are just speculation not supported by
facts. But these conclusions are interesting.

Multiple leases can be held on a datum.

## Disconnected Operation in the Coda File System
There are a lot of insightful idioms in this paper.

### 1. Introduction
The central idea is that caching of data is exploited to improve performance and
enhance availability.

### 2. Design
Volume is used to partition the Coda name space. Two high availability mechanism:
1. Server replication which allows volumes to have read-write replicas at
   multiple servers.
2. Cache coherence protocol based on callbacks.

### 3. Design Rationale
#### 3.1 Scalability
- Callback-based cache coherence
- Whole-file caching
- Placing functionality on clients
- Avoidance of system-wide rapid change

#### 3.4 Optimistic vs. Pessimistic Replica Control
Chose optimistic replica control for both client replication and server
replication. This choice trace consistency for availability.

## Scale and Performance in a Distributed File System
- Cache management: callback
- Whole-file transferring
- Volume
- Read-only replication
- Open-close consistency

### 3.1 Cache Management
- Two caches: one for status and one for data.
- Modifications to a cached file are done locally and are reflected back to Vice
  when the file is closed.
- Callback is like lease. But callback does not ensure consistency.

## Teaching Concurrency

For p[i] to set 0 to y[i], step-1 of p[i] must happen before the step-0 of
p[i-1]. If p[i] set 0 to y[i] for i=0...N-1, there is a loop in happens-before
relation. It is impossible. So some p[i] must set 1 to y[i]. Take N=3 as an
example.

       +-----   +-----    +----
    step-0  | step-0 | step-0 |
       |    |   |    |    |   |
       |    |   |    |    |   |
  ---| +    --| +    --|  +   |
  | step-1    step-1   step-1 |
  -----------------------------

But I don't think that the above proof is what Leslie wants. He wants an
invariant.

## Communicating Sequential Processes
|- stands for OR in alternative command.

SQUASH:
  flag:boolean;
  flag := false;
  X::*[c1:character; west?c ->
        [c1 != asterisk -> east!c1
         |- c1 == asterisk -> flag:=true;[west?c2 ->
            [c2 != asterisk -> east!c1; east!c2; flag:=false;
            |- c2 == asterisk -> east!^; flag:=false;]]
  ]]
  [flag -> east!asterisk];

Multiple Exits: Remove the Least Member
w/o least():
  S(i:1..100)::
  *[n:integer;S(i-1)?has(n) -> S(0)!false
    |-n:integer;S(i-1)?insert(n) ->
      *[m:integer;S(i-1)?has(m) ->
        [m <= n -> S(0)!(m = n)
         |-m > n  -> S(i+1)!has(m)
        ]
        |-m:integer;S(i-1)?insert(m) ->
        [m < n  -> S(i+1)!insert(n); n = m;
         |-m = n -> skip
         |-m > n -> S(i+1)!insert(m)
    ]]]
S is sorted in stictly increasing order. The paper says "For efficiency, the set
should be sorted, i.e. the ith process should contain the ith largest
number." which is wrong.

w least:
  S(i:1..100)::
  b:boolean; b:=true;
  *[n:integer;S(i-1)?has(n) -> S(0)!false
    |-S(i-1)?least() -> noneleft()
    |-n:integer;S(i-1)?insert(n) ->
      *[b;m:integer;S(i-1)?has(m) ->
        [m <= n -> S(0)!(m = n)
         |-m > n  -> S(i+1)!has(m)
        ]
        |-b;m:integer;S(i-1)?insert(m) ->
        [m < n  -> S(i+1)!insert(n); n = m;
         |-m = n -> skip
         |-m > n -> S(i+1)!insert(m)
        ]
        |-b;S(i-1)?least() ->
        S(i-1)!n;S(i+1)?n;[n = noneleft()->b:=false]
    ]]]

Dining Philosopers:
  PHIL = *[... during ith lifetime ... ->
           THINK;
           room!enter();
           fork(i)!pickup();fork((i+1) mod 5)!pickup();
           EAT;
           fork(i)!putdown();fork((i+1) mod 5)!putdown();
           room!exit();
          ]

  FORK = *[phil(i)?pickup() -> phil(i)?putdown();
           |-phil((i-1) mod 5))!pickup() -> phil((i-1) mod 5)!putdown()
          ]

  ROOM = occupancy:integer; occupancy := 0;
    *[(i:0..4)phil(i)?enter -> occupancy := occupancy +1
      |- (i:0..4)phil(i)?exit() -> occupancy := occupancy - 1
     ]

  ROOM = occupancy:integer; occupancy := 0;
    *[occupancy < 5; (i:0..4)phil(i)?enter -> occupancy := occupancy +1
      |- (i:0..4)phil(i)?exit() -> occupancy := occupancy - 1
     ]

Prime Numbers: The Sieve of Eratosthenes
  SEIVE(0)...SEIVE(101) processes can only produce 102 primes. But there are
  more than 100 primes which are less than 10000.

## Monitors: An Operating System Structuring Concept
### Errta
In 4. Example: Bounded Buffer, "count := count -1 " should be added
to remove procedure. The remove procedure should be as follows:

  procedure remove(result x:portion);
    begin if count = 0 then nonempty.wait;
          note 0 < count < N;
          x := buffer[lastpointer-count];
          count := count - 1;
          nonfull.signal
    end remove;

In 6.1 Buffer Allocation, "freepool := freepool - {b}" should be
changed to "freepool := freepool + {b}". The release procedure should
be as follows:

  procedure release(b:bufferaddress);
    begin freepool := freepool + {b};
      nonempty.signal
    end release;

And the release procedure of buffer allocator using scheduled-wait
should be:

  procedure release(b:bufferaddress; s:stream)
    begin count[s] := count[s] - 1;
      freepool := freepool + {b};
      nonempty.signal
    end

In 6.2 Disk Head Scheduler, the inner if test should be updated as
shown by the following text:

  procedure request (dest:cylinder) ;
    begin if busy then
      {if headpos < dest V headpos = dest & direction = up |
          headpos < dest & direction = down
        then upsweep.wait(dest)
        else downsweep.wait(cylmax-dest)};
      busy := true; headpos := dest
    end request;

If the direction is down and headpos is less than dest, dest can only
be reached after the direction becomes up.


## C-Store: A Column-oriented DBMS
The B-tree "offset indexes" are over run-length-compressed bitmap.

## ARIES
<pre>
Why we MUST do logical undo?
  The split of an index page containing uncommitted data of another transaction.
  Such a split may not happen during redo pass.

transactionTable: list of active transactions.
dirtyPageTable: list of pages which have been modified and not yet written to
disk.

Is it possible that some new pages are added to dirtyPageTable during undo pass?
  No. Such kind of pages is in CP or have been added to dirtyPageTable during
  analysis pass.

Analysis Pass
  transactionTable: adding new xaction to or removing committed xactions.
  dirtyPageTable: adding pages updated by log entries

Redo Pass
  This pass only involves dirtyPageTable.
    - Update recoveryLSN for log entries which's LSN is bigger than pageLSN
    - Remove the page from dirtyPageTable for log entries which is equal to
      pageLSN
    - Otherwise, do nothing.
  In this page, page are not written back to disk for efficiency since the page
  may need to be updated again during the later logging scan of this pass or
  undo pass.

Undo Phase
  This pass involves both dirtyPageTable and transactionTable.
    recoveryLSN is updated to CLR LSN when undoing page updates.
    xaction is removed from transactionTable after EOT is written.
  CLR log entries are redo log.
</pre>

Sam Madden says the ARIES paper is "Also incredibly painful to read about". One
reason is the ARIES logging protocol is complicated. It takes some time for me
to feel comfortable with it.

## Two Phase Commit
<pre>
TC: transaction coordinator
TS: transaction subordinate

After returning true, it is possible that one TS to discard temporary u[t] for
some reasons. For example, the TS may discard it to break deadlock.

TC does not need to wait for response for reserve_handler. If TC detects a
timeout, it can just abort the whole transaction. In such a case. if a TS answers
false for reserve_handler, nothing needs to be done. If a TS answers true, the
TS will discard temporary u[t] after a timeout of waiting a commit/abort from TC.

- http://pdos.csail.mit.edu/6.824/notes/l15.txt
</pre>

## MapReduce: Simplified Data Processing on Large Clusters
<pre>
If a Map finishes, then worker fails, do we need to re-run?
    Yes
  Where is the Map's intermediate output stored?
    Local disk.
What if Map had started to produce output?
  Will some Reduces see Map's output twice?
  And thus produce e.g. word counts that are too high?
    No. If the machine producing map output fails, the master will notify the
    reducer. The reducer will discard the map output fetched so far. After a new
    machine fininishes re-execution of the map task, the master will notify the
    reducer the new locations of the map output. Then the reducer will fetch the
    output ouput from the new locations.
How do Reduces know where to find re-computed Map output?
    The master will notify it the re-computed map output.

Why does Map write intermediate data to local disk?
  Why not pro-actively send to Reduce machine?
    In the current implementation, there is a clear commit point between map and
    reduce phase. If intermediate data is pro-actively sent to reduce machine,
    the commit point is lost. The coordination of map and reduce tasks will be
    much complicated. In fact, MapReduce Online paper explores this approach.
  Why not store in GFS for availability?
    The intermediate data only need to be available during copy phase. So GFS
    availability does not make much sense. And writing intermediate data to
    local disk saves net b/w which is a scarce resource.

What if a worker fails while running Reduce?
  Where can a restarted worker find Reduce input?
    The master stores the locations of map output (reduce input). The restarted
    worker can find reduce input through the master.
  If a Reduce finishes, then worker fails, do we need to re-run?
    Where is the Reduce's output stored?
      If the worker has stored reduce output to GFS, there is not need to
      re-run.

Figure 2 / Section 5.2
  A simple grep, just Map, essentially no shuffle or reduce
  One terabyte of input
  1000 machines
  Figure 2 x-axis is time, y-axis is input read rate
  Why does it go up, then go down?
  Why does it go up to 30,000 MB/s? Why not 3,000 or 300,000?
      300,000 is impossible since disk I/O b/w for 1000 machines is 200,000 (100
      MB/s per disk, one machine has 2 disks).
    What limits the peak rate?
      network b/w. 30GB/s is about 100-200 Gbps.
  Why does it take 60 seconds to reach the peak rate?
    Why doesn't it go up to 30,000 immediately?
      startup overhead


Figure 3(a) / Section 5.3
  sorting a terabyte
  Top graph -- Input rate
    Why peak of 10,000 MB/s? Why less than Figure 2's 30,000 MB/s?
    Why does read phase last abt 100 seconds?
      The sort tasks spend about half their time and I/O b/w writing
      intermediate output to their local disks.
  Middle graph -- Shuffle rate
    How is shuffle able to start before Map phase finishes?
      Shuffle starts as soon as the first map task completes.
    Why does it peak at 5,000 MB/s?
      Shuffle runs in parallel with read phase and reduce phase. Both of them
      consume net b/w.
    Why a gap, then starts again?
      Need to wait for second round of map tasks to finish
  Lower graph -- Reduce output rate
    How can reduces start before shuffle has finished?
    Why is output rate so much lower than input rate?  Why the gap between
    apparent end of output and vertical "Done" line?
</pre>
How soon after it receives the first file of intermediate data can a reduce
worker start calling the application's Reduce function? Explain your answer.


## Pregel
If no further vertices change in a superstep, the following condition holds:

V\_i >= V\_j (V\_j in In(V\_i)) [1]

For any two vertices V\_p and V\_q, there is path from V\_p to V\_q since the graph
is strongly connected. From [1], we have:

V\_p >= V\_p\_1 >= V\_p\_2 >= ... >= V\_p\_m >= V\_q [2]

From [2], we have V\_p >= V\_q [3]. Similarly, we can have V\_q >= V\_p [4]. From
[3] and [4], we have V\_q == V\_q. Since the graph is strongly connected, V\_q can
be any vertex in the graph. We can conclude that all vertices are equal to each
other.

## Flat Datacenter Storage
###Question
- Suppose tractserver T1 is temporarily unreachable due to a network problem, so
  the metadata server drops T1 from the TLT. Then the network problem goes away,
  but for a while the metadata server is not aware that T1's status has changed.  
  During this time could T1 serve client requests to read and write tracts that
  it stores? If yes, give an example of how this could happen. If no, explain
  what mechanism(s) prevent this from happening.

  Yes. If the client sends read/write requests to T1 before the client gets new
  TLT from metadata server.

Assume there are `n` disks. TLT is only a permutation of tractservers. Assume
that tractservers are sorted in ascending order. The TLT is like:
<pre>
NO      Tractserver
~~~~~~~~~~~~~~~~~~~
0       0
1       1
2       2
...
n       n
</pre>
Now assume that `l` clients access `k` large blobs whose length is many times of
`n` and whose first tract is `0`. Assume `0` tractserver is slow. Locator will
become lockstep as described in the paper. Now consider that TLT is `m` random
permutation of the tractservers.
<pre>
NO      Tractserver
~~~~~~~~~~~~~~~~~~~
0       0
1       1
2       2
...
n-1     n-1
----------------
0       n-2
1       6
2       7
...
n-1     2
......
</pre>
For this TLT, tracts with a Locator 0 in the former TLT has Locator: L0\_0,
L1\_1, ..., L0\_m. So clients fan out to multiple `m` other tractservers.

<pre>
Q: why are 128-bit blob IDs a nice interface?
   why not file names?
     File names in a namespace need coordination between file operations. For
     example, it need to ensued that a directory can't be deleted if a file is
     being created under it. So a central metadata server is needed for the
     coordination. 128-bit blob IDs eliminate such a need. So distributed
     metadata is possible in FDS.

Q: what kinds of client applications is the API aimed at?
   and not aimed at?
      The API is asynchronous API. It trades for programming easiness for high
      performance.
Q: why have tracts at all? why not store each blob on just one server?
   what kinds of apps will benefit from striping?
   what kinds of apps won't?
   Tracts increase parallelism for read/write operations. If storing each blob
   on one server, all read/write operations will go to the single server which
   will become a bottleneck. For applications which needs to do a lot random
   accesses of different data concurrently, this is a benefit. For applications
   which process big amount of data off-line, this does not help much.

Q: how fast will a client be able to read a single tract?
    This will be only limitted by the DISK read speed on server.

Q: where does the abstract's single-client 2 GB number come from?
    2GB means two 10Gbps network ports and 20 100MBs disks.

Q: why not the UNIX i-node approach?
   store an array per blob, indexed by tract #, yielding tractserver
   so you could make per-tract placement decisions
     e.g. write new tract to most lightly loaded server
      This will complicate the tractserver. For now, the only metadata is blob
      size and replication level. For the current implementation, we can locate
      a tract by only blob ID and tract number. If the i-node structure is used,
      we need to access the tract server which hosts the i-node structure before
      accessing a tract.

Q: how long will adding a tractserver take?
  It is limited by the new tractserver's NIC b/w, disk b/w and the number of TLT
  entries which are assigned to it.

Q: what about client writes while tracts are being transferred?
      The writes are sent to both the existing servers and the new server.
   receiving tractserver may have copies from client(s) and from old srvr
   how does it know which is newest?
      By TLT entry version number.

Q: what if a client reads/writes but has an old tract table?
  If the tractserver has the updated tract assignments, it rejects the
  reads/writes from the client. This prompts the client to retrieve an updated
  TLT from the metadata server.

Q: why don't they send writes through a primary?
  - Not pipelined though a primary since a bisection network is used.
  - All replica take the same roles during a write. This increase throughput.
  - FDS aims to provide a weak consistency. FDS's consistency is weaker than
    GFS. GFS guarantees defined state for succesful writes. FDS can't guarantee
    it. Image client A issues two writes w0 and w1 to three replica: R0, R1 and
    R2 at about the same time. w0 and w1 writes on the same tract with some
    overlapping area. If R0 order them in w0, w1 and R1 order them in w1, w0.
    Client A will observe different states on R0 and R1.

    w0 w1   R0  R1
    -  -    -   -
    /       /   /
    /  \    \   /
       \    \   \

Q: what problems are they likely to have because of lack of primary?
    See the above answer.
   why weren't these problems show-stoppers?
    Such random overlapping writes on the same tract at about the same time is
    rare. And client can avoid this by combining these two writes into one
    write. But this is indeed a problem. Even GFS's undefined hehaviour for
    failed writes cause troubles (Refer to GFS: Evolution on Fast-forward).


Q: why not just pick one replacement server?
    One replacement server's disk and net b/w limits the speed of recovery. FDS
    wants to use all avaiable disk and net b/w.

Q: if a tractserver's net breaks and is then repaired, might srvr serve old data?
    Yes. When network partition happens, stale reading is possible if
    - The client don't contact any other tractserver for reading.
    - The client don't do any writes.
    - The client pick the partitioned tractserver for reading.

Q: if a server crashes and reboots with disk intact, can contents be used?
   e.g. if it only missed a few writes?
   3.2.1's "partial failure recovery"
   but won't it have already been replaced?
   how to know what writes it missed?
    TLT version number.

Q: while metadata server is down, can the system proceed?
    Yes.

Q: is there a backup metadata server?
    No.

Q: how does rebooted metadata server get a copy of the TLT?
    Construct TLT from all tractservsers. But how metadata server know which
    tractservsers are running before a TLT is given to it?

Q: does their scheme seem correct?
    No. A RSM is better.


Q: is the metadata server likely to be a bottleneck?
    No. It is only involved in tractservser failures and cluster growth.

Q: why do they need the scrubber application mentioned in 2.3?
   why don't they delete the tracts when the blob is deleted?
   can a blob be written after it is deleted?

Q: why do they need the scrubber application mentioned in 2.3?
   why don't they delete the tracts when the blob is deleted?
    Tracts of a blob is distributed on all the tractservsers. Such a deleteing
    will canuse a lot of network traffic.
   can a blob be written after it is deleted?
    Yes.

Q: Figure 4b shows random r/w as fast as sequential (Figure 4a).
   is this what you'd expect?
    Yes, the 8MB tract size ensures that.

Q: why are writes slower than reads with replication in Figure 4c?
  Writes needs to be performed on three copies.

Q: where does the 92 GB in 6.2 seconds come from?
   Table 1, 4th column
   that's 15 GB / second, both read and written
   1000 disks, triple replicated, 128 servers?
   what's the limiting resource? disk? cpu? net?
      The 1000 disks's throughput is 100GB/s. And network b/w is the same as
      disk b/w. So the limiting resource is cpu.
        - cpu: generaing and distributing a new TLT

</pre>

### A Comparison of FDS and GFS
- Block management is done by GFS namenode. Every operation involves block
  updates needs to contact GFS namenode. Only operation involves meta data
  change needs two-phase commit among metadata tractservers.
- FDS is a block file system. No file system hierarchy provided.
- Disk aggregate bandwidth equals to network aggregate bandwidth. Data recovery
  is very fast in FDS.

## Replication in the Harp File System
### Question
- Figures 5-1, 5-2, and 5-3 show that Harp often finishes benchmarks faster than
  a conventional non-replicated NFS server. This may be surprising, since you
  might expect Harp to do strictly more work than a conventional NFS server (for
  example, Harp must manage the replication). Why is Harp often faster?  Will
  all NFS operations be faster with Harp than on a conventional NFS server, or
  just some of them? Which?

  Read operations:
    With the early-reply-option, Harp is better since it only involves memory
    operation. Without it, Harp is similar to un-replicated NFS. The reason is
    that the amount of data is small, the speed difference between network and
    disk does not make a big difference.
  Write operations:
    The amount of data is usually big. So the network will need less time to
    transfer it than writing it to disk since network is faster than disk.

Harp's view change algorithm is like Cheap Paxos.

Three server setup used in the paper:
<pre>
+---------+---------+---------+
| A       | B       | C       |
+---------+---------+---------+
| Primary | Backup  | Witness |
+---------+---------+---------+
| Witness | Primary | Backup  |
+---------+---------+---------+
| Backup  | Witness | Primary |
+---------+---------+---------+
</pre>

"four servers supporting four different three-server groups" can be arranged as:
<pre>
+----------------------------------------+
| A         B         C         D        |
+----------------------------------------+
| Primary1  Backup1   Witness1  Primary2 |
+----------------------------------------+
| Backup2   Witness2  Primary3  Backup3  |
+----------------------------------------+
| Witness3  Primary4  Backup4   Witness4 |
+----------------------------------------+
</pre>

Besides server groups in three server setup. B's Backup, C''s Witness and D's
Primary

## ZooKeeper: Wait-free coordination for Internet-scale systems
### Questions
1. In fact, we can implement consensus for any number of processes with our API,
   and according to the hierarchy of Herlihy, Zoo-Keeper implements a universal
   object [14].
2. Because only update requests are A-linearizable, ZooKeeper processes read
   requests locally at each replica. This allows the service to scale linearly
   as servers are added to the system.

## Dynamo: Amazon's Highly Available Key-value Store
### Questions
1. Suppose Dynamo server S1 is perfectly healthy with a working network
   connection. By mistake, an administrator instructs server S2 to remove S1
   using the mechanisms described in 4.8.1 and 4.9. It takes a while for the
   membership change to propagate from S2 to the rest of the system (including
   S1), so for a while some clients and servers will think that S1 is still part
   of the system. Will Dynamo operate correctly in this situation? Why, or why
   not?

   Dynamo will operate correctly in this situation. The reason is that before
   the key range transfer from S1 to its N successors, it can continue to serve
   get/put operations. After the key range transfer, these get/put operations
   will be served by S1's N successors.

## Time, Clocks, and the Ordering of Events in a Distributed System
### The partial ordering:
The relation "->" on the set of events of a system is the smallest relation
satisfying the following three conditions:

1. If a and b are events in the same process, and a comes before b, then a -> b.
2. If a is the sending of a message by one process and b is the receipt of the
   same message by another process, then a-> b.
3. If a->b and b->c then a->c.

Two distinct events a and b are said to be concurrent if !a->b and !b->a.
### Logical Clocks
### Ordering the Events Totally

## Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing

Optimization for the common case:
  cost = success_cost * success_prob + fail_cost * fail_prob
  fail_prob is every small in the real world. So spark increases fail_cost and
  decrease success_cost. This is a fundamental system design principle.

## Spanner: Google's Globally-Distributed Database
Questions:
1. Spanner Suppose a Spanner server's TT.now() returns correct information, but
   the uncertainty is large. For example, suppose the absolute time is 10:15:30,
   and TT.now() returns the interval [10:15:20,10:15:40]. That interval is
   correct in that it contains the absolute time, but the error bound is 10
   seconds. See Section 3 for an explanation TT.now(). What bad effect will a
   large error bound have on Spanner's operation? Give a specific example.

It will cause a long commit wait which in turn slows down Spanner's operation.  
Suppose the coordinator leader assigns a commit timestamp s for transaction T at
10:15:30. s = TT.now().latest = 10:15:40. The coordinator leader must wait to
commit until TT.after(S) (s > TT.now().earliest) is true. The absolute time to
satisfy this condition is 10:15:50. The commit wait time is 20s.

<pre>
actual performance?
  Table 3
    pretend just measuring paxos for writes, read at any replica for reads
    latency
      why doesn't write latency go up w/ more replicas?
        - Paxos execution in parallel
        - Commit wait domintes the latency
      why does std dev of latency go down w/ more replicas?
        See Spanner.md
      r/o a *lot* faster since not a paxos agreement + use closest replica
        - no network travel between Paxos peers
        - no disk writes
    throughput
      why does read throughput go up w/ # replicas?
      why doesn't write throughput go up?
      does write thruput seem to be going down?
        - No. Since the number of spanservers equaled the number of replicas,
          and leaders were randomly distributed among the zones.
    what can we conclude from Table 3?
      is the system fast? slow?
    how fast do your paxoses run?
      mine takes 10 ms per agreement
      with purely local communication and no disk
      Spanner paxos might wait for disk write
</pre>

### Possible Optimization
- Try to co-locate participant leaders involved in two phase commit in a single
  spanserver.

## Resolving File Conflicts in the Ficus File System
<pre>
            b c d e
site-1: add a and remove e
          a b c d
site-2: add f and remove b
              c d e f
</pre>

### Questions
1. Ficus Imagine a situation like the paper's Figure 1, but in which only Site A
   updates file Foo. What should Ficus do in that case when the partition is
   merged? Explain how Ficus could tell the difference between the situation in
   which both Site A and Site B update Foo, and the situation in which only Site
   A updates Foo.

   Ficus will use the version updated by Site A as the new version of Foo. In
   the former case, Site A will produce (Site-A, M+1) in Foo's version vector.  
   And Site B will produce (Site-B, N+1) in Foo's version vector. In this case,
   version vector at site A can't be merged with version vector at site B. In
   the latter case, only Site A will produce (Site-A, M+1) in Foo's vector
   vector.

## How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs
Errata:
- In "We first observe that a sequential processor could execute the "b := 1"
  and "fetch b" operations of process 1 in either order.", "b := 1" should be "a
  := 1".

- IR1: Every processor issues memory requests in the order specified by its
  program.
- IR2:Memory requests from all processors issued to an individual memory module
  are serviced from a single FIFO queue. Issuing a memory request consists of
  entering the request on this queue.

The following text are how Robert Morris summarizes it [1]. Lamport paper from
1979 shows system is seq consistent if:

 1. each machine executes one op at a time, waiting for it to complete
 2. executes ops on each mem location one at a time

[1]: http://pdos.csail.mit.edu/6.824-2012/notes/l06.txt

## PNUTS: Yahoo!'s Hosted Data Serving Platform
### Questions
- Briefly explain why it is (or isn't) okay to use relaxed consistency for
  social applications (see Section 4). Does PNUTS handle the type of problem
  presented by Example 1 in Section 1, and if so, how?

  Relaxed consistency will only return data which is a valid one from the
  record's history.  
  Yes. Applying U1 precedes applying U2 in the record's timeline. U1 -> U2. A
  read may return the version after U1 but before U2 or return the version after
  U2. A version with U2 applied but without U1 applied is impossible.

#### 3.1 Data Storage and Retrieval
Three components: tablet controller, router and storage unit.

Interval mapping:
- Ordered table: binary search.
- Hash-organized table: also binary search. A pure hashing approach should be
  faster.

Mapping changes:
- Add tablet
- Remove tablet
- Move a tablet

The mechanism described in the paper can cause inconsistencies during mapping
chagnes. If strong consitency is wanted, a 2PC protocol is needed.

## Scaling Memcache at Facebook
### Questions
- Section 3.3 implies that a client that writes data does not delete the
  corresponding key from the Gutter servers, even though the client does try to
  delete the key from the ordinary Memcached servers (Figure 1). Explain why it
  would be a bad idea for writing clients to delete keys from Gutter servers.

  If writing clients delete keys from Gutter servers, there will be more SELECT
  queries issued to the backend storage service. Gutter chooses to limit the
  load on backend services at the cost of slightly stale data.

## Memory Coherence in Shared Virtual Memory Systems
<pre>
what if there were no IC message?
  (this is the new Question)
  i.e. MGR didn't wait for holders of copies to ack?

  The servers in copy_set may continue to read stale data if the IV is received
  after the write is finished.

  copy_set server                          |read data|    |receive IV|
  writer          |finish write handler|

what if there were no RC message?
  i.e. MGR unlocked after sending RF?
  could RF be overtaken by subsequent WF?
    Yes.
  or by a subsequent IV?
    No. Since a subsequent IV will not be sent to owner.  It will be only sent
    to machines in copy_set.
</pre>

## Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing

<pre>
Q: What applications can Spark support well that MapReduce/Hadoop cannot support?
Iterative algorithms and interactive data mining tools.
</pre>

## TreadMarks: distributed shared memory on standard workstations and operating
systems
<pre>
Q: is LRC a win over IVY if each variable on a separate page?
   NO. If one page contains only one variable, multiple writers only open the
   door for writting conflications and stale reading.
   or a win over IVY plus write diffs?
   Yes. Even with write diffs, IVY does not allow multiple writters of the same
   page.
</pre>

## Paxos Made Simple <pre>
Paxos Made Simple Suppose that the acceptors are A, B, and C. A and B are also
proposers. How does Paxos ensure that the following sequence of events can't
happen? What actually happens, and which value is ultimately chosen?

1. A sends prepare requests with proposal number 1, and gets responses from A,
   B, and C.
2. A sends accept(1, "foo") to A and C and gets responses from both. Because a
   majority accepted, A thinks that "foo" has been chosen. However, A crashes
   before sending an accept to B.
3. B sends prepare messages with proposal number 2, and gets responses from B
   and C.
4. B sends accept(2, "bar") messages to B and C and gets responses from both, so
   B thinks that "bar" has been chosen.
In Step 4, B sends accept(2, "foo") C will return "foo" (v\_a).

 A: p1 a1foo
 B: p1       p2 a2foo
 C: p1 a1foo p2 a2foo

If A only accept response from A. Both bar or foo can be decided. Which value is
decided depends on B contact which acceptors.

 A: p1 a1foo
 B: p1       p2 a2bar
 C: p1       p2 a2bar

 A: p1 a1foo p2 a2foo
 B: p1
 C: p1       p2 a2foo

example 2 (concurrent proposers):
A1 starts proposing n=10
A1 sends out just one accept v=10
A3 starts proposing n=11
  but A1 does not receive its proposal
  A3 only has to wait for a majority of proposal responses
A1: p10 a10v10
A2: p10        p11
A3: p10        p11  a11v11
A1 and A3 have accepted different values!
what will happen?
  what will A2 do if it gets a10v10 accept msg from A1?
    Reject.
  what will A1 do if it gets a11v11 accept msg from A3?
    Accept.
what if A3 were to crash at this point (and not restart)?
  A1's a10v10 will be rejected by A2. A1 will start to p12 to start a new round.


how about this:
A1: p10  a10v10               p12
A2: p10          p11  a11v11  
A3: p10          p11          p12   a12v10
has the system agreed to a value at this point?

what's the commit point?
  i.e. exactly when has agreement been reached?
  i.e. at what point would changing the value be a disaster?
  after a majority has the same v_a? no -- why not?
    p13 is sent to A1 and A2. a10v10 and a11v11 will returned. Since 11 > 10,
    v11 will be chosen.
  after a majority has the same v_a/n_a? yes -- why sufficient?
    same v_a means that v_a will be returned in prepare response. same n_a means that
    v_a has hightest n_a among prepare responses. In other words, a11v11 a11v11
    a12v12 is impossible. a12 must use the value v11 returned from prepare
    responses.
</pre>

## In Search of an Understandable Consensus Algorithm

<pre>
Suppose we have the scenario shown in the Raft paper's Figure 7: a cluster of
seven servers, with the log contents shown. The first server crashes (the one at
the top of the figure), and cannot be contacted. A leader election ensues. For
each of the servers marked (a), (d), and (f), could that server be elected? If
yes, which servers would vote for it? If no, what specific Raft mechanism(s)
would prevent it from being elected?

(a) can get votes from (a), (b), (e) and (f).
(d) can get votes from any live servers.
(f) can get votes from (f).

4 votes are needed to for a server to be elected as leader.
(f)'s possible vote count is 1. So it can't be elected as leader.
(a)'s possible vote count is 4. So it can be elected as leader;
(d)'s possible vote count is 7. So it can be elected as leader;
</pre>

Cluster membership changes:

S1 is the old leader.
<pre>
S1: 1  2  3
S2: 1  2  3
S3: 1  2  3
</pre>

We want to replce S3 with S4. We start S4 as a non-voting member. S1 begins to
send AppendEntries to S4.

<pre>
S1: 1  2  3
S2: 1  2  3
S3: 1  2  3
S4:
</pre>

S4 has caught up.

<pre>
S1: 1  2  3
S2: 1  2  3
S3: 1  2  3
S4: 1  2  3
</pre>

S4 send configuration change to S1. S1 logs (C_old, C_new).

<pre>
S1: 1  2  3  ((1,2,3),(1,2,4)) (1,2,4)
S2: 1  2  3  
S3: 1  2  3
S4: 1  2  3  
</pre>

S1 replicates (C_old, C_new) to a majority of C_old and a majority of C_new.

<pre>
S1: 1  2  3  ((1,2,3),(1,2,4))
S2: 1  2  3  ((1,2,3),(1,2,4))
S3: 1  2  3
S4: 1  2  3  
</pre>

S1 logs C_new.

<pre>
S1: 1  2  3  ((1,2,3),(1,2,4)) (1,2,4)
S2: 1  2  3  ((1,2,3),(1,2,4))
S3: 1  2  3
S4: 1  2  3  
</pre>

S1 replicates C_new to a majority of C_new.

<pre>
S1: 1  2  3  ((1,2,3),(1,2,4)) (1,2,4)
S2: 1  2  3  ((1,2,3),(1,2,4))
S3: 1  2  3
S4: 1  2  3  ((1,2,3),(1,2,4)) (1,2,4)
</pre>

Configuration finishes.

<pre>
Why "Before this point, it may be the case that only a server from C_old can be
elected leader"
</pre>

See [My discussion with Diego](https://groups.google.com/forum/#!searchin/raft-dev/Before$20this$20point$2C$20it$20may$20be$20the$20case$20that$20only$20a$20server$20from$20C_old$20can$20be$20elected$20leader%22/raft-dev/OKYzZ8e7QN4/Txpis8KDYVEJ)
