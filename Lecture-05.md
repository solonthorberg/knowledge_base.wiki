
# Lecture 5 – Cryptography

## Lecture Notes

### 1. Introduction

Cryptography is used to protect information through mathematical techniques. Different cryptographic primitives serve different security purposes, including confidentiality, integrity, authenticity, and non-repudiation.

An important lesson from this lecture is that choosing the correct cryptographic primitive matters just as much as implementing it correctly.

### 2. Cryptographic Primitives


| Primitive | Main purpose | Important limitation |
|---|---|---|
| Hash function | Detect changes to data | Does not provide secrecy or authentication by itself |
| Symmetric encryption | Protect confidentiality using a shared key | Encryption alone does not guarantee integrity |
| Asymmetric encryption | Encrypt data using a public/private key pair | Slower than symmetric encryption |
| MAC / HMAC | Verify message integrity and authenticity using a shared secret | Does not provide non-repudiation |
| Digital signature | Verify integrity and authenticity | Requires a trusted public key |


<p><strong><span>Example:</span></strong><span> If Alice wants to send Bob a confidential message, she can use encryption to hide its contents. If Bob also needs to verify that the message was not modified, they need an integrity-protection mechanism, such as authenticated encryption.</span></p><p><strong><span>Key takeaway:</span></strong><span> No single cryptographic primitive solves every security problem. The correct choice depends on what we want to protect and against which threats.</span></p><p><em><span>Source: T-401-ICYB, Lecture 5 – Cryptography, slides 9–17.</span></em></p>

### 3. Cryptographic Hash Functions

A cryptographic hash function converts an input of any length into a fixed-size output called a **hash value** or **digest**.

A cryptographic hash function should be deterministic, one-way, and resistant to certain types of attacks. Even a small change in the input should produce a significantly different hash value, known as the **avalanche effect**.

#### Important Security Properties

- **Preimage Resistance:** Given a hash value, it should be computationally difficult to find an input that produces that hash.
- **Second-Preimage Resistance:** Given an existing input, it should be difficult to find a different input with the same hash.
- **Collision Resistance:** It should be difficult to find any two different inputs that produce the same hash.
- **Avalanche Effect:** A small change in the input should cause a substantial change in the output.

#### Real-World Examples

**Flame Malware (2012):** Attackers exploited an MD5 collision to forge a Microsoft code-signing certificate. This demonstrated the security risks of weak collision resistance.

**SHAttered (2017):** Researchers demonstrated that two different PDF files could produce the same SHA-1 hash, proving a practical collision attack against SHA-1.

#### Key Takeaway

Hash functions can help detect changes to data, but an ordinary unkeyed hash does not provide confidentiality or authenticate the sender. Different hash security properties protect against different types of attacks, and they can fail independently.

**Source:** Lecture 05 – Cryptography, Stephan Schiffel, Reykjavik University, 27 November 2026, slides 10–11 and 19–21.

<h3><span>4. Secure Password Storage</span></h3><p><span>Servers should not store user passwords in plaintext. Instead, they should store the output of a password hashing function and compare it during login.</span></p><p><span>General-purpose hash functions such as SHA-256 are designed to be fast. This makes them unsuitable for password storage because an attacker who obtains a password database can test large numbers of password guesses offline.</span></p><h4><span>Password Hashing Algorithms</span></h4><ul><li><p><strong><span>Argon2id:</span></strong><span> A memory-hard password hashing algorithm recommended as the first choice.</span></p></li><li><p><strong><span>scrypt:</span></strong><span> A memory-hard alternative that makes password guessing computationally expensive.</span></p></li><li><p><strong><span>bcrypt:</span></strong><span> A well-established and widely supported password hashing algorithm.</span></p></li><li><p><strong><span>PBKDF2:</span></strong><span> Uses repeated iterations to increase the cost of password guessing.</span></p></li></ul><p><span>These algorithms use a configurable </span><strong><span>work factor</span></strong><span>, allowing the cost of password verification to increase over time.</span></p><h4><span>Salt, Pepper, and Nonce</span></h4>
Term | Purpose | Secret?
-- | -- | --
Salt | A unique random value stored with each user's password hash, reducing the effectiveness of precomputed attacks | No
Pepper | An additional shared secret stored separately from the password database | Yes
Nonce | A value used once in cryptographic operations, such as encryption or signing | No

<h4><span>Example</span></h4><p><span>If two users choose the same password, using different salts produces different password hashes. An attacker cannot efficiently use one precomputed table against all users.</span></p><p><span>However, </span><strong><span>salting does not prevent password guessing</span></strong><span>. The password hashing algorithm must also make each guess expensive.</span></p><h4><span>Key Takeaway</span></h4><p><span>Secure password storage requires a dedicated password hashing function, a unique salt for each user, and an appropriate work factor. A pepper can provide additional protection if it is stored separately from the password database.</span></p><p><em><span>Source: T-401-ICYB, Lecture 5 – Cryptography, slides 23–30.</span></em></p>

