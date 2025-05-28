### RabbitMQ and it's usage
* It is open-source lightweight, easy-to-manage message broker for general-purpose messaging or microservices integration.
* Supports Advanced Message Queuing Protocol (AMQP) by default, along with STOMP and MQTT.
* Used specially in moderate throughput is needed, no long-term message retention required.
* **Use-cases**: 
   * Asynchronous Messaging
   * Load Balancing/Parallel processing -distributes the tasks among consumers
   * Task Distribution- Distribute heavy background processes among workers

How does RabbitMQ works?

![image](https://github.com/user-attachments/assets/c4278a43-52d1-4de7-91c5-fb4696428ec0)

What is RabbitMQ cluster and how does that works?

![image](https://github.com/user-attachments/assets/5b2c71b1-5f7d-461a-8cfc-36f43b1270b4)

### How RabbitMQ is different from Kafka?
* Kafka is used for high-throughput(millions of writes per sec) while RabbitMQ is for low or moderate load.
* Kafka retains the messages for configured time, but RabbitMQ doesn't.
* Kafka is pull based by RabbitMQ is push. RabbitMQ pushes data to consumers.
* Kafka only supports TCP while RabbitMQ supports multiple protocols.
* Kafka is good for streaming, real-time analytics, log aggregation etc, while RabbitMQ is for transactional systems, job queues, and microservices.

