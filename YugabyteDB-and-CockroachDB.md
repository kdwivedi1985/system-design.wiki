### YugabyteDB

* YugabyteDB is multi-model distributed database supports both SQL and No-SQL features. 
* It extends Postgres's capabilities by adding:
  * Automatic sharding
  * Fault-tolerance and
  * Multi-region support
* It can be partitioned horizontally in same DB, vertically and Sharded.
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

**What is GIS (Global secondary index) in Yugabyte?**
* A global secondary index is an index that **enables fast queries** on **non-partition key** attributes. e.g. other columns of the table.
* It covers all records across partitions or shards, and is independent of the table’s primary partition key.
* Used mainly in distributed databases (like YugabyteDB, DynamoDB, Citus, or CockroachDB),  enables fast queries on non-partition key attributes.
* e.g. A time-series app: Partitions data by created_at (monthly). Uses a GSI on user_id to quickly find all events for a given user across months.

**What is YSQL and YCQL?**
* **YSQL** :Yugabyte supports Postgres compatible SQL-API for relational DB.
* **YCQL** :Yugabyte supports cassandra compatible CQL (Cassandra Query Language) for querying No-SQL tables.
* Cassandra and Postgres compatibility helps in easily migrating applications to Yugabyte from those.
* Both APIs are separate but runs in parallel under the same distributed storage layer support both relational and No-SQL data in separate tables.
* YSQL is for transactional, relational apps (e.g., e-commerce, finance, ERP, user management).
* YCQL is for real-time NoSQL apps (e.g., telemetry, IoT, shopping carts, analytics).
* Justuno has consolidated Cassandra, Neo4j, MSQL Server, and CockroachDB in single YugabyteDB cluster to simplify the oepration. Justuno provides Conversion Rate Optimization (CRO) for e-commerce websites to help retailers increase their revenue.

**When should we use YugabyteDB for No-SQL use-case over Cassandra?**
* Use if you need **Strong consistency and ACID behavior in No-SQL**, have more data like **5-10TB** over cassandra's support to 1-2TB.


Fault tolerance,
High availability