### What is MongoDB?
* MongoDb is open-source NoSQL document based data store.
* Every document in MongoDB has a primary key called the **_id** field, which uniquely identifies the document. A document can also contain another document as the value of one of its fields— that is known as an **embedded document**. e.g. User and Address in one single JSON object- _{"_id": 1, "name": "Alice", "address": { "city": "New York", "zip": "10001" }}_.
* Mongo also supports **reference collection called- Object collection**. In this approach related data is stored in separate document. e.g. User- > _{ "_id": 1,"name": "Alice","address_id": 101 }_  and Address will be stored separatly-> _{ "_id": 101, "city": "New York", "zip": "10001 }_
* Mongo is a sharded database, useful in high through secnarios. It default provides **strong consistency and partition tolerant**. Default cofiguration of Read and Write through primary node makes it strongly consistent.
* Usually NOSQL DBs are considered are non ACID compliant but **Mongo 4.0 and + are considered as ACID compliant**. previous versions did not have Atomicity.
* Any field in Mongo can be used for querying but index must be created over those used for filters.

****

### How does Mongo cluster works?
* MongoDB uses a **multiple-masters** architecture which has **Multiple Masters + Replica Sets** [Primary + Secondary].
* There is one Controller with replica set (followers) which holds, Meta-data about shards.
* All writes happens through master and data is written to followers (replica set) for high-availability. It has (master + replica set configuration). Controller(config-server) and Shards both has master and replicas.
* Writes always goes in the primary node in each replica set. it writes its OPLOGS, Secondaries replicate the changes through oplog asynchronously.

It has a shard_key as well if sharding is enabled. e.g. region key if partitioned with region etc.ed with region etc.


<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/3351114c-88b7-4dad-8561-a2d260a81d15" />


-> 
Write always goes in the primary node in each replica set. it writes its OPLOGS, Secondaries replicate the changes through oplog asynchronously.
By default Read also goes to primary for strong consistency but that can be changed to secondary for read preferences.
Mongo can handle millions of write requests if it is sharded properly.
Mongo has a config-server that acts as controller, and maintains the meta-data about shards. And Config-server has its own replica set.
Supports hash-based, range-based or zone-based partitioning. 

Cloud managed Mongo and Redis supports auto scaling. On-perm scaling is manual.
Mongo-DB Atlas cloud managed supports auto scaling, on-perm is manual or through script.
Mongo 4.0 and + are considered as ACID compliant. previous versions did not have Atomicity.
Atomicity is supported through collections and Mongo supports multi-document transactions and distributed multi-document transactions .
Mongo 4.2+ has a distributed transaction coordinator or SAGA or 2PC in a distributed environment that supports distributed multi-document transactions.
With this change mogo becomes a Fully ACID compliant, but the trade off of Atomicity is performance. It’s good for small, quick transactions but large transactions may have conflicts so not recommended to use where relations and strong ACID compliance as they are meant for unstructured data.
Mongo schema is more flexible with better querying capabilities, compared to Cassandra. Cassandra has limited querying.
Mongo supports hash-based, range-based and zone-based sharding (geo-based partitioning)
