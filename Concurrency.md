# Database
## Serializability
Serializability definition: Serializability is the property that a (possibly 
interleaved) execution of a group transactions has the same effect on the 
database, and produces the same output as some serial (i.e., non-interleaved) 
execution of those transactions. 

It is important to note that serializability does not specify any particular 
serial order, but rather, only that the execution is equivalent to some serial order.

__Strict serializability__: transactions that are already in serial order in a 
history must remain in the same relative order.

__Linearizability__: Linearizability can be viewed as a special case of strict 
serializability where transactions are restricted to consist of a single 
operation applied to a single object.

xfer operation:

<pre>
xfer(A, B, amount):
1 A_bal = Read(A)
2 A_bal = A_bal - amount
3 Write(A, A_bal)
4 B_bal := Read(B)
5 B_bal := B_bal + A_bal
6 Write(B, B_bal)
</pre>

int operation:
<pre>
int(A, B, ratio):
A_bal = Read(A)
A_bal = A_bal * (1 + ratio)
Write(A, A_bal)
B_bal = Read(B)
B_bal = B_bal * (1 + ratio)
Write(B, B_bal)
</pre>

report_sum operation:
<pre>
report_sum(A, B): 
1 A_bal = Read(A)
2 B_bal = Read(B)
3 Print(A_bal + B_bal)
</pre>

Write-Write Conflict example:
<pre>
A = 100 B = 50
xfer(A, B, 10) int(0.1)
1. A = 99,  B = 66 (xfer -> int)
2. A = 100, B = 65 (int -> xfer)
Bad schedule
xfer:  RA        WA       RB WB
       100       90       50 60
int:        RA       WA          RB WB
            100      110         60 66
Result is: A = 110, B = 66.
</pre>
int's WA overwrites xfer's WA. int's RA is not repeatable.
(violate REPEATABLE READ isolation level).
If a schedule has Write-Write conflicts, it may produce database states which 
can't be produced by serial schedules.

Write-Read Conflict example:
<pre>
A = 100 B = 50
xfer(A, B, 10) report_sum(A, B)
1. A = 90,  B = 60 (xfer -> report_sum)
2. A = 90,  B = 60 (report_sum -> xfer)
And report_sum always reports 150
Bad schedule
xfer:       RA  WA            RB WB 
            100 90            50 60
report_sum:         RA  RB 
                    90  50
report_sum report 140.                  
</pre>

report_sum's RA sees xfer's WA which is an uncommitted write. But report_sum's RB 
does not see xfer's WB. The isolation level for this schedule is READ UNCOMMITTED.
A Write-Write conflict free schedule with Write-Read conflicts produces a 
database state as the same as produced by some serial schedule. But it lets the 
outside world see database states which can't be seen in any serial schedule.

Another conflict is Read-Write conflict. For details, check the reference.

## Schedule
A schedule for a set of transaction executions is a partial ordering of the 
operations performed by those transactions, which shows how the operations are 
interleaved. The ordering defined by a schedule can be partial in the sense that 
it is only required to specify two types of dependencies:

1. All operations of a given transaction for which an order is specified by that transaction must
appear in that order in the schedule. 
2. The ordering of all conflicting operations from different transactions must be specified.
Two operations are said to conflict if they both operate on the same data item and at least
one of them is a write().

Actual, 1 can relaxed. If SS2PL is used, `4 5 6` can be reordered before `1 2 
3` since `4 5 6 1 2 3` satisfies serializability definition. Consider the 
following transaction:
<pre>
1 Read(A)
2 Write(B)
3 Read(C)
4 Write(D)
</pre>
Spanner will execute it in `1 3 2 4` with SS2PL because Spanner needs to execute 
a Write-Read transaction in two phases: read-phase and write-phase. `1 3 2 4` 
with SS2PL also satisfies serializability definition.

## Schedule Equivalence
Two schedules are said to be equivalent if:

1. They contain the same transactions and operations; and
2. They order all conflicting operations of non-aborting transactions in the same way.

