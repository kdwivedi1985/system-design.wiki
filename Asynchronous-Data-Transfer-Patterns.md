**One-to-One/ Point-to-Point**
* Producer sends data to a queue, and consumer reads data from queue in order it was received (FIFO). (Amazon SQS, RabbitMQ)

**One-to-Many/ Many-to-Many**
* Publish/Subscribe (Pub/Sub) - Use Kafka
* Fanout - Use Kafka

**Batch Processing**
* Job Scheduling/ Workflow Orchestration - Use Custom logic or Snaplogic, Dell Boomi, mulesoft etc for workflow orchestration.



**Different Terminologies used by different integration platforms. Here are few common once:**

* **Enterprise Service Bus:**
  * ESB acts a bus, which transports data between system. It facilitates real-time data exchange between systems within org. It enables SOA (Service Oriented Architecture). Acts as bridge with different communication protocols eb. SOAP-to-REST etc. (ETL is for async transfer)
Used in Mulesoft. It is central backbone for integration between systems.
  * **Usecase - If multiple communication protocols are used.**

* **Message Broker**
   * A message broker is an architecture pattern facilitates communication and data exchange between different parts of a distributed systems or services. It acts as an intermediary, receives messages, validates, transforms, routes and delivers reliably between 
producer and one or more consumers asynchronously.
Used in Kafka, RabbitMQ, ActiveMQ. It is like Hub-and-Spoke. Acts as central hub which routes messages between producers and consumers.
   * **Usecase- Simple decoupling, event distribution or queuing.**


Kafka
RabbitMQ