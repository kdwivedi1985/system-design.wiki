### Web Application Security Issues
**Cross-Site Scripting (XSS)** :
  * Cross-Site Scripting (XSS) is a type of security vulnerability typically found in web applications. It allows attackers to inject malicious scripts into webpages that are viewed by other users. These scripts are usually written in JavaScript and can execute on the client side, allowing attackers to steal sensitive data, hijack user sessions, deface websites, or perform other malicious actions.
  * XSS can occur when a web application does not properly validate or sanitize user inputs, allowing malicious code to be embedded in the data. When another user loads a page containing the injected code, the script runs in their browser, potentially compromising the security and privacy of their session.
  * **Types**-  
     * **Stored XSS (Persistent XSS)**: The malicious script is permanently stored on the server (e.g., in a database, forum post, comment section) and is served to users who visit the affected page.
     * **Reflected XSS (Non-Persistent XSS)**: The malicious script is reflected off the web server, often as a result of a user interacting with a URL or submitting a form.
     * **DOM-based XSS**: In this case, the vulnerability exists in the client-side code (JavaScript), and the execution occurs when the malicious script is inserted into the DOM (Document Object Model).

* **How to protection from XSS attack?**:
     * Input Validation and Sanitization
     * Content Security Policy (CSP):, Avoid using eval(), innerHTML javascript function, When dynamically injecting data into HTML, CSS, JavaScript, or URLs, ensure that the data is properly escaped to prevent it from being executed as code.

* **Why iFrames are unsecure?**
    * <iframe> tags can be unsecure when used improperly, leading to various vulnerabilities, primarily related to Cross-Site Scripting (XSS), Clickjacking, and Malicious Content Injection.  E.g. An attacker might load a legitimate page inside an iframe on their malicious website and position the iframe so that it is invisible or covers something else, like a button.The user thinks they are interacting with the visible content, but they are unknowingly interacting with the embedded page (for example, clicking a hidden "Buy" button or "Transfer Funds" button).
   * **How to Make Iframes More Secure?**
       * Use the sandbox Attribute: As mentioned, the sandbox attribute provides an additional layer of security by restricting certain iframe actions (such as form submission or running JavaScript).
          * <iframe src="example.com" sandbox="allow-scripts allow-same-origin"></iframe> 
       * Apply Content Security Policy (CSP): CSP can be used to restrict the sources from which content can be loaded, including within iframes.
       * Set X-Frame-Options Header: To prevent your website from being embedded in iframes altogether (protecting against clickjacking), use the X-Frame-Options header with the values DENY or SAMEORIGIN.
       * Limit Cross-Origin Communication: Use the postMessage API to securely communicate between the iframe and the parent document when cross-origin communication is needed. Avoid exposing sensitive data through direct DOM access between the iframe and parent page.
----

**Cross-Site Request Forgery (CSRF)**:
* Cross-Site Request Forgery (CSRF) is a type of attack where a malicious actor tricks a user into performing an unwanted action on a web application in which the user is authenticated. This attack is carried out by exploiting the trust that a website has in the user's browser.
* In a CSRF attack, the attacker relies on the fact that the user is already logged in to the target site (e.g., an online bank, email service, or shopping website) and can use this to perform unauthorized actions on behalf of the user without their consent or knowledge.
  * Imagine you are logged into a banking application (bank.com) where you have a session that’s authenticated by a cookie. The bank allows you to transfer money by sending a POST request to:
     * POST https://bank.com/transfer 
  * with parameters like:   amount=1000   to_account=attacker_account
  * Now, the attacker sends you an email or a message with the following malicious link:
     * https://bank.com/transfer?amount=1000&to_account=attacker_account
