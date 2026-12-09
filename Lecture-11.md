# Lecture 11 – Principles of Defense

## Lecture Notes

### 1. Risk and Security

Defenders must protect against many possible attacks, while attackers only need to find one successful path.

Security is about managing risk, not removing it completely.

**Risk = Likelihood × Impact**

Four ways to handle risk:
- **Mitigate:** Reduce the risk.
- **Avoid:** Stop the risky activity.
- **Accept:** Accept the risk when fixing it costs more than the expected loss.
- **Transfer:** Share or transfer risk to another party.

Security should also be balanced with usability and cost.

### 2. Security Design Principles

The lecture introduces several important principles:

- **Least Privilege:** Give users and programs only the permissions they need.
- **Fail-Safe Defaults:** Deny access unless it is explicitly allowed.
- **Economy of Mechanism:** Keep security designs simple.
- **Complete Mediation:** Check permission for every access.
- **Open Design:** Security should not depend on keeping the design secret.

### 3. Defense in Depth

Defense in Depth means using multiple security layers. If one control fails, another may still protect the system.

Examples include physical locks, firewalls, antivirus software, secure coding, encryption, and employee training.

Security controls also have different purposes:
- **Preventive:** Stop attacks, such as firewalls and patches.
- **Detective:** Detect attacks, such as monitoring and logs.
- **Corrective:** Recover after incidents, such as restoring backups.

### 4. Security Frameworks and Standards

Organisations use established frameworks instead of creating their own security processes.

- **ISO/IEC 27000:** Information security management.
- **NIST CSF:** Identify, Protect, Detect, Respond, Recover.
- **CIS Controls:** Practical security improvements.
- **OWASP:** Web application security.

The lecture also discusses regulations and compliance requirements such as GDPR, NIS2, CRA, DORA, PCI-DSS, HIPAA, and SOC 2.

### 5. Incident Response and Recovery

Organisations should prepare for security incidents before they happen.

An Incident Response Plan explains what to do during an attack. Logs and evidence should be protected.

Two important recovery measurements are:
- **RPO:** How much data loss is acceptable?
- **RTO:** How long can the system remain unavailable?

The **3-2-1 backup rule** recommends three copies of data, two different storage media, and one offline offsite copy.

### 6. CTFs, Bug Bounties and Zero Trust

**CTFs** are cybersecurity exercises where participants solve challenges or defend systems.

**Bug bounties** allow security researchers to report vulnerabilities, sometimes for rewards.

Testing must stay within the authorised scope. Testing systems without permission can be illegal.

**Zero Trust** follows the principle "Never trust, always verify." Access should be checked even when a user is already inside the network.

**Main takeaway:** Good security combines risk management, secure design, multiple layers of protection, and preparation for failures.

*Source: T-401-ICYB, Lecture 11 – Principles of Defense, Stephan Schiffel, 7 December 2026.*

---

## Further Studies / Q&A

**Q1. Why is Defense in Depth important?**

No security control is perfect. Using several layers reduces the chance that one failure will compromise the whole system.

**Q2. Why is Zero Trust different from traditional network security?**

Traditional security often trusts users inside the network. Zero Trust checks each access request rather than trusting someone only because they are inside.

*Further reading: [[Google BeyondCorp](https://research.google/pubs/pub43231/)](https://research.google/pubs/pub43231/).*

## Terminology

- **CIA Triad:** Confidentiality, Integrity, and Availability.
- **Risk:** The likelihood of an event and its possible impact.
- **Least Privilege:** Giving only the necessary permissions.
- **Defense in Depth:** Using multiple layers of security.
- **Preventive Control:** A measure that helps stop attacks.
- **Detective Control:** A measure that helps identify attacks.
- **RPO:** The maximum acceptable amount of data loss measured in time.
- **RTO:** The maximum acceptable recovery time.
- **Zero Trust:** A security approach that verifies access requests instead of automatically trusting them.

## Tools and Commands

**Log monitoring (Linux/macOS):**

```bash
grep "Failed password" /var/log/auth.log
```

Searches an authentication log for failed login attempts. The log path depends on the operating system.

**File permissions (Linux/macOS):**

```bash
chmod 600 sensitive.log
```

Limits file access to its owner.

Documentation: [[GNU Coreutils](https://www.gnu.org/software/coreutils/manual/)](https://www.gnu.org/software/coreutils/manual/)

## Online Resources

**NIST Cybersecurity Framework**  
https://www.nist.gov/cyberframework

Provides guidance for managing cybersecurity risks.  
*Tags: Risk Management, Security Framework*

**OWASP Top 10**  
https://owasp.org/www-project-top-ten/

Describes common web application security risks.  
*Tags: Web Security, Vulnerabilities*

**Google BeyondCorp**  
https://research.google/pubs/pub43231/

Explains Google's approach to enterprise security without relying only on a network perimeter.  
*Tags: Zero Trust, Access Control*