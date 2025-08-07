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
   * The Hotspot (also known as the Celebrity Problem) is a classic scalability and load distribution issue that often arises in system design. It occurs when one particular key, resource, or partition receives disproportionately high traffic or access, leading to performance bottlenecks, resource exhaustion, or system instability. e.g.
      * Caching- One key (homepage) is requested by millions of users.
      * All writes go to one shard (e.g., shard 0 for users A–F).
      * A single partition or range receives the majority of reads/writes.
      * A celebrity profile receives 1M likes while others get very few.
      * Everyone updates the top score entry at once.
   *  **It can be fixed by** - 
      * **Key randomization** (Instead of caching key homepage, use homepage:v1, homepage:v2), 
      * **Replication** (replicate to multiple node), 
      * **Hashing, CDN, rate limiting, batching** etc.

* **What is Cold Start Problem?** : 
  * A **cold start** happens when a system or component receives a request but needs to initialize, load, or warm up before it can serve the request — leading to higher latency or temporary unavailability.
  Initial built up of cache. Use simulated requests to build the cache.

* **Hot Standby** : Fully Active, mirrors the primary DB and ready to take the load in event of failure Already serving. E.g. Sharding. 

* **Cold Standby** : Inactive backup. DB Backup to tape or S3. Which will take few mins to hours to standup the DB

* **Warm Standby** : Active Backup with reduced capacity. Replicate the data simultaneously. E.g. Read DB. It will be ready to take primary load whenever needed. Load balancer can be set at DNS level.

* **Durability** : Continued persistence of data
