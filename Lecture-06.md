# Lecture 6 OSINT & OPSEC

## Lecture Notes

### Open Source Intelligence (OSINT)

The practice of collecting, analyzing and deciding on information that s publicly available and legally accessible.

OSINT vs.  Classified Intelligence
- Does not involve hacking, spying, or stealing restricted data.
- Relies entirely on data found in the public domain.

OSINT encompasses:
- The Internet (search engines, social media, discussion boards, domain registrations).
- Government & public records (court filings, property records, consensus data, financial records, annual reports).
- Grey literature (technical reports, whitepapers, conference proceedings, metadata, GitHub commit history).
- Mass media (news broadcasts, print media, radio).

**Applications in Cybersecurity**

Red Team: Penetration Testing
- Gathering info before touching a server.
- Mapping network infrastructure via public DNS records.
- Identifying employees for social engineering tests.

Blue Team: Defense
- Monitoring "paste sites" (e.g., Pastebin) for leaked credentials.
- Tracking threat actors on dark web forums.
- Scanning for accidental public code repository leaks.

**Applications in Other Sectors**

- Law Enforcement & Intelligence (counter terrorism and tracking criminal networks without needing warrants for private data).
- Business Intelligence (competitive analysis and supply chain verification).
- Journalism (fact-checking and geolocation of events, verifying war zone footage using satelliite imagery and landmarks).

**Malicious Applications (Black Hats)**

