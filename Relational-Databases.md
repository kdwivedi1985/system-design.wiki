### Common features and differences among Postgres, Oracle, MySQL, SQLServer, YugabyteDB and CockroachDB:
<google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
Feature | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle Database | YugabyteDB | CockroachDB
-- | -- | -- | -- | -- | -- | --
**License** | Open-Source (PostgreSQL License) | Open Source (GPL) / Commercial | Microsoft | Oracle | Open Source (Apache 2.0) | CockroachLabs
**Partitioning** | Manual,Declarative (RANGE, LIST, HASH) | Manual | No native sharding | Yes, RAC (Real Application Cluster) | Native, Automatic,Declarative (RANGE, LIST, HASH) | Native, Automatic, Declarative (RANGE, LIST, HASH)
**Distributed 2PC** | No | No | Yes, using MSDTC Microsoft Distibuted Transaction Coordinator) | Yes | Yes | Yes
**Spatial Features** | PostGIS Extension | Limited. | Yes, supports bothGeometry and Geography | Extensive Sapatial capabilities | Not native but, PostGIS-Compatible | Not native but, PostGIS-Compatible
**Concurrency Control** | MVCC + Pessimistic Locking | MVCC + Pessimistic Locking | Pessimistic Locking (default), row versioning to emulate MVCC if enabled | MVCC + Pessimistic Locking | Distributed MVCC + OCC | Distributed MVCC + OCC
**Data Type Support** | Extensive (JSONB, UUID, etc.) | JSON, UUID | JSON, XML, UUID | JSON, XML, UUID | JSON, UUID, Arrays | JSON, UUID, Arrays



### What is Multi-version concurrency(MVCC)?
* Multi-version concurrency control (MVCC) is a method used by database systems to manage concurrent access to data, **allowing multiple transactions to read and write data simultaneously without blocking each other**. It achieves this by maintaining multiple versions of each row, allowing each transaction to see a consistent snapshot of the data at the time it started. 
* It defines how versions are created, used, garbage-collected, and how conflicts are resolved.

### What is Row Versioning?
* It is a mechanism to achieve MVCC. It stores historical versions of rows. Used in SQL Server to achieve MVCC.
* Row Versioning = Building block for MVCC
* MVCC = The rules or Full Architecture (create, use, garbage-collected, and resolve conflicts of versioning)

### What is Shared Lock?
* A shared lock is a type of database lock that allows multiple transactions to read the same data simultaneously, but prevents any of them from modifying that data until all shared locks are released. e.g. Most of RDBMS databases use shared lock for read operations e.g. SQLServer, Oracle without MVCC mode.

### What is row level Lock?
* A row-level lock is a type of lock used in most of the databases (like Oracle, Postgres, SQL Server, MySQL with InnoDB, etc.) that locks only the specific row(s) being accessed or modified during a transaction. It ensure data consistency and isolation.
* A row-level lock allows read operation in Databases which supports MVCC. e.g. MySQL, Oracle, Postgres.

### What is table level Lock?
* A table-level lock is a type of database lock that restricts access to an entire table. It blocks both read and write operations on the table based on lock mode. 
* Generally used in DDL operations (Create, Crop, Alter etc).

### What MVCC + OCC?
* MVCC allows non-blocking reads by maintaining multiple versions.
* If conflict is detected during commit, it enforce rollback and retry (re-read/update). 
* Each row has timestamp and version. **OCC is achieved by matching timestamp and version**.
* Used in Distributed databased like CockroachDB and YugabyteDB

### What MVCC + Pessimistic Locking?
* Allow non-blocking reads by maintaining multiple versions.
* Locks the transaction/row(s) while being updated. No other process can update while locked.
* Used in Distributed databased like Postgres and Oracle etc.

