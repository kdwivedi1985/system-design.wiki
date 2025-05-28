### RabbitMQ and it's usage
* It is open-source lightweight, easy-to-manage message broker for general-purpose messaging or microservices integration.
* Supports Advanced Message Queuing Protocol (AMQP) by default, along with STOMP and MQTT.
* Used specially in moderate throughput is needed, no long-term message retention required.
* **Use-cases**: 
   * Asynchronous Messaging
   * Load Balancing/Parallel processing -distributes the tasks among consumers
   * Task Distribution- Distribute heavy background processes among workers

### What are different components of RabbitMQ?
* **Producer**: An application that sends messages to RabbitMQ.
* **Consumer**: An application that receives messages from RabbitMQ.
* **Broker**: The central RabbitMQ server that manages message routing, storage, and delivery.
* **Exchange**: Receives messages from producers and routes them to queues based on rules (bindings and routing keys).
* **Queue**: Buffers messages until they are consumed.
* **Binding**: The relationship between an exchange and a queue, defining how messages should be routed.
* **Channel**: A lightweight, virtual connection within a TCP connection, used for publishing and consuming messages.
* **Virtual Host (vhost)**: Provides logical separation for multi-tenant environments, allowing isolation of users, queues, and exchanges within the same broker instance.
   * Each RabbitMQ broker can host multiple virtual hosts (vhosts), and each vhost can contain its own set of exchanges, queues, bindings, and user permissions. e.g. There may be separate vhost for Dev, SIT, UAT on same cluster and each client must know the the which vhost they are connecting to.

How does RabbitMQ works?

![image](https://github.com/user-attachments/assets/4a34c4fe-7f63-44ee-a28b-c77fac8b435e)


What is RabbitMQ cluster and how does that works?

![image](https://github.com/user-attachments/assets/031463b4-ffb6-431a-9c2e-9ab253088b09)


### How RabbitMQ is different from Kafka?
* Kafka is used for high-throughput(millions of writes per sec) while RabbitMQ is for low or moderate load.
* Kafka retains the messages for configured time, but RabbitMQ doesn't.
* Kafka is pull based by RabbitMQ is push. RabbitMQ pushes data to consumers.
* Kafka only supports TCP while RabbitMQ supports multiple protocols.
* Kafka is good for streaming, real-time analytics, log aggregation etc, while RabbitMQ is for transactional systems, job queues, and microservices.

