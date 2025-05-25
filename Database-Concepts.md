#### **ACID Properties**
 * **Atomicity**- Treats a transaction as single unit of work. Commit all or none. e.g Place order will involve set of transactions create Order Header, Order line items, payment record, shipping address in separate table. Successful transaction will create records in all tables and failure of any one of those will revert respective transaction from all tables.
 * **Consistency**- Standardization and uniformity across all the records. Follows predefined set of rules and constraints. e.g. schema, pk, foreign key, unique key and not null constraint etc.
 * **Isolation**- Each concurrent transactions is executed independently and maintains consistence snapshot of data. It handles the race condition. 
 * **Durability**- The permanent storage after commit.

* **Idempotent**- Performing one operation multiple times results in same result. e.g. If a client sends the same "create order" request multiple times due to network retries, an idempotent system will recognize the repeated request (via the unique key) and create only one order, ignoring subsequent duplicates. Unique keys/idempotency tokens (like UUIDs) are often used to ensure idempotency.

#### **OLTP (Online Transaction Processing)**
 * OLTP is used for processing real-time transactions and updates. e.g. Relational databases, used for order, payment processing etc.

#### **OLAP (Online Analytical Processing)**
 * OLAP is used for complex data analytics and reporting. It is read-heavy and batch oriented. Uses Relational Db, multiple dimensional(such as time, geography, and product categories etc.)Db or Hybrid. e.g. Snowflake, Redshift etc. mainly used for Business Intelligence and Data warehousing.

#### **CAP(Consistency, Availability and Partition tolerance) Theorem**
* CAP theorem helps selecting and designing distributed databases. At a time only one of the two properties are guaranteed. The tradeoff between partition is relevant during **network partitions** or **failures**.
* If network partition happens choose between Availability and Consistency.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/9ed418d9-7fdd-4f1e-b3cf-c540816fe86b" />

#### **PACELC(Partitioning, Availability, Consistency --ELSE-- Latency, Consistency) Theorem**
 * It is an extension to CAP theorem, considers extra element : **Latency**.
 * In case of network partitioning, distributed systems must choose between Consistency and Availability. (Same as CAP)
 * If there is no partitioning, choose between Latency and Consistency.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/1b1cb949-6341-4eee-8412-5b4bd5226900" />


#### **Database Partitioning**
 * **Vertical Partitioning** 
 * **Horizontal Partitioning / Sharding** :
#### **Multi-Tenant Database**