### Microservices
* A **microservices** is a small, independent, and self-contained software service that **does one specific business function** and communicates with other services over a network (usually via APIs).

* **Key Characteristics of Microservice**
    * **Single Responsibility** – Each service focuses on one business capability (e.g., "User Management," "Payment Processing").
    * **Independent Deployment** – We should be able to update or roll back one service without touching others.
    * **Loose Coupling** – Each service should work without depending too much on the inner details of other services, so that if one changes internally, others don’t break.
    * **Own Data Storage** – Each service manages its own database to avoid tight coupling at the data layer.
    * **Technology Agnostic** – Services can use different programming languages, databases, or frameworks.
    * **Communication via APIs** – Usually HTTP (REST/GraphQL) or messaging (Kafka, RabbitMQ, gRPC).

### How to start with Microservice?

<img width="1100" height="450" alt="AD_4nXcNlZx1vw0WiVPnPmiIISO1-5aBwAsrzpDHSF1XUycyiXeDGv1lRKog-QC5bnI_rvMCWj5O9UOmEQeYslunH_4O3miUI6rBdA_-q-y5dUXCHfRw88eWwD9b" src="https://github.com/user-attachments/assets/120bf724-2c38-4647-8248-cbaa5d725749" />

* Starting Point for Designing microservice are
   * Functional Requirements
   * Wireframes
* Understand the requirement and follow the steps below: 
   * Define operations
   * Define Subdomains
   * Design Services and Operations- For each operation group subdomains into services and design operation collaboration
   * Evaluate
   * Refactor

### How to design Distributed Operations
* Implementing distributed operations is one of biggest challenge with Microservices. Distributed operations span multiple services. This is especially challenging since each service has its own database. 
* The **solution** is to use the **service collaboration patterns**, which implement distributed operations as a series of local transactions:
  * **Command Patterns**- Changes in data (Create/Update/ Delete)
      * **Saga** which implements a distributed command as a series of local transactions.
      * **Command-side replica** which replicas read-only data to the service that implements a command.
  * **Query Pattern**- Fetches the Data
      * **API composition** which implements a distributed query as a series of local queries
      * **Command Query Responsibility Segregation (CQRS)** which implements a distributed query as a series of local queries

<img width="1000" height="500" alt="AD_4nXfehLLVpgmSShAL4skyJa1kfUx-ChAHvGXgdXeAYj31Zc5NcAEAyWobHHLeOG7WiISBKiTBCwp28KjGq-eQ_nXnVR6OMBIQGGnnqT-7d0tk_r9w2jfdDqtu" src="https://github.com/user-attachments/assets/2f9ac4d9-2f60-47c5-95bf-2713ac550ac2" />


### SAGA Pattern
* **A Saga is a sequence of local transactions in different services**. It helps to implement transactions that span services.

* In a monolith, a single database transaction (BEGIN → COMMIT) can ensure ACID properties across multiple operations, but in microservices,
Each service owns its own database and a single business process (e.g., Place Order) often touches multiple services and we can’t use a single transaction across databases. e.g. Place order may touch Inventory, credit limit and Payment services.

* 2PC(2Phase commit) is transaction involving multiple tables in one DB. Either it makes changes to all or rollback the complete transaction. 2PC is not possible in microservices and **that's where SAGA helps to maintain the consistency across services**.

<img width="779" height="465" alt="AD_4nXf8zS6XICUNoaH7KjthyaeIksP-X7wCAoY_GN2npvbXSGaAVi2A2kTBhYO5p-oJzO5UaS1c3Y0cwlE3GSCQwB9GcomT71hsxbPixzRCegNeHb92MfUWjHxC" src="https://github.com/user-attachments/assets/f0eed3d4-b89a-4e9f-9109-213ad4a21d39" />

**Solution to achieve consistency in microservices** - Implement business transaction (Operation) that spans multiple services as a saga. A saga is a sequence of local transactions so, **Each local transaction updates the database and publishes a message or event to trigger the next local transaction** in the saga. If a local transaction fails because it violates a business rule then the saga **executes a series of compensating transactions that undo the changes** that were made by the preceding local transactions.

There are **two ways to implement SAGA**: **_Orchestration_** and **_Choreography_**.
  * **Orchestration (Central controller)**: A single orchestrator (process manager) directs the workflow, telling each microservice what to do and when to do it. Services don’t talk to each other directly — they only respond to commands from the orchestrator. **e.g.**
       * _Orchestrator tells Order Service → create order_
       * _Then tells Payment Service → reserve money_
       * _Then tells Inventory Service → deduct stock_
       * _Then tells Shipping Service → arrange shipment_
    * **If Payment fails, the orchestrator instructs services to roll back (compensating actions)**.
    * It is used for complex, **step-by-step** business processes where **strict ordering or reliability** is needed. **It is easier debugging and observability but has single point of failure**.

      
  * **Choreography (Event-based)**: It is **event-driven, loosely coupled and scalable** due to decentralized control. There is **no central controller**. Services communicate through events and each service listens for events and publishes its own when done. **e.g.** 
       * _Order Service → create order → publish OrderCreated_
       * _Payment Service → reserve money → publish PaymentCompleted_
       * _Inventory Service → reduce stock → publish InventoryUpdated_
       * _Shipping Service → arrange shipment → publish OrderShipped_
    * **If something fails (e.g., Payment fails), compensating actions are triggered**:
       * _Payment Service → refund_
       * _Order Service → cancel order_
    * It is used for highly decoupled, asynchronous business flows which favors flexibility and adaptability. It is harder to debug and monitor, as control flow is distributed.

