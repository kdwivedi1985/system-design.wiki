### OSI Model
* The Open Systems Interconnection (OSI) model is a conceptual framework that divides network communications functions into seven layers. 
<img width="692" height="589" src="https://github.com/user-attachments/assets/10c1b9f7-0974-419a-a01a-533e88c4b732" />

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