I have tried two ways to augment a B-Tree. One is https://github.com/yaojingguo/cockroach/issue-6465. The other is  is https://github.com/yaojingguo/cockroach/tree/augmented-bst. The difference between these two ways is that the later uses a rightmost interval end array to guide the binary search over `node.interfaces`. The maintenance of this array make `Insert` and `Delete` methods slow. Its use also complicates the traversal of the interval tree which is also slower.



Intel(R) Core(TM) i7-4600U CPU @ 2.10GHz, 8G Mem, Go 1.7