<img width="1000" height="500" alt="Orchestration-VS-Choreography-1600x800" src="https://github.com/user-attachments/assets/7469c4f2-7239-4fad-9eb8-d80a4fe2a111" />


**Orchestration vs Choreography**

**Aspect** | **Orchestration** | **Choreography**
-- | -- | --
**Control** | Centralized via orchestrator | Decentralized, event-driven
**Error Handling** | Managed centrally | Distributed, more complex
**Scalability** | Limited | More scalable
**Debugging** | Easier and centralized | More difficult and distributed
**Flexibility** | Less flexible | Highly flexible

### Command Side Replica
* A Command Side Replica is a **local, read-optimized copy of state maintained by the Command Side** in CQRS/Event Sourcing systems, so that command handlers can quickly validate and process new commands without reprocessing all past events every time. **e.g.**
  * We have Product Service, Price Service and Order Service.
  * In general without CQRS, If client send placeOrder request, It goes to Order Service (Command Side), and which needs product details (stock, price) and calls respective services.
  * With CQRS, instead of calling Product/Price synchronously at order time, the Order Service maintains its own replica of necessary data (subset, not full DB).
     * Product Service emits events when product data changes e.g. ProductCreated, ProductUpdated, StockChanged.
     * Price Service emits events e.g. PriceUpdated, DiscountApplied.
     * Order Service subscribes to above events and builds replica.
     * Now, Order Service can read data from local database for validation.
<img width="750" height="400" alt="image" src="https://github.com/user-attachments/assets/3e8270ba-77f9-4295-8f12-7d1699c37390" />


### API Composition
* It enables **combining responses from multiple services into a single, unified API response** called Composer (Aggregator). This pattern addresses the challenge where a client needs information that resides in several microservices.
* Instead of the client making separate calls to each microservice, it sends one request to a composition layer—usually an API Gateway or a dedicated API composer service.

￼
<img width="474" height="320" alt="Provider Service A" src="https://github.com/user-attachments/assets/0ccb1a76-7e40-4100-a4ee-21095dc45358" />

### Command Query Responsibility Segregation (CQRS)
* CQRS is an architectural pattern used in microservices to separate reads from writes for better scalability, performance, and maintainability.
* CQRS splits CRUD operations into two different models:
  * **Command Side** (Write model) → Handles requests that change state. e.g. create, update, or delete operations
  * **Query Side** (Read model) → Handles requests that read state. e.g. select

### Microservice Design Patterns

* Service Communication Patterns


Pattern | Purpose | Example
-- | -- | --
API Gateway | Single entry point for all client requests; handles routing, authentication, load balancing, rate limiting | Netflix Zuul, NGINX, Kong
Service Mesh | Manages service-to-service communication with features like mTLS, retries, and observability | Istio, Linkerd
Backend for Frontend (BFF) | Tailor APIs for specific clients (web, mobile, IoT) to avoid over-fetching/under-fetching | Separate mobile API and web API layers
Aggregator | One service calls multiple other services and aggregates results for the client | Composite services
Chained or Chain of Responsibility | Sequential calls from one service to another until processing is complete | Order → Payment → Shipping



**Data Management Patterns**

Pattern | Purpose | Example
-- | -- | --
Database per Service | Each service owns its own database to ensure loose coupling | User service → PostgreSQL, Order service → MongoDB
Shared Database (anti-pattern if misused) | Multiple services share a DB (quick but tightly coupled) | Not recommended for large-scale systems
Saga Pattern | Manage distributed transactions using events or orchestration | Booking system: reserve hotel → reserve flight → confirm payment
CQRS (Command Query Responsibility Segregation) | Separate read and write models for performance and scalability | Writes go to one model, reads from optimized views
Event Sourcing | Persist state as a sequence of events rather than overwriting data | Banking ledger storing "transactions" instead of just "balance"


**Resilience & Reliability Patterns**

Pattern | Purpose | Example
-- | -- | --
Circuit Breaker | Stop calls to a failing service to prevent cascading failures | Hystrix, Resilience4j
Retry | Automatically retry failed requests | Retry with exponential backoff
Bulkhead | Isolate resources per service/component to limit failure scope | Separate thread pools for each dependency
Failover | Switch to a backup service if the primary fails | DNS-level or application-level failover
Timeouts | Define maximum wait time for responses | HTTP client timeout configs



**Deployment & Evolution Patterns**

Pattern | Purpose | Example
-- | -- | --
Strangler Fig | Gradually replace parts of a monolith with microservices | New microservice handles some requests while monolith handles others
Sidecar | Deploy helper services alongside main service for logging, proxying, monitoring | Envoy sidecar in Istio
Service Discovery | Automatically locate services at runtime | Consul, Eureka
Blue-Green Deployment | Two identical environments; switch traffic between them for zero downtime | Blue = live, Green = idle (and vice versa)
Canary Release | Deploy new version to a small subset of users first | 10% users get new API version

￼
**Observability & Monitoring Patterns**

Pattern | Purpose | Example
-- | -- | --
Log Aggregation | Centralize logs from all services | ELK Stack, Splunk
Distributed Tracing | Track requests across services | Jaeger, Zipkin
Health Check API | Endpoints to report service health | /healthz endpoint in Kubernetes



Decomposition Patterns
By Business Capability
Decompose services by stable, meaningful business functionalities aligned with the organization’s structure.

By Subdomain (using Domain-Driven Design)
Break down complex domains into bounded contexts and model microservices around subdomains for better alignment with business logic and scalability.