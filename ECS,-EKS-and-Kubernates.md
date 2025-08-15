### Kubernates
* Kubernetes (also called K8s) is an open-source **container orchestration platform** that automates: 
  * **Deployment**:  Launching containers in a controlled, repeatable way.
  * **Scaling**:  Automatically adding or removing containers based on demand.
  * **Networking**: Making sure containers can talk to each other and to the outside world.
  * **Storage**: Managing persistent data for applications.
  * **Self-healin**g: Restarting or replacing failed containers automatically.
* It provides features like - Horizontal scaling, Service discovery & load balancing, Rolling updates & rollbacks, and Can run in any environment (on-prem, cloud, hybrid).

**Kubernetes Consists of two control plans:**
   * **Kubernetes Control Plan** – Manages Kubernetes clusters and workloads running on them. It includes:
     * API Server
     * Scheduler
     * Controller Manager etc.
* **Kubernetes Data Plan**- Machines that can run containerized workloads. Each node is managed by Kubelet, an agent that receives command from Control Plan.

**Key Components**:
* **Pods**- are smallest units provided by Kubernetes to manage containerized workloads. A pod typically includes several containers which together form a functional unit called microservice.
* **Persistent Storage**- Local storage on Kubernetes nodes, deleted when pod is shut down. This makes it difficult to run stateful application. 	Kubernetes provides persistence volumes mechanism, allowing containerized applications to store data beyond the lifetime of pod or node.

* **Worker Nodes**- are VMs or physical machines. A node hosts Pods which can run one or more containers.
* **API Server**- Responsible for handling internal/external requests. API can be accessed by Kubectl command line, or REST API etc.
* **Schedule**- schedule pods or nods according to specific workflows or used defined conditions.
* **Etcd**- key-value database. Contains data about cluster state is distributes.
* **Cloud Controller Manager**- Accesses cloud providers load balancer service.
* **Container Runtime Engine**- Each node comes with container runtime engine, which is responsible for running containers. Docker is popular container runtime engine. 
* **Container Networking**- Enables containers to communicate with host or other services. 


<img width="1024" height="698" alt="AD_4nXeSXXvbFpv9tA9hZDZm336WAr_vdolDUquPdshBUuHKMFRYR5A6HP-F2DMHoswMkHb57jEgaMIGJS6O6jlGtueruoQ8DR9WKV7OG1QOrnT4abFpIQpSCcEv" src="https://github.com/user-attachments/assets/4f504297-3f10-4692-880f-c6717812b332" />

**Common Kubernetes concepts**

* **Ingress (Resource)** is an API object in Kubernetes that defines **rules for how external traffic (from outside the cluster) should be routed to services inside the cluster**. It’s basically a **set of instructions** saying: If a request comes to example.com/api, send it to Service A; if it’s /app, send it to Service B. (e.g. YAML definition).


* **Ingress controller** is a specific type of controller that focuses solely on managing **external traffic routing to services within the cluster (Layer 7)** using Ingress resources; essentially acting as a **reverse proxy and load balancer** for incoming connections. It can be replaced by NGINX etc. It can terminate SSL, **provide API gateway functions**, etc. It runs as a pod or set of pods that actually reads those Ingress rules and implements them—usually by configuring a reverse proxy/load balancer (like NGINX, HAProxy, or Traefik) to make the routing happen.



    **Feature** | **Ingress** | **Ingress Controller**
    -- | -- | --
    **Type** | Kubernetes resource (YAML definition) | Kubernetes component/pod (actual implementation)
    **Role** | Declares routing rules | Executes routing rules


* **Service-Proxy** in Kubernetes typically refers to something like **kube-proxy**, focuses on **network level load balancing and routing** to pods in Kubernetes cluster. Handles internal traffic and routing between services. It handles basic, low-level network **routing between pods** or services at **Layer 4 (TCP/UDP)**.



* **Service-Mess** Manages complex **service-to-service (internal at layer7)** communication for microservices, sitting between pods to provide smart routing, security, and observability.



    **Feature** | **Service Proxy** | **Service Mesh** | **Ingress Controller**
    -- | -- | -- | --
    **Layer** | Network (L4) | Network/Application (L4/L7) | Application (L7)
    **Traffic Type** | Internal (east-west) | Internal (east-west) | External (north-south)
    **Observability/Tracing**| No | Yes | Basic
    **Load Balancing** | Yes (simple) | Yes (advanced) | Yes
    **SSL Termination** | No | No | Yes
    **Example Tools** | kube-proxy | Istio, Linkerd | NGINX, Traefik, HAProxy
    **Use Case** | Route service traffic | Microservices management | Route external HTTP/HTTPS





