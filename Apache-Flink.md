### Apache Flink
* Apache Flink is an open-source, distributed **stream-processing framework** designed for **high-throughput, low-latency, and scalable data processing**. It can process both streaming (real-time) and batch (historical) data, though its **core model is based on streaming**.
* It can be used for Real-time analytics, Event-driven applications, ETL pipelines, Monitoring and alerting and Fraud detection.

### Apache Flink Architecture
* Flink works on master-worker architecture. 
* **JobManager (Master Node)**: It works as brain of Flink cluster.
  * Accepts jobs submitted by users,  splitting those into tasks, scheduling and TaskManagers
  * Managing checkpoints and restarts on failure
  * Tracking task and cluster health
  * Flink supports High Availability (HA) mode with multiple JobManagers (only one is active).
* **TaskManagers (Worker Nodes)**: 
  * It is an executors that run tasks assigned by the JobManager, Provide slots (execution resources) to run subtasks and manage task state and participate in checkpointing.
  * Each TaskManager runs multiple task slots (configurable), and each slot can run one parallel subtask of a job.
