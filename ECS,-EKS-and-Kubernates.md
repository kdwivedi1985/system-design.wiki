### Difference between ECS and EKS?
* ECS is AWS proprietary container orchestration platform, tightly coupled with AWS Services. Easy to use with the AWS ecosystem.

* EKS is a managed kubernetes service, allowing you to run Kubernetes on AWS without managing your own control plan. Suitable for complex and hybris/ multi-cloud strategies.

----
### How does auto-scaling work in Kubernetes?
* Kubernetes has a built-in mechanism for auto scaling pods, nodes, CPU and Memory.
  * **Horizontal Pod Autoscaler (HPA)**
     * Scales pod replicas up/down based on CPU and Memory.
     * It monitors resource usage based on server metrics. - average utilization.
          * _apiVersion: autoscaling/v2_
          * _kind: HorizontalPodAutoscaler_
          * _spec:_
             * _name: my-app_
             * _minReplicas: 2_
             * _maxReplicas: 10_
             * _metrics:_
               - _type: Resource_
                 * _resource:_
                   * _name: cpu_
                   * _target:_
                     * _type: Utilization_
                     * _averageUtilization: 70_

  * **Vertical Pod Autoscaler (VPA)**: Adjusts CPU/Memory resource limits of Pods. Recommends/Automatically applies the new resource value but often needs Pod restart to apply the changes.
     * **VPA modes**:
         * **Off**: Only gives recommendations.
         * **Auto**: Automatically updates pods (with restarts).
         * **Initial**: Sets resource values at pod creation time.

     * **Cluster AutoScaler**- Automatically adjusts nodes in the cluster.
         * It monitors pending pods and Adds nodes when Pods can’t be scheduled due to insufficient resources. 
         * Installed as a separate deployment, often using Helm or via a cloud provider (e.g., GKE, EKS, AKS).

     * **Custom/ External AutoScaler**- Scales pods based on custom business metrics (queue length, request count).Requires an adapter like Prometheus Adapter to expose custom metrics.

* **What is a helm?**
	Helm is package manager for Kubernates. Same like apt for ubuntu, yum for  centos and brew for mac.
* **What is Prometheus?**
	Prometheus is an open source monitoring and alerting tool. collects metrics/time series data for your application and infrastructure
	Supports PromQL for querying
	Integrates with Grafana for visualization
* **Prometheus Adapter**- It is a Kubernates component that converts the metric in a format HPA can use. By default it only works with memory and CPU. Prometheus Adapter allows you to scale based on custom metrics- Query length, request rate, error rate etc. 
  * **How does Prometheus Adapter work?**- It queries Prometheus using PromQL and exposes metrics to Kubernetes HPA.

----
### How does Auto-Scaling work in EKS?
* It leverages Kubernate native auto-scaler along with AWS integration.
* **Auto-scaling with Fargate**-
  * Fargate provisions micro VM ver POD- called Fargate miniVMs. When POD terminates, the underlying micro VM also gets terminated.
  * Each pod runs in its own dedicated VM (microVM).
  * In terms of Node management it moves away from Kubernetes basics. It introduces 20-60 sec of startup latency because of provisioning VM, that is the trade-off we do for serverless.

### How does auto scaling work in ECS with EC2?
* In ECS with EC2 auto scaling is handled at two levels:
   * **Container level and cluster level**.
      * **Container scaling** is based on Cloud Watch metrics and scaling rules: CPUUtilization, MemoryUtilization, Custom metrics
        * We can define scaling policies, such as:
          * **Target tracking**: Maintain average CPU at 70%
          * **Step scaling**: Add 2 tasks if CPU > 80%
          * **Scheduled scaling**: Scale up at 9 AM, down at 6 PM
     * **Cluster scaling** for EC2 backed ECS is based on:
         * ECS Capacity Provider + Auto Scaling Group 
         * dECS capacity provider will keep a watch on how much capacity is used etc.


### How does auto scaling work with ECS with Fargate?
* It is backed by Fargate MicroVM per container like EKS.
