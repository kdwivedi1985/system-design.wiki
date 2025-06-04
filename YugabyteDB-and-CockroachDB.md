### YugabyteDB

* YugabyteDB is distributed SQL database with a flexible underlying storage engine called **DocDB** that supports **multiple data models**, including relational (**SQL**) and semi-structured **JSON** document models.
* **DocDB** is the underlying distributed storage engine that powers both the YSQL and CQL. It is short for Document Database which stores 
data as key-value pair. Each row is stored as a document-like structure. e.g. **[Table ID] + [Primary Key] + [Columns/Subfield] + [Hybrid Timestamp]** -> {Value}
  * (table_id, id, 'name', ts) → "abc"
  * (table_id, id, 'email', ts) → "abc@example.com"

* It extends Postgres's capabilities by adding:
  * Automatic sharding
  * Fault-tolerance and
  * Multi-region support
* It can be partitioned horizontally in same DB, vertically and Sharded.
* These features makes it suitable for cloud native and globally distributed applications.
* Yugabyte supports row level sharding by **hashing, or range partitioning** on PK.
* When new nodes are added, shards are **rebalanced automatically** to utilize the new resources. This enables seamless horizontal scaling.
* It provides strong ACID compliance with distributed transactions in YSQL and Non distributed(single-partition) ACID with CQL.
* Yugabyte offer high performance by combining table partitioning and Sharding.

****
**Explain the architecture, Fault Tolerance, High availability in YugabyteDB?**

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
* YSQL and YCQL are isolated and independent APIs. Data written via YSQL cannot be queried via YCQL and vice versa. You can run both YSQL and YCQL workloads on the same YugabyteDB cluster instance.
* Cassandra and Postgres compatibility helps in easily migrating applications to Yugabyte from those.
* Both APIs are separate but runs in parallel under the same distributed storage layer support both relational and No-SQL data in separate tables.
* YSQL is for transactional, relational apps (e.g., e-commerce, finance, ERP, user management).
* YCQL is for real-time NoSQL apps (e.g., telemetry, IoT, shopping carts, analytics).
* Justuno has consolidated Cassandra, Neo4j, MSQL Server, and CockroachDB in single YugabyteDB cluster to simplify the oepration. Justuno provides Conversion Rate Optimization (CRO) for e-commerce websites to help retailers increase their revenue.
* NO-SQL/semi-structured data is supported through JSON or JSONB, which can be part of a relational table or separate table.
* Use YSQL if tables are **created and managed via Postgres compatible interface**. It uses postgres provides oerators and functions to query JSON/JSONB attributes.
* Use YCQL if tables are **created via cassandra compatible interface**. It uses CQL like syntax for querying JSON data.

****
**When should we use YugabyteDB for No-SQL use-case over Cassandra?**
* Use if you need **Strong consistency and ACID behavior in No-SQL**, have more data like **5-10TB** over cassandra's support to 1-2TB.
* YCQL combines Cassandra-like API with strong consistency and ACID guarantees but **doesn't support distributed ACID**.
****