### Database scaling 
* Database scaling is the process of improving a database system’s ability to handle increasing loads — in terms of queries, connections, transactions, and data size while maintaining performance and availability.

* Database scaling is needed to handled following secenerios:
   * Handle growing traffic or data volume
   * Maintain low query latency
   * Improve write throughput
   * Support global users efficiently
   * Ensure resilience and availability

* **Types of Scaling** :
   * **Vertical Scaling (Scale Up)**:
       * Add more CPU, RAM, or faster disks to a single database server.
       * Easy to implement, no data sharding, but single point of failure.

   * **Horizontal Scaling (Scale Out)**:
       * Distribute data or queries across multiple nodes or replicas. It can be achieved by Sharding.
       * Scales beyond single-machine limits, improves fault tolerance.

       * **Horizontal Scaling Strategies**:
           * **Read Replicas (Read Scaling)**:
               * Create replica nodes that sync with a primary (master) database.
               * Read traffic is distributed to replicas, writes go to the primary.
               * e.g. MySQL Replication, PostgreSQL Streaming Replication, Aurora Replicas

           * **Database Sharding (Write Scaling)**:
               * Split data across multiple shards (databases), each responsible for a subset of data.
               * Can shard by customer ID, region, or hash of primary key.
               
           * **Partitioning (Logical Division within DB)**:
               * Split tables into partitions within a single database instance.
               * Improves performance and maintenance
 
           * **Distributed Databases**:
               * Use databases that natively support horizontal scaling and replication.
               * e.g. **NoSQL**: Cassandra, MongoDB, DynamoDB
                      **NewSQL**: CockroachDB, Google Spanner

* **What is Hotspot/Celebrity problem?** : 
   * Hotspot issue is also known as Celebrity Problem. If any data is fetched more than other and separate partition can be used for that.

* **Cold Start** : Initial built up of cache. Use simulated requests to build the cache.

* **Hot Standby** : Fully Active, mirrors the primary DB and ready to take the load in event of failure Already serving. E.g. Sharding. 

* **Cold Standby** : Inactive backup. DB Backup to tape or S3. Which will take few mins to hours to standup the DB

* **Warm Standby** : Active Backup with reduced capacity. Replicate the data simultaneously. E.g. Read DB. It will be ready to take primary load whenever needed. Load balancer can be set at DNS level.

* **Durability** : Continued persistence of data