### 5. Random Number Generation

Random numbers are important in cryptography because they are used to create private keys, shared keys, salts, and nonces. If these values are predictable, attackers may be able to guess them and break the security of a system.

#### PRNG and CSPRNG

- **PRNG (Pseudo-Random Number Generator):** Produces numbers that look random, but knowing its internal state can make future outputs predictable.
- **CSPRNG (Cryptographically Secure PRNG):** Designed to produce unpredictable random numbers suitable for cryptographic use.

Operating systems collect randomness from events such as interrupt timings, keyboard activity, and disk latency. On Linux, programs can obtain secure random values through `/dev/urandom` or `getrandom()`.

#### Real-World Examples

**Debian OpenSSL Bug (2008):** A software patch reduced the randomness used by OpenSSL to generate keys. This made the number of possible keys small enough for attackers to guess. Keys created on affected systems had to be replaced.

**PlayStation 3 (2010):** Sony used a constant nonce when creating digital signatures. Reusing the same nonce allowed attackers to recover the private signing key.

#### Key Takeaway

Cryptographic security depends on unpredictable random values. Even if an encryption or signing algorithm is mathematically secure, weak random number generation can make its keys vulnerable.

*Source: T-401-ICYB, Lecture 5 – Cryptography, slides 31–38.*

<h3><span>6. Symmetric and Asymmetric Encryption</span></h3><p><span>Symmetric and asymmetric encryption have different strengths and weaknesses. In practice, they are often used together to establish secure communication.</span></p><h4><span>Symmetric vs. Asymmetric Encryption</span></h4>
Type | How it works | Main advantage | Main limitation
-- | -- | -- | --
Symmetric encryption | Both sides use the same shared key | Fast and suitable for encrypting data | Both sides need to share a secret key first
Asymmetric encryption | Uses a public key and a private key | Does not require a pre-shared secret | Slower and suitable for smaller inputs

<p><span>The main idea is to use asymmetric cryptography to establish a shared secret and then use symmetric encryption to protect the actual data.</span></p><h4><span>Diffie-Hellman Key Exchange</span></h4><p><span>Diffie-Hellman allows two people to agree on a shared secret over a public connection.</span></p><p><span>Each person combines their own private value with the other person's public value. This allows both sides to calculate the same shared secret without directly sending that secret over the network.</span></p><p><span>Similar ideas are used in TLS 1.3, SSH, end-to-end messaging applications such as Signal and WhatsApp, and WPA3.</span></p><h4><span>Man-in-the-Middle Attack (MitM)</span></h4><p><span>Key agreement alone does not prove who is on the other side of a connection.</span></p><p><span>For example, Alice may think she has established a secure connection with Bob, while an attacker named Eve has created separate encrypted connections with both Alice and Bob.</span></p><p><span>Both connections can be encrypted, but Eve may still be able to read and change the messages passing between them.</span></p><h4><span>Key Takeaway</span></h4><p><span>Symmetric encryption is fast, while asymmetric cryptography helps establish shared secrets without a pre-existing shared key. However, encryption and key agreement alone do not prove the identity of the other person. Authentication is also necessary.</span></p><p><em><span>Source: T-401-ICYB, Lecture 5 – Cryptography, slides 39–43.</span></em></p>

### 7. Certificates and Trust

A digital certificate connects a public key to a name or identity. It is a signed statement issued by a Certificate Authority (CA).

Certificates are used in HTTPS, TLS, smart cards, and Secure Boot. A common certificate format is **X.509**.

#### Certificate Chain of Trust

Browsers use a chain of certificates to decide whether a website's certificate can be trusted.

- **Leaf Certificate:** The certificate used by a website.
- **Intermediate Certificate:** A certificate issued by another CA that can sign website certificates.
- **Root Certificate:** A trusted certificate already included in the operating system or browser's trust store.

The browser trusts the website certificate because an intermediate CA signed it. It trusts the intermediate CA because a root CA signed it.

The root is trusted because it is already installed on the user's device. This trust list is usually chosen by the operating system or browser vendor, not by the user.

#### Real-World Example: eMudhra (2026)

In October 2026, eight intermediate CA certificates from eMudhra were affected by weak private keys.

Because these intermediate certificates were connected to trusted root certificates, the problem could affect users worldwide.

This example shows that a mistake made by one Certificate Authority can affect people who have never directly chosen to trust that company.

#### Certificate Transparency