* When you click on the link (because you are already logged in to the bank), your browser will automatically send this request to bank.com (because you're authenticated) and transfer money from your account to the attacker’s account without your knowledge.
* This is possible because the browser will include the session cookie automatically with the request to bank.com, making the request appear legitimate.

* **How to Protect your App from CSRF Attacks?**
  * A common defense against CSRF is to include a unique token with each request that is made by the user. This token is tied to the user's session and must be sent along with the request. The server can then verify that the token is valid before processing the request.
When the user logs in, the server generates a CSRF token and sends it as part of the page or form.
  * Every time the user submits a form or makes a request that could change data (e.g., transferring money), the CSRF token must be sent along with the request.
  * The server checks the token to ensure that the request is legitimate (and not forged).
  * **example**:
     * When the user logs into the banking app, the server generates a unique CSRF token and includes it in the HTML of the page.
     * When the user submits the form, the CSRF token is included in the request, making it look like this.

----

**SQL Injection (SQLi)**
* SQL Injection (SQLi) is a type of security vulnerability that allows an attacker to interfere with the queries made to a database by a web application. It occurs when an application improperly validates or sanitizes user input, allowing malicious SQL code to be inserted into the query. If the database query is improperly executed, it can lead to unintended behavior, such as unauthorized data access, deletion, or modification.
* Let's say you have a login form where users enter their username and password. The backend constructs a query to check whether the entered credentials match those in the database:
    * SELECT * FROM users WHERE username = 'user_input' AND password = 'user_input’;
	* If the input fields are not properly sanitized, an attacker can manipulate the input to perform a SQL injection. Add --, 
	    * SELECT * FROM users WHERE username = 'admin' --' AND password = ’’;
               * --, that will ignore everything after that and query will become like following
	          
                   * SELECT * FROM users WHERE username = 'admin’;
                       
                                       OR

                   * SELECT * FROM users WHERE username = 'admin' AND 1=1;
                   * SELECT * FROM users WHERE username = 'admin' AND 1=2;

----

**DDoS (Distributed Denial of Service)**
* A DDoS attack is when a large number of systems flood a target (like a server or website) with traffic, overwhelming it and making it unavailable to legitimate users.
* **Common DDOS Attacks**:
    * Volumetric Attacks (e.g. UDP floods, ICMP floods)
    * Protocol Attacks (e.g. SYN flood)
    * Application Layer Attacks (e.g. HTTP floods)

----

### Web Security and Firewalls
**WAF (Web Application Firewall)** : A WAF is a security solution that filters, monitors, and blocks HTTP/HTTPS traffic to and from a web application. WAF can protect from following issues:
   * SQL Injection
   * Cross-site Scripting (XSS)
   * File Inclusion
   * Cross-site Request Forgery (CSRF)
   * And other OWASP(Open Worldwide Application Security Project) threats.

* It analyzes incoming traffic and applies predefined rules/policies and **blocks or flags any suspicious traffic**.

* **Common WAF Tools**: Cloudflare WAF, AWS WAF, Azure WAF, ModSecurity (open source), Imperva, F5 and Akamai etc.

----
**DDoS (Distributed Denial of Service) Protection**
  * **Use a DDoS Mitigation Service**: Cloudflare, AWS Shield, Akamai, etc.
  * **Rate Limiting & Throttling**: Limit requests per IP
  * **Anycast Network Distribution**: Distribute traffic globally to avoid a single point of failure
  * **Web Application Firewall (WAF)**: Some layer-7 (application layer) DDoS attacks can be mitigated with WAF
  * **CDNs (Content Delivery Networks)**: Reduce server load by serving cached content
  * **Auto Scaling and Load Balancers**: Absorb and distribute traffic spikes

----
**WAF vs DDOS**

**Feature** | **WAF** | **DDOS Protection**
-- | -- | --
**Area** | Web application attacks | Traffic volume-based attacks
**Targeted Layer** | Layer 7 (App Layer) | Layers 3, 4, and 7
**Tools** | Akamai, AWS WAF, ModSecurity | F5 Cloudflare, AWS Shield
**Protection** | XSS, SQLi, CSRF | Traffic spikes, flooding

