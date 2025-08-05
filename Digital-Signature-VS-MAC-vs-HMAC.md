### MAC (Message Authentication Code)
* A short, fixed-size tag generated using a secret key and a message to ensure data integrity and authentication. 
*  It uses a secret key to generate a fixed-size output (the MAC) from a variable-length message. This MAC is then appended to the message and transmitted. The receiver can then use the same secret key and algorithm to generate a MAC from the received message. If the generated MAC matches the received MAC, the message is verified as authentic and unaltered. 
* It is used for integrity and authentication (e.g., CBC-MAC, CMAC). 
* **Use Case**- Smart cards, embedded systems, low-level protocols [**MACs can be faster and simpler than hash-based options**.]
![image](https://github.com/user-attachments/assets/feb5acd4-1b2f-436b-9632-9e55e2193c17)

----

### Hash-based Message Authentication Code
* It used cryptographic hash function (like SHA-256) along with a secret key to produce the tag. It's more standardized and widely used. 
* It is used for integrity and authentication. [**Symmetric cryptography (Shared secret key) +  (HMAC-SHA256, HMAC-SHA1, etc.)**]. 
* **Use Cases**- API authentication (e.g., AWS), TLS, JWT, webhooks these includes SHA256.
![image](https://github.com/user-attachments/assets/34b5c22a-724c-4a52-992d-a99ad599b8e3)

----

### Digital Signature
* It is used for integrity, authentication, non-repudiation, Asymmetric cryptography (Public/Private key pair), (RSA, ECDSA, EdDSA)
UseCase- TLS cert, Secure email, legal docs (docusign)


Feature / Property | MAC | HMAC | Digital Signature
-- | -- | -- | --
Crypto Type | Symmetric | Symmetric (with hash) | Asymmetric
Key Type | Shared secret | Shared secret | Private/Public key pair
Integrity | ✅ | ✅ | ✅
Authentication | ✅ | ✅ | ✅
Non-repudiation | ❌ (anyone with key can forge) | ❌ | ✅ (only private key holder can sign)
Hash Function | Optional or not standard | Required (e.g., SHA-256) | Used before signing
Efficiency | Very fast | Fast | Slower (depends on key size, algorithm)
Tamper Detection | ✅ | ✅ | ✅
Public Verification | ❌ | ❌ | ✅
Example Algorithms | CBC-MAC, CMAC | HMAC-SHA256, HMAC-SHA1 | RSA, ECDSA, EdDSA
Used in | Internal systems, devices | API keys (e.g., AWS, Stripe) | TLS certs, PGP, blockchain, secure email

