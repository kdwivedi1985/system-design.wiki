### Common features and differences among PostgreSQL, Oracle, MySQL, SQLServer:
* All DBs are ACID complaint and support referential integrity.
* All the relational DBs are ACID complaint. PostgreSQL is the most popular open-source relational database.
* Oracle Enterprise edition natively supports horizontal and Vertical partitioning.
* PostgreSQL, MySQL and SQLServer supports vertical partitioning manually, no native support. 
* PostgreSQL, MySQL and SQLServer provides horizontal partitioning (Sharding) using other tools and extensions.
* All DBs support Spatial Queries. 
* Oracle, MYSQL and PostgreSQL supports Multi-version concurrency(MVCC) while others provide row/table level lock.
* By default MVCC is not enabled in Oracle. PostgreSQL strictly supports MVCC, it can't be disabled.

### What is Multi-version concurrency(MVCC)?
* Multi-version concurrency control (MVCC) is a method used by database systems to manage concurrent access to data, allowing multiple transactions to read and write data simultaneously without blocking each other. It achieves this by maintaining multiple versions of each row, allowing each transaction to see a consistent snapshot of the data at the time it started. 

A shared lock is a type of database lock that allows multiple transactions to read the same data simultaneously, but prevents any of them from modifying that data until all shared locks are released

### PostgreSQL Feature Details
PostgreSQL supports spatial through the PostGIS extension.
Sharding
PostGIS adds extensive spatial data types and functions, making PostgreSQL a popular choice for GIS and geospatial applications.
* PostgreSQL is used for Data warehousing, analytics, extensible apps, scientific and academics.

Foreign Data Wrappers (FDW)
PostgreSQL’s Foreign Data Wrapper (FDW) feature (especially postgres_fdw) allows you to partition tables so that each partition resides on a different PostgreSQL server.

Citus is the most popular extension for sharding PostgreSQL. It transforms PostgreSQL into a distributed database by automatically sharding tables across multiple nodes and parallelizing queries

