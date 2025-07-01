### MinIO 
* MinIO is a high-performance, **distributed object storage system** designed to store unstructured data such as photos, videos, log files, backups, and container/VM images. 
* It is API-compatible with Amazon S3, which means it can act as a drop-in replacement for AWS S3 in on-premises or hybrid cloud environments.
* Full support for the S3 API (GET, PUT, POST, DELETE, etc.)
* Supports Horizontal Scaling: Easily scales from a single node to thousands of nodes.
* MinIO is more popular than HDFS for on-perm use cases for Object storage.

####

### Compare MinIO with S3 and HDFS

**Feature** | **Amazon S3** | **MinIO** | **HDFS (Hadoop Distributed File System)**
-- | -- | -- | --
**Type** | Cloud Object Storage | Self-hosted Object Storage | Distributed File System (block-based)
**Storage Format** | Object-based | Object-based (S3-compatible) | Block-based (POSIX-like semantics)
**Deployment** | Managed AWS service | **On-prem, cloud, container-native** | On-prem or cloud (with Hadoop ecosystem)
**API Interface** | RESTful (S3 API) | RESTful (S3 API compatible) | Java-based API, CLI, limited HTTP support
**Performance** | High, but abstracted | **Very high (optimized for speed)** | Moderate to high (for big data workloads)
**Scalability** | Virtually unlimited | High (horizontal scaling) | High (scales with Hadoop nodes)
**Consistency** | Strong | **Strong** (read-after-write) | Eventually consistent for some operations
**Use Cases** | Cloud storage, backup, CDN | S3 replacement, hybrid, edge storage | Big Data, analytics, Hadoop/MapReduce jobs
**Security** | IAM, encryption, fine-grained | IAM, encryption, policy control | Kerberos, ACLs, less granular
**License** | Proprietary | Open source (AGPLv3) | Open source (Apache 2.0)