### PostgreSQL Features and Details
* Postgres is an open-source RDBMS used for Data warehousing, analytics, high-traffic web apps, scientific and academics.
* Postgres core provides some features of sharding using FDW (Foreign Data Wrappers), but many core capabilities like distributed 2PC, parallel foreign scan are missing. Foreign scan is sequential at the moment. It is WIP - https://wiki.postgresql.org/wiki/WIP_PostgreSQL_Sharding .

  * **FDW (Foreign Data Wrappers)** - This provides a mechanism to query external/sharded Postgres databases. This enables the bulk of query processing to be done on the foreign server side (Shard) and only the filtered results will be sent back to the parent node. The push down capabilities enable the shards (i.e. foreign servers) to do the heavy lifting, which greatly improves the performance of this feature. 
    * Distributed joins and transactions are not supports.
    * It ties push down Select, Where clause, Joins between tables on same sever, projection (select columns), aggregation, upate/delete, order by etc.
    * Query execution is sequential at the moment.
    * Doesn't help with horizontal write scalability

* **Postgres Native Partitioning - Vertical**
    * CREATE TABLE sales (
        id SERIAL,
        region TEXT,
        sale_date DATE,
        amount NUMERIC
      ) PARTITION BY RANGE (sale_date);

* **Citus** is the most popular open-source extension for sharding PostgreSQL. It transforms PostgreSQL into a distributed database by automatically sharding tables across multiple nodes and supports parallel queries. 
  * It is also eventual consistent and used single-phase commit. Doesn't support distributed 2PC.
  * Choose Citus over FDW if Sharding the database. It is production grade. 
  * It provides one logical view- We can write simple SQL, Citus autmatically manage shards, while FDW needs us to write remote connections and joins.
  * High write/read throughput and parallel execution.

### How does Sharding works in Postgres?
  * Some small reference tables can be replicated in all shards to support joins e.g. country table. e.g. SELECT create_reference_table('products');
  * By default Citus supports only hash base sharding, range based sharding is not supported
  
  * **Sharding example - distribute orders table by customer_id**
    * SELECT create_distributed_table('orders', 'customer_id');

  * **Query normally**
    * SELECT * FROM orders WHERE customer_id = 50;
    * Citus automatically routes that query to the worker node holding the shard for customer_id = 50.

### How is region base Shard created in Postgre?
Choose a Distribution Column
Pick a column that represents region (e.g., region_code, country_id, data_center_id).
-- Example: orders table
CREATE TABLE orders (
  id BIGINT,
  region_code TEXT,     -- e.g., 'us-east', 'eu-west'
  customer_id BIGINT,
  amount NUMERIC,
  order_date TIMESTAMP
);

This makes Citus shard your data based on the region.

SELECT create_distributed_table('orders', 'region_code');

sub-partition large regions
CREATE TABLE orders_us_east PARTITION OF orders
  FOR VALUES IN ('us-east');

No automatic geo routing, instead it is based on where clause -  WHERE region_code = 'X'

* **What are the different data types supported by Postgres**?

* **How does Sharding works in PostgreSQL (Postgres)?**
* 
Sharding

* **How does Geo fensing/ Spatial feature works in Postgres?**
Postgres supports spatial through the PostGIS extension.
PostGIS adds extensive spatial data types and functions, making PostgreSQL a popular choice for GIS and geospatial applications.

* **How does simultaneous update works on PostgreSQL?**



To handle millions of web requests, raw PostgreSQL is not enough on its own. You’ll likely need:

✅ 1. Connection Pooling
Use PgBouncer or Pgpool-II to manage thousands of app connections efficiently.

✅ 2. Indexing
Proper indexes (e.g., btree, GIN, GIN/JSONB) are critical for fast lookups and filtering.

✅ 3. Read Replicas
Use replication to scale reads across multiple PostgreSQL nodes.

✅ 4. Caching Layer
Add Redis or Memcached for hot data to reduce DB load.

✅ 5. Partitioning & Sharding
Partition large tables (e.g., by time or region) using native partitioning.

For very large scale, consider sharding (Citus, or manual).



