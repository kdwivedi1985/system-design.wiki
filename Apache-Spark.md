### Spark
* **Apache Spark** is an open-source, **distributed computing in-memory system** designed for fast, scalable data processing, often used for big data analytics, machine learning, and real-time stream processing.
* It is alternate to Map-Reduce in Hadoop. It can Run with or Without Hadoop, meaning Spark can also be run independently in separate cluster from Hadoop.
* It is used for interactive querying but not for OLTP to be accessed from Web. Spark SQL can be used to query the data from HDFS and processes query parallelly in separate nodes.
* SPARK supports Batch Processing, used for ML, Graph Processing etc. It read data from one source and move that to another. Spark Streaming can be integrated with Kinesis, Kafka, or EMR.
* Spark doesn't support raw HTTP requests , need a streaming system or connector for processing streaming data from Web apps. e.g. Kafka, Kinensis etc. can be used as connectors.
* It can process data in real-time or batches. Batch processing is default.

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/b936a0e5-1734-4981-9f21-fb18275b2e65" />

----------

### **Spark vs MapReduce**

<img width="1200" height="900" alt="image" src="https://github.com/user-attachments/assets/5af5e58b-220b-4631-9e61-ee5bdf0e4e13" />


### Can we run Spark with Kafka, EMR, Kinesis?
* Yes, Apache Spark integrates with Kafka and Kinesis mainly to consume (read) streaming data for real-time processing, and sometimes to produce (write) results back into those systems or other sinks like databases or data lakes.
* Kafka → Spark (running standalone or on EMR) → Transforms → Writes to S3
* Kafka → Spark on YARN → HDFS or Hive → Dashboards
* Kafka -> Spark Structured Streaming -> Transformations -> Kafka / S3 / HDFS / DB
* Kinesis -> Spark Structured Streaming -> ETL / Aggregation -> Redshift / S3 / DynamoDB

### What are the real time use cases for Spark?
* **Ecommerce clicks stream **analysis- Kinesis-> Spark (real-time product recommendations)-> Elastic Search/ DB
**Fraud Detection**- Kinesis-> ML Spark -> Alert/Database
* **IOT Fleet**- Kafka-> Spark (sensor data, location, speed) -> DB/Notification
* **Video Platform**- Kafka-> Spark (clicks)-> Adds


### Core Components of Spark
* **Spark Core**- Enables distributed execution on a cluster, and handles task scheduling, memory management, fault recovery, I/O, etc.
* **Spark SQL**- It supports structured data processing using SQL or the DataFrame API. It supports SQL syntax, Hive-compatible queries, and integrating with JDBC/ODBC. It can read data from Parquet, ORC, JSON, Hive, JDBC, etc.
* **Spark Streaming / Structured Streaming**- It is for real-time data processing. It can ingest data from Kafka, Kinesis, sockets, files, etc.
* **MLlib (Machine Learning Library)**- Works with DataFrames and Pipelines and supports classification, regression, clustering, PCA, and feature engineering.
* **GraphX**- Supports graph-parallel computations. It allows graph processing (like PageRank, connected components, etc.).

![Apache Spark Ecosystem](https://github.com/user-attachments/assets/b403b5af-88ed-4386-8e7a-d9d8a2d718b1)

----

### Hadoop Cluster Architecture and it's components

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/0865d89d-d826-48cc-abd6-1f782e505523" />

* **Driver Program**: Orchestrats the execution of a Spark application. It runs the main function and coordinates the job. It translates code into tasks.
  * **Spark Contex**t:  It is part of Driver program that represents a connection between Spark application (the driver) and the Spark cluster (or SparkSession in SQL).
* **Cluster Manager**:Allocates resources across the cluster (e.g., YARN, Kubernetes, Standalone, Mesos).
* **Worker Nodes**: Machines in the cluster that run tasks and store data.
  * **Executors**: JVM processes on worker nodes that actually run the tasks and hold data. It sends heart-beat to driver.
  * **Tasks**: The smallest units of work sent to executors by the driver.
  * **Cache**: It stores data in memory on the worker nodes to avoid recomputing it across multiple actions.
* If driver detects heart-beat loss for executor, driver considered the tasks as lost and reassign them to other executors.






