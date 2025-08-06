How Does network load balancer works? Can we have more than one network load balance?
All external traffic is routed from DNS (e.g. Route 53) to one external IP which is your network load balancer IP. At a time, there can be only one N/W load balancer which can point to multiple Global load balancers.
DNS can point to multiple load balances. E.g. one primary and another for failover. All this routing has to be done at DNS level.

At the DNS Level (e.g., Route 53, Azure Traffic Manager, GCP Cloud DNS)
* The DNS service returns different NLB IPs (or DNS names) based on:
    * Geolocation (send users to the closest region).
    * Latency-based routing (send users to the fastest responding region).
    * Weighted routing (manually split traffic, e.g., 70/30).
    * Health checks (failover if one NLB is unhealthy).
* This is the most common approach for cross-NLB load balancing.
📌 Example: app.company.com is a DNS name that resolves to either:
* nlb-us-east.company.com
* nlb-europe.company.com
based on user location or latency.
Akamai is not a DNS provider; it can use DNS-like techniques within its CDN. Or Edge cache.
What is the difference between Network and Application load Balancers?

<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>


Feature | Network Load Balancer (NLB) | Application Load Balancer (ALB)
-- | -- | --
Layer | Layer 4 (Transport layer) | Layer 7 (Application layer)
Protocol | TCP/UDP (raw connections) | HTTP/HTTPS (application-aware)
Performance | Extremely fast, handles millions of requests per second | High, but not as low-latency as NLB
Sticky Sessions | N | Y
Path-based Routing | N | Y
Host-based Routing | N | Y
WebSocket / HTTP/2 | N | Y
IP Target Support | Y | Y

How Does network load balancer works? Can we have more than one network load balance?
All external traffic is routed from DNS (e.g. Route 53) to one external IP which is your network load balancer IP. At a time, there can be only one N/W load balancer which can point to multiple Global load balancers.
DNS can point to multiple load balances. E.g. one primary and another for failover. All this routing has to be done at DNS level.

At the DNS Level (e.g., Route 53, Azure Traffic Manager, GCP Cloud DNS)
* The DNS service returns different NLB IPs (or DNS names) based on:
    * Geolocation (send users to the closest region).
    * Latency-based routing (send users to the fastest responding region).
    * Weighted routing (manually split traffic, e.g., 70/30).
    * Health checks (failover if one NLB is unhealthy).
* This is the most common approach for cross-NLB load balancing.
📌 Example: app.company.com is a DNS name that resolves to either:
* nlb-us-east.company.com
* nlb-europe.company.com
based on user location or latency.
Akamai is not a DNS provider; it can use DNS-like techniques within its CDN. Or Edge cache.
What is the difference between Network and Application load Balancers?
Feature | Network Load Balancer (NLB) | Application Load Balancer (ALB)
-- | -- | --
Layer | Layer 4 (Transport layer) | Layer 7 (Application layer)
Protocol | TCP/UDP (raw connections) | HTTP/HTTPS (application-aware)
Performance | Extremely fast, handles millions of requests per second | High, but not as low-latency as NLB
Sticky Sessions | N | Y
Path-based Routing | N | Y
Host-based Routing | N | Y
WebSocket / HTTP/2 | N | Y
IP Target Support | Y | Y





### Reverse Proxy vs. Forward Proxy
* **Reverse Proxy** is for incoming traffic. That hides the actual server details from client.
* **Forward proxy** is for outgoing traffic from an organization. This hides the internal IPs to be recognized by third party systems. 

<img width="800" height="350" alt="AD_4nXd1Zzrfw9ccmnRbYeNYvAntjjS-_qWpB68rHhQ6I-S1ybNTcCHTKT--vNQDqEhuO9CURHdsKY2gMD7jGTV55NiVcLcxKDGENdVpitNIK3tNjlhzLLcawWPo" src="https://github.com/user-attachments/assets/bbb0b496-41ef-46c0-ab49-9b377a27c76b" />
