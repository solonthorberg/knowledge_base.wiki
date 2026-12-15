
# Lecture 15 – Summary

## Lecture Notes

### 1. The CIA Triad

The three fundamental properties of information security are:

- Confidentiality: information is only accessible to authorised parties.
- Integrity: information remains accurate and unauthorised changes can be detected.
- Availability: systems and information remain accessible when needed.

Security controls should be evaluated according to which properties they protect.

### 2. Risk Assessment

Risk = Likelihood × Impact

Likelihood = Threat × Vulnerability

There are four main ways to handle risk:

- Mitigate: reduce the likelihood or impact.
- Avoid: stop the activity that creates the risk.
- Accept: acknowledge and accept the remaining risk.
- Transfer: transfer some financial or operational consequences to another party.

Security spending should be based on risk rather than fear.

### 3. A Framework for Analysing Security

The lecture introduces four questions for analysing security problems:

1. Surface: which part of the system does the attacker interact with?
2. Layer: where is the security control applied?
3. Function: does the control prevent, detect or correct?
4. Principle: which security design principle applies, and what does it cost?

This framework can be applied across the different topics covered in the course.

### 4. Security Across Different Layers

| Topic | Attack Surface | Example Security Controls |
|---|---|---|
| OSINT | Publicly available information | OPSEC and limited disclosure |
| Virtualisation | Hypervisors and virtual devices | Isolation and patching |
| Operating Systems | Users, permissions and services | Least privilege and auditing |
| Command Line | Shell input and environment variables | Quoting and absolute paths |
| Networks | Protocols, ports and services | Firewalls, TLS and IDS |
| Web Security | Client-controlled input | Server-side validation and authorisation |
| Binary Exploitation | Process memory | Bounds checking and compiler protections |
| Cryptography | Data, passwords and keys | Encryption, signatures and secure hashing |
| Phishing | Users and communication channels | Training, passkeys and reporting |
| Generative AI | Prompts, documents and tool outputs | Input validation and restricted tool access |
| Incident Response | Systems, data and services | Monitoring, backups and recovery |

### 5. Security Design Principles

- Least Privilege: grant only the permissions necessary for a task.
- Fail-Safe Defaults: deny access unless explicitly permitted.
- Complete Mediation: verify every access request.
- Economy of Mechanism: keep security mechanisms simple.
- Open Design: security should not depend on keeping the mechanism secret.
- Psychological Acceptability: security controls should be usable.

These principles apply across multiple layers.

For example, default-deny policies can be used for firewalls, filesystem permissions, application input and AI tool access.

### 6. Never Trust the Client

A common security mistake is making decisions based on information controlled by an attacker.

Examples include:

- Trusting client-controlled HTTP headers.
- Returning database records without checking ownership.
- Trusting unsafe entries in the PATH environment variable.
- Treating instructions found in external documents as trusted AI instructions.

Security decisions should rely on validated information and trusted sources.

### 7. Defence in Depth

Security requires multiple complementary controls.

- Preventive controls reduce the likelihood of incidents.
- Detective controls identify incidents and suspicious behaviour.
- Corrective controls support recovery after incidents.

Examples of detective controls include system logs, network IDS, application access logs and AI tool-call traces.

Prevention alone is insufficient because organisations must also be able to detect incidents and recover from them.

### 8. Threat Modelling and Security Decisions

Security measures should be evaluated according to:

- What they protect against.
- What they do not protect against.
- Their costs and limitations.
- Who is responsible for maintaining them.

Automatic updates reduce exposure to known vulnerabilities but cannot eliminate every threat.

Security controls should be selected based on likelihood, impact and available resources.

**Main takeaway:** Cybersecurity is a combination of risk management, secure design, layered controls, monitoring and recovery.

*Source: T-401-ICYB, Lecture 15 – Summary, Stephan Schiffel, 11 December 2026.*

---

## Further Studies / Q&A

**Q1. Can TLS prevent ARP poisoning or BGP hijacking?**

No. TLS does not prevent network traffic from being redirected.

However, properly configured TLS protects confidentiality through encryption and detects unauthorised modification through integrity protection. Certificate validation helps authenticate the intended endpoint.

TLS cannot prevent an attacker from dropping traffic, so availability may still be affected.

**Q2. Why is defence in depth necessary?**

Individual controls have limitations. Combining preventive, detective and corrective controls reduces dependence on any single security mechanism.

For example, MFA reduces account compromise, monitoring helps detect suspicious activity, and recovery procedures help restore affected systems.

**Q3. How should an organisation prioritise security controls with a limited budget?**

Controls should be prioritised according to the assets being protected, relevant threats, likelihood, impact and cost.

There is no universal answer because organisations face different risks and operational requirements.

---

## Terminology

- **CIA Triad:** Confidentiality, Integrity and Availability.
- **Risk:** The combination of likelihood and impact.
- **Attack Surface:** All exposed points through which a system may be attacked.
- **Defence in Depth:** Combining multiple layers of security controls.
- **Least Privilege:** Providing only necessary permissions.
- **Complete Mediation:** Checking authorisation for every access request.
- **Fail-Safe Defaults:** Denying access unless explicitly permitted.
- **Preventive Control:** A measure that reduces the likelihood of an incident.
- **Detective Control:** A measure that identifies suspicious activity or incidents.
- **Corrective Control:** A measure that supports recovery.
- **IDS:** Intrusion Detection System.
- **OPSEC:** Operational Security.
- **Trust Boundary:** A boundary between different levels of trust.

---

## Tools and Commands

### Network and Web Analysis

| Tool | Purpose | Example |
|---|---|---|
| curl | Inspect HTTP responses | curl -i https://example.com |
| ssh | Secure remote access | ssh user@host |
| scp | Secure file transfer | scp file user@host:/tmp/ |

### System Administration and Monitoring

| Tool | Purpose | Example |
|---|---|---|
| id | Display user and group identity | id |
| sudo | Review permitted administrative commands | sudo -l |
| chmod | Change file permissions | chmod 600 file |
| journalctl | Review system logs | journalctl -b |
| ps | Display running processes | ps aux |

### File and Binary Analysis

| Tool | Purpose | Example |
|---|---|---|
| file | Identify file type | file program |
| strings | Display printable strings | strings program |
| sha256sum | Calculate a SHA-256 hash | sha256sum file |
| objdump | Disassemble binary instructions | objdump -d program |

Most examples are intended for Linux. Several are also available on macOS.

### Log Analysis

    grep -hi "^2025-12-09.*cron" /var/log/* | sort

This example searches for cron-related log entries on a specified date and sorts the matching lines.

The -h option suppresses filenames so that sorting can use the timestamp at the beginning of each matching line.

Documentation:

- https://www.gnu.org/software/grep/manual/grep.html
- https://www.gnu.org/software/coreutils/manual/
- https://curl.se/docs/manpage.html

---

## Online Resources

**NIST Cybersecurity Framework**

https://www.nist.gov/cyberframework

A framework for managing organisational cybersecurity risks.

*Tags: Risk Management, Security Controls*

**OWASP**

https://owasp.org/

Resources for application security and vulnerability prevention.

*Tags: Web Security, Secure Design*

**MITRE ATT&CK**

https://attack.mitre.org/

A knowledge base of adversary tactics and techniques.

*Tags: Threat Analysis, Detection*

**GNU Coreutils Documentation**

https://www.gnu.org/software/coreutils/manual/

Reference documentation for common command-line utilities.

*Tags: Linux, Commands, System Administration*
