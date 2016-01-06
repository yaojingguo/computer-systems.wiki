Here is the my initial design of user priority feature. Please give your
feedbacks.

## SQL Command Syntax
`priority_value` can only be one of LOW, NORMAL and HIGH. And the default value is NORMAL.

Make `BEGIN TRANSACTION` to support the following new usages:

```
BEGIN TRANSACTION USER PRIORITY priority_value
BEGIN TRANSACTION USER PRIORITY priority_value ISOLATION LEVEL SNAPSHOT
BEGIN TRANSACTION ISOLATION LEVEL SNAPSHOT USER PRIORITY priority_value
```

Make `SET TRANSACTION` to support the following new usages:

```
SET TRANSACTION USER PRIORITY priority_value
SET TRANSACTION USER PRIORITY priority_value ISOLATION LEVEL SNAPSHOT
SET TRANSACTION ISOLATION LEVEL SNAPSHOT USER PRIORITY priority_value
```

Add the following new SQL command to show user priority:

```
> SHOW TRANSACTION USER PRIORITY
NORMAL
```

## Value Range of User Priority

The type of user priority is int32 now. The comment for `MakePriority` in
[data.go] and the comment for `user_priority` in [api.proto] say that the range
of user priority is [1, 2^31-1). But `MakePriority` converts a user priority
from [-2^31, 2^31-1] to [1, 2^31] before generating the random priority. So the
actual value range of user priority should be [1, 2^31-1] instead of [1,
2^31-1). A negative user priority may be supplied by `InternalSetPriority` in
[txn.go].

[Transact-SQL] uses a numeric priority in the range of `[-10, 10]`. And it
defines the following symbolic priorities:

```
LOW    = -5
NORMAL = 0
HIGH   = 5
```

These three priorities split the range into four equal parts. If we follow
[Transact-SQL]'s way, we can assign LOW, NORMAL and HIGH in the following way:

```
LOW    = 0x1fffffff
NORMAL = 0x40000000
HIGH   = 0x5fffffff
```

These priorities split the range [1, 2^31-1] into four roughly equal parts. 
The followoing documentation of `MakePriority` says:

> // MakePriority generates a random priority value, biased by the
> // specified userPriority. If userPriority=100, the resulting
> // priority is 100x more likely to be probabilistically greater
> // than a similar invocation with userPriority=1.

So we should have the following statements:


| user priority a | user priority b | the likelihood that a's resulting priority is probabilistically greater that b's| 
|--------|-----|-----|
| NORMAL | LOW | 2x since `0x40000000/0x1fffffff ≈ 2` |
| HIGH | LOW | 3x since `0x5fffffff/0x1fffffff ≈ 3` |
| HIGH | NORMAL | 1.5x since `0x5fffffff/0x40000000 ≈ 1.5` |


But the above statements do not hold. The reason is the rounding error of
`math.MaxInt32/userPriority`: 

```
math.MaxInt32/LOW = 4
math.MaxInt32/NORMAL = 1
math.MaxInt32/HIGH = 1
```

HIGH and NORMAL always result the same priority because of the rounding error.
When `userPriority` is passed a bigger value, the documentation about the
probability of `MakePriority` does not hold. One possible way to assign user
priority values is:

```
LOW    = 10
NORMAL = 100
HIGH   = 1000
```

The following statements hold for the above assignments:

| user priority a | user priority b | the likelihood that a's resulting priority is probabilistically greater that b's |
|-----|---|-----|
| LOW | 1 | 10x |
| NORMAL | LOW | 10x |
| HIGH | NORMAL | 10x |

## Scope of USER PRIORITY

ISOLATION LEVEL has already been implement as local scoped. So I suggest to
implement USER PRIORITY in the same way.

[data.go]: https://github.com/cockroachdb/cockroach/blob/master/roachpb/data.go
[api.proto]: https://github.com/cockroachdb/cockroach/blob/master/roachpb/api.proto
[txn.go]: https://github.com/cockroachdb/cockroach/blob/master/client/txn.go
[Transact-SQL]: https://msdn.microsoft.com/en-us/library/ms186736(v=sql.105).aspx
