### OSI Model
* The Open Systems Interconnection (OSI) model is a conceptual framework that divides network communications functions into seven layers. 
<img width="692" height="589" src="https://github.com/user-attachments/assets/10c1b9f7-0974-419a-a01a-533e88c4b732" />

* **Physical Layer**- Hardware Cabel transfer bits in a specefic format with [source, address and payload frames] source and address are MAC address. **[Layer 1]**
* **Datalink Layer**- Devices his has unique MAC address [ethernet port etc] **[Layer 2]**
* **Network layer**- connects to internet[allows devices to talk to each other on internet. e.g. router, (delivers data between two networks]- IP - **[Layer 3]**
  * Routers share data with each other via a protocol called Border Gateway Protocol(**BGP**). 
* **Transport Layer**- [TCP/UDP protocol]- Ensure the end-to-end communication. Find which client or service needs to get the data and how]  **[Layer4]**
  * [TCP Data segment includes -SYN, FIN, ACK etc for establishing connection].


Layer | Name | Role | Example
-- | -- | -- | --
7 | Application | End-user services | HTTP, SMTP, FTP
6 | Presentation | Data formatting, encryption | SSL/TLS, JPEG, ASCII
5 | Session | Manage sessions between hosts | Session tokens, NetBIOS
4 | Transport | Reliable delivery, error recovery | TCP, UDP
3 | Network | Routing, addressing | IP, ICMP, BGP
2 | Data Link | Frames, MAC addresses | Ethernet, PPP, ARP
1 | Physical | Electrical signals, cables | Cables, switches, NICs

### Communication Protocols in OSI layes
* **The transmission control protocol (TCP)** is defined as a connection-oriented communication protocol that allows computing devices and applications to send data via a network and verify its delivery, forming one of the crucial pillars of the global internet. Before one can send any data, the client and server must establish a connection. The server must actively listen for client requests whenever a connection is established. 
* **User datagram protocol (UDP)** is a message-oriented communication protocol that allows computing devices and applications to send data via a network without verifying its delivery, which is best suited to real-time communication and broadcast systems. 
* **HTTP** is a request-response protocol that allows users to communicate data on the World Wide Web (WWW) and transfer hypertext.
* **HTTPS** is secured version of HTTP which encrypts the data being transmitted between the client and server using SSL/TLS encryption

* **TCP vs UDP**:
   * The main difference between TCP (transmission control protocol) and UDP (user datagram protocol) is that TCP is a connection-based protocol and UDP is connectionless. While TCP is more reliable, it transfers data more slowly. UDP is less reliable but works more quickly.
   * Use UDP for critical tasks where speed is important. No Guarantee of Delivery, - Live Audio, Video streaming, Online gaming.
   * TCP is for connection-oriented communication. Reliable- HTTP, FTP, SMTP, Database Comm
     <img width="692" height="589" alt="Pasted Graphic" src="https://github.com/user-attachments/assets/ac410a50-e163-4518-8b3a-d486bd666efb" />

* **TCP vs HTTP**
  * HTTP relies on the TCP standard to successfully do its job. Before a client and server can exchange an HTTP request/response, they must first establish a TCP connection.
  * TCP manages the data stream, whereas HTTP describes what the data in the stream contains. TCP contains information about what data has or has not been received yet, while HTTP contains specific instructions on how to read and process the data once it's received.

----

### Elements of network communication

* **IP Address**- is combination of NetworID + HostID
  * NetworID-> 1-127 .e.g. 1.0.0.0 -127.0.0.0
  * **IPV4**- 32 bit [Decimal] - Address space limitation and need NAT to connect
  * **IPV6**- 128 bit [Hexadecimal]- Billion’s of IP, end-to-end connectivity without NAT, IPSec support

* **Subnet**- a small individual sub network. [Dividing a large network in logical sub networks with IP ranges]

* **Gateway Router**- Entry or Exit path for certain network

* **CIDR**- Method for allocating IP address. 192.168.1.0/24 -> 192.168.1.0

* **Routing Table**- Set of rules determine where the data packets are traveling. Hides the actual IP using NAT. 

* **Communication from Application to physical layer**-
<img width="800" height="450" alt="AD_4nXf3mX5yNDym28DchdEhTLU8H4iNwHiqLcLfu6KU-Ehx3gvRSwoPJaCylJQ5EnaPcx_NWN3vvQCW8NOCImwGAslPGcno9_M5WtzAW4JQ869txKncfjUzCifc" src="https://github.com/user-attachments/assets/4c867f5e-e87b-43d0-94da-76019f43f6df" />

* **DNS**- Resolves string into IP address

* **A Record**- A record points to certain domain name at certain IP. One domain name may have many **A records** with unique IPs. This allows DNS to balance the traffic.
  * Let’s say we are in charge of a domain name [www.xyz.com](http://www.pqr.com/). XYZ may be a large organization, and their website likely sees a lot of traffic. To help balance this traffic across multiple servers, we configure **four** **A Records** for [www.xyz.com] at the Authoritative Name Server for xyz.com domain. e.g.  10.1.1.1,   10.1.1.2,   10.1.1.3 ,   and   10.1.1.4  
  * When a DNS resolver performs a lookup of [www.Microsoft.com] all fours Ips will be returned in the order first configured. These may be network load balance IPs.
  * First client may get 10.1.1.1,   10.1.1.2,   10.1.1.3 ,   and  10.1.1.4, second client will get in different order to balance the load e.g.10.1.1.2,   10.1.1.3 ,   10.1.1.4, and 10.1.1.1

* **CNAME**- Transfers traffic from one domain to another. [xyz.com](http://xyz.com/) -> [internal.xyz.com](http://xyz.internal.xyz.com/) [External network to internal network]

* **FDQN(Fully qualified domain name)**-  <hostname>.<domain>.<top-level-domain> [www.xyz.com](http://www.xyz.com/)

* **NAT (Network address Translation)** - NAT is gateway which translates one IP to another. Purpose is to safeguard the IPV4 addresses within local network.
  * If client sends requests, NAT at firewall/router will override the source IP while preserving the original and communicate with server/ other device.  
  <img width="774" height="268" alt="AD_4nXfQQYPGz7n5t0YY7rkn-gBOeM_Ljl9_QHMaC6lLD_S_nmrGSIsr5BGJcg3MYIquMDGrvp_KTOVv2RFiTuXV_2jpGuGJBNhiMF_788_lz8lLcfNLL_4zblvx" src="https://github.com/user-attachments/assets/2eb43cb6-b4ed-48a5-88ca-1d4dc46845b7" />
  
  * Computer 1 wants to communicate with a Web server on Computer 2. So it crafts an appropriate packet at all layers and sends this to its primary Gateway, the Router
  * In this case, let’s assume the Router is configured to perform NAT for any outbound packet.
  * Normally a Router will inspect the contents of a IP datagram, decrease the TTL by 1, recalculate the checksum and forward the rest of the data at the network layer without touching it. 
  * But with NAT, the Router will also rewrite the source IP address which should have been 10.1.1.1 but will be overwritten as 192,168.1.1

* **Checksum**- One of the oldest ways to ensure data is correct/ authentication.
  * A checksum is a value (a number) calculated from a set of data to help detect errors during data transmission or storage.
  * It's like a digital fingerprint of the data — if the fingerprint doesn’t match when checked later, something went wrong.
