This implementation does not use a Tree interface which implemented by LLRB based interval tree and B-Tree based interval tree because such an indirection will cause more memory allocations. Instead, it choose LLRB implementation or B-tree implementation based on tags given at build time. The only difference between the old LLRB implementation and the new LLRB implementation is that `Overlapper` is struct instead of a function in the new LLRB implementation.



