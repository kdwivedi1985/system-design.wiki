### Relational Database (RDBMS)- MySQL, PostgreSQL, Oracle
* ACID Complaint
* Use when schema is fixed, Referential Integrity and Constraints are need.
* Supports complex querying
 * **Use-cases**: Banking and Finance, Ecommerce orders, payment transactions etc.

### Key-Value Store - Redis, Memcache, DynamoDB
* Key-Value stores are No-SQL databases, used for fast retrieval of data. Usually stores data as String.
* **No Schema, No querying and indexing on data**
 * **Use-case**: Caching, session storage, Real-time analytics etc.

### Document DB - MongoDB, CouchDB
* It is No-SQL DB with flexible schema. Information is typically stored in JSON, BSON and XML.
* Designed for high read/write.
* **Semi structured Schema, supports querying and indexing on data.**
 * **Use-case**: Product Catalog, User Profile, Comments, real-time analytics etc. 

### Wide Column DB - Cassandra, DynamoDB
* It is another type of NoSQL DB which has rows and columns but each row may have different columns. Used for storing and querying large amount of data.
* Support extremly-high read/write requests.
 * **Use-case**: Web analytics (Click-stream data), Inventory updates etc.. 

### Text Search - Solr, Elastic Cache
* Use for fast retrieval of text data 
 * **Use-case**: text search- product name, description etc., log analysis, google search etc.

### In-Memory - Redis, Memcache
* Temporary storage for fast data retrieval.
 * **Use-case**: Cache frequently used data- leaderboards, frequently retrieved products etc.

### Spatial - Redis, PostgreSQL, Oracle Spatial
* Designed for storing, analyzing and easily retrieving geographical data (coordinates, location etc.)
 * **Use-case**: Uber, Search restaurants near me

### Time-Series DB - InfluxDB, Prometheus, Graphite, TimescalDB, OpenTSDB
* Specialized in storing, retrieving and analyzing timestamp based data.
* Time-based partitioning, Primary index on time eables fast storage and retrieval based on timestamp.
* Handles continuous writes from thousands from resources.
 * **Use-case**: Monitoring and Observability (Logs ect.), IOT and Sensor data, financial trading platform

### Vector DB- FAISS, PineCone,
### Ledger Database - Amazon QLDB (Quantum Ledger),MS SQL Server Ledger, Ethereum (a block chain DB)
* Specialized in blockchain transactions.
* Each transaction is immutable and uses append-only mode which means every change is recorded as new entry and preserves the full audit-trail.
* Transactions are cryptographically hashed to prevent tempering. 
 * **Use-case**: Banking (transactions, balances etc.), supply-chain, healthcare, regulatory compliance, blockchain etc.

### Blob/Object Storage- S3, Azure Blob Storage, HDFS
* Can store large amount of unstructured data e.g. Documents, media (Images, audio, video) and other content(vmware, db backup as blobs" (Binary Large Objects).
* **Types of Blob Storage**
  * **Block Blobs**: Efficiently stores large files into chunks and supports parallel update/uploads. e.g. document, images, media, backups.
  * **Append Blobs**: Optimized for data needs to be appended frequently. e.g. logging, audit-trails etc.
  * **Page Blobs**: Stores random access files for read/write. Page blobs are collection of 512 byte pages. Used in Azure Blob Storage. e.g. Your VM is backed by disc in Azure Storage which is stored as page blobs. If you want to install any software, VM writes that to a specific **offset** corresponding to those changes.




### Graph DB
### Embedded DB
### Object-Oriented
### Hierarchical

### Columnar Databases

