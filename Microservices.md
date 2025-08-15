### Microservices
* A **microservices** is a small, independent, and self-contained software service that **does one specific business function** and communicates with other services over a network (usually via APIs).

* **Key Characteristics of Microservice**
    * **Single Responsibility** – Each service focuses on one business capability (e.g., "User Management," "Payment Processing").
    * **Independent Deployment** – We should be able to update or roll back one service without touching others.
    * **Loose Coupling** – Each service should work without depending too much on the inner details of other services, so that if one changes internally, others don’t break.
    * **Own Data Storage** – Each service manages its own database to avoid tight coupling at the data layer.
    * **Technology Agnostic** – Services can use different programming languages, databases, or frameworks.
    * **Communication via APIs** – Usually HTTP (REST/GraphQL) or messaging (Kafka, RabbitMQ, gRPC).


### Microservice Design Patterns

