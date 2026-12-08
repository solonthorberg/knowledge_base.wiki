<h2><span>Lecture 5 – Cryptography</span></h2><h3><span>1. Introduction</span></h3><p><span>Cryptography is used to protect information through mathematical techniques. Different cryptographic primitives serve different security purposes, including confidentiality, integrity, authenticity, and non-repudiation.</span></p><p><span>An important lesson from this lecture is that choosing the correct cryptographic primitive matters just as much as implementing it correctly.</span></p><h3><span>2. Cryptographic Primitives</span></h3>
Primitive | Main purpose | Important limitation
-- | -- | --
Hash function | Detect changes to data | Does not provide secrecy or authentication by itself
Symmetric encryption | Protect confidentiality using a shared key | Encryption alone does not necessarily provide integrity
Asymmetric encryption | Encrypt data using a public/private key pair | Slower than symmetric encryption
MAC / HMAC | Verify message integrity and authenticity using a shared secret | Does not provide non-repudiation
Digital signature | Verify integrity, authenticity, and support non-repudiation | Requires a trustworthy public key

<p><strong><span>Example:</span></strong><span> If Alice wants to send Bob a confidential message, she can use encryption to hide its contents. If Bob also needs to verify that the message was not modified, they need an integrity-protection mechanism, such as authenticated encryption.</span></p><p><strong><span>Key takeaway:</span></strong><span> No single cryptographic primitive solves every security problem. The correct choice depends on what we want to protect and against which threats.</span></p><p><em><span>Source: T-401-ICYB, Lecture 5 – Cryptography, slides 9–17.</span></em></p>