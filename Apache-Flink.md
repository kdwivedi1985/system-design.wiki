### Apache Flink
* Apache Flink is an open-source, distributed **stream-processing framework** designed for **high-throughput, low-latency, and scalable data processing**. It can process both streaming (real-time) and batch (historical) data, though its **core model is based on streaming**.
* It can be used for Real-time analytics, Event-driven applications, ETL pipelines, Monitoring and alerting and Fraud detection.

### Apache Flink Architecture

<img width="1100" height="800" alt="image" src="https://github.com/user-attachments/assets/00af2f07-7978-4d39-8dbe-b82eda69a0dc" />


* **Flink works on master-worker architecture.** 
* **JobManager (Master Node)**: It works as brain of Flink cluster.
  * Accepts jobs submitted by users,  splitting those into tasks, scheduling and TaskManagers.
  * For each running job, a JobMaster instance is created, that owns the full lifecycle of its job (maintains meta-data) which coordinates with ResourceManager to acquire TaskManagers and slots.
  * Managing checkpoints and restarts on failure.
  * Tracking task and cluster health.
  * Flink supports High Availability (HA) mode with multiple JobManagers (only one is active).
  * JobManager has following components:
    * **Resource manager**: Responsible for resource de-/allocation, manages task slots
    * **Dispatcher**: Provides a REST interface to submit Flink applications for execution and starts a new JobMaster.
    * **JobMaster**: It is responsible for managing the execution of a single [JobGraph].
      * **Scheduler**: Decides when and where to run the tasks.
      * **Checkpoint Coordinator**: Manages state snapshots (checkpoints) for fault tolerance and state consistency across all tasks of a job.

* **TaskManagers (Worker Nodes)**: 
  * It is an **executors** that run tasks assigned by the JobManager, Provide slots (execution resources) to run subtasks and manage task state and participate in checkpointing.
  * Each TaskManager runs multiple task slots (configurable), and each slot can run one parallel subtask of a job.
  * Flink jobs are distributed and parallelized, so each operator can run on multiple TaskManagers. **DataStream** between TaskManagers is a network connection that transfers data records (events, rows, etc.) from one operator’s task to another operator’s task. DataStream handles stream partitioning.

### Spark vs Flink