Certificate Transparency (CT) is a system where issued certificates are recorded in public, append-only logs.

These logs make it easier to monitor certificate issuance and detect suspicious certificates.

According to the lecture, no fraudulent certificates were found in the Certificate Transparency logs during the eMudhra incident.

#### Key Takeaway

A certificate helps connect a public key to an identity, but trust depends on the entire certificate chain. Browsers and operating systems decide which root authorities to trust, so a problem with one CA can affect many users.

*Source: T-401-ICYB, Lecture 5 – Cryptography, slides 44–48.*

### 8. Key Lifecycle

Cryptographic keys need to be generated, stored, shared, and sometimes replaced. A secure key is not only about how it is created, but also how it is managed throughout its lifetime.

#### SSH Keys

In Lab 2, we generated an SSH key pair using:

`ssh-keygen -t ed25519`

This creates two files:

- **id_ed25519.pub:** The public key, which can be shared with other people or servers.
- **id_ed25519:** The private key, which must be kept secret.

The public key allows a server to recognise a user, while the private key is used to prove that the user owns the corresponding key.

#### How Does a Server Trust Your Key?

In our university labs, SSH keys are connected to our university accounts through Canvas.

The process works as follows:

1. We log in using our Reykjavik University credentials.
2. Canvas verifies our identity and stores our public key.
3. The lab server retrieves the public key and adds it to `~/.ssh/authorized_keys`.
4. The server then accepts authentication using the corresponding private key.

This shows that trust does not always depend on digital certificates. In this example, the server trusts our public key because it trusts the authentication process used by Canvas.

#### What Happens If a Key Is Leaked?

If a private key is exposed, we should consider:

- Where is the key stored, and who can access it?
- How can the key be replaced?
- Which servers or systems still trust the old key?
- How long will it take to remove all copies and update the systems that depend on it?

The eMudhra incident discussed in the lecture is an example of why replacing compromised keys and certificates can be difficult.

#### Key Takeaway

Creating a secure key is only the beginning. Keys must also be protected, managed, and replaced when necessary. If a private key is leaked, simply creating a new key is not enough. Systems that trust the old key must also be updated.

*Source: T-401-ICYB, Lecture 5 – Cryptography, slides 49–52.*

<h3><span>9. Summary</span></h3><p><span>Cryptography provides different tools for protecting information. It is important to choose the right tool for each security problem.</span></p><h4><span>Choosing the Right Cryptographic Tool</span></h4>
What you want to do | What to use
-- | --
Detect accidental changes to data | Hash function
Store passwords securely | Argon2id
Keep data secret during transmission | Symmetric encryption with AEAD
Prove a message is genuine to someone who shares your key | MAC (HMAC)
Prove a message is genuine to anyone | Digital signature
Agree on a shared key with someone you have not met | Key agreement with certificates

<h4><span>Important Security Practices</span></h4><ul><li><p><strong><span>Do not create your own cryptographic algorithms.</span></strong><span> Use trusted implementations and their recommended defaults.</span></p></li><li><p><strong><span>Keep private keys secret.</span></strong><span> Never store them in public repositories or logs.</span></p></li><li><p><strong><span>Use secure random values.</span></strong><span> Generate keys and nonces using the operating system.</span></p></li><li><p><strong><span>Replace compromised keys.</span></strong><span> Keys that are leaked or easy to guess should not continue to be used.</span></p></li><li><p><strong><span>Renew certificates before they expire.</span></strong></p></li><li><p><strong><span>Use salts when storing passwords.</span></strong><span> Increase the password hashing work factor over time.</span></p></li><li><p><strong><span>Use authenticated encryption (AEAD).</span></strong><span> Encryption alone may not protect data from being modified.</span></p></li></ul><h4><span>Key Takeaway</span></h4><p><span>Cryptographic algorithms are not always the weakest part of a security system. Problems often come from weak keys, poor key management, incorrect configurations, or using the wrong cryptographic tool.</span></p><p><em><span>Source: T-401-ICYB, Lecture 5 – Cryptography, slides 53–55.</span></em></p>

## Further Studies / Q&A

### Q1. How could a Certificate Authority detect a very weak private key?

A Certificate Authority (CA) could check whether a private key was generated using a secure random number generator and whether it has enough randomness.

In the eMudhra case, some private keys were extremely small and easy to guess. They still worked correctly for signing, so normal functional tests did not detect the problem.

This shows that checking whether a key works is not enough. The key generation process also needs to be checked.

