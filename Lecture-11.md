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
