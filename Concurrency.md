# Serializability
Serializability is the property that a (possibly interleaved) execution of a group
transactions has the same effect on the database, and produces the same output as
some serial (i.e., non-interleaved) execution of those transactions. It is important
to note that serializability does not specify any particular serial order, but rather
, only that the execution is equivalent to some serial order.

# Schedule

# Schedule Equivalence

# Two-phase Locking

- strict serializability
- linearizability (external consistency)