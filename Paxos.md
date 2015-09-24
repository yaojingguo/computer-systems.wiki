## Terminology
### Synchronous vs. Asynchronous Systems
In a synchronous system, there are bounds on:
- Time of computation
- Time of message deliver
 
An asynchronous system is one that is not synchronous.

## Algorithm Properties
- Safety
- Not liveness

## Main Content
A walk-through of Paxos Made Simple.

## Problems

* Describe a scenario for not being liveness. 
* What is the commit point? After the commit point, how is the chosen value is 
  ensured to be chosen?

### 6.824 Examples
Questions in [6.824 Lecture Notes](http://pdos.csail.mit.edu/6.824/notes/l05.txt) and [6.824 Paper Question](http://pdos.csail.mit.edu/6.824/questions.html?q=qpaxos)

### Paxos Made Simple
* Recite how P2c ensure P2b?
* Why "To maintain the invariance of P2c , a proposer that wants to issue a proposal numbered n must learn the highest-numbered proposal with number less than n, if any, that has been or **will be** accepted by each acceptor in some majority of acceptors".
* Why "Note that the proposer can always abandon a proposal and forget all about it—as long as **it never tries to issue another proposal with the same number**"
* Why "The leader could take the next two commands requested by clients to be commands 136 and 137."

### Paxos Made Live
* Why the extra instance of Paxos in Section 5.1?
* How does the master lease works in Section 5.2?
* How to expend the concept of leases to all replicas?
* Why Epoch numbers?
[SCN](http://docs.oracle.com/database/121/CNCPT/glossary.htm#CHDBFAEG)
Three acceptors: 1, 2, 3. Acceptor 1 accepts (n\_a=1, v\_a=A). Then the proposor 
dies. Another proposor start a new Paxos. If it proposes to 2 and 3, it can 
chose a new value. If it proposes to 1 and 2, it will learn (v\_a=A). Is this 
scenario correct?

## Reference 
* [Paxos Made Simple](http://research.microsoft.com/en-us/um/people/lamport/pubs/paxos-simple.pdf)
* [6.033 video](http://techtv.mit.edu/videos/18986)
* [6.033 slides](http://web.mit.edu/6.033/2012/wwwdocs/lec/s20.pdf)
* [Paxos wikipedia page](http://en.wikipedia.org/wiki/Paxos_(computer_science)
* [Paxos Made Live](http://research.google.com/archive/paxos_made_live.pdf)
* [consensus made simple](http://www.searchtb.com/2013/06/consensus-made-simple-2.html?spm=0.0.0.0.gplaUX)
* [Camille Fournier on The Chubby lock service for loosely-coupled distributed systems](https://speakerdeck.com/paperswelove/camille-fournier-on-the-chubby-lock-service-for-loosely-coupled-distributed-systems)