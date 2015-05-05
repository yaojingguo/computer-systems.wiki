## 3. Kafka Architecture and Design Principles
Figuare 1 is misleading. A partition of a topic can only exist in a broker if 
no replication is involved.
When locating a segment to serve date to a consumer, the broker uses binary 
search.

### 3.1 Efficiency on a Single Partition
the sorted list of offsets:
- the offset of the first message in every segment file
- the offset of the first unread message by a consumer
The partition and its segment file are not circular since disk space are only 
reclaimed after 7 days.

### 3.2 Distributed Coordiation

```
broker registry:
  host-name
  port
  map[topic]partions

consumer registry:
  consumer group
  topics

consumer group:
  ownership registry:
    map[partition]consumer
  offset registry:
   map[partition]offset
```
The only persistent data in Zookeeper is offset registry.

A topic is split into a lot of partitions which make a consumer owns many 
partitions.

rebalance retries can be avoid if some coordination between consumers are used.

<pre>
|<-    0  ->|<-  1    ->|<-  2    ->|     
-------------------------------------
|0 |1 |2 |3 |4 |5 |6 |7 |8 |9 |10|11|
-------------------------------------
|<- 0  ->|<- 1  ->|<-  2 ->|<- 3  ->|
</pre>

consumer id is in [0..n-1] (n is the consumer count). New consumer id is n-1.
- add sequence:    rebalance from 0 to n-1
- remove sequence: assume i is removed. rebalance in two directions: from i-1 to 
  0 and from i+1 to n-1

### 3.3 Delivery Guarantees
Duplicated message deliveries are possible since the receiving of a message and 
its ACK is not a atomic action.
