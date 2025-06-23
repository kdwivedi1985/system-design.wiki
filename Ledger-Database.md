### Amazon QLDB (Quantum Ledger)
* Amazon QLDB is fully managed quantum ledger database which provides **immutability**, **cryptographic integrity**, and a **complete, verifiable history of all changes**.
* Every data change (INSERT, UPDATE, DELETE) is written to an immutable journal, are recorded as **journal blocks**.
* Each journal entry is cryptographically hashed and chained to the previous one. This creates a tamper-evident chain, similar to a blockchain, but centralized and private. It uses SHA-256 hash.
* QLDB is ACID Complaint. All writes are transactional and, supports serializable serializable isolation.
* QLDB best fits for Financial transactions/audit logs, Supply chain tracking, Healthcare or legal records, Compliance-heavy apps.
  * Vechile owner history can be maintained in QLDB

#### How does Amazon QLDB stores data?
* Amazon QLDB is document-based, not row-column like relational DBs.
* Each table holds **Ion documents** (a rich format like **JSON + typed data**).
* Tables have no fixed schema by default (but you can enforce constraints).
* **Ion** is a data serialization format developed by Amazon. It is:
   * A superset of JSON: all JSON is valid Ion
   * Supports rich types (e.g. timestamps, decimals, symbols, blobs)
   * Has both a text and binary format
   * Designed for high performance, schema flexibility, and machine readability

### Ethereum (a block chain DB)
