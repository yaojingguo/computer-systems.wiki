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

```
|<-    0  ->|<-  1    ->|<-  2    ->|     
-------------------------------------
|0 |1 |2 |3 |4 |5 |6 |7 |8 |9 |10|11|
-------------------------------------
|<- 0  ->|<- 1  ->|<-  2 ->|<- 3  ->|
```

The following state machine shows the state transitions:

- consumer number from 12 to 11
- Consumer number from 11 to 10

```
+----+      +----+     +----+
| 12 | ---->| 11 |---->| 10 |   
+----+      +----+     +----+
```

For the transition from 12 to 11, all the surviving consumers need to run 
Algorithm 1. What happens if the transition from 12 to 11 is running when 
another consumer removal triggers the transitions from 11 to 10? Since Algorithm 
will be executed by the surviving 10 consumers twice, the state machine will 
stablilize in state 10.


Consumer id is in 0..n-1 (n is the consumer count). New consumer id is n-1.
- add sequence:    rebalance from 0 to n-1
- remove sequence: assume i is removed. rebalance in two directions: from i-1 to 
  0 and from i+1 to n-1

Broker change:
- Remove: means some partitions are gone if the broker hosts some partitions.
- Add: means re-partition of topics.

### 3.3 Delivery Guarantees
Duplicated message deliveries are possible since the receiving of a message and 
its ACK is not a atomic action.
