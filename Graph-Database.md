# Neo4j
* Neo4j is **Graph Database Management System** designed **store, manage, query in form of graph**(nodes, relationships, properties).
* **Node** represent entities (Person, Product etc).
* **Relationships** connect nodes and have a direction and type (e.g., FRIENDS_WITH, PURCHASED).
* **Properties** are key-value pairs attached to nodes and relationships.
* Data is stored natively as a **property graph** format—optimized for traversal operations.
* It is ACID complaint.
* It open source under the GPLv3 license and have enterprise version which is distributed and offers (clustering, fine-grained access control, monitoring, etc.).
* Enterprise version supports Clustering for high availability and scalability, replica set and leader-follower architecture.

### Example of Node, Relationship and Properties
*  Create Data
   * _CREATE (:Person:Actor {name: 'Tom Hanks', born: 1956})-[:ACTED_IN {roles: ['Forrest']}]->(:Movie {title: 'Forrest Gump', released: 1994})<-[:DIRECTED]-(:Person {name: 'Robert Zemeckis', born: 1951})_
* It creates:
   * **Nodes**: 
     * _(:Person:Actor {name: 'Tom Hanks', born: 1956})_
     * _(:Movie {title: 'Forrest Gump', released: 1994})_
     * _(:Person {name: 'Robert Zemeckis', born: 1951})_
   * **Relationships**:
     * _(:Person:Actor)-[:ACTED_IN {roles: ['Forrest']}]->(:Movie)_
     * (:Person)-[:DIRECTED]->(:Movie)
* Each node stores its **properties** as **key-value** pairs (e.g., name: 'Tom Hanks', born: 1956)

* **Query** - **Find all movies Tom Hanks acted in:**
  * Cypher is Neo4j’s declarative query language (like SQL for graphs):
    * _MATCH (tom:Person {name: 'Tom Hanks'})-[:ACTED_IN]->(movie:Movie)_
    * _RETURN movie.title, movie.released;_





# Amazon Neptune



# Use cases for GraphDB
* **Social networks**: Friend relationships, group memberships, interactions.
* **Recommendation engines**: Suggesting products or content based on user relationships.
* **Fraud detection**: Identifying suspicious activity via graph patterns.
* **Knowledge graphs**: Managing complex domain knowledge (e.g., in healthcare or law).
* **Network & IT operations**: Infrastructure modeling, impact analysis.