**Sources:**
- Lecture 05 – Cryptography, slides 5 and 38.
- [[NIST SP 800-90B – Recommendation for the Entropy Sources Used for Random Bit Generation](https://csrc.nist.gov/pubs/sp/800/90/b/final)](https://csrc.nist.gov/pubs/sp/800/90/b/final)

### Q2. What is Forward Secrecy, and why is it important?

Forward Secrecy protects past encrypted communications even if a server's long-term private key is stolen later.

For example, an attacker might record encrypted HTTPS traffic today and steal the server's private key next year.

When temporary session keys are created using an ephemeral key exchange, such as Diffie-Hellman, stealing the long-term private key later should not reveal the old session keys.

This is important because it reduces the damage caused by a future private key leak.

**Sources:**
- Lecture 05 – Cryptography, slides 41–43 and 57.
- [[RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)](https://www.rfc-editor.org/rfc/rfc8446.html)

<h2><span>Terminology</span></h2>
Term | Definition | Context / Example | Related Concepts
-- | -- | -- | --
Cryptography | The use of mathematical techniques to protect information. | Encryption protects messages from being read by others. | Encryption, Integrity
Hash Function | A function that converts data into a fixed-size hash value. | A file hash can help detect changes to the file. | Integrity, SHA-256
Preimage Resistance | It should be difficult to find an input from its hash value. | An attacker tries to find a password matching a stolen hash. | Hash Function
Second-Preimage Resistance | It should be difficult to find another input with the same hash as a given input. | An attacker tries to replace an existing signed document. | Hash Function, Digital Signature
Collision Resistance | It should be difficult to find two different inputs with the same hash. | The SHAttered attack demonstrated a SHA-1 collision. | SHA-1, MD5
Symmetric Encryption | Encryption that uses the same shared key for encryption and decryption. | Two people use a shared key to protect messages. | Confidentiality, AEAD
Asymmetric Encryption | Encryption that uses a public key and a private key. | Alice encrypts a message using Bob's public key. | Public Key, Private Key
MAC / HMAC | A method that uses a shared secret to verify message integrity and authenticity. | Bob checks whether a message came from someone who knows their shared secret. | Integrity, Authentication
Digital Signature | A method that uses a private key to sign data and a public key to verify it. | A software publisher signs an update. | Public Key, Authenticity
AEAD | Authenticated encryption that protects both confidentiality and integrity. | Used to protect data during secure communication. | Symmetric Encryption
Salt | A unique random value added during password hashing. | Two users with the same password can have different stored hashes. | Argon2id, Password Hashing
Pepper | A secret value used in password hashing and stored separately from the database. | A server keeps its pepper in a secure vault. | Salt, Password Hashing
Nonce | A value intended to be used only once in a specific cryptographic operation. | Reusing a signing nonce caused problems with the PlayStation 3. | Randomness, Digital Signature
Work Factor | A setting that controls how expensive password hashing is. | Increasing the work factor makes password guessing slower. | Argon2id, bcrypt
CSPRNG | A random number generator designed to produce unpredictable values for cryptography. | Used to generate secure private keys. | PRNG, Randomness
Diffie-Hellman | A method that allows two parties to agree on a shared secret over a public connection. | Alice and Bob establish a shared key without sending the secret directly. | Key Exchange, Symmetric Encryption
Man-in-the-Middle (MitM) | An attack where someone secretly intercepts communication between two parties. | Eve creates separate connections with Alice and Bob. | Authentication, Key Exchange
Certificate Authority (CA) | An organisation that issues and signs digital certificates. | A CA signs a website certificate. | Digital Certificate, Trust
Digital Certificate | A signed statement connecting a public key to an identity. | An HTTPS certificate connects a public key to a website name. | CA, X.509
Root Certificate | A certificate already trusted by an operating system or browser. | A browser uses a trusted root to validate a certificate chain. | Trust Store, CA
Intermediate Certificate | A certificate used by a CA to sign other certificates. | An intermediate CA signs a website certificate. | Root Certificate, Leaf Certificate
Certificate Transparency | A system that records issued certificates in public logs. | Public logs help detect suspicious certificate issuance. | CA, Digital Certificate
Private Key | A secret key that must be protected from other people. | The SSH file id_ed25519 contains a private key. | Public Key, SSH
Public Key | A key that can be shared and used for encryption or signature verification. | The SSH file id_ed25519.pub can be uploaded to a server. | Private Key, Digital Signature
Key Rotation | Replacing a cryptographic key and updating systems that use it. | A leaked SSH key must be replaced and removed from trusted servers. | Private Key, Key Lifecycle
Forward Secrecy | Protection that prevents a later compromise of a long-term key from exposing earlier sessions. | Old TLS traffic remains protected when ephemeral session keys are used correctly. | Diffie-Hellman, TLS

<p><strong><span>Source:</span></strong><span> T-401-ICYB, Lecture 05 – Cryptography, Stephan Schiffel, Reykjavik University, 27 November 2026.</span></p>