Given the same database state A, equivalent schedules transform the database into the same state B.

A schedule is said to be serializable if and only if it is equivalent to some serial schedule. 

## Two-phase Locking (2PL)
Two phase locking requires that all transactions be well-formed and that they 
respect the following rule:  
__Once a transaction has released a lock, it is not allowed to obtain any 
additional locks.__  
This rule results in transactions that have two phases:  

1. A growing phase in which the transaction is acquiring locks; and
2. A shrinking phase in which locks are released.

Strict two-phase locking (S2PL):  
__Release its write locks only after it has aborted or committed__

Strong strict two-phase locking (SS2PL):  
__Release all of its locks only after it has aborted or committed__

Enforcing SS2PL is like enforcing data-race-free in Java. Java Memory Model 
guarantees sequential consistency to data-race-free programs. SS2PL guarantees 
serializability to DB transactions.

## Hierarchial Locking
single granualarity locking

| granualarity | concurrency | locking overhead |
|:-----------|------------|----:|
| fine | high | high  |
| coarse | low | low |

Hierarchial locking is to optimize the above trade-off.

Intention locks:
- IS: Intention Shared
- IX: Intention Exclusive
- SIX: S + IX

Why intension locks? 

[2] is a paper by Jim Gary to propose hierarchial locking and intention locks. The following
text from [2] gives the purpose of intention locks:

> In order to lock a subtree rooted at node R in share or exclusive mode it is
> important to prevent share or exclusive locks in the ancestors of R which
> implicitly lock R and its descendants. Hence a new access mode, intention mode
> (I), is introduced. Intention mode is used to "tag" (lock) all ancestors of a
> node to be locked in share or exclusive mode. These tags signal the fact that
> locking is being done at a "finer" level and prevent implicitly or explicitly
> exclusive or share locks on the ancestors.

And here are some other texts from [2] related to intention locks:

> The three modes: X, S and I are incompatible with one another, but distinct
> S requests may be granted together and distinct I request may be granted
> together.

> Share mode allows reading but not modification of the corresponding resource by
> the requestor and by other transactions.

> The semantics of exclusive mode is that the grantee may read and modify the
> resource while the exclusive lock is set.

> Intention mode was introduced to be incompatible with share and exclusive mode
> (to prevent share and exclusive locks). However, intention mode is compatible
> with itself since two transactions having intention access to a node will
> explicitly lock descendants of the node in X, S or I mode and thereby will either
> be compatible with one another or will be scheduled on the basis of their
> requests at the finer level. For example, two transactions can be concurrently
> granted the data base and some area and some file in intention mode. In this
> case their explicit locks on records in the file will resolve any conflicts
> among them.


Compatibility Matrix

|     | IS | IX | S | SIX | X |
|:----|----|----|---|-----|--:|
| IS  | y  | y  | y |  y  | n |  
| IX  | y  | y  | n |  n  | n |
| S   | y  | n  | y |  n  | n |
| SIX | y  | n  | n |  n  | n |
| X   | n  | n  | n |  n  | n |


`n` if granting the indented locks ensures lock conflicts. Intention locks are 
invented to easy the detection of locking conflicts. Without intention locks, 
transaction must use `S` or 'X' on all levels. For example, if transaction A
want to update tuple-1 in page-1. Without intention locks, it uses a `X`
lock on page-1. No other transactions which needs to update other tuples in
page-1 will be locked. So without intention locks, hierarchical locking does 
not works. 

Here is an intention lock example, assume that A wants to update tuple-1 in 
page-1. A first tries to aquire IX-lock on page-1.
If page-1 is already S-locked, lock conflicts. If page-1 is already
IX-locked, A can acquire a IX-lock. When A needs to update tuple-1, it tries to
acquire X-lock on tuple-1. If there is no locks on tuple-1, A can acqure X-lock 
and do the update. This procedure corresponds to the following part of 
Compatibility Matrix. Page Level:

|    |  IX |
|:--:|:---:|
| S  |  n  |
| IX |  y  |

Tuple Level:

