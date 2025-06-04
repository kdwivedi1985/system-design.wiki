### YugabyteDB

* YugabyteDB extends Postgres's capabilities by adding:
  * Automatic sharding
  * Fault-tolerance and
  * Multi-region support
* These features makes it suitable for cloud native and globally distributed applications.
* Yugabyte supports row level sharding by **hashing, or range partitioning** on PK.
* When new nodes are added, shards are **rebalanced automatically** to utilize the new resources. This enables seamless horizontal scaling.
* It provides strong ACID compliance with distributed transactions.

****

global secondary indexes, table partitioning
Fault tolerance,
High availability