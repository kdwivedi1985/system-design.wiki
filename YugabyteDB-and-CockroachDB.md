### YugabyteDB

* YugabyteDB supports both Vertical & Horizontal scalling, and extends Postgres's capabilities by adding:
  * Automatic sharding
  * Fault-tolerance and
  * Multi-region support
* These features makes it suitable for cloud native and globally distributed applications.
* Yugabyte supports row level sharding by **hashing, or range partitioning** on PK.
* When new nodes are added, shards are **rebalanced automatically** to utilize the new resources. This enables seamless horizontal scaling.
* It provides strong ACID compliance with distributed transactions.
* Yugabyte offer high performance by combining table partitioning and Sharding.
****
**What is Table Partitioning and how does that works in YugabyteDB?**
 * Table Partitioning is Horizontal scaling in single DB. Yugabyte supports:
   * **Range Partitioning**: Based on a range of values (e.g., date ranges).
   * **List Partitioning**: Based on a list of values (e.g., country names).
   * **Hash Partitioning**: Based on a hash function for even data distribution.
   * **Composite**: Combining two types (e.g., hash + range).

****

**What is GIS (Global secondary index)?**
* A global secondary index is an index that **enables fast queries** on **non-partition key** attributes. e.g. other columns of the table.
* It covers all records across partitions or shards, and is independent of the table’s primary partition key.
* Used mainly in distributed databases (like YugabyteDB, DynamoDB, Citus, or CockroachDB),  enables fast queries on non-partition key attributes.
* e.g. A time-series app: Partitions data by created_at (monthly). Uses a GSI on user_id to quickly find all events for a given user across months.




Fault tolerance,
High availability