### What is MongoDB?
* MongoDb is open-source NoSQL document based data store.
* Every document in MongoDB has a primary key called the **_id** field, which uniquely identifies the document. A document can also contain another document as the value of one of its fields— that is known as an **embedded document**. e.g. User and Address in one single JSON object- {"_id": 1, "name": "Alice", "address": { "city": "New York", "zip": "10001" }}.
* Mongo also supports reference collection called- Object collection. In this approach related data is stored in separate document. e.g. User- { "_id": 1,"name": "Alice","address_id": 101 }  and Address will be stored separatly- { "_id": 101, "city": "New York", "zip": "10001 }
* Mongo is a sharded database, useful in high through secnarios. It default provides **strong consistency and partition tolerant**. Default cofiguration of Read and Write through primary node makes it strongly consistent.
* 
* Mongo 4.0 and + are considered as ACID compliant. previous versions did not have Atomicity.


Mongo 4.0 and + are considered as ACID compliant. previous versions did not have Atomicity.

* Objects can be stored in separate docs- order/orderentry. - called Referencial Doc.
Any field can be used for querying but index must be created over those used for filters.
It has a shard_key as well if sharding is enabled. e.g. region key if partitioned with region etc.
MongoDB uses a similar approach like multiple masters and slaves like Redis with little difference. It has (master + replica set) 

<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/3351114c-88b7-4dad-8561-a2d260a81d15" />


-> Multiple Masters + Replica Sets [Primary + Secondary]
-> Writing happens through Primary. Replica set is used for high-availability.
MongoDB uses multiple primaries (across shards) and secondaries within each replica set.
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
