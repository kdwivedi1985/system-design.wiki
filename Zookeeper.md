Zookeeper
Why should I use zookeeper for configuration?
Zookeeper- is distributed in-memory coordination service/ small database used for:
* Configuration data
* Distributed locks and synchronization
* Service Discovery and Leader selection
Zookeeper maintains strong consistency while Redis is eventual consistent. It is fast and has low latency.
Why is Zookeeper strongly consistent?
Zooker writes through leader and broad cast message to slaves, but final commit is only made when acknowledge is received from slaves.
Failure Handling- Periodically it takes snapshot and stores in disk for handling failure.
Leader Selection in zookeeper-
* Zookeeper uses heat-beat between nodes. All nodes keep sending heart beats to zookeeper.
* If leader goes down, all other nodes votes and select another leader among them.
How does Zookeeper stores the data?
* Zookeeper stores the data in hierarchical tree- (file like structure)
* File path is key and data in path represents value

In Database design how does nodes controller and zookeeper communicate?
* In a distributed database, I’d have the controller or metadata service handle communication with ZooKeeper. Data nodes would heartbeat to the controller, which would then update ZooKeeper with their status. This reduces ZooKeeper load, centralized coordination logic, and scales better as the system grows.”
* Your controller is the brains, and ZooKeeper is the shared memory and lock manager that helps multiple controllers or components agree on who’s in charge and what state the cluster is in.
