### Apache Solr
* Apache Solr is an open-source search platform built on Apache Lucene. It’s designed to provide fast, scalable, and feature-rich search capabilities for websites, applications, or big data systems.

* **Feature**: 
  * Full-text search (search inside documents, not just exact matches).
  * Faceted search (filter results by categories, ranges, etc.).
  * Distributed search (search across multiple servers or data nodes).
  * Real-time indexing and querying.
  * Highlighting, suggestions, spellchecking, and analytics.

* **How does Solr works?**
* Solr takes your data (text, numbers, JSON, XML, CSV) and builds an inverted index.
* An inverted index maps **words to the documents** that contain them, allowing very fast search. e.g. 
    * Document 1: "Kubernetes is awesome"
    * Document 2: "Apache Solr is fast"

    * **Inverted Index**:
       * "Kubernetes" → Doc1
       * "awesome" → Doc1
       * "Apache" → Doc2
       * "Solr" → Doc2
       * "fast" → Doc2
* Solr uses Lucene’s scoring algorithm (TF-IDF or BM25) to rank search results by relevance.
* It provides Distributed Search (SolrCloud).  Data is split into shards, replicated across nodes for fault tolerance.
* Clients send queries to Solr using HTTP requests (REST API) or SolrJ (Java client).
* Solr parses the query, looks up the inverted index, applies filters/facets, and returns ranked results.