![AD_4nXfNWa2Nv5l4V0koa_jQbJW6Z_gjynDsr_zlWVk7SCGuNu2BQ5lRWN2dowTELOIct_sstlar9THbtSiqXjMpRWEoD3XerTXkLijU6jqcnl9j3YPc_PL6gPpt](https://github.com/user-attachments/assets/46bfd25e-bb01-4fec-aa4b-1d90ed051f1c)


* **Kubernates Commands**- (deployment.yaml) kubectl - apply, delete, create, get (get pods)

### How does Service Discovery works in Kubernates?
* In Kubernetes, service discovery is the mechanism by which applications (pods) communicate with each other without needing to hard-code IP addresses.
* Since pod IPs in Kubernetes change when pods are recreated, **Kubernetes provides built-in service discovery through Services and DNS**.
* Service abstracts the pod ip. **A Service is a stable network endpoint** that routes traffic to one or more pods matching a selector. Even if pods come and go, the service’s ClusterIP or DNS name stays constant.
* Kubernetes runs a DNS add-on (usually CoreDNS) that automatically assigns DNS names to services. e.g. **< service-name >.< namespace >.svc.cluster.local**


**Types of Service Discovery in Kubernetes**

**Type** | **How it works** | **Example**
-- | -- | --
**DNS-based** | Pods resolve service names to ClusterIPs using DNS. | curl http://my-service
**Environment Variables** | Kubelet injects env vars with service info into pods at startup. | $MY_SERVICE_SERVICE_HOST
**Headless Services** | Service without ClusterIP, DNS returns pod IPs directly for client-side load balancing. | StatefulSets, database clusters
**ExternalName Services** | Maps service to an external DNS name instead of a cluster IP. | Pointing to external API


### What is Service Mess?
* A service mesh in Kubernetes is like an **invisible traffic control system for communication between your microservices**.
* It’s not part of Kubernetes itself — it’s an add-on layer (e.g., Istio, Linkerd, Consul) that runs alongside your applications to manage how services talk to each other.
* It uses a sidecar proxy (usually Envoy e.g. Istio) deployed next to each application pod. **Envoy** is an open-source, high-performance edge and service proxy created by Lyft, now part of the Cloud Native Computing Foundation (CNCF). It’s designed specifically for microservices and service mesh architectures.
* Every request between services goes through these sidecars instead of directly between pods.
* The service mesh control plane tells these sidecars how to route, secure, and observe traffic.
* **e.g.** Service A wants to call Service B. Instead of talking directly, Service A sends the request to its local sidecar proxy.The proxy applies rules (e.g., encryption, retries, routing) and forwards the request. Service B’s proxy receives the request and passes it to Service B.


**Benefits of Service Mess**

**Benefit** | Description
-- | --
**Traffic management** | Route traffic based on rules (e.g., canary releases, A/B testing, version splitting). It is defined in Service definition YAML.
**Security** | **Automatic mTLS(mutual TLS)** between services, authentication, and encryption. 
**Observability** | Detailed telemetry, tracing, and metrics for all service-to-service calls. Envoy sidecars automatically collect metrics, logs, and traces. Metrics go to Prometheus (visualized with Grafana). Traces go to Jaeger or Zipkin.
**Resilience** | Retries, circuit breakers, rate limiting without changing application code. It is defined in YAML.
**Service discovery integration** | Works with Kubernetes DNS but adds policy-based routing. Istio doesn’t replace Kubernetes service discovery but Envoy proxies intercept the DNS-resolved traffic and apply Istio’s routing policies before forwarding requests.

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
### Difference between ECS and EKS?
* ECS is AWS proprietary container orchestration platform, tightly coupled with AWS Services. Easy to use with the AWS ecosystem.

* EKS is a managed kubernetes service, allowing you to run Kubernetes on AWS without managing your own control plan. Suitable for complex and hybris/ multi-cloud strategies.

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