- Target Profiling (using LinkedIn to identify SysAdmins and their tech stack).
- Social Engineering (spear-phising emails based on social media posts).
- Doxing / doc dropping (aggregating disparate data points to reveal a user's identity and address in order to intimidate, harass or endanger).

**Tools and Techniques**

- Using commands to filter results for specific data types.
- Alternative search engines (different rankings and different vendor promises).
- OSINT Framework for different tools.
- DNS Records (describe a company's suppliers, not only its addresses).
- Certificates/crt.sh (finds subdomains, internal and staging hostnames).
- Metadata in Documents (e.g., author, software & version, creation & modification dates in PDFs).
- Technology Stack Fingerprinting (response headers, HTML, Wappanalyzer, job ads).

### Operational Security (OPSEC)

The process of protecting individual pieces of data that could be grouped together to give away critical information (like your identity or location).

The risk:
- Every website logs your IP address, device type, and "Referrer".
- Reciprocal Surveillance: if you investigate a sophisticated target, they read their server logs and seee who is looking and from where.

**Protecting Hardware & Software**

Isolating the research environment to protect the host machine from malware and trackers.
- Virtual Machines (VMs).
- Tails OS: an amnesic live system on a USB stick, all traffic through Tor.

**Hiding Location & Identity**

- Location (VPN, Tor, a network that is not yours - keeps your address from target but not from the provider).
- Fingerprinting (use a script blocker, and a browser that has never logged into your own accounts).
- Identity (use a sock puppet, a fake persona with a photo that cannot be traced, e.g. AI generated).

**Behavioral OPSEC (Human Factors)**

Technology does not matter if human error occurs.
- Avoid Cross-Contamination (never log into a personal account inside your investigation VM, one cookie can link your real identity to your sock puppet).
- Physical Separation (do not conduct investigations on your personal devices).
- Copy/Paste Discipline (ensure you do no accidentally paste a personal URL or password into a research window).

## Terminology

**OSINT (Open Source Intelligence):** Gathering and analysing information that's public and legal to access.

**Reconnaissance:** Collecting information before an attack or test.

**Target profiling:** Researching a target's people and technology.

**Doxing:** Exposing someone's identity or address to harm them.

**Google dorking:** Searching with special operators.

**Whois:** Shows who registered a domain, and when.

**DNS records:** Public settings for a domain.

**MX:** Mail server.

**TXT:** Text notes and policies.

**NS:** Name server.

**A/AAAA:** IPv4/IPv6 address.

**CNAME:** Alias.

**SPF:** Who may send email for a domain.

**DMARC:** What to do with email that fails checks.

**Certificate Transparency:** Public logs of website certificates.

**Stack fingerprinting:** Working out what software a site runs.

**OPSEC:** Protecting details that could reveal you when combined.

**Reciprocal surveillance:** The target sees you looking.

**Browser fingerprinting:** Identifying your device by its settings.

**VPN/Tor:** Hide your IP address from the target.

**Tails OS:** A USB operating system that uses Tor and forgets everything by default.

**Sock puppet:** A fake online identity.

**Cross-contamination:** Mixing your real identity with your research one.

## Tools and commands

`dig target.is MX`: find the mail server

`dig target.is TXT`: show text records, including SPF

`dig +short target.is NS`: find the name servers

`site:linkedin.com "project manager"`: search only one website

`filetype:pdf "confidential"`: find a certain file type

`intitle:"index of"`: find open server folders

`%.target.is`: search on crt.sh to find subdomains

# Lecture 6 Computer Networks (part 1)

## Lecture Notes

### Network Equipment

- LAN switch: frames to the addressed port.
- Router: between networks.
- Home router: switch + AP + router + NAT + firewall.

### Packet Switching

Data is delivered via packet switching. Packets may take any path, the receiver reassembles them.

### Identity & Addressing

**Problem: How do we identify a device among billions?**

- LAN: MAC address (physical, hardcoded on the NIC).
- Internet: IP address (logical, routable across the internet).
- Application: domain names (readable, and mapped to IP addresses by DNS).

**Potential Attacks**

- Spoofing: faking the source address in a packet.
- Attacks on the mappings between addresses: ARP poisoning, DNS cache poinsoning, ...

### Finding the Path

**Problem: How does a packet know which wire leads to the destination?**

- Layer 2 (LAN): the switch's MAC table, broadcast, default gateway.
- Layer 3 (Internet): routers keep routing tables, next hop per destination, built by protocols such as BGP.

**Potential Attacks**

- Overloading the switch, until it falls back to broadcast.
- Attacking the protocols that build the table, e.g. BGP hijacking.

### Application Multiplexing

**Problem: Which application gets the data once it arrives?**

- Ports: 0-1023 well known (HTTP 80, SSH 22), higher numbers ephemeral, one per client connection.
- Socket: IP address + port = one connection.

**Security Context: Attack Surface**

Every open port is a potential entry point (port scanning - nmap).

### Communication Language: What is a Protocol?

- Definition: the rules for the format, order and timing of the messages two entities exchange, and the bahavior expected of each.
- Components: syntax (format), semantics (meaning), timing (speed, timeouts), expected behavior (what comes next).

**Security Context:  Protocol vs. Reality**

Vulnerabilites arise when the implementation assumes that the other side follows the protocol.

### Physical + (Data) Link Layer

**Physical Layer Functions**

- Transmitting and receiving bits over a physical medium.
- Synchronization between sender and receiver clocks.
- Encoding & signaling: how bits are represented (+5V vs 0V, light pulses, RF waves).

**Physical Layer: Security Context**

- Wiretapping: copper radiates, so it can be tapped without cutting the wire.
- Jamming: denial of servce against the medium (common on wireless).
- Rouge devices: anything plugged into a wall port is inside the firewall.
- Rule #1: physical access beats every software control.

**Link Layer Functions**

Node-to-Node delivery on the same network.
- Framing: determining the start and end of packets in the bit stream.
- Error detection and correction: deal with transmission errors.
- Medium access control: who gets to transmit when?
- Flow control: don't send faster than the receiver can handle.
- Provide an interface to the Network Layer that is (somewhat) independent of type of physical link.

**Link Layer Protocols**

- Ethernet (802.3): wired LANs. Shared medium with collision detection (CSMA/CD), in practice point-to-point through switches.
- Wi-Fi (802.11): shared medium, every packet broadcast to everyone in range, collision avoidance (CSMA/CA).
- Bluetooth (802.15.1): personal area network, master/slave with frequency hopping (FHSS) against interference.
- USB: host-controlled polling - a device speaks only when the host asks.
- ARP: maps an IP address to a MAC address on the local link by asking everyone.

### Layer 2 Vulnerabilities

**Wired Networks**

ARP Poisoning -> Man-in-the-Middle
- Mechanism: unsolicited ARP replies - "I am the router", "I am the victim".
- Result: traffic now floods through the attacker, who can read and modify it.

MAC Flooding
- Mechanism: thousands of random fake MAC addresses per second.
- Result: the table fills, the switch fails open and broadcasts everything to every port.

**Bluetooth**

Each of these is an implementation bug, due to the design.
- Economy of Mechanism: two stacks (Classic, LE) and dozens of profiles, so the attack surface is a pruduct of optional features.
- Complete Mediation: a pairing outlives the session, so one trust decision is permanent.
- Fal-Safe Defaults: security is negotiated, not required.
- Least Privilege: trust is per device, not per capability (a paired speaker can claim to be a keyboard).

**Rogue Access**

A rogue access point listens for client probe requests and answers them. Clients join it, and the attacker can then:
- Capture packets: all unencrypted traffic.
- Spoof DNS: resolve known websites to a fake login page.
- Show a captive portal: "Login to Free Wi-Fi" to collect credentials.

**Deauthentication**

Deauthentication/Jamming (Dos)
- Mechanism: spoofed "deauth" management frames disconnect clients from the real access point.
- Goal: disruption, or forcing a reconnect to capture the handshake for offline cracking.

**Physical**

Physical Interface Trust (e.g., BadUSB)
- Mechanism: A USB flash drive masquerading as a Human Interface Device (keyboard).
- Result: OS trusts keystrokes implicitly, allows instant script execution.

### Defending Layer 2

- MAC flooding: port security (cap the MAC addresses a port may learn, so the table cannot be flushed)
- ARP poisoning: dynamic ARP inspection, or static ARP entries on the hosts that matter.
- A rogue device on a wall port: the port authenticates the device before it gets a network.
- BadUSB: no software control exists, disable the port or trust only your own cables.