### Common features and differences among Postgres, Oracle, MySQL, SQLServer, YugabyteDB and CockroachDB:
* All the relational DBs are ACID complaint. Postgres is the most popular open-source relational database.
* Oracle Enterprise edition natively supports horizontal and Vertical partitioning. 
* SQLServer and Oracle both support 2PC for single server and distributed transactions. (commit/rollback all transactions in sharded databases).
* Postgres, MySQL and SQLServer supports vertical partitioning manually, no native support.
* Postgres, MySQL and SQLServer provides horizontal partitioning (Sharding) using other tools and extensions.
* While Postgres and MySQL supports full 2PC for single server, it is not supported for distributed transactions across the shards.
* All DBs support Spatial Queries. 
* Oracle, MYSQL and Postgres supports Multi-version concurrency(MVCC) while others provide row/table level lock.
* By default MVCC is not enabled in Oracle. Postgres strictly supports MVCC, it can't be disabled.
* Oracle and PostgreSQL supports JSON as well.

### What is Multi-version concurrency(MVCC)?
* Multi-version concurrency control (MVCC) is a method used by database systems to manage concurrent access to data, **allowing multiple transactions to read and write data simultaneously without blocking each other**. It achieves this by maintaining multiple versions of each row, allowing each transaction to see a consistent snapshot of the data at the time it started. 

### What is Shared Lock?
* A shared lock is a type of database lock that allows multiple transactions to read the same data simultaneously, but prevents any of them from modifying that data until all shared locks are released. e.g. Most of RDBMS databases use shared lock for read operations e.g. SQLServer, Oracle without MVCC mode.

### What is row level Lock?
* A row-level lock is a type of lock used in most of the databases (like Oracle, Postgres, SQL Server, MySQL with InnoDB, etc.) that locks only the specific row(s) being accessed or modified during a transaction. It ensure data consistency and isolation.

* A row-level lock allows read operation in Databases which supports MVCC. e.g. MySQL, Oracle, Postgres.

### What is table level Lock?
* A table-level lock is a type of database lock that restricts access to an entire table. It blocks both read and write operations on the table based on lock mode. 
* Generally used in DDL operations (Create, Crop, Alter etc).

### PostgreSQL Features and Details
* Postgres is an open-source RDBMS used for Data warehousing, analytics, extensible apps, scientific and academics.
* Postgres core provides some features of sharding using FDW (Foreign Data Wrappers), but many core capabilities like distributed 2PC, parallel foreign scan are missing. Foreign scan is sequential at the moment. It is WIP - https://wiki.postgresql.org/wiki/WIP_PostgreSQL_Sharding .

  * **FDW (Foreign Data Wrappers)** - This provides a mechanism to query external/sharded Postgres databases. This enables the bulk of query processing to be done on the foreign server side (Shard) and only the filtered results will be sent back to the parent node. The push down capabilities enable the shards (i.e. foreign servers) to do the heavy lifting, which greatly improves the performance of this feature. 
    * Distributed joins and transactions are not supports.

* **Citus** is the most popular open-source extension for sharding PostgreSQL. It transforms PostgreSQL into a distributed database by automatically by sharding tables across multiple nodes and supports parallel queries. 
  * It is also eventual consistent and used single-phase commit. Doesn't support distributed 2PC.

* **What are the different data types supported by Postgres**?

* **How does Sharding works in PostgreSQL (Postgres)?**
* 
Sharding

* **How does Geo fensing/ Spatial feature works in Postgres?**
Postgres supports spatial through the PostGIS extension.
PostGIS adds extensive spatial data types and functions, making PostgreSQL a popular choice for GIS and geospatial applications.

* **How does simultaneous update works on PostgreSQL?**

