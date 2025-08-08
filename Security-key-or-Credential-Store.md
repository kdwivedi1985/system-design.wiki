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
