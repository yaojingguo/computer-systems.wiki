I have tried two ways to augment a B-Tree. One is https://github.com/yaojingguo/cockroach/issue-6465. The other is  is https://github.com/yaojingguo/cockroach/tree/augmented-bst. The difference between these two ways is that the later uses a rightmost interval end array to guide the binary search over `node.interfaces`. The maintenance of this array make `Insert` and `Delete` methods slow. Its use also complicates the traversal of the interval tree. As a result, event the traversal is slower. Here a run 



Intel(R) Core(TM) i7-4600U CPU @ 2.10GHz, 8G Mem, Go 1.7


```
name                            old time/op  new time/op  delta
Insert-4                        1.40µs ± 1%  0.96µs ± 1%  -31.28%   (p=0.000 n=9+9)
FastInsert-4                     971ns ± 9%   901ns ± 1%     ~     (p=0.203 n=10+9)
Delete-4                        3.17µs ± 4%  1.13µs ±10%  -64.38%  (p=0.000 n=10+9)
Get-4                           4.37µs ± 8%  3.71µs ± 1%  -15.18%  (p=0.000 n=10+8)
RandomInsert-4                  5.01µs ± 6%  3.14µs ± 3%  -37.35%   (p=0.000 n=9+8)
RandomFastInsert-4              3.47µs ± 5%  3.01µs ± 3%  -13.17%   (p=0.000 n=9+8)
RandomDelete-4                  6.84µs ± 2%  3.41µs ± 5%  -50.15%   (p=0.000 n=8+9)
RandomGet-4                     1.86ms ± 6%  0.98ms ±12%  -47.29%   (p=0.000 n=9+9)
GetFrom1k-4                     4.43µs ± 4%  3.79µs ± 5%  -14.43%  (p=0.000 n=10+9)
GetFrom10k-4                    5.24µs ± 3%  4.85µs ± 2%   -7.48%   (p=0.000 n=9+9)
GetFrom100k-4                   4.00µs ± 6%  3.73µs ± 2%   -6.72%  (p=0.000 n=10+8)
GetFrom1000k-4                  4.57µs ± 2%  3.99µs ± 1%  -12.57%  (p=0.000 n=10+8)
InsertWithSmallTree-4           2.04µs ± 2%  2.31µs ± 1%  +12.98%   (p=0.000 n=9+8)
FastInsertWithSmallTree-4       1.97µs ± 1%  2.29µs ± 3%  +16.20%   (p=0.000 n=9+9)
InsertAndDeleteWithSmallTree-4  2.69µs ± 2%  3.44µs ± 1%  +27.89%   (p=0.000 n=9+9)
InsertAndGetWithSmallTree-4     5.77µs ± 1%  5.68µs ± 2%   -1.58%   (p=0.000 n=9+9)
```