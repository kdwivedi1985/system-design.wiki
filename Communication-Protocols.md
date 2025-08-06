### SOAP VS REST:

* **SOAP** is a standardized messaging protocol with strict rules for message structure and communication. **SOAP is used for ACID-compliant transactions**. 
* **REST** is an architectural style that leverages existing web standards and protocols, primarily HTTP and it is **Highly flexible and scalable**.

**Feature** | **SOAP (Simple Object Access Protocol)** | **REST (Representational State Transfer)**
-- | -- | --
**Protocol** | Strict protocol, uses XML and WSDL | Architectural style, uses HTTP
**Data Format** | XML only | XML, JSON, HTML, plain text (mostly JSON)
**Transport** | Can use HTTP, SMTP, TCP, etc. | Uses HTTP only
**Security** | Built-in security (WS-Security) | HTTPS, OAuth, custom implementations
**Performance** | Slower due to XML and overhead | Faster, lightweight due to JSON and statelessness
**Statefulness** | Can be stateful | Stateless by default
**Use Case** | Enterprise-level, ACID-compliant transactions | Web services for mobile, web apps, and APIs
**Flexibility** | Less flexible, more rigid | Highly flexible and scalable

----

### GraphQL vs gRPC:
* **GraphQL** is a query language for APIs and a runtime for executing those queries. It allows clients to request exactly the data they need, preventing over-fetching or under-fetching of data. **Designed to let clients define what data they want.**
* **gRPC** is a high-performance, open-source RPC framework for building distributed systems. It allows applications to directly call methods on a server application in a different location as if it were a local object. ****Designed for efficient communication between services.****


**Feature** | **GraphQL** | **gRPC**
-- | -- | --
**Protocol** | HTTP (typically over REST) | HTTP/2
**Data Format** | JSON (text-based) | Protocol Buffers (protobuf - binary)
**Performance** | Medium (text-based, heavier payload) | High (efficient binary serialization)
**Communication Style** | Request-response (client controls shape) | Request-response, streaming (client/server/bidirectional)
**Typing** | Strongly typed (schema defined in SDL) | Strongly typed (via .proto files)
**Use Case** | Flexible APIs for frontend clients | High-performance internal APIs, microservices

----

### Websocket vs Webhook:

* **Webhooks** are a "push" mechanism where one application sends automated notifications to another application when a specific event occurs. **They are typically one-way, event-driven push (server-to-server communication)**. 
  * In REST API (Pull), client initiates the communication by sending a request to the server, and the server then sends a response, while Webhook push the notification, but don't expect a response except success/failure. e.g. Getting a notifications on mobile apps. e.g. Security App sending you notification in App if un-usual activity is detected.

* **WebSockets** establish a persistent, **full-duplex communication** channel between a client and a server over a single TCP connection. **Designed for bidirectional, real-time communication**.

**Feature** | **WebSocket** | **Webhook**
-- | -- | --
**Type** | Full-duplex, persistent connection | One-way, HTTP callback
**Communication** | Real-time bi-directional communication | Event-driven one-time push from server
**Initiator** | Client initiates and maintains the connection | Server initiates HTTP POST to a client URL
**Connection** | Long-lived (kept open) | Short-lived (per request)
**Protocol** | WebSocket protocol (ws:// or wss://) | HTTP/HTTPS (usually POST)
**Use Cases** | Chat, gaming, stock tickers, live notifications | Payment status updates, GitHub push events, Stripe events
**Setup Complexity** | Higher (needs state management, scaling) | Lower (just expose an HTTP endpoint)
**Scalability** | Harder to scale (needs connection handling) | Easier to scale (stateless HTTP requests)
**Security** | Needs protection from DoS, must manage sessions | Requires endpoint validation and secret keys
**Client Control** | Client can send & receive messages | Client only receives messages (passive)

----

### MQTT vs AMQP:
* MQTT (Message Queuing Telemetry Transport) and AMQP (Advanced Message Queuing Protocol) are both popular messaging protocols that facilitate asynchronous communication between applications. 
* **MQTT (Message Queuing Telemetry Transport)** is lightweight, publish-subscribe (pub/sub) protocol optimized for constrained devices, low-bandwidth networks, and applications requiring efficient telemetry data exchange.
* **AMQP (Advanced Message Queuing Protocol)** is more feature-rich, robust protocol emphasizing reliable and flexible messaging for enterprise-level applications, supporting a wider range of messaging patterns beyond pub/sub.


**Feature** | **MQTT (Message Queuing Telemetry Transport)** | **AMQP (Advanced Message Queuing Protocol)**
-- | -- | --
**Designed For** | Lightweight IoT communication | Enterprise messaging and broker interoperability
**Message Pattern** | Publish/Subscribe | Message Queuing (Point-to-Point), Pub/Sub, Routing
**Transport Protocol** | TCP | TCP
**Data Format** | Binary, very lightweight | Binary, more structured
**Broker Examples** | Mosquitto, EMQX, HiveMQ | RabbitMQ, Apache Qpid
**Use Cases** | IoT, mobile, constrained networks | Banking, enterprise integration, B2B systems


### EDI:
* **Electronic Data Interchange (EDI)** is the computer-to-computer exchange of business documents in a standard electronic format between trading partners. Specialized EDI software converts the document into a standardized EDI format, adhering to a specific standard like ANSI X12 (used in North America) or EDIFACT (used internationally). It can be used for order processing, inventory management, EDI in ecommerce between supplier and partners etc.

----

## Video Streaming Protocols
* Video streaming protocols are the methods used to deliver video over the internet or other networks. 

### HTTP Live Streaming (HLS)
* Developed by apple for iOS, Safari and widely adopted across platforms.
* Video is broken into small .ts or .m4s segments
* A manifest file (.m3u8) lists the available video chunks and bitrates.
* The client downloads and plays chunks one by one, adapting to bandwidth.
* Latency (usually 6–30 seconds)

### Dynamic Adaptive Streaming over HTTP (MPEG-DASH)
* Similar to HLS but more codec-agnostic (supports H.264, H.265, VP9, AV1, etc.) and standards-based.
* Uses .mpd manifest files and .m4s segments
* Not supported in Safari/iOS (without workarounds)

### Real-Time Messaging Protocol (RTMP)
* Developed by Adobe.
* Persistent connection between client and server.
* Streams audio, video, and data with low latency(~1–3 seconds).

### WebRTC (Web Real-Time Communication)
* Peer-to-peer, real-time.
* Ultra-low latency (~0.2–1 second)

### Real-Time Streaming Protocol (RTSP)
* Low latency
* Used in closed systems and LANs
* Not supported in most browsers

### Compare Video Protocols

**Protocol** | **Latency** | **Use Case** | **Browser Support** | **Adaptive Bitrate** | **Transport**
-- | -- | -- | -- | -- | --
**HLS** | 6–30 sec | VOD, Live | ✅ (except old browsers) | ✅ | HTTP (TCP)
**MPEG-DASH** | 6–30 sec | VOD, Live | ✅ (except Safari) | ✅ | HTTP (TCP)
**RTMP** | 1–3 sec | Live Ingest | ❌ (not native) | ❌ | TCP
**WebRTC** | ~0.5 sec | Live, Real-time | ✅ | ❌ | UDP
**RTSP** | < 1 sec | IP Cameras, LAN | ❌ (VLC, custom apps) | ❌ | RTP/UDP


