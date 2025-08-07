### Application Scaling
* Application scaling is the process of adjusting the capacity of your application to handle varying workloads either by increasing resources during high demand or reducing them to save cost during low usage. It ensures:
   * High availability
   * Improve performance and responsiveness
   * Optimize cost and infrastructure usage
   * Resiliency, fault-tolerant systems
* **Types of Scaling**:
   * **Vertical (Scale Up)** : Add more resources (CPU, RAM, SSD) to a single server, but it is expensive and introduces a single point of failure.
   * **Horizontal (Scale Out)** : Add more server instances to distribute the load. It brings High availability, elastic scaling, no single point of failure.

* **Availability** : System up time. Minimal interruption.

* **Reliability** : Probability of the system to work as expected.

* **Resiliency** : Ability to self-heal or over come from failure, outage or security incident. Overcome from disruption.

* **Fault Tolerance** : Similar to availability but goes step forward and guarantees zero downtime. Quite expensive to maintain. It involves running active-active copies.

* **Durability** : Continued persistence of data


### Network Load Balancer
* Works at layer 4 and handles TCP, UDP or TLS protocol.
* Good for intelligent routing and sticky sessions.
* Used when you have static or elastic ip

### Application Load Balancer
* Works at layer 7 and handles HTTP, HTTPS protocol.
* It Millions of requests per second.
* Slower than NLB.
* Application load balancers are designed to handle multiple types of routing based on following:
   * **Path-Based Routing** : Routes traffic based on the URL path of the request.
     * /api/* → microservice A
     * /admin/* → microservice B
   * **Host-Based Routing** : Routes requests based on the host or domain name in the HTTP header.
     * api.example.com → API service
     * shop.example.com → e-commerce frontend
   * **Header-Based Routing** : Routes traffic based on the custom HTTP headers.
     * X-Env: staging → staging environment targets
     * User-Agent: Mobile → mobile-optimized backend
   * **Query String Parameter Routing** : Routes traffic based on query parameters in the URL.
     * /products?type=books → books service
     * /offers?region=us → US-specific offer service
   * **HTTP Method-Based Routing**:  Routes requests based on the HTTP method (GET, POST, etc.).
     * GET /products → read replica
     * POST /products → write backend
   * **Weighted Target Group Routing (Canary or Blue/Green)** : Routes a percentage of traffic to different target groups.
     * 90% → stable version
     * 10% → canary release

<img width="750" height="650" alt="image" src="https://github.com/user-attachments/assets/5c2c3690-3a96-4543-8b87-7cf9e0d0dc94" />


### What is the difference between Network and Application load Balancers?
**Feature** | **Network Load Balancer (NLB)** | **Application Load Balancer (ALB)**
-- | -- | --
**Layer** | Layer 4 (Transport layer) | Layer 7 (Application layer)
**Protocol** | TCP/UDP (raw connections) | HTTP/HTTPS (application-aware)
**Performance** | Extremely fast, handles millions of requests per second | High, but not as low-latency as NLB
**Sticky Sessions** | N | Y
**Path-based Routing** | N | Y
**Host-based Routing** | N | Y
**WebSocket / HTTP/2** | N | Y
**IP Target Support** | Y | Y

### How Does network load balancer works? Can we have more than one network load balance?
* All external traffic is routed from DNS (e.g. Route 53) to one external IP which is your network load balancer IP. At a time, there can be only one N/W load balancer which can point to multiple Global load balancers.
* DNS can point to multiple load balances. E.g. one primary and another for failover. All this routing has to be done at DNS level.
* The DNS service returns different NLB IPs (or DNS names) based on:
    * **Geolocation** (send users to the closest region).
    * **Latency-based routing** (send users to the fastest responding region).
    * **Weighted routing** (manually split traffic, e.g., 70/30).
    * **Health checks** (failover if one NLB is unhealthy).
* This is the most common approach for cross-NLB load balancing.
  * **Example**: app.company.com is a DNS name that resolves to either:
     * nlb-us-east.company.com
     * nlb-europe.company.com 
     * based on user location or latency.

### What are the DR(Disaster Recovery) strategies?
* **Disaster recovery** strategies define how an organization prepares for, responds to, and recovers from a disruptive event. The right strategy depends on factors like **RTO (Recovery Time Objective)**, **RPO (Recovery Point Objective)**, budget, system criticality, and compliance.
   * **RTO (Recovery Time Objective)** : Maximum acceptable time to restore service after a failure.
   * **RPO (Recovery Point Objective)** : Maximum acceptable data loss measured in time (e.g., last 5 minutes of transactions).
   
* **Disaster Recovery Strategies**
    * **Backup and Restore/ Cold Standby** : Data is periodically backed up (daily/hourly) and stored offsite or in the cloud. Recovery is done by restoring from backup.RTO/RPO is very high. Inactive backup. DB Backup to tape or S3. Which will take few mins to hours to standup the DB
    * **Pilot Light** : Core infrastructure is running (like database or minimal app stack), but full environment is launched only when disaster strikes.
    * **Hot Standby / Active-Passive** : A full duplicate of the production environment is always running and ready to take over traffic instantly (but does not serve traffic until failover). Fully Active, mirrors the primary DB and ready to take the load in event of failure Already serving. 
    * **Warm Standby** : A scaled-down version of the full environment is always running and updated. During a disaster, it’s scaled up to full capacity. Replicate the data simultaneously. E.g. Read DB. It will be ready to take primary load whenever needed. Load balancer can be set at DNS level.
    * **Active-Active** : Multiple sites are live and serve traffic. If one fails, traffic is rerouted with little to no disruption.

### Reverse Proxy vs. Forward Proxy
* **Reverse Proxy** is for incoming traffic. That hides the actual server details from client.
* **Forward proxy** is for outgoing traffic from an organization. This hides the internal IPs to be recognized by third party systems. 

<img width="800" height="350" alt="AD_4nXd1Zzrfw9ccmnRbYeNYvAntjjS-_qWpB68rHhQ6I-S1ybNTcCHTKT--vNQDqEhuO9CURHdsKY2gMD7jGTV55NiVcLcxKDGENdVpitNIK3tNjlhzLLcawWPo" src="https://github.com/user-attachments/assets/bbb0b496-41ef-46c0-ab49-9b377a27c76b" />
