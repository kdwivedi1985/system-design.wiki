### What is Hadoop?
* Apache Hadoop is an **open source framework** for **storing and processing of large datasets across distributed clusters**. It can scale up from a single computer to thousands of clustered computers, with each machine offering local computation and storage. It supports datasets from gigabytes to petabytes of data. [**We can say Hadoop is Big data platform which has storage and computation capabilities**]. 

### What are the components/modules of Hadoop?
* **Hadoop Distributed File System (HDFS)**: HDFS is a **distributed file system** in which individual Hadoop nodes operate on data that resides in their **local storage**. It is one of the primary component of Hadoop, and removes **network latency, providing high-throughput** access to application data.

* **Yet Another Resource Negotiator (YARN)**: YARN is a **resource-management platform** responsible for managing compute resources in clusters and using them to schedule user's applications. **It performs scheduling and resource allocation across the Hadoop system.**

* **MapReduce**: MapReduce is a **programming model for large-scale data processing**. In the MapReduce model, subsets of larger datasets and instructions for processing the subsets are dispatched to multiple different nodes, where each subset is processed by a node in parallel with other processing jobs. **After processing the results, individual subsets are combined into a smaller, more manageable dataset.**
![image](https://github.com/user-attachments/assets/4fbfe288-85bc-4647-87c1-f836388c7e2c)

* **Hadoop Common**: Hadoop Common includes the **libraries and utilities used and shared** by other Hadoop modules. 

* Beyond HDFS, YARN, and MapReduce there are other tools and applications to help collect, store, process, analyze, and manage big data. These include Apache Pig, Apache Hive, Apache HBase, Apache Spark, Presto, and Apache Zeppelin etc.

![image](https://github.com/user-attachments/assets/b58fb6f0-9e95-4f81-8a87-b729fae661e6)

### How does Hadoop works?
* Hadoop allows distribution of datasets across a cluster. **Processing is performed in parallel on multiple servers simultaneously**.
* Client applications input data into Hadoop. **HDFS handles metadata and the distributed file system**. MapReduce then processes and converts the data. Finally, **YARN divides the jobs across the computing cluster.**

### Hadoop Cluster Architecture
* In a Hadoop cluster has Master and Slave architecture. Master node controls or manages other nodes.
* Master Node consists of **NamedNode** (HDFS) and **ResourceManager** (YARN).
* Requests are served by Primary node. Secondary Master Node is setup for high availability.
* Zookeeper Promote Standby to Active if the current Active node fails.

a "NameNode" is specifically responsible for managing the file system metadata (like file locations) within the HDFS, essentially acting as the "master node" for the file system, 
while "YARN" is a separate resource management system that allocates computing resources across the entire cluster, allowing different applications to run on the same nodes without conflicting with each other; meaning a "master node" could refer to either the NameNode (for HDFS operations) or the YARN ResourceManager depending on the context.



