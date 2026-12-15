
# Lecture 08 – Web Security

## Lecture Notes

### 1. Attack Surface

The golden rule of web security is **never trust the client**.

Users can modify HTML, bypass JavaScript validation, change HTTP headers and edit cookies. Security validation must therefore take place on the server.

The web attack surface includes:

- Server: forms, uploads, URL parameters, cookies and API endpoints.
- Client: browser scripts, local storage and third-party JavaScript.
- Human: phishing, social engineering and account recovery.

### 2. OWASP

The Open Worldwide Application Security Project (OWASP) provides resources for improving software security.

The OWASP Top 10 identifies major web application security risks, including broken access control, security misconfiguration and software supply chain failures.

### 3. Common Web Vulnerabilities

| Vulnerability | Description | Prevention |
|---|---|---|
| SQL Injection | Untrusted input is interpreted as SQL code | Parameterised queries |
| IDOR | Accessing another user's object without authorisation | Server-side ownership checks |
| Path Traversal | Accessing files outside the intended directory | Validate resolved paths |
| Local File Inclusion | Including unintended local files | Fixed mappings of permitted files |
| XSS | Executing malicious scripts in another user's browser | Context-aware output encoding |
| Broken Authentication | Weak authentication or session management | MFA and standard authentication libraries |

UUIDs can make object enumeration harder, but they do not replace authorisation checks.

### 4. Cross-Site Scripting (XSS)

- Stored XSS: malicious input is stored and later displayed to users.
- Reflected XSS: malicious input is immediately returned in a response.
- DOM-based XSS: unsafe browser-side JavaScript processes untrusted data.
- Attribute injection: untrusted input breaks out of an HTML attribute.

Defences include context-aware output encoding, HttpOnly cookies and Content Security Policy (CSP).

HttpOnly prevents JavaScript from reading protected cookies, but an XSS vulnerability may still allow actions on behalf of the victim.

### 5. Authentication and Delegated Identity

- OAuth 2.0: delegates authorisation through scoped access tokens.
- OpenID Connect (OIDC): adds an identity layer to OAuth 2.0.
- Single Sign-On (SSO): allows multiple applications to trust one identity provider.
- JWT: contains a header, payload and signature. Base64url encoding is not encryption.
- Passkeys: use public-key authentication and are bound to the website's origin.

In the OAuth authorisation code flow, the user authenticates with an identity provider, the application receives an authorisation code, and the code is exchanged for an access token.

Security measures include exact redirect URI matching, PKCE, state validation and limited token permissions.

### 6. Defence in Depth

Web applications should combine multiple security controls:

- Least privilege for application and database accounts.
- Server-side authentication and authorisation.
- Secure configuration and dependency management.
- Logging, monitoring and security testing.

Automated scanners can identify many known vulnerabilities, but they may miss business logic and authorisation problems.

**Main takeaway:** Never make security decisions based solely on information controlled by the client.

*Source: T-401-ICYB, Lecture 08 – Web Security, Stephan Schiffel, 2 December 2026.*

---

## Further Studies / Q&A

**Q1. What is the difference between CSRF and XSS?**

CSRF tricks an authenticated browser into sending an unwanted request. XSS executes untrusted scripts within a victim's browser.

CSRF can be mitigated using anti-CSRF tokens, SameSite cookies and origin validation. It belongs to Broken Access Control in the OWASP Top 10.

**Q2. What is SSRF?**

Server-Side Request Forgery occurs when an application makes unintended server-side requests based on user-controlled input.

Defences include destination allowlists, URL validation and network restrictions. SSRF was A10 in OWASP 2021 and is included under Broken Access Control in OWASP 2025.

**Q3. What is insecure deserialisation?**

Insecure deserialisation occurs when untrusted serialised data is processed without sufficient protection. It may lead to unauthorised actions or code execution.

Avoid deserialising untrusted objects and verify data integrity. It is associated with Software or Data Integrity Failures.

---

## Terminology

- **Attack Surface:** All points through which a system can be attacked.
- **SQLi:** Injection of untrusted input into SQL commands.
- **IDOR:** Missing authorisation checks on object references.
- **XSS:** Execution of untrusted scripts in a user's browser.
- **CSRF:** Causing a browser to perform an unwanted authenticated request.
- **SSRF:** Causing a server to make unintended requests.
- **CSP:** A browser security policy restricting permitted content.
- **JWT:** A token format used to represent claims.
- **MFA:** Authentication using multiple independent factors.
- **OAuth:** A framework for delegated authorisation.
- **OIDC:** An identity layer built on OAuth 2.0.
- **PKCE:** Protection against authorisation code interception.
- **Passkey:** An origin-bound public-key authentication credential.

---

## Tools and Commands

Only perform security testing on systems you own or have permission to test.

**curl (Linux/macOS/Windows):**

    curl -i https://example.com

Displays HTTP response headers and body.

Documentation: https://curl.se/docs/manpage.html

**Browser Developer Tools:**

Inspect HTTP requests, response headers, cookies and browser storage.

**Nmap:**

Identifies network services and exposed ports on authorised systems.

Documentation: https://nmap.org/book/man.html

**Burp Suite / OWASP ZAP:**

Intercepting proxies used to inspect and test web application requests.

---

## Online Resources

**OWASP Top 10**

https://owasp.org/Top10/

Overview of major web application security risks.

*Tags: Web Security, Vulnerabilities*

**OWASP Cheat Sheet Series**

https://cheatsheetseries.owasp.org/

Practical guidance on preventing common web vulnerabilities.

*Tags: Secure Coding, Prevention*

**PortSwigger Web Security Academy**

https://portswigger.net/web-security

Educational material and authorised web security practice labs.

*Tags: Web Security, Practical Learning*
