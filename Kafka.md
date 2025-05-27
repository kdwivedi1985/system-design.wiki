### Kafka and It's usage:
* Kafka is open-source distributed event streaming platform.
* It provides durability and reliability as long as you want.
* Used for real-time data pipeline, streaming, messaging, website activity tracking, Metrics and Logging(aggregate and process logs and metrics from distributed systems).

* #### What is event Streaming?
  * Event streaming is capturing data in real-time from event sources like- DB, sensors, applications, mobiles etc.

* #### How does Kafka works?
  * It is consists or servers and clients which communicates using TCP network protocol.
  * **server**:
  * **client**:

* ### What are core components of Kafka?
   * **Publisher**: Producer that writes the data to Kafka Topic.
   * **Subscriber**: Consumer which reads the data from Kafka Topic.
   * **Topic**: A **named stream** where data is published and subscribed from.
   * **Broker**: A Kafka **server** that stores data and serves client requests.
   * **Cluster**: A group of Kafka brokers working together.
   * **Offset**: Each record within a partition has a unique ID called an offset, which helps consumers keep track of their position.
   * **Partition**: Topics are split into partitions, allowing Kafka to scale horizontally. 
     * You can use a partition key to avoid a race condition. e.g. customer_id, quote_id can be partition key, this will ensure that the data for same customer or quote goes to the same partition every time and ensures the processing order. 
     * By default, Kafka uses round-robin to distribute messages evenly across the partitions, but it doesn't guarantee the order of the message



Scalable
Fault-tollerant
multiple data bases?


Kafka supports joins and other operations, primarily through its Kafka Streams API(inner, left, outer, foreign-key). Kafka also supports manual joins for custom use-cases like data enrichment, event correlation, and building real-time analytics or materialized views within distributed systems.
