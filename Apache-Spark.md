### Spark
* **Apache Spark** is an open-source, **distributed computing in-memory system** designed for fast, scalable data processing, often used for big data analytics, machine learning, and real-time stream processing.
* It is alternate to Map-Reduce in Hadoop. It can Run with or Without Hadoop, meaning Spark can also be run independently in separate cluster from Hadoop.
* It is used for interactive querying but not for OLTP to be accessed from Web. Spark SQL can be used to query the data from HDFS and processes query parallelly in separate nodes.
* SPARK supports Batch Processing, used for ML, Graph Processing etc. It read data from one source and move that to another. Spark Streaming can be integrated with Kinesis, Kafka, or EMR.
* Spark doesn't support raw HTTP requests , need a streaming system or connector for processing streaming data from Web apps. e.g. Kafka, Kinensis etc. can be used as connectors.
* It can process data in real-time or batches. Batch processing is default.

### Can we run Spark with Kafka, EMR, Kinesis?
* Yes, Apache Spark integrates with Kafka and Kinesis mainly to consume (read) streaming data for real-time processing, and sometimes to produce (write) results back into those systems or other sinks like databases or data lakes.
* Kafka → Spark (running standalone or on EMR) → Transforms → Writes to S3
* Kafka → Spark on YARN → HDFS or Hive → Dashboards
* Kafka -> Spark Structured Streaming -> Transformations -> Kafka / S3 / HDFS / DB
* Kinesis -> Spark Structured Streaming -> ETL / Aggregation -> Redshift / S3 / DynamoDB

### What are the real time use cases for Spark?
* Ecommerce clicks stream analysis- Kinesis-> Spark (real-time product recommendations)-> Elastic Search/ DB
Fraud Detection- Kinesis-> ML Spark -> Alert/Database
* IOT Fleet- Kafka-> Spark (sensor data, location, speed) -> DB/Notification
* Video Platform- Kafka-> Spark (clicks)-> Adds

![AD_4nXeDEJJedNvQ-O9kN4tSWhdw6T-nyShPOC2E1Y9MYgQuTYd1LS4oVRCayxbd3npbmCdEhN0gAZGyltU5A4s0qLq4fDjbfbdZ7XbJJ8CD5m0CEIGPwVZ9TXSH](https://github.com/user-attachments/assets/72f33d92-962f-40c7-b613-eb24ad92dbe3)

<img width="472" height="239" alt="AD_4nXfivXcVTN7bZU2Zl-UJu3HLOkCTAbm75V93u_s6UI0IU6eDAhCaUJy8czLXxED0rMGzTRSUO-zvoRIZD1R_DRKxtdulC3XHLegtaBlOpaqo0lv_cDLRhO0b" src="https://github.com/user-attachments/assets/d4589c38-292e-44e7-9089-9d173aa4453c" />


![Apache Spark Ecosystem](https://github.com/user-attachments/assets/b403b5af-88ed-4386-8e7a-d9d8a2d718b1)






