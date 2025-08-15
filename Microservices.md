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

<img width="1200" height="500" alt="AD_4nXcNlZx1vw0WiVPnPmiIISO1-5aBwAsrzpDHSF1XUycyiXeDGv1lRKog-QC5bnI_rvMCWj5O9UOmEQeYslunH_4O3miUI6rBdA_-q-y5dUXCHfRw88eWwD9b" src="https://github.com/user-attachments/assets/120bf724-2c38-4647-8248-cbaa5d725749" />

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
  * **Query Pattern**- Fetches the Data

* **There are four service collaboration patterns**:
    * **Saga** which implements a distributed command as a series of local transactions.
    * **Command-side replica** which replicas read-only data to the service that implements a command.
    * **API composition** which implements a distributed query as a series of local queries
    * **Command Query Responsibility Segregation (CQRS)** which implements a distributed query as a series of local queries

<img width="1200" height="500" alt="AD_4nXfehLLVpgmSShAL4skyJa1kfUx-ChAHvGXgdXeAYj31Zc5NcAEAyWobHHLeOG7WiISBKiTBCwp28KjGq-eQ_nXnVR6OMBIQGGnnqT-7d0tk_r9w2jfdDqtu" src="https://github.com/user-attachments/assets/2f9ac4d9-2f60-47c5-95bf-2713ac550ac2" />



### Microservice Design Patterns

￼
