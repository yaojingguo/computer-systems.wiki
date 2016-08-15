B-Tree based with the direct use of `bytes.Compare`:

```
BenchmarkInsert-4                    	 2000000	       965 ns/op
BenchmarkFastInsert-4                	 2000000	       907 ns/op
BenchmarkDelete-4                    	 1000000	      1116 ns/op
BenchmarkGet-4                       	  500000	      3484 ns/op
BenchmarkGetFrom1k-4                 	  500000	      2912 ns/op
BenchmarkGetFrom10k-4                	  300000	      3798 ns/op
BenchmarkGetFrom100k-4               	  500000	      3321 ns/op
BenchmarkGetFrom1000k-4              	  500000	      3515 ns/op
BenchmarkInsertWithSmallTree-4       	 1000000	      1959 ns/op
BenchmarkFastInsertWithSmallTree-4   	 1000000	      2025 ns/op
BenchmarkDeleteWithSmallTree-4           1000000	      1932 ns/op
BenchmarkGetWithSmallTree-4   	          300000	      4386 ns/op
```

LLRB-based with the direct use of `bytes.Compare`:

```
BenchmarkInsert-4                    	 1000000	      1385 ns/op
BenchmarkFastInsert-4                	 2000000	      1010 ns/op
BenchmarkDelete-4                    	 1000000	      3272 ns/op
BenchmarkGet-4                       	  500000	      3582 ns/op
BenchmarkGetFrom1k-4                 	  500000	      3298 ns/op
BenchmarkGetFrom10k-4                	  300000	      3977 ns/op
BenchmarkGetFrom100k-4               	  500000	      3230 ns/op
BenchmarkGetFrom1000k-4              	  500000	      3642 ns/op
BenchmarkInsertWithSmallTree-4       	 1000000	      1691 ns/op
BenchmarkFastInsertWithSmallTree-4   	 1000000	      1653 ns/op
BenchmarkDeleteWithSmallTree-4           1000000	      1301 ns/op
BenchmarkGetWithSmallTree-4   	          300000	      4161 ns/op

```