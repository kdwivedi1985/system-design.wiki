### Web Application Security Issues
**Cross-Site Scripting (XSS)** :
  * Cross-Site Scripting (XSS) is a type of security vulnerability typically found in web applications. It allows attackers to inject malicious scripts into webpages that are viewed by other users. These scripts are usually written in JavaScript and can execute on the client side, allowing attackers to steal sensitive data, hijack user sessions, deface websites, or perform other malicious actions.
XSS can occur when a web application does not properly validate or sanitize user inputs, allowing malicious code to be embedded in the data. When another user loads a page containing the injected code, the script runs in their browser, potentially compromising the security and privacy of their session.
Types-  
Stored XSS (Persistent XSS): The malicious script is permanently stored on the server (e.g., in a database, forum post, comment section) and is served to users who visit the affected page.
Reflected XSS (Non-Persistent XSS): The malicious script is reflected off the web server, often as a result of a user interacting with a URL or submitting a form.
DOM-based XSS: In this case, the vulnerability exists in the client-side code (JavaScript), and the execution occurs when the malicious script is inserted into the DOM (Document Object Model).
Protection- Input Validation and Sanitization, Content Security Policy (CSP):, Avoid using eval(), innerHTML javascript function, When dynamically injecting data into HTML, CSS, JavaScript, or URLs, ensure that the data is properly escaped to prevent it from being executed as code.

**Cross-Site Request Forgery (CSRF)**
**SQL Injection (SQLi)**
