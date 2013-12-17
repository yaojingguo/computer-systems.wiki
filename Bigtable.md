- row_key = table_name + end_row_key
- rows_per_tablet = 128M / 1K = 2^17
- tablet_count = 2^17 * 2^ = 2^34
- byte_count = 2^34 * 128M = 2^34 * 2^27 = 2^61

SSTable: a persistent, ordered immutable map from keys to values (indexed).

## Questions
- Why duplicated log entries are generated during log switching?
- How does Bigtable ensure not to read stale GFS data?


## Reference
- http://research.google.com/archive/bigtable-osdi06.pdf