|    |  X |
|:--:|:---:|
| S  |  n  |
| X  |  n  |

Hierarchial Locking Rules:

| To Get | Must Have on all Anscestors |
|:-------|----------------------------:|
|IS or S | IS or IX |
|IX, SIX or X | IX or SIX |



- IS on a page: read some tuples in a page
- IX on a page: write some tuples in a page
- SIX: scan the tuples in a page and update some records based on their values.

Core idea of hierarchial locking with intention locks:
- Allow transactions to proceeds unless they are certain to conflict with each 
  other. 
It has a higher concurrency level than only with coarse locking. And it 
has a lower overhead compared with only finest locking.

Database implementations which support this feature.

| Database             |   Hierarchial Locking     |  Lock Escalation |
|:-----------|------------|----:|
| MS SQL Server | Yes    | Yes |
| IBM DB2   | Yes | Yes |

## Snapshot Isolation
PostgreSQL provides snapshot isolation level. Since snapshot isolation has
the Write Skew problem, it is not serializable. Multiple versioned memory
is usually needed to provide snapshot isolation level.

The reason why multiple vesioned memory is needed is illustrated by the
following example. Orignally, A = 1. If no multiple vesioned memory is 
provided, T2 will have R(A=2) which is A's value before T2 begins. But
snapshot isolation demands that a transaction read the last committed
value before it begins.

```
T1: Begin   W(A=2)                      Commit
T2:               Begin R(A=1) Commit
```

PostgreSQL's default isolation level is READ COMMITTED. For this isolation
level, multiple versioned memory is not needed.

## Two-Phase Commit Protocol
Terms:
<pre>
COORD:  coordiator
SUBORD: subordinator
USER:
</pre>

The commit point of 2PC is the force-write of commit log record by COORD. [1]
says:

> The completion of the force-write takes the transaction to its commit point.
> Once this point is passed the user can be told that the transaction has been
> committed.

Think about this scenario:

1. COORD writes the commit log record
2. COORD tells the user that the transaction has been committed.
3. The user sends a request to read the data updated by one SUBORD before the
   SUBORD writes its own commit log record.

Will the user see the stale data before the transaction? The answer is no since
the user can't read the data. SUBORD still holds the write lock on the data.
Only after SUBORD writes the commit log record and releases the write lock, the
user can proceed to read the data.

The key point to understand the 2PC commit point is that after the commit log
record is writted by COORD, no partipants including COORD and SUBORDs can change
their minds. There are only two results afterwards. 

- Some failure causes the system blocking. 
- Finally all participants commit this transaction.

6.830 way:

1. USER sends the whole SQL to COORD
2. COORD parses the whole SQL to SQLs related to different SUBORDs and sends these 
  SQLs to corresponding SUBORDs.
3. Once COORD gets a commit request from USER, it initializes 2PC.

6.824 way:

1. USER sends SQL to SUBORDs
2. USER sends a commit request to COORD
3. COORD initializes 2PC.

Spanner way:

1. USER sends SQL to SUBORDs
2. USER initliazes the first phase of 2PC.
3. COORD initliazes the second phase of 2PC.

References:

