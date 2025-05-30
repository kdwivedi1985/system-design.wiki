**Zookeeper is open-source distributed in-memory coordination service. It is used for handling deadlocks and race condition in distributed applications. It provides high performance, highly available, and follows strictly ordered access.**
****
**How does Zookeeper works?**
* It stores data in hierarchical namespace(e.g.directory path) which is organized similarly to a standard file system. Namespaces consists of data registers called znodes (e.g.files). **It maintains data in byte array upto 1MB. You can serialize JSON, YAML or properties.**
* Zookeeper is replicated for failover (min 3 nodes)- called ensemble.
* One server is selected as leader.
* All **write** happens through leader and which passes write to ensembles. Once QUORM acknowledges, write is commited to all. This provides high consistency. Any node can accept the write request and internally forwards that to leader and that replicated to QORUM.
* All nodes/servers in ensemble maintains all the data. 
* **Read** happens through followers/secondary nodes.
* Clients can randomly connects to any server, establishes session and sends the heartbeats to that node. Once session is establish, client and zookeeper maintains the session for heart-beat check.
* Client (Any microservice or app) sends heartbeat (TCP connection using zookeeper client lib) to any zookeeper server. If server doesn't receive the heartbeat in set time, it is treated as dead.
* It is considered as consistent and partition-tolerance as per CAP Theorem.

<img width="1096" alt="image" src="https://github.com/user-attachments/assets/a2706c5b-bc3b-4a79-acb2-f439985b2a25" />

****
**How does leader section happens when leader goes down or ensemble starts?**
* Zookeeper uses heart-beat check between leader and followers. If leader doesn't respond in given time, is treated as down and new leader slection is initiated using ZAB(Zookeeper Atomic Broadcast) Protocol. 
* ZAB works based on voting and consistency, all nodes present themself as leader and the node which has most up-to date data is selected as leader and others become followers.

**Why should we use zookeeper?**
It can be used in large-scale distributed systems for
* leader election (Kafka)
* service discovery (Twitter)
* configuration management (Hadoop)
* distributed locking (Twitter)
* metadata storage (Twitter/Kafka)

**How does zookeeper is used for leader selection in client apps?**
* Each server creates a sequential znode (/election/guid/00001) under common election path. The node which has smallest number is elected as leader and other are followers. If any time that node goes down second highest will be picked up for leader slection.

**How does zookeeper maintains meta-data?**
For service discovery, it creates the service specific path(/services/my-service/instance1) and znode contains metadata like host-port etc.

**How does zookeeper helps with Configuration Management?**
You can store configurations as meta-data. Serialized JSON, YAML, Properties files for DEV, UAT and Prod etc.
**Why is Zookeeper maintains strong consistency?**
* Zooker writes through leader and broad cast message to slaves, but final commit is only made when acknowledge is received from slaves.
Failure Handling- Periodically it takes snapshot and stores in disk for handling failure.
  /system/prod/         # Global config for 'prod' environment
  /system/prod/serviceA # Config for serviceA in 'prod'
  /system/dev/serviceB  # Config for serviceB in 'dev'

**The tradeoff of strong consistency is performance hit. Redis is much faster than zookeeper. Both have different purpose but consistency comes with cost in zookeeper.**

