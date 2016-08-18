I have tried two approaches to augment a B-Tree. One is https://github.com/yaojingguo/cockroach/issue-6465. The other is is https://github.com/yaojingguo/cockroach/tree/augmented-bst. The difference between these two approaches is that the latter uses a rightmost interval end array to guide the binary search over `node.interfaces`. The maintenance of this array makes `Insert` and `Delete` methods slow. Its use also complicates the traversal of the interval tree. As a result, event the traversal is slower. If `rightmosts` are updated incrementally instead of rebuilt every time, `Insert` and `Delete` method might run faster. But I can't figure out how to speed up the traversal. So I think that the latter is not a viable approach


benchstat of 10 runs of 4 benchmarks for the latter approach :
```
name          time/op
Insert-4      11.4µs ± 2%
FastInsert-4   982ns ± 3%
Delete-4      11.5µs ± 1%
Get-4         6.34µs ± 1%
```

one run of all the benchmarks for the latter approach:

```
name                            time/op
Insert-4                        11.7µs ± 0%
FastInsert-4                     957ns ± 0%
Delete-4                        11.7µs ± 0%
Get-4                           6.41µs ± 0%
RandomInsert-4                  11.4µs ± 0%
RandomFastInsert-4              3.91µs ± 0%
RandomDelete-4                  16.9µs ± 0%
RandomGet-4                     1.95ms ± 0%
GetFrom1k-4                     5.60µs ± 0%
GetFrom10k-4                    7.49µs ± 0%
GetFrom100k-4                   6.37µs ± 0%
GetFrom1000k-4                  6.75µs ± 0%
InsertWithSmallTree-4           3.56µs ± 0%
FastInsertWithSmallTree-4       3.20µs ± 0%
InsertAndDeleteWithSmallTree-4  4.64µs ± 0%
InsertAndGetWithSmallTree-4     7.89µs ± 0%
```

<!--
Intel(R) Core(TM) i7-4600U CPU @ 2.10GHz, 8G Mem, Go 1.7
-->