- [6.824](http://pdos.csail.mit.edu/6.824-2013/notes/l15.txt)

## Recovery
ARIES logging protocol.
<pre>
Why ARIES logging does not need to log actions performed by lock manager? 
  The reason is that the log sequence in the log file represent the schedule 
  which obeys the corrrect locking rules. If action A precedes action B, then 
  either A precedes B or A and B are concurrent in the schedule.
</pre>

The following condition needs to be ensure for log replaying. Log replaying involves
applying log records to in-memory database pages. When it involves flushing pages to disk
does not matter for this discussion.

<pre>
Normal_Schedule == Serial_Schedule_A == Serial_Schedule_B == Replay_Schedule
<=> means schedule equivalence
Normal_Schedule: schedule for normal operations
</pre>

Replaying the log records one by one can ensure the above condition. Otherwise, 
the condition may be broken.

<pre>
        A_BEGIN A_UPDATE A_COMMIT 
B_BEGIN                           B_UPDATE B_COMMIT
</pre>
A_UPDATE and B_UPDATE are conflicting operations. So the schedule is A -> B in 
Normal_Schedule. During the log record replaying, if A_UPDATE is replayed after 
B_UPDATE. A schedule B -> B will be produced.

Replaying the log records one by one is too strict. If two transaction are not
conflicting, it is OK to play them in any order or in parallel. 

## Optimistic Concurrency Control (OCC)
The following code is a copy from 
[lec14-handout](http://db.csail.mit.edu/6.830/lectures/lec14-handout.pdf). 
[lec14-notes](http://db.csail.mit.edu/6.830/lectures/lec14-notes.pdf) gives
the following conclusion for serial validation:

> Third condition can never occur because if Ti completes its read phase before 
> Tj, it will also complete it's write phase before Tj.

The fact that Ti completes its read phase before Tj means that Ti first enters 
the critical section in `tend` for serial validation. Only after Ti aborts or 
writes, Tj can enter this critical section.

```
tnc = 0; // current transaction id
void tbegin {
  read_set = new Set();
  write_set = new Set();
  start_tn = tnc; //the transaction that finished just before this one started
}

// Serial Validation
boolean tend(Transaction T[], int start_tn, Set my_read_set, Set my_write_set) {
  lock();
  int finish_tn = tnc; //the transaction that finished just before this one
  bool valid = true;
  for(int t = start_tn + 1; t <= finish_tn; t++)
    if(T[t].write_set intersects with my_read_set)
      valid = false;
  if(valid) {
    write_phase();
    tnc = tnc+1;
    tn = tnc;
  }
  unlock();
  if(valid)
    cleanup();
  else
    backup();
  return valid;
}

// Two-pass Serial Validation
boolean tend(Transaction T[], int start_tn, Set my_read_set, Set my_write_set) {
  int mid_tn = tnc;
  bool valid = true;
  for(int t = start_tn + 1; t <= mid_tn; t++)
    if(T[t].write_set intersects with my_read_set)
      valid = false;
  lock();
  int finish_tn = tnc;
  for(int t = mid_tn + 1; t <= finish_tn; t++)
    if(T[t].write_set intersects with my_read_set)
      valid = false;
  if(valid) {
    write_phase();
    tnc = tnc+1;
    tn = tnc;
  }
  unlock();
  if(valid)
    cleanup();
  else
    backup();
  return valid;
}

// Parallel Validation
List<Transaction> active = new List();
boolean tend(Transaction T[], int start_tn, Set my_read_set, Set my_write_set) {
  lock();
  int finish_tn = tnc;
  List<Transaction> finish_active = active.copy(); //transactions in tend concurrently
  active.append(me.id);
  unlock();
  bool valid = true;
  for(int t = start_tn + 1; t <= finish_tn; t++)
    if(T[t].write_set intersects with my_read_set)
      valid = false;
  for (id t : finish_active)
    if(T[t].write_set intersects with (my_read_set Union my_write_set))
      valid = false;
  if(valid) {
    write_phase();
    lock();
    tnc = tnc+1;
    tn = tnc;
    active.remove(me.id);
    unlock();
    cleanup();
  } else {
    active.remove(me.id);
    backup();
  }
  return valid;
}
```
One possible optimization to all the three versions of `tend` is to goto 
`backup()` after setting `valid` to `false`.

# Java
## Monitor
What advantages do Object.wait/notify provide over synchronized?

Take the classic bounded buffer example. The implementation with synchronized:

```
BoundedBuffer
  append
    synchronized(this) 
      if appendable? 
        doAppend
        return true
      else
        return false  
    
  remove
    synchronized(this) 
      if removable?
        doRemove
        return true
      else
        return false
```

If a thread wants to do an append and don't want to continue its execution until
an append is performed. Busy checking is needed:

```
do {
  if (append) break
 } while (true)
```

But if the bounded buffer is implemented with monitor 
(refer to `Monitors: An Operating System Structuring Concept`), the code is simple
`append`.

The key functionality that a monitor provides is the ability for a thread to wait 
(release CPU) and get signaled if some other thread signals it. With only
synchronized, the thread can't release CPU since no one will signals it. So it
must keep trying its desired operation (wasting CPU cycles).

## Spurious Wakeup
People use spurious wakeup to mean different things. There are two different 
meanings:
- [An Introduction to Programming with C# Threads](http://research.microsoft.com/pubs/70177/tr-2005-68.pdf)
- [Wikipedia entry](http://en.wikipedia.org/wiki/Spurious_wakeup), [java.lang.Object.wait](https://docs.oracle.com/javase/10/docs/api/java/lang/Object.html#wait(long,int))

__References__:
- [Why does pthread_cond_wait have spurious wakeups?](https://stackoverflow.com/a/8594644/431698)
- [什么是spurious wakeups（虚假唤醒）](https://blog.csdn.net/Tornado1102/article/details/76158390)

## Double Checked Locking
* http://jeremymanson.blogspot.hk/2008/05/double-checked-locking.html
* http://www.cs.umd.edu/~pugh/java/memoryModel/DoubleCheckedLocking.html
* http://jeremymanson.blogspot.hk/2007/08/causality-and-java-memory-model.html

<pre>
1         private volatile Helper helper = null;
2         public Helper getHelper() {
3             if (helper == null) {
4                 synchronized(this) {
5                     if (helper == null)
6                         helper = new Helper();
7                 }
8            }
9            return helper;
10        }

Divide 6 into:
w1: construct a helper instance
w2: assign a ref for the new help instance
w2: assign the ref to helper

r1: read helper in 3.

Initially, helper == null
-----------+-----------
Thread 1   | Thread 2
-----------+-----------
w1         | r1
w2         | 
w3         |
-----------+-----------
Without volatile, w2 can be executed during due to happens-before (w1 will always lead 
to the execution of w2). So w2 is executed. w3 is also executed due to happens-before. 
Now r1 can be executed since w2 and w3 have been justified. As a result, r1 can see 
an uninitialized helper instance. `w2 w3 r1 w1`.

With volatile, synchronization-order consistency demands that r1 can 
</pre>

## Excerpts from [2]

> The three modes: X, S and I are incompatible with one another, but distinct
> S requests may be granted together and distinct I request may be granted
> together.

> Share mode allows reading but not modification of the corresponding resource by
> the requestor and by other transactions.

> The semantics of exclusive mode is that the grantee may read and modify the
> resource while the exclusive lock is set.

> Intention mode was introduced to be incompatible with share and exclusive mode
(to prevent share and exclusive locks). However, intention mode is compatible
> with itself since two transactions having intention access to a node will
> explicitly lock descendants of the node in X, S or I mode and thereby will either
> be compatible with one another or will be scheduled on the basis of their
> requests at the finer level. For example, two transactions can be concurrently
> granted the data base and some area and some file in intention mode. In this
> case their explicit locks on records in the file will resolve any conflicts
> among them.

## Reference
 * [Concurrency Control and Recovery](http://db.csail.mit.edu/6.830/lectures/franklin97concurrency.pdf)
 * http://en.wikipedia.org/wiki/Two-phase_locking
 * [The Serializability of Concurrent Database Updates](https://dl.acm.org/citation.cfm?id=322158)
 * [Write–read conflict](http://en.wikipedia.org/wiki/Write%E2%80%93read_conflict)
 * [Read–write conflict](http://en.wikipedia.org/wiki/Read%E2%80%93write_conflict)
 * [Write–write conflict](http://en.wikipedia.org/wiki/Write%E2%80%93write_conflict)

[1]: http://dl.acm.org/citation.cfm?id=7266 "Transaction management in the R* distributed database management system"
[2]: http://jimgray.azurewebsites.net/papers/granularity%20of%20locks%20and%20degrees%20of%20consistency%20rj%201654.pdf "Granularity of Locks and Degrees of Consistency in a Shared Data Base"