### System Design
* **System Design** is the process of defining the architecture, components, modules, interfaces, and data flow of a software system to meet specific requirements (scalability, reliability, performance, security, etc.). 

### Building Blocks of System Design
* **Clients**
  * Users or devices interacting with the system.
  * Examples: web apps, mobile apps, IoT devices.

* **API Layer**
  * Entry point for client requests.
  * Examples: REST APIs, GraphQL, gRPC.

* **Load Balancers**
  * Distribute incoming requests across multiple servers.
  * Ensures high availability and better performance.

* **Application Servers / Services**
  * The actual logic layer (e.g microservices).
  * Handle business rules, process requests.

* **Databases**
  * Relational DBs (SQL): strong consistency (e.g., PostgreSQL, MySQL).
  * NoSQL DBs: flexible, scalable (e.g., MongoDB, Cassandra, DynamoDB).
  * NewSQL: combines benefits of SQL + NoSQL (e.g., YugabyteDB, CockroachDB).

**Caching**
  * Store frequently accessed data in-memory for faster response.
  * Examples: Redis, Memcached, CDN caches.

* **Message Queues / Streaming**
  * Decouple services with asynchronous communication.
  * Examples: Kafka, RabbitMQ, AWS SQS.

* **Storage Systems**
  * Object storage for large data (S3, GCS).
  * Block storage for low-latency.
  * Distributed file systems (HDFS, Ceph).

* **Observability**
  * Monitoring, logging, tracing.
  * Tools: Prometheus, Grafana, ELK Stack, Jaeger.

* **Security Components**
  * API Gateway, WAF, IAM, TLS, OAuth/JWT.

### Key Elements

* [Application Scaling and Load Balaning](https://github.com/kdwivedi1985/system-design/wiki/Application-Scaling)

* [Database Scaling](https://github.com/kdwivedi1985/system-design/wiki/Database-Scaling)

* [Web Security Issues and Solutions](https://github.com/kdwivedi1985/system-design/wiki/Web-Application-Security-Issues-and-Solutions)

* [Caching Techniques](https://github.com/kdwivedi1985/system-design/wiki/Caching-Techniques)

* [Secret Store / Key Store](https://github.com/kdwivedi1985/system-design/wiki/Secret-Store-or-Key-Store)


### Types of System Design

* **High-Level Design (HLD)**: Focuses on architecture & components. e.g. Using microservices with Kafka and Redis cache.

* **Low-Level Design (LLD)**: Focuses on detailed implementation. e.g How many end-points the service will have, DB schema etc.

----

- [System Design Problems and Solutions](https://github.com/kdwivedi1985/system-design/wiki/Common-System-Design-Problems-and-Solutions)

- [Design Problems](https://github.com/kdwivedi1985/system-design/wiki/Design-Problems)