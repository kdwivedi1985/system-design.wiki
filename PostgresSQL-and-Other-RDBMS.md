### Common features and differences among PostgreSQL, Oracle, MySQL, SQLServer:
* All DBs are ACID complaint and support referential integrity.
* All the relational DBs are ACID complaint. PostgreSQL is the most popular open-source relational database.
* Oracle Enterprise edition natively supports horizontal and Vertical partitioning.
* PostgreSQL, MySQL and SQLServer supports vertical partitioning manually, no native support. 
* PostgreSQL, MySQL and SQLServer provides horizontal partitioning (Sharding) using other tools and extensions.
* All DBs support Spatial Queries. 
* Oracle and PostgreSQL supports Multi-version concurrency(MVCC) while others provide row/table level lock.

### What is Multi-version concurrency(MVCC)?
* Multi-version concurrency control (MVCC) is a method used by database systems to manage concurrent access to data, allowing multiple transactions to read and write data simultaneously without blocking each other. It achieves this by maintaining multiple versions of each row, allowing each transaction to see a consistent snapshot of the data at the time it started. 

### PostgreSQL Feature Details
PostgreSQL supports spatial through the PostGIS extension.
Sharding
PostGIS adds extensive spatial data types and functions, making PostgreSQL a popular choice for GIS and geospatial applications.
* PostgreSQL is used for Data warehousing, analytics, extensible apps, scientific and academics.

