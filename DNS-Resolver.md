### How does a DNS resolver work?

<img width="1600" height="640" alt="AD_4nXdrO7pF478q_A_ynSrIjefUJyyUNo6bs19EiU0HDlu2Wcse0PQoSGQLEkfVudMQAWJSdUnPvO74AzbE4kyKOZf_7l7YEGcRUiX-SANHm5Eq5IMBSdknaMxd" src="https://github.com/user-attachments/assets/2896e97a-67f7-4216-a028-17f85781478d" />


* **User Request**- When we type a domain name like https://shop.xyz.com/ into our browser, our computer starts the process of finding the corresponding IP address to connect to the website. 
  * shop.xyz.com - host/domain
  * shop - is subdomain
  * xyz- second-level domain
  * com - top level domain (TLD)

----
* **User request takes following steps**:
  * **Check Local Cache**- The first place our system looks is in its local cache, which may include:
     * **Browser Cache**: The browser might have recently stored the IP address if we’ve visited the site before. Chache for 60 sec or so
        * Run chrome://net-internals/#dns on browser
         * Type in the dns, it will return the cached IP
     * **Operating System (OS) Cache**: The OS maintains a DNS cache to speed up lookups. DNS resolver cache (also called the DNS cache).
       * Windows: ipconfig /displaydns
       * Linux: systemd-resolve –statistics
         * Has ttl, can be changed
     * **Router Cache**: Our router might also store previously requested IP addresses.
   * If the IP address is found in any of these caches, the process ends here and the browser connects to the website. Otherwise, the process moves forward.
     * **Check Host Files**: If the IP address is not in the local cache, the system may check host files, which are manually configured mappings of domain names to IP addresses. This is rare in modern systems, but it might still be used for certain network configurations.

  * If no IP address found locally

    * **Query DNS Resolver**: If no IP address is found locally, the request is sent to a DNS Resolver. The Resolver is a server provided by our Internet Service Provider (ISP) or a public DNS service like Google DNS (8.8.8.8) or Cloudflare (1.1.1.1). The Resolver acts as the intermediary that communicates with various DNS servers to find the IP address.
Contact the Root Server: Resolver first contacts the Root DNS Server which is the starting point for DNS lookups. The Root server doesn’t know the exact IP address of https://shop.xyz.com/ but directs the query to the Top-Level Domain (TLD) Server responsible for .org, .com etc. 
    * **Query TLD Server**: Resolver sends the query to the TLD Server for .com domains. The TLD server handles domain names ending in .com and knows where to find the authoritative nameserver for [xyz.com](https://shop.xyz.com/).

    * **Query the Authoritative Named Server**: The Resolver then queries the authoritative nameserver for *.[xyz.com](https://shop.xyz.com/). This server is responsible for storing DNS records for the domain, including the mapping of the domain name to its IP address.
Retrieve the IP Address: Authoritative nameserver responds to the Resolver with the exact IP address (e.g., 192.0.2.1) for https://shop.xyz.com/.
    * **Return IP Address to Computer**: Resolver receives the IP address from the authoritative nameserver and sends it back to our computer. At this point, our computer knows how to connect to the website.
    * **Connect to the Real Server**: With the IP address in hand, our browser sends a request to the real server that hosts https://shop.xyz.com/. This server processes the request and sends the necessary data back to our browser and Website Loads
Our browser receives the response from the real server and the website content is displayed on our screen. All of this happens in just milliseconds, making the process seamless for the user.