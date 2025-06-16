

* is a distributed NoSQL database that stores data across the nodes.

* How does cassandra supports wide column?
* It is a 
wide-column DB, similar to Dynamodb. Wide column DBs have rows and columns but 
each row may have different columns. It is not relational like SQL. query can be formed on partition+cluster key, not all the columns.Two rows which don't have the same rows can&rsquo;t be queried. Even if two columns are the same, only columns which are indexed can be used for querying.</span></p>Or data can be filtered based on the partition key. e.g. orderid.
* Partition key- order_id
  * Primary Key index.
    * PRIMARY KEY ((order_id), item_id)
  * Index- Use for applications that require fast read and write speeds. It is considered </span>
eventually-consistent as reads and writes both can happen on any node.
It is masterless
. All nodes are considered as slaves, it doesn;t mean all data is replicated to all nodes.
There is a Replication Factor (RF), based on RF value data that will be replicated to a number of nodes. e.g. RF=3, means 3 replicas. so data will have 3 replicas for high availability.
All nodes communicate with each other and maintain the partition details about all the nodes.An incoming request can go to any node. That node acts as coordinator. It will figure out which node data needs to be replicated based on the partition key, and send requests to all those nodes. Coordinator replicates data to all the nodes. No peer-peer sync.In the following example coordinator 59 is relocating the data to node 0, 83 and 67.

<img width="1235" alt="image" src="https://github.com/user-attachments/assets/42bb2ecf-a2d2-43ba-a2fd-c88285de8522" />
<img width="1539" alt="image" src="https://github.com/user-attachments/assets/b11f80dc-639c-4abd-9412-33a1d0d24fe6" />


Cassandra has different 
consistency levels (e.g., 
QUORUM, ALL, ONE,Two,Any), it waits for those many replicas to acknowledge read/write before it is considered as successful.
By Default - OneAll- can make cassandra strongly consistent.
Quorum- Majority of replicas How is the partition key generated and mapped to a node?Primary key of the table is used to define the partition key. Cassandra hases the partition key to find the token value to map it with a replica.assandra stores all the meta-data, nodes and token/partition mapping in memtable(in-memory) and also in disc in System Tables (SSTable). Each node maintains the meta-data (memtable and SSTable) for all nodes.<img alt="Diagram showing data simultaneously moving to Commit log and Memtable. The Memtable is periodically flushed to SSTable for storage." src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdSKTpGvSnuq4mXYuVsqF_zsW_DWcymhdDDdfOfW6QSTH7b86OX6V7uUt_P-rdZMmfxhKfKEDz_QDeluIcFLdOe3aO5Me-Qu7PZvI1UgV33BHBKYigflHs8MD2KJ27P-0TLNneZQxebuOi6aWXekow?key=Nu61AiI-Bx2Sw37FWfszlA" width="625" height="212" style="margin-left:0px;margin-top:0px;" />Cassandra supports auto-scaling using - Kubernetes with the Cass-Operator (DataStax) or K8ssandra.Rebalancing needs to be done manually if node is added or removed.Mongo and Cassandra supports regional clusters and needs to be created manuallyRedis doesn&rsquo;t have any regional clusters.Cassandra doesn&rsquo;t support custom Sharding like Mongo. Cassandra supports only one type of automatic, hash-based sharding, controlled by the partition key and consistent hashing.Zone-aware sharding can be achieved by Active-Active, Multi-Region Clusters:Deploy Cassandra clusters in each major region (e.g., US, EU, APAC) using the NetworkTopologyStrategy. This allows each region to have its own set of nodes and replicas, providing low-latency access for local users and resilience in case of regional failures.CREATE KEYSPACE orders WITH REPLICATION = {: 'NetworkTopologyStrategy'
'US-East': 3,'EU-West': 3};Each write is replicated to 3 nodes in US-East and 3 nodes in EU-WestIf a whole region (e.g., US-East) goes down, EU-West can still serve requests. This provides resilience and high-availability and local read/writes.It reads/writes to the local DB and behind the seen data will be replicated. QUORUM will only check for local replicas.

****

### How can wide columns be supports? 
Cassandra achieves per-row column flexibility by storing each row as a map of columns, allowing columns to be added or omitted dynamically.
The row key (e.g., user_id) identifies the row.

Rows as Maps and Columns as Key-Value Pairs.

### Indexing 
Primary Indexing:
The partition key is always indexed, and lookups using the partition key are the fastest and most efficient.

Secondary Indexing (2i):
Allows you to create indexes on non-partition columns, including clustering columns, static columns, and collection types (lists, sets, maps). These indexes are stored in separate, hidden tables (column families) on each node. After creating an index, you can query using that column, but the performance is best when used in conjunction with the partition key. Secondary indexes are local to each node and not globally distributed, so queries may need to contact all nodes, which can impact performance for high-cardinality columns or large clusters.

Storage-Attached Indexing (SAI):
SAI is a newer, more flexible indexing method that attaches index data directly to SSTables, supporting a wide range of data types and enabling efficient queries on non-partition columns.

****

Feature | MongoDB | Cassandra | Relational DB (SQL)
-- | -- | -- | --
Data Model | Document (JSON/BSON) | Wide-column (rows with dynamic columns) | Relational (tables with fixed schema)
Schema | Flexible / schema-less | Flexible per row family | Strict schema (tables, columns)
Primary Use Case | Operational apps with nested or semi-structured data | Write-heavy, high-availability systems | Transactional apps needing strong consistency
Joins | Not supported (use embedding or $lookup) | Not supported | Fully supported
Query Language | MongoDB Query Language (MQL) | CQL (Cassandra Query Language) | SQL (Structured Query Language)
Write Consistency | Tunable (eventual by default) | Eventual by default (tunable) | Strong (ACID)
Read Consistency | Tunable | Eventual by default (tunable) | Strong (unless configured otherwise)
Horizontal Scaling | Native sharding | Excellent (built-in, masterless) | Difficult (usually vertical scale)
Performance Goal | Balanced read/write | Write-optimized | Read-optimized with consistent writes
Indexing | Rich secondary indexing | Limited indexing support | Rich indexing support
Best For | Product catalogs, CMS, analytics | IoT, messaging, logging, real-time big data | Financial, ecommerce, ERP, CRM

</div><br /></b>
