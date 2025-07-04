### What is Hadoop?
* Apache Hadoop is an **open source framework** for **storing and processing of large datasets across distributed clusters**. It can scale up from a single computer to thousands of clustered computers, with each machine offering local computation and storage. It supports datasets from gigabytes to petabytes of data. [**We can say Hadoop is storage and computation Engine**]. 

### What are the components/modules of Hadoop?
* **Hadoop Distributed File System (HDFS)**: HDFS is a distributed file system in which individual Hadoop nodes operate on data that resides in their local storage. It is one of the primary component of Hadoop, which removes network latency, providing high-throughput access to application data. In addition, administrators don’t need to define schemas up front.

* **Yet Another Resource Negotiator (YARN)**: YARN is a resource-management platform responsible for managing compute resources in clusters and using them to schedule users’ applications. It performs scheduling and resource allocation across the Hadoop system.

* **MapReduce**: MapReduce is a programming model for large-scale data processing. In the MapReduce model, subsets of larger datasets and instructions for processing the subsets are dispatched to multiple different nodes, where each subset is processed by a node in parallel with other processing jobs. After processing the results, individual subsets are combined into a smaller, more manageable dataset.

* **Hadoop Common**: Hadoop Common includes the libraries and utilities used and shared by other Hadoop modules. 

Beyond HDFS, YARN, and MapReduce, the entire Hadoop open source ecosystem continues to grow and includes many tools and applications to help collect, store, process, analyze, and manage big data. These include Apache Pig, Apache Hive, Apache HBase, Apache Spark, Presto, and Apache Zeppelin.
