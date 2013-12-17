# 5 Implementation
# 5.1 Tablet Locations
Tablet location is a three-level hierarchy analogous to a B+tree index in a database system

row_key = table_name + end_row_key. 

Capacity computation:
- rows_per_tablet = 128M / 1K = 2^17
- tablet_count = 2^17 * 2^ = 2^34
- byte_count = 2^34 * 128M = 2^34 * 2^27 = 2^61

## Cache
Tablet location caching is similar to B+tree index caching in a database. 
- 3 round-trips if cache is empty
 - Fetch Chubby File
 - Fetch Root tablet
 - Fetch METADATA tablet
- 6 round-trips if cache is stale
 - Read from UserTablet (miss)
 - Read from METADATA tablet (miss)
 - Read from Root tablet (miss)
 - Fetch Chubby File
 - Fetch Root tablet
 - Fetch METADATA tablet
- prefech METADATA tablets

SSTable: a persistent, ordered immutable map from keys to values (indexed).

## Questions
- Why duplicated log entries are generated during log switching?
- How does Bigtable ensure not to read stale GFS data?


## Reference
- http://research.google.com/archive/bigtable-osdi06.pdf