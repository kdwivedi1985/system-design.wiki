### Common features and differences among Postgres, Oracle, MySQL, SQLServer:
* All the relational DBs are ACID complaint. Postgres is the most popular open-source relational database.
* Oracle Enterprise edition natively supports horizontal and Vertical partitioning.
* Postgres, MySQL and SQLServer supports vertical partitioning manually, no native support. 
* Postgres, MySQL and SQLServer provides horizontal partitioning (Sharding) using other tools and extensions.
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
* **What are the different data types supported by Postgres**?

* **How does Sharding works in PostgreSQL (Postgres)?**
Postgres supports spatial through the PostGIS extension.
Sharding
PostGIS adds extensive spatial data types and functions, making PostgreSQL a popular choice for GIS and geospatial applications.
* Postgres is used for Data warehousing, analytics, extensible apps, scientific and academics.

Foreign Data Wrappers (FDW)
PostgreSQL’s Foreign Data Wrapper (FDW) feature (especially postgres_fdw) allows you to partition tables so that each partition resides on a different PostgreSQL server.

Citus is the most popular extension for sharding PostgreSQL. It transforms PostgreSQL into a distributed database by automatically sharding tables across multiple nodes and parallelizing queries

* **How does simultaneous update works on PostgreSQL?**

