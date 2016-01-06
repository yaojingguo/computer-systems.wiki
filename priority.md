## probability description of MakePriority function does not hold

Comment one for `MakePriority` in [data.go]:

```
// MakePriority generates a random priority value, biased by the
// specified userPriority. If userPriority=100, the resulting
// priority is 100x more likely to be probabilistically greater
// than a similar invocation with userPriority=1.
```

The likelihood should be computed in the following way:

```
max = math.MaxInt32
top = max/userPriority # The fraction part of the quotient will be discarded here.
bottom = max-top
P(1's resulting priority is bigger that 100's) = (top/max) * (1-(1/top))/2
P(100's resulting priority is bigger that 1's) = bottom/max + P(1's resulting priority is bigger that 100's)
likelihood = P(100's resulting priority is bigger that 1's) / P(1's resulting priority is bigger that 100's)
```

So the likelihood should be roughly `199` instead of `100`. Another problem of the
comment is that for two big user priority values, the resulting priorities
are always equal to each other. For example, user priority `0x40000000` and user priority 
`0x5fffffff` always results the same priority `0x7fffffff`.

Comment one for `MakePriority` in [data.go]:

```
// The idea here is to bias selection of a random priority from the
// range [1, 2^31-1) such that if userPriority=100, it's 100x more
// likely to be a higher int32 than if userPriority=1. The formula
// below chooses random values according to the following table:
//   userPriority  |  range
//   1             |  all positive int32s
//   10            |  top 9/10ths of positive int32s
//   100           |  top 99/100ths of positive int32s
//   1000          |  top 999/1000ths of positive int32s
//   ...etc

```

The likelihood part has the problem as the previous comment. The range part of
the above comment should be:

```
//   userPriority  |  range
//   1             |  all positive int32s
//   10            |  top 1/10ths of positive int32s
//   100           |  top 1/100ths of positive int32s
//   1000          |  top 1/1000ths of positive int32s
//   ...etc
```

[data.go]: https://github.com/cockroachdb/cockroach/blob/master/roachpb/data.go