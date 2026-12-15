
# Lecture 12 – Threat Modelling

## Lecture Notes

### 1. Threat Modelling and Basic Concepts

Threat modelling helps us identify what needs protection, what could go wrong, and which security controls should be used.

- **Asset:** Something valuable that needs protection, such as data, money, accounts or services.
- **Threat:** Something that could harm an asset.
- **Adversary:** A person or group responsible for an intentional attack.
- **Control:** A measure used to reduce security risks.

Security controls have three main functions:

- **Preventive:** Prevent attacks or reduce their likelihood.
- **Detective:** Identify attacks or suspicious activities.
- **Corrective:** Help recover after an incident.

A preventive control alone may not tell us when it has failed. Detection and recovery are also important.

### 2. The Four Questions

When evaluating a security measure, we should ask four questions:

1. What does it protect against, and from whom?
2. What does it not protect against?
3. What does it cost in terms of money, time, convenience or work?
4. Who is responsible for it, and what happens if they fail to do it?

No security measure protects against every possible threat. Security decisions should consider both benefits and limitations.

### 3. Worked Example: Automatic Updates

Automatic updates are an example of a preventive security control.

**Protection:**

- Fix known vulnerabilities when security patches are available.
- Reduce the risk of attacks targeting outdated software.

**Limitations:**

- Cannot protect against vulnerabilities that have not been fixed.
- Cannot protect unsupported or forgotten systems.
- A compromised software update can introduce a supply chain attack.

**Costs:**

- Unexpected system restarts.
- Possible compatibility problems.
- Time required to test updates.

**Responsibility:**

- Users or administrators must enable updates.
- System owners must ensure that devices remain supported and updated.

Patch management should be treated as an ongoing process rather than a one-time configuration.

### 4. The STRIDE Model

STRIDE is a checklist for identifying different types of security threats.

| Threat | Description | Example |
|---|---|---|
| Spoofing | Pretending to be another identity | Using stolen login credentials |
| Tampering | Modifying data without permission | Changing a configuration file |
| Repudiation | Denying an action without reliable evidence | Denying an unauthorised transaction |
| Information Disclosure | Exposing confidential information | Leaking customer records |
| Denial of Service | Disrupting legitimate access | Overloading a server |
| Elevation of Privilege | Obtaining higher permissions | A normal user gaining root access |

STRIDE can help identify threats that are not covered by an existing security control.

### 5. Security Controls in Practice

Security improvements should not unnecessarily disrupt legitimate services.

During Lab 11, the following practices were emphasised:

- Maintain service availability while fixing vulnerabilities.
- Record configuration changes in a war log.
- Make changes reversible where possible.
- Test fixes before relying on them.
- Update the security playbook with findings and actions.

**Main takeaway:** Good security requires understanding threats, evaluating the limitations of controls, assigning responsibility and maintaining the ability to recover.

*Source: T-401-ICYB, Lecture 12 – Threat Modelling, Stephan Schiffel, 8 December 2026.*

---

## Further Studies / Q&A

**Q1. Why are automatic updates not enough to secure a system?**

Automatic updates reduce the risk of known and patched vulnerabilities. However, they cannot prevent every zero-day attack, phishing attack or malicious software update. Other controls, such as access restrictions, monitoring and backups, are still needed.

**Q2. What is the difference between STRIDE and risk assessment?**

STRIDE helps identify and classify potential threats. Risk assessment evaluates their likelihood and impact to determine which threats should be addressed first.

**Q3. Why should security changes be documented?**

Documentation helps administrators understand what was changed, investigate problems and reverse changes if necessary. It also supports accountability and cooperation between team members.

Further reading: [OWASP Threat Modeling](https://owasp.org/www-community/Threat_Modeling)

---

## Terminology

- **Asset:** Something valuable that requires protection.
- **Threat:** A potential event that could cause harm.
- **Adversary:** An actor responsible for an intentional attack.
- **Security Control:** A measure used to manage security risks.
- **Threat Modelling:** A structured process for identifying threats and evaluating security measures.
- **STRIDE:** A model containing six categories of security threats.
- **Trust Boundary:** A point where data or actions cross between different levels of trust.
- **Zero-day Vulnerability:** A vulnerability for which an effective patch may not yet be available.
- **Patch Management:** The process of identifying, testing and installing software updates.
- **War Log:** A record of actions and configuration changes during security operations.
- **Security Playbook:** A documented set of procedures for handling security tasks and incidents.

---

## Tools and Commands

**Check available software updates (Ubuntu/Debian Linux):**

```bash
apt list --upgradable
```

Lists installed packages for which newer versions are available.

**Refresh package information (Ubuntu/Debian Linux):**

```bash
sudo apt update
```

Updates the local package index without installing upgrades.

**Check automatic update timer (Ubuntu Linux):**

```bash
systemctl status apt-daily-upgrade.timer
```

Checks the status of the timer associated with automatic package upgrades.

**Review system logs (Linux with systemd):**

```bash
journalctl -p err -b
```

Displays error-level and more severe system messages from the current boot.

Documentation:

- [Ubuntu Automatic Updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/)
- [journalctl Manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)

---

## Online Resources

**OWASP Threat Modeling**

https://owasp.org/www-community/Threat_Modeling

Introduces threat modelling and methods for identifying application security risks.

*Tags: Threat Modelling, Application Security*

**Microsoft Threat Modeling**

https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool

Provides information about threat modelling tools and identifying security threats.

*Tags: STRIDE, Threat Identification*

**Ubuntu Automatic Updates**

https://documentation.ubuntu.com/server/how-to/software/automatic-updates/

Explains how automatic security updates can be configured and managed on Ubuntu systems.

*Tags: Patch Management, Linux, Preventive Controls*

