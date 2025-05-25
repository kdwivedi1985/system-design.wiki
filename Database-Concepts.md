**ACID Properties**
 * **Atomicity**- Treats a transaction as single unit of work. Commit all or none. e.g Place order will involve set of transactions create Order Header, Order line items, payment record, shipping address in separate table. Successful transaction will create records in all tables and failure of any one of those will revert respective transaction from all tables.
 * **Consistency**- Standardization and uniformity across all the records. Follows predefined set of rules and constraints. e.g. schema, pk, foreign key, unique key and not null constraint etc.
 * **Isolation**- Each concurrent transactions is executed independently and maintains consistence snapshot of data. It handles the race condition. 
 * **Durability**- The permanent storage after commit.

* **Idempotent**- Performing one operation multiple times results in same result. e.g. If a client sends the same "create order" request multiple times due to network retries, an idempotent system will recognize the repeated request (via the unique key) and create only one order, ignoring subsequent duplicates. Unique keys/idempotency tokens (like UUIDs) are often used to ensure idempotency.

**OLTP (Online Transaction Processing)** - OLTP is used for processing real-time transactions and updates. e.g. Relational databases, used for order, payment processing etc.

**OLAP (Online Analytical Processing)** - OLAP is used for complex data analytics and reporting. It is read-heavy and batch oriented. Uses Relational or multiple dimensional(such as time, geography, and product categories etc.). e.g. Snowflake, Redshift etc.



