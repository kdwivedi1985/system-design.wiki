**Zookeeper is open-source distributed in-memory coordination service. It is used for handling deadlocks and race condition in distributed applications. It provides high performance, highly available, and follows strictly ordered access.**

**How does Zookeeper works?**
* It stores data in hierarchical namespace(e.g.directory path) which is organized similarly to a standard file system. Namespaces consists of data registers called znodes (e.g.files).
* Zookeeper is replicated for failover (min 3 nodes)- called ensemble.
* One server is selected as leader.
* All **write** happens through leader and which passes write to ensembles. Once QUORM acknowledges, write is commited to all. This provides high consistency. Any node can accept the write request and internally forwards that to leader and that replicated to QORUM.
* All nodes/servers in ensemble maintains all the data. 
* **Read** happens through followers/secondary nodes.
* Client (Any microservice or app) sends heartbeat (TCP connection using zookeeper client lib) to zookeeper server. If server doesn't receive the heartbeat in set time, it is treated as dead.
* It is considered as consistent and partition-tolerance as per CAP Theorem.
* Clients can randomly connects to any server, establishes session and sends the heartbeats to that node.

<img width="1096" alt="image" src="https://github.com/user-attachments/assets/a2706c5b-bc3b-4a79-acb2-f439985b2a25" />

**How does leader section happens when leader goes down or ensemble starts?**
* Each server creates a sequential znode (/election/guid/00001). The node which has smallest number is elected as leader and other are followers.

**Why should we use zookeeper?**
It can be used in large-scale distributed systems for
* leader election (Kafka)
* service discovery (Twitter)
* configuration management (Hadoop)
* distributed locking (Twitter)
* metadata storage (Twitter/Kafka)

**Why is Zookeeper maintains strong consistency?**
* Zooker writes through leader and broad cast message to slaves, but final commit is only made when acknowledge is received from slaves.
Failure Handling- Periodically it takes snapshot and stores in disk for handling failure.

In Database design how does nodes controller and zookeeper communicate?
* In a distributed database, I’d have the controller or metadata service handle communication with ZooKeeper. Data nodes would heartbeat to the controller, which would then update ZooKeeper with their status. This reduces ZooKeeper load, centralized coordination logic, and scales better as the system grows.”
* Your controller is the brains, and ZooKeeper is the shared memory and lock manager that helps multiple controllers or components agree on who’s in charge and what state the cluster is in.

The tradeoff of strong consistency is performance hit. Redis is much faster than zookeeper and both the different purpose.

