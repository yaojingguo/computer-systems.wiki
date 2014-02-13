# HBase
1.  Group commit. Delay committing to do commit group for HBase. The current 
    LogSyncer sacrifice durability for performance. After writting returns, the 
    data is only still in memory. How google do commit group? How leveldb do it?  
    commit log grouping (compromise durable) (what about mysql and postgresql)
2.  two log writing threads. each with its own log file.
3.  Configurabale consistency like Dynamo.
4.  Co-locate SSTables for a specific tablet on a tablet server. Then these 
    SSTables can be merged w/o network traffic.
5.  Think HBase in db way (Eric Brewer).
6.  Block cache: If tablet server and chunk server co-exists. There is no need 
    to cache the block since local file system has a block buffer.
7.  Optimize HDFS for special workloads of HBase.
    1. Contiunous appending to commit log
    2. SSTable are read-only. 
8.  Statistics for system activities for adaptive tuning.
9.  One region server per replica for high read performance for HBase? For now, 
    at any time, only one replica is in used.

    replica-0      replica-1      replica-2
       |               |            |
       |               |            |
    regionserver-0 regionserver-1 regionserver-2
10. FileSystem provides consistency and performance for general applications. A 
    filesystem which can be configured for specialized worklaods is needed.
11. More flexiable sharding policy. Currently, only range partition is 
    supported. Options: round-robin, hashing, range, range with heat.
12. HDFS write called fsync? Does it use relative file name. Open a relative 
    file name is quicker. Refer to the source code in xv6. ext3 should have done 
    optimization for this kind of cases.

# HDFS
1. Configuable consistency.
2. Configurale replication policy and placement policy like Colossus.
3. HDFS on top of a local file system with only block management function. Refer 
   to "End-To-End Arguments in System Design".

HDFS use inode structrue similar to ext4. Directory entries are sorted inside a 
directory inode. Refer to: FSNamesystem, FSDirectory, and INodeDirectory. In 
0.20.2, rootdir is used as lock. In 3.0.0, ReentrantReadWriteLock is used.

## dfs.datanode.sync.behind.writes
- Classes: BlockReceiver.(receivePacket) PacketReceiver.receiveNextPacket
- https://issues.apache.org/jira/browse/HDFS-2465
- Flush after every packet is received not after the write operation is finished.

## javadoc
To generte all javadocs for all classes:
- Edit hadoop-project-dist/pom.xml
  - Comment out 
  `<doclet>org.apache.hadoop.classification.tools.ExcludePrivateAnnotationsStandardDoclet</doclet>`
  - Add <show>package<show>
- mvn javadoc:javadoc

# MapReduce
## Speed up Tianya Hadoop MapReduce Computation #

The cause for the low MapReduce performance is the bad network environment. All 
the following solutions are aiming to utility the scarce network bandwidth in an 
efficient way.

## Solution 1 ##
Google don't do sorting at map phase[1]. Google only does sorting at reduce 
phase. Hadoop handles it in a different way. It does sorting at both map and 
reduce phase. 

1. Google way begins copy phase earlier than Hadoop way.
1. Only doing sorting phase at reduce phase might save some IO (by carefully 
   crafting sort-merge external sort).

## Solution 2 ##
A more radical way is to use pipelines between operations. "MapReduce Online" 
describes it. There is already a JIRA issure for this job.


## Solution 3 ##
Use a hash table for reduce phase.

# Preparation #
Have a clear understanding of MapReduce code. Chapter 6 in "Hadoop: The 
Definitive Guide" has a good explanation abort Hadoop "Shuffle and Sort".

# References #

* [MapReduce Online](http://db.cs.berkeley.edu/papers/nsdi10-hop.pdf)
