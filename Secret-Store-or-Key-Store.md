### Secret Store or Key Store
* A Software or hardware-based repository used to securely store sensitive security credentials is called Key Store, Secure Store, or Secret Store.
* We can use Secret Store for Cryptographic keys (private/public), Digital certificates, Passwords, API keys, Access tokens, Secrets and configuration values.

* **Benefits of a Secret Store**
    * **Centralized Secret Management** : Stores all secrets (API keys, DB passwords, tokens, certificates) in one place.
    * **Improved Security** : Secrets are stored encrypted at rest and in transit.
    * **Fine-Grained Access Control** : Integrates with IAM (Identity and Access Management) systems.
    * **Automated Secret Rotation** : Many secret stores support automatic key/secret rotation.
    * **Auditability and Monitoring** : Logs all access to secrets (who accessed what, when, and how).
    * **Secure Integration with Applications** : Most secret managers offer API or SDK access, so apps can fetch secrets securely at runtime.
    * **Environment Isolation** : Secrets can be scoped per environment (e.g., dev, staging, prod), preventing accidental cross-use.
    * **Scalability** : Secret stores scale with your application infrastructure. It supports large numbers of secrets across microservices, containers, VMs, or serverless platforms.
    * **Versioning & Recovery** : Many secret stores support versioning and rollback of secrets.
    * **Compliance and Regulatory Support** : Helps meet standards like: PCI-DSS, GDPR, HIPAA, ISO 27001

* **Example of Secret Stores** : HashiCorp Vault, AWS Secrets Manager

### HSM (Hardware Security Module)
* It is a physical device (or a virtual appliance) designed to securely generate, store, and manage cryptographic keys used in encryption, decryption, authentication, and digital signing.
* HSMs are used to protect sensitive cryptographic operations and keys from theft, tampering, and unauthorized access.
* We can use an HSM for:
   * Handling high-value cryptographic keys
   * Comply with security regulations (e.g., FIPS 140-2, PCI-DSS)
   * Manage digital identities, certificates, or financial transactions.
* **Examples of HSM Devices**:
   * **YubiHSM 2 – by Yubico**: A compact, USB-based HSM
   * **AWS CloudHSM (Virtual HSM in the cloud)**: Fully managed HSM as a Service from Amazon
   * **Smart Cards and USB Tokens (Mini-HSMs)**: YubiKey etc, which is used for 2FA / MFA, SSH key storage or Digital document signing.
