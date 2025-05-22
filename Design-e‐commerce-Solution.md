## Design systems like Amazon, Flipkart, Groupon.

### Functional Requirements
* Register User
* Product and Catalog
* Product Listing & Search
* Price and Discount
* Inventory Updates
* Notification
* Real-time Recommendations

### Non-Functional Requirements
* Scalable and High Performance
* Support Millions of hits/orders
* Operates in multiple regions/ countries
* Resilient

### Complete System Design
* Microservices- Build based on microservices architecture
* Load Balancer- for scalability 
* API Gateway- for traffic routing
* Object/Image Store- S3, AdobeScene7 - For storing media files (images, videos, thumbnails)
* CDN (Content Delivery Network)- Caching content at edge. (static files and media)
* Elasticache - for free text search and product listing 
* Redis - Caching cart, inventory, user sessions and frequently used items
* Meta-Data (MongoDB)- Store reference to media. e.g. product image links with product document
* Wide column/Key-val (Casandra) - for frequent writes and multi region clusters [Resilience and geo based Sharding]
* Event Stream (Kafka, RabbitMQ) -[Event Stream for asynchronous processing of orders, click streams etc.]
* Relation DB (PostgreSQL) - for Regional/geo-based Sharding, high read/writes
* Event Processing (Flink/Spark Streaming)- for data processing from Kafka. Flink is faster than Spark stream and real-time. 
* Data Lake/Warehouse (Hadoop)- for long-term persistence, ML model training and analytics

![image](https://github.com/user-attachments/assets/bf761d33-e118-4531-833b-2e38de8e8275)

### Checkout, Inventory Updates and Notification
![image](https://github.com/user-attachments/assets/13efee0d-133f-43ad-addd-6ef4e96e2613)

### Real-Time recommendations
![image](https://github.com/user-attachments/assets/e0cf9a76-4926-47c9-9dd3-c75275cf3ac0)

