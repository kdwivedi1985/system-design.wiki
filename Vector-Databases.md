### Most Popular Open Source Vectore DBs: 

**FAISS vs Milvus**

**Feature** | **FAISS** | **Milvus**
-- | -- | --
**Type** | Library | Full Vector Database
**Hosting** | Self-hosted | Self-hosted
**Persistence** | No (In-Memory) | Yes, RocksDB, MinIO, etc.
**Query Interface** | Python/Java/C++ API | REST, gRPC, Python SDK
**Scaling** | No (single node) | Yes (distributed, sharded, scalable)
**Vector Count Support** | Millions (in RAM) | Billions (with distributed storage)
**Use in RAG/LLM apps** | Requires manual orchestration, POC | Production Grade.
**Cost** | Open-Source | Open-Source(Apache)


****


### Most Popular Proprietary Vector DBs: 
**Pinecon Vs Zilliz Cloud(Powered by Milvus) Vs Redis Vector (Pro)**

**Feature** | **Pinecone** | **Zilliz Cloud** | **Redis Vector (Pro)**
-- | -- | -- | --
**Type** | Managed vector DB | Managed vector DB (based on Milvus) | Vector search in Redis Stack Pro
**Hosting** | Cloud-only | Cloud-only | Cloud (Redis Enterprise) / Self-hosted
**Persistence** | Yes | Yes | Yes
**Max Vectors** | Billions | Billions | Millions
**Real-time Inserts** | Yes | Yes | Yes (very fast)
**Best for** | LLM/RAG at scale | Advanced search with full DB | Realtime + simple vector use cases

****

