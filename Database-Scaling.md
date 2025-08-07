* **Hotspot** : Celebrity Problem. If any data is fetched more than other and separate partition can be used for that.

* **Cold Start** : Initial built up of cache. Use simulated requests to build the cache.

Hot Stand By – Fully Active, mirrors the primary DB and ready to take the load in event of failure Already serving. E.g. Sharding. 

Cold Stand By – Inactive backup. DB Backup to tape or S3. Which will take few mins to hours to standup the DB

Warm Stand By – Active Backup with reduced capacity. Replicate the data simultaneously. E.g. Read DB. It will be ready to take primary load whenever needed. Load balancer can be set at DNS level.

Availability- System up time. Minimal interruption. 

Durability- Continued persistence of data

Reliability- Probability of the system to work as expected

Resiliency- Ability to self-heal or over come from failure, outage or security incident. Overcome from disruption.

Fault Tolerance – Similar to availability but goes step forward and guarantees zero downtime. Quite expensive to maintain. It involves running active-active copies

