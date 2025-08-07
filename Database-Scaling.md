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

 

* **Hotspot** : Celebrity Problem. If any data is fetched more than other and separate partition can be used for that.

* **Cold Start** : Initial built up of cache. Use simulated requests to build the cache.

* **Hot Standby** : Fully Active, mirrors the primary DB and ready to take the load in event of failure Already serving. E.g. Sharding. 

* **Cold Standby** : Inactive backup. DB Backup to tape or S3. Which will take few mins to hours to standup the DB

* **Warm Standby** : Active Backup with reduced capacity. Replicate the data simultaneously. E.g. Read DB. It will be ready to take primary load whenever needed. Load balancer can be set at DNS level.

* **Durability** : Continued persistence of data
