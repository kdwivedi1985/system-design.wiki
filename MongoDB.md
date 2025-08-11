### What is MongoDB?
* MongoDb is open-source NoSQL document based data store.
* Every document in MongoDB has a primary key called the **_id** field, which uniquely identifies the document. A document can also contain another document as the value of one of its fields— that is known as an **embedded document**. e.g. User and Address in one single JSON object- _{"_id": 1, "name": "Alice", "address": { "city": "New York", "zip": "10001" }}_.
* Mongo also supports **reference collection called- Object collection**. In this approach related data is stored in separate document. e.g. User- > _{ "_id": 1,"name": "Alice","address_id": 101 }_  and Address will be stored separatly-> _{ "_id": 101, "city": "New York", "zip": "10001 }_
* Mongo is a sharded database, useful in high through secnarios. It default provides **strong consistency and partition tolerant**. Default cofiguration of Read and Write through primary node makes it strongly consistent.
* Usually NOSQL DBs are considered are non ACID compliant but **Mongo 4.0 and + are considered as ACID compliant**. previous versions did not have Atomicity.
* Any field in Mongo can be used for querying but index must be created over those used for filters.
* MongoDB stores data in a binary JSON format called **BSON (Binary JSON)**. It is a binary-encoded serialization of JSON-like documents. It supports data types like (e.g., Date, Binary, Decimal128, ObjectId etc.). BSON helps in be efficiently in storing and traversing the document.
****

### Why MongoDB is not considered as highly-available?
* In Mongo, only one node is selected as primary taking the write operations.
* MongoDB may become unavailable for few seconds during leader section when primary is down.
* It prioritizes consistency over availability during network partition: If **majority of your replicas (secondary node) are not reachable**, primary node will stop taking the request to maintain consistency. 

****

### How does Mongo cluster works?
* MongoDB uses a **multiple-master architecture with replica set**. which means **Multiple Masters + followers** [Primary + Secondary].
* Replica set is formed at both controller(config-server) and shared level. It means Controller(config-server) and Shards both has master and followers.
* Mongo has a config-server that acts as controller, and maintains the meta-data about shards. And Config-server has its own replica set.
Supports **hash-based, range-based or zone-based partitioning**. 
* All writes happens through master and data is written to followers for high-availability. 
* In a MongoDB replica set, all writes go to the primary node. The primary records the operations in a special collection called the **oplog (operations log)**. Secondary nodes replicate data by reading the oplog and applying those changes **asynchronously**.
* By default Read also goes to primary for strong consistency but that can be changed to secondary for read preferences.
* Mongo can handle millions of write requests if it is sharded properly.
* If sharding is enabled in MongoDB, each collection must have a shard key— a field (or compound of fields) used to determine how data is distributed across shards. e.g., you might use a **region** field as the shard key to partition data by region."


<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/3351114c-88b7-4dad-8561-a2d260a81d15" />


****

#### Is Mongo ACID compliant?
* Mongo 4.2+ has a distributed transaction coordinator or SAGA or **2PC in a distributed environment** that supports distributed multi-document transactions.
* **Atomicity** is supported through collections and Mongo supports multi-document transactions and distributed multi-document transactions.
With this change mogo becomes a **Fully ACID compliant**, but the **trade off of Atomicity is performance**. It’s good for small, quick transactions but large transactions may have conflicts so not recommended to use where relations and strong ACID compliance as they are meant for unstructured data.
* Mongo-DB Atlas cloud managed supports auto scaling in cloud, on-perm is manual or through script.

****

### MongoDB Capability
* Mongo supports **hash-based, range-based and zone-based sharding (geo-based partitioning)**.
* Mongo schema is more flexible with better querying capabilities, compared to Cassandra. Cassandra has limited querying.

****