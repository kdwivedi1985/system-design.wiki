### MinIO 
* MinIO is a high-performance, **distributed object storage system** designed to store unstructured data such as photos, videos, log files, backups, and container/VM images. 
* It is API-compatible with Amazon S3, which means it can act as a drop-in replacement for AWS S3 in on-premises or hybrid cloud environments.
* Full support for the S3 API (GET, PUT, POST, DELETE, etc.)
* Supports Horizontal Scaling: Easily scales from a single node to thousands of nodes.
* MinIO is more popular than HDFS for on-perm use cases for Object storage.

####

### Compare MinIO with SeaweedFS and S3

Feature | MinIO | SeaweedFS | Amazon S3
-- | -- | -- | --
**Storage Format** | Object storage (S3-compatible); flat key-value | Hybrid: Object storage + POSIX-like file system via Filer | Object storage; flat key-value
**Deployment** | Self-hosted; lightweight binary or container; Kubernetes-native | Self-hosted; standalone or clustered; supports Kubernetes | Fully managed by AWS (no self-hosted version)
**API Interface** | **Full S3 API compatibility**; AWS SDK-compatible | **S3-compatible API** + gRPC + REST + Filer API (POSIX-like) | Native S3 REST API; AWS SDKs & CLI support
**Performance** | **Very high**(optimized for throughput and latency); supports erasure coding | **Very high** (fast writes, seeks, streaming); efficient small file storage | High (backed by AWS infra; performance abstracted from user)
**Scalability** | Horizontally scalable; distributed mode supports multi-node and petabytes | Horizontally scalable; supports volume tiering and replication | Virtually unlimited (scales with AWS infrastructure globally)
**Consistency** | Strong consistency (read-after-write by default) | Strong consistency across volumes and files | Strong consistency for most operations; eventual for multipart uploads
**Use Cases** | AI/ML pipelines, hybrid cloud storage, backup/archive, S3 replacement | Media storage, edge systems, document storage, file-object hybrid use | General-purpose cloud apps, web/mobile apps, analytics, SaaS
**Security** | TLS, IAM-style access control, encryption-at-rest & in-transit, audit logs | TLS, volume-level security, JWT/token-based auth, optional encryption | IAM, bucket policies, encryption (KMS/SSE), access logs, compliance tools
**License** | AGPL v3 (open source, commercial license available for enterprise) | Apache 2.0 (fully open source, permissive) | Proprietary (AWS)

####

### Usecases
**Use Case** | **Best Option**
-- | --
Lightweight S3-compatible storage | MinIO or SeaweedFS
Massive-scale unified storage (object/block/file) | Ceph
Geo-replicated clusters with minimal setup | Garage

