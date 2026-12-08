# Lecture 5 – Cryptography

## Lecture Notes

### 1. Cryptographic Primitives

Different cryptographic tools have different purposes:

- **Hash:** Detects changes to data but does not provide authentication by itself.
- **Symmetric encryption:** Protects confidentiality using a shared key.
- **Asymmetric encryption:** Uses a public/private key pair.
- **MAC (HMAC):** Provides integrity and authenticity using a shared secret.
- **Digital signature:** Uses a private key to sign and a public key to verify.

Choosing the correct tool is important because no single method provides every security property.

### 2. Hash Functions and Password Storage

Cryptographic hash functions should provide preimage resistance, second-preimage resistance, and collision resistance.

The Flame (2012) and SHAttered (2017) attacks showed weaknesses in MD5 and SHA-1 collision resistance.

Passwords should not be stored in plaintext or hashed directly using fast functions such as SHA-256.

- **Argon2id:** Recommended password hashing algorithm.
- **Salt:** A unique random value stored with each password hash.
- **Pepper:** An additional secret stored separately.
- **Work factor:** Makes password guessing more expensive.

### 3. Random Numbers and Keys

Cryptographic keys must be unpredictable. A CSPRNG provides secure random values, unlike an ordinary PRNG.

The Debian OpenSSL bug (2008) showed how weak randomness can produce predictable keys.

The PlayStation 3 incident (2010) showed how reusing a signing nonce can expose a private key.

Private keys must be protected and replaced if compromised.

### 4. Encryption and Key Exchange

Symmetric encryption is fast but requires a shared key. Asymmetric cryptography is slower but helps establish secure communication without a pre-shared secret.

Diffie-Hellman allows two parties to agree on a shared secret over a public connection.

However, key agreement alone does not prove the identity of the other party. Without authentication, a Man-in-the-Middle (MitM) attack is possible.

### 5. Certificates and Trust

A digital certificate connects a public key to an identity.

Browsers verify certificates through a chain of trust:

**Root CA → Intermediate CA → Website Certificate**

The eMudhra incident (2026) showed how weak CA private keys can affect many users.

Certificate Transparency provides public logs to help monitor certificate issuance.

**Main takeaway:** Secure cryptography depends not only on strong algorithms but also on correct implementation, random number generation, and key management.

*Source: T-401-ICYB, Lecture 05 – Cryptography, Stephan Schiffel, 2026.*

---

## Further Studies / Q&A

**Q1. Why is secure randomness important?**

Weak random numbers can make private keys predictable, even when the cryptographic algorithm itself is secure.

**Q2. What is Forward Secrecy?**

Forward Secrecy protects earlier encrypted sessions if a server's long-term private key is compromised later, provided suitable ephemeral key exchange is used.

*Further reading: [[RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)](https://www.rfc-editor.org/rfc/rfc8446.html).*

## Terminology

- **Hash:** A fixed-size value calculated from data.
- **HMAC:** Verifies message integrity and authenticity using a shared secret.
- **Salt:** A unique random value used in password hashing.
- **CSPRNG:** A secure random number generator.
- **Nonce:** A value intended to be used once.
- **Diffie-Hellman:** A method for agreeing on a shared secret.
- **Certificate Authority:** An organisation that issues digital certificates.
- **Forward Secrecy:** Protects past sessions against later long-term key compromise.

## Tools and Commands

**SSH key generation (Linux, macOS, Windows):**

```bash
ssh-keygen -t ed25519
```

Generates an SSH public/private key pair.

**Secure random bytes (Linux):**

```bash
head -c 16 /dev/urandom
```

Reads 16 random bytes from the operating system.

Documentation: [[OpenSSH](https://man.openbsd.org/ssh-keygen)](https://man.openbsd.org/ssh-keygen)

## Online Resources

**OWASP Password Storage Cheat Sheet**  
https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

Explains password hashing, salts, and Argon2id.  
*Tags: Password Security, Argon2id*

**Debian OpenSSL Vulnerability (CVE-2008-0166)**  
https://security-tracker.debian.org/tracker/CVE-2008-0166

Explains how weak randomness affected cryptographic keys.  
*Tags: OpenSSL, Randomness*