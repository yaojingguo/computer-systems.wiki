## Logical Clocks (LC)
Clock Condition.  For any events `a`, `b`: `if a --> b then C(a) < C(b)`.
Since `A--> B` is equivalent to `!B --> !A`, we have: `if C(a) >= C(b) then a 
!--> b`. We ignore the case `C(a) == C(b)`, we have `if C(a) > C(b) then a !--> 
b` which is equivalent to `if C(b) < C(a) then b --> a or a and b are 
concurrent`. Since `a` and `b` are symmetrical, we have `if C(a) < C(b) then a 
--> b or a and b are concurrent`. Therefore when we order events `a` and `b` 
according to this rule, if we have `C(a) < C(b)`, we know:

- `a happened before b` or
- `a` and `b` are concurrent 

For both two cases, we order `a` and `b`. And we ensure that we respect Clock 
Condition since `b !--> a`.

> IR2. (a) I f event a is the sending of a message m
> by process Pi, then the message m contains a timestamp
> Tm = Ci(a). (b) Upon receiving a message m, process
> Pi sets Ci greater than or equal to its present value and
> greater than Tm.

References: 
* [Time, Clocks and the Ordering of Events in a Distributed 
  System](http://research.microsoft.com/en-us/um/people/lamport/pubs/time-clocks.pdf)

## Vector Clock (VC)
Dynamo uses it

## TrueTime (TT)

Spanner uses it.

## Hybrid Logical Clock (HLC)


