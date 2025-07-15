**Secrete rotation without downtime- **
* 1. Maintain the meta-data about id-key mapping and pass id with data
* 2. Backward compatibility for existing with existing key
* 3. Maintain key in secrete store and retrieve from there or using API between system.
* 4. For any reason key is not reached, build fallback to pull from API, cache etc.

**Process extra large volume of data without scaling-**
* 1. Implement asynchronous processing, Batch processing
* 2. Buffer the data before storing
* 3. Simplify the payload and prioritize.

**Process data even after kafka failover-**
* 1. Replicate cluster if that is not an option
* 2. Introduce Cache like Redis or S3 or persistence storage in-front of Kafka for failover
* 3. Or Setup alternate queue like RabbitMQ etc.