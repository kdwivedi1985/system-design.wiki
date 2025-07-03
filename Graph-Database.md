# Neo4j
* Neo4j is **Graph Database Management System** designed **store, manage, query in form of graph**(nodes, relationships, properties).
* **Node** represent entities (Person, Product etc).
* **Relationships** connect nodes and have a direction and type (e.g., FRIENDS_WITH, PURCHASED).
* **Properties** are key-value pairs attached to nodes and relationships.
* Data is stored natively as a **property graph**, not as tables or documents.

Cypher is Neo4j’s declarative query language (like SQL for graphs).

MATCH (a:Person)-[:FRIENDS_WITH]->(b:Person)
WHERE a.name = "Alice"
RETURN b.name

Social networks: Friend relationships, group memberships, interactions.

Recommendation engines: Suggesting products or content based on user relationships.

Fraud detection: Identifying suspicious activity via graph patterns.

Knowledge graphs: Managing complex domain knowledge (e.g., in healthcare or law).

Network & IT operations: Infrastructure modeling, impact analysis.

* It is ACID complaint.
* It open source under the GPLv3 license and have enterprise version which is distributed and offers (clustering, fine-grained access control, monitoring, etc.).
* Enterprise version supports Clustering for high availability and scalability, replica set and leader-follower architecture.

Read replicas and leader-follower architecture.
# Amazon Neptune

