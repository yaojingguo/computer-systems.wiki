## 3. Kafka Architecture and Design Principles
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

### 3.3 Delivery Guarantees
Duplicated message deliveries are possible since the receiving of a message and 
its ACK is not a atomic action.
