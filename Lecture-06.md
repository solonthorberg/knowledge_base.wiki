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

  - Example: Looking up Whois/domain history, DNS records, and subdomains to see who owns a website and spot lookalike phishing domains.

***

**Reconnaissance:** Collecting information before an attack or test.

  - E.g. External Attack Surface Mapping: Used by red hats to map external assets and spot weaknesses before attackers.

***

**Target profiling:** Researching a target's people and technology.

  - The publicly available information about the individual or organization is gathered and correlated to build a picture of the target.
    - Focus areas for organizations: Domains, subdomains, exposed tech stack, leadership, key staff, public filings, job postings and physical footprint.

***

**Doxing:** Exposing someone's identity or address to harm them.

  - The difference between a background check and doxing: the intent behing it.
    - Doxing involves publicly sharing someone's private or personally identifiable information online without their consent, usually to harass, intimidate, shame, or put them at risk.
  - Related terms and concepts:
    - Doxxing, Dropping dox / dropping docs / doc dropping
    - Deanonymizing / outing
    - Cyberstalking / online harassment

***

**DNS records:** Public settings for a domain.

  - **MX:** Mail server.

  - **TXT:** Text notes and policies.

  - **NS:** Name server.

  - **A/AAAA:** IPv4/IPv6 address.

  - **CNAME:** Alias.

  - **SPF:** Who may send email for a domain.

  - **DMARC:** What to do with email that fails checks.

***

**Certificate Transparency:** Public logs of website certificates.

  - It is a publc, append-only logging system that tracks TLS/SSL certificates issued by Certificate Authorities (CAs) so anyone can audit them for mistakes or fraud. Major web browsers require proof of CT logging before they will trust a public website.
  - Resources / Further reading:
    - **crt.sh:** A free search tool that indexes publc CT logs to find SSL/TLS certificates and subdomains tied to a domain or organization (https://crt.sh/).
    - **MDN:** https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Certificate_Transparency (Developer-oriented overview of CT logs, signed certificate timestamps (SCTs), browser requirements and specifications)
    - **certificate.transparency.dev:** https://certificate.transparency.dev/howctworks/ (How CAs, logs, monitors and browsers work together)
    - **DigiCert:** https://www.digicert.com/faq/certificate-transparency (How CT helps detect fraudulent or wrongly issued certificates)

***

**Stack fingerprinting:** Working out what software a site runs.

  - Identifies the software, frameworks, servers, and network stacks running behind a target. Can be used to map an organization's attack surface.
  - How?
    - Inspecting HTTP response headers of a website: `Server`, `X-Powered-By`, and `Set-Cookie` headers.
    - Inspecting the HTML of a website: the `generator` meta tag, script and asset paths (`/wp-content/`, `/static/js/`).
    - **Wappalyzer:** Names the stack and the versions it can see; an outdated version is the finding (https://www.wappalyzer.com/).

***

**OPSEC:** Protecting details that could reveal you when combined.

  - The process of protecting individual pieces of data that could be grouped together to give away critical information (like your identity or location).
  - Preventing adversaries from being able to piece together your plans, actions, or vulnerabilities.
  - To do this you want to:
    - Compartmentalize accounts and devices
    - Limit your external footprint
    - Monitor what's already out (leaks or breaches)
    - (and more)

***

**Reciprocal surveillance:** The target sees you looking.

  - Example: If you investigate a sophisticated target, they can read their server logs and see who is looking and from where. OPSEC can avoid giving away your identity or location.

***

**Browser fingerprinting:** Identifying your device by its settings.

  - Screen size, fonts and user agent identify a device even without cookies.
  - Fix: Use a script blocker, and a browser that has never logged into your own accounts.

***

**VPN/Tor:** Hide your IP address from the target.

  - **VPN (Virtual Private Network):** creates an encrypted connection over a public network like the internet, routing your traffic through a server to hide your IP address and protect your data in transit.

  - **Tor (The Onion Router):** hides your internet activity and identity by routing traffic through multiple encrypted relays - no single relay sees both who you are and what site you visit.
    - It is a free, open-source network and privacy tool (https://www.torproject.org/)

***

**Tails OS:** A USB operating system that uses Tor and forgets everything by default.

  - Tails (The Amnesic Incognito Live System) is a Free open-source Linux operating system designed for privacy and anonymity that boots from a USB drive and routes all internet traffic through the Tor traffic.
  - It runs in memory (RAM) and leaves no trace on the host computer's hard drive unless you explicitly save data to an encrypted Persistent Storage partition on your USB stick.
  - Features:
    - It forces all network traffic thorugh the Tor network and blocks non-Tor connections.
    - It wipes session data from RAM on shutdown
    - It comes pre-loaded with privacy tools like Tor Browser, Thunderbird and metadata-cleaning tools

***

**Sock puppet:** A fake online identity.

  - It is used to conceal a personðs or organization's real identity.
  - They can be used to gather intelligence safely without being detected
  - Can also be used for malicious purposes, like deception and social engineering

  - **Things to keep in mind:**
    - Cross-contamination: logging into a personal account on the same browsser,  using a traceable photo or leaking any personal information can blow cover.
    - Sock puppets frequently violate platform Terms of Service, and depending on how the account is used (impersonation, fraud, harassment, or unauthorized acces) they can also carry legal risk.

## Tools and commands

`dig` (Domain Information Groper): a command-line tool used to query DNS name servers, inspect DNS records, and troubleshoot domain resolution issues.

  - Examples:
    - Basic A record lookup: `dig target.is`
    - Short answer only: `dig target.is +short`
    - Query a specific DNS server: `dig target.is @1.1.1.1`
    - Look up mail servers: `dig target.is MX`
    - Look up name servers: `dig +short target.is NS`
    - Look up TXT records (SPF, verification, etc.): `dig target.is TXT`
    - Reverse DNS lookup (IP to domain): `dig -x 1.1.1.1`
    - Trace the full resolution path: `dig target.is +trace`

  - Operating Systems:
    - macOS: Pre-installed
    - Linux: Package manager
    - Windows: Not built in natively, can run it via WSL

  - The dig Linux man page: https://linux.die.net/man/1/dig

***

**Google dorking:** Searching with special operators.

  - Using advanced search operators on Google to find specific, hard-to-spot, or unintentionally exposed public information.
  - Examples:
    - `site:` - Limits results to one domain or top-level domain (e.g., `site:example.com` or `site:.gov`.
    - `filetype:` or `ext:` - Filters by file format like `pdf`, `xls`, `csv`, `log`, or `sql`.
    - `intitle:` - Looks for a word or phrase inside the page title (e.g., `intitle:"index of"`).
    - `inurl:` - Looks for specific text inside the web address itself (e.g., `inurl:admin` or `inurl:login`).
    - `intext:` - Searches for words appearing in the body text of a page.

***

**crt.sh:** search certificate logs
  - A free search tool that indexes publc CT logs to find SSL/TLS certificates and subdomains tied to a domain or organization (https://crt.sh/).
  - Searching on crt.sh to find subdomains: `%.target.is`

***

**Sherlock, Epieos:** find accounts by username or email
  - **Sherlock:** A free open-source Python command-line tool that hunts usernames across hundreds of websites.
    - Can be used to track where a person or handle reuses the same username across platforms.
    - Runs locally via CLI, supports bulk searches, and exports results to formats like CSV or JSON.
    - Runs on Windows, macOS and Linux and installed via Python package managers or by running the official Sherlock Docker image.
  - **Epieos:** A web-based reverse lookup tool that takes an email address or phone number to find linked public profiles, Google account details (like profile photos, names, or public reviews), and associated accounts without notifying the target. 
    - https://epieos.com/

***

**Google Lens, TinEye, Yandex Images:** reverse image search
  - **Google Lens:** To identfy objects, products, text, and landmarks.
    - Best at visual identification. Great at spotting products, translating text in images, identifying plants or animals, and finding visually similar items. 
    - Less focused on strict exact file source tracing.
  - **TinEye:** To trace exact or edited copies of a file.
    - Built to find where an image (including cropped, resized, or edited versions) appears online and check publication dates.
    - Not built to find "similar-but-different".
    - https://tineye.com/
  - **Yandex Images:** To use as a second broad search engine when Google comes up empty.
    - Often stronger on buildings, places outside Western coverage, and visually similar matches.
    - Weaker for Western sources.
    - https://yandex.com/images

***

**Whois:** doman registration details

  - A lookup protocol used to check registration details for domain names, IP addresses, and autonomous systems.
  - Whois shows: 
    - Registration dates: When a domain was created, updated and when it expires.
    - Registrar info: Which company manages the domain and its contact details.
    - Nameservers: Which servers handle the domain's DNS.
    - Registrant details: Owner or organization info, often hide personal data.
  - How to run a lookup:
    - Web tools: lookup sites such as WhoIs (https://who.is/) and Whois.com (https://www.whois.com/)
    - Command line: run `whois target.is` or `whois 1.1.1.1` in a  Mac or Linux terminal.

***

**DNSDumpster:** find subdomains

  - A free onlne domain research and DNS reconnaissance tool that maps out subdomains, DNS records, and related host infrastructure for a given domain https://dnsdumpster.com/.

***

**Wayback Machine:** view old or deleted web pages

  - A free digital archive that lets you view past snapshots of over one trillion web pages https://web.archive.org/.

***

**pdfinfo, exiftool:** read file metadata

  - `pdfinfo` prints metadata, page details, and document properties from a PDF file.
    - Usage: `pdfinfo document.pdf`
    - Output fields include:
      - Metadata: title, subject, keywords, author, creator, producer, creation date and modification date.
      - Document properties: page count, page size/dimensions, file size, PDF version.
      - Security: encryption status, permissions, forms and JavaScript presence.
    - Available on Linux, macOS and Windows
  - `exiftool` lets you read, write and delete metadata from images, audio and video files.
    - Examples:
      - View all metadata: `exiftool photo.jpg`
      - View specific tags: `exiftool -DateTimeOriginal -GPSLatitude photo.jpg`
    - Runs on Windows, macOS and Linux.

***

**Wappalyzer:** identify a website's software

  - A technology profiles that detects the software, frameworks, and tools used to build websites.
  - Can be used through the web platform (https://www.wappalyzer.com/), APIs, browser extensions, and it also connects with tools like HubSpot and Slack.

***

**OSINT Framework:** directory of more tools

  - A free, browser-based directory that organizes OSINT tools and public data sources into a clickable tree. I helps researchers and investigators find free tools for looking up publc information. https://osintframework.com/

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

## Terminology

**LAN (Local Area Network):** A computer network that connects devices within a small, single physical location.
  - Examples: A home, office, school
  - Used for communication locally and sharing resources.
  - Typically uses Ethernet cables, Wi-Fi, or both to link computers, phones, printers, and servers.

***

**Packet switching:** A networking method that breaks data into small blocks called packets and sends them across a shared network without reserving a dedicated path.
  - Older circuit-switched phone calls held an entire line open, but with packet switching, many users share the same links dynamically.
  - Packets take any pagh and then the receiver reassembles them.

***

**MAC address (Media Access Control address):** A unique hardware identifier assigned to a device's NIC (Network Interface Card/Controller) to identify it on a local network.
  - Every interface (Wi-Fi, Ethernet, Bluetooth, USB adapters, and virtual NICs) has its own MAC address.
  - 12 hexadecimal characters split into six pairs.
    - Example: 00:1A:2B:3C:4D:5E (Linux and macOS format) or 00-1A-2B-3C-4D-5E (Windows format).
    - Cisco switches and routers use a dot-separated format.
  - How to find a computer's MAC address:
    - Linux: `ifconfig` (HWaddr)
    - Windows: `getmac`
    - MacOS: `ifconfig` (ether)

***

**IP address (Internet Protocol address):** A numerical label assigned to a device's network interface so routers can identify it and send data packets to the right place.
  - IPv4 and IPv6 (see lecture 7)
  - How to find a computer's local (private) IP address:
    - Linux: `ip a` or `ip addr`
    - Windows: `ipconfig`
    - MacOS: `ifconfig`

***

**Domain name:** The human readable equivalent of an IP address. It identifies a site, service or email space on the internet. 
  - Example: canvas.ru.is
  - Top-level domain (TLD), second-level domain (2LD) and subdomains.

***

**DNS (Domain Name System):** Translates domain names into IP addresses.
  - Example: When you type a domain name in a browser, DNS looks up the web server's IP address so your browser can fetch the page.
  - Process:
    - Your device/browser frst check their cache to see if they know the IP address.
    - If not, your device asks a recursive DNS resolver.
    - The recursive resolver checks root servers, then TLD servers, and finally authoritative name servers.
    - The answer is cached.
  - DNS cache poisoning (DNS spoofing) is an attack where attackers try to beat legitimate nameserver answers. This results in false DNS records slipping into a resolver's cache so lookups for a real domain send traffic to the wrong server.

***

**ARP (Address Resolution Protocol):** Maps an IP address to a physical MAC address on a local network.
  - IP addresses route traffic across networks, but MAC addresses are necessary to deliver frames to the exact hardware on a local network.
  - Process:
    - Your device checks its local ARP cache first.
    - If the MAC address isn't listed, it broadcasts an ARP request asking who has the target IP address.
    - The matching device replies with its MAC address.
  - How to view cached entries:
    - Linux: `ip neigh show`
    - Windows: `arp -a` (Command Prompt) or `Get-NetNeighbor` (PowerShell)
    - MacOS: `arp -a`
  - ARP poisoning (or ARP spoofing) is an attack where someonw sends fake ARP messages to trick devices into linking an attacker's MAC address with anothe device's IP address (MITM). Devices accept these false mappings because ARP does not verify the senders.

***

**Default gateway:** Forwards traffic from a local network (LAN) to other networks (like the internet) when the destination isn't on the local subnet.
  - Usually the home or office router.

***

**MAC table:** A lookup table inside a network switch that maps device MAC addresses to specific switch ports so Ethernet frames go to the right destination instead of flooding every port.
  - MAC flooding fills the MAC table, overloading the switch, until it fails open and broadcasts to all ports (like a hub).

***

**Routing table (Routing Information Base):** Helps a router decide the best path for forwarding data packets toward their destination.
  - A routing table entry includes:
    - Destination & subnet mask (most precise subnet mask wins)
    - The IP address of the next router to hand the packet to (gateway / next hop)
    - The port the packet leaves through (interface)
    - A metric used to compare competing routes, like hops, bandwidth or delay (lower usually wins)

***

**BGP (Border Gateway Protocol):** The routing protocol that decides how traffic moves between Autonomous Systems (large networks).
  - ASes announce which ranges they control and pick paths based on rules, business relationships and AS-level hop counts.
  - BGP hijacking (prefix/route hijacking) happens when an AS falsely announces ownership of IP address prefixes it doesn't control, which reroutes internet traffic to the wrong place.

***

**Port:** A numbered endpoint (0-65,535) that routes incoming and outgoing traffic to a specific application or service on a device.
  - Port numbers: 0-65,535
    - 0-1023: well-known, reserved for core protocols (HTTP 80,  SSH 22)
    - Hgher numbers ephemeral, one per client connection
  - Every open port is a potential entry point, port scanning (`nmap`).

***

**Socket:** An endpoint that lets a program send and receive data over a network. Identified by an IP address, protocol and port number.
  - Stream sockets (`SOCK_STREAM`): TCP sockets
  - Datagram sockets (`SOCK_DGRAM`): UDP sockets

***

**Spoofing:** Faking the source address in a packet.
  - Traffic looks like it came from a trusted source. Lets attackers bypass filters, intercept traffic, or launch amplification floods.

***

**Wiretapping:** Copper radiates, so it can be tapped without cutting the wire.
  - Passive wiretapping listens to or records traffic.
  - Active wiretapping alters, injects or redirects it.

***

**Jamming:** Denial of service against the medium (common on wireless).
  - Disrupts communication channels by injecting interference, noise, or fake traffic so legitimate signals can't get through.

***

**Rogue device:** Any unauthorized or unapproved piece of hardware connected to a network.
  - Anything plugged into a wall port is inside the firewall.

***

**Rogue Access Point:** Listens for client probe requests and answers them.
  - If clients join it, the attacker can then capture packets, spoof DNS, or show a captive portal to collect credentials.

***

**Deauthentication attack:** A Wi-Fi DoS attack that kicks a device off a wireless network by forging disconnect messages.
  - To disrupt: temporarily drop laptops, phones, or wireless security cameras offline.
  - Handshake capture: forces a reconnect so attackers can capture the handshake for offline passwork cracking.
  - Evil twin setups: knocks devices off a legitimate router so they connect to a rogue lookalike access point.

***

**BadUSB (Physical Interface Trust):** A hardware security exploit where a USB device's firmware is reprogrammed so it impersonates another type of device (like a keyboard) to inject commands or malware when plugged into a computer.
  - Human Interface Device (HID) masquerading

## Tools and commands

`nmap`: A tool for network discovery and security auditing.
  - What it does:
    - Finds active devices on a network using ping sweeps, TCP/IP probes, or ARP requests.
    - Checks which ports are open, closed, or filtered (port scanning).
    - Identifies applications and version numbers running behind open ports.
    - Guesses the operating system and device type based on network responses.
    - Runs scripts for deeper service checks, vulnerability detection and network tasks.
  - Examples:
    - `nmap <target>` - scans the top 1,000 TCP ports on a host or IP range.
    - `nmap -sV <target>` - detects service versions on open ports.
    - `nmap -p- <target>` - scans all 65,535 ports.
    - `nmap -A <target>` - runs an aggressive scan (OS detection, version detection, script scanning, and traceroute).
  - **Only scan networks and systems you own or have explicit permission to test**
    - Port scanning is often the first step in a cyberattack, aggressive scanning or accessing restricted services without permission can cross into criminal offenses.
    - https://www.althingi.is/lagas/nuna/1940019.html
  - You can install and run Nmap on Linux, Windows, and macOS. 
  - https://nmap.org/

## Further Studies

### Bluetooth attacks

**Overview**

| Attack | Found | Type of flaw | Where it lives | What the attacker gets |
| :--- | :--- | :--- | :--- | :--- |
| BlueBorne | 2017 | Implementation bugs, enabled by design choices | Several Bluetooth stacks | Code execution, data leaks, man-in-the-middle |
| BleedingTooth | 2020 | Implementation bugs | Linux (BlueZ) | Kernel code execution, crashes, memory leaks |
| KNOB | 2019 | Specification flaw | Bluetooth Classic (BR/EDR) | Decrypting and injecting traffic |
| BIAS | 2020 | Specification flaw | Bluetooth Classic (BR/EDR) | Impersonating a trusted device |

***

**BlueBorne:** A set of eight vulnerabilities that let an attacker compromise a device over the air, without pairing or discoverable mode. The Linux one is a stack overflow in L2CAP configuration responses (kernel 2.6.32 to 4.13.1), giving remote code execution in the kernel.
  - **What makes it possible:**
    - L2CAP and SDP process data _before_ authentication, so anyone in range can reach their bugs.
    - Non-discoverable devices still listen for connections if the attacker knows or derives the MAC address.
  - **Mitigation:** Install OS and firmware updates, and turn Bluetooth off when unused.
  - Relevant NVD records: https://nvd.nist.gov/vuln/detail/cve-2017-1000251 (Linux RCE) and https://nvd.nist.gov/vuln/detail/cve-2017-14315 (iOS LEAP).
  - Additional resources: https://www.kb.cert.org/vuls/id/240311 

***

**BleedingTooth:** A set of zero-click vulnerabilities in BlueZ. The most severe, BadKarma, is reached through AMP, a rarely used feature for moving Bluetooth traffic over Wi-Fi.
  - **What makes it possible:**
    - Packers are parsed in the kernel (ring 0), so a memory bug gives full privleges.
    - C requires manual bounds checking and memory intitialization.
    - Parsing happens before authentication.
    - AMP was compiled in and enabled by default, exposing systems that never used it.
  - **Mitigation:** Update the kernel, or disable Bluetooth.
  - Relevant NVD records: https://nvd.nist.gov/vuln/detail/cve-2020-12351 (BadKarma), 
  - Additional resources: https://google.github.io/security-research/pocs/linux/bleedingtooth/writeup.html

***

**KNOB (Key Negotiation of Bluetooth):** An attacker forces two devices to agree on a 1-byte encryption key (256 possibilities), brute forces it, then reads or injects traffic.
  - **What makes it possible:**
    - The specification allowed key lengths from 1 to 16 bytes.
    - The length negotiation had no encryption or integrity protection.
  - **Mitigation:** Patches enforce a 7-byte minimum. One patched device is enough, since it rejects shorter keys.
  - Relevant NVD records: https://nvd.nist.gov/vuln/detail/cve-2019-9506
  - Additional resources: https://knobattack.com/, https://www.bluetooth.com/learn-about-bluetooth/key-attributes/bluetooth-security/statement-key-negotiation-of-bluetooth/

***

**BIAS (Bluetooth Impersonation Attacks):** An attacker poses as a previously paired device and passes authentication without knowing the link key.
  - **What makes it possible:**
    - Legacy authentication doesn't require both sides to prove their identity.
    - Devices can switch master/slave roles without authentication.
  - **Mitigation:** Update firmware and OS to enforce mutual authentication, disable Bluetooth when unused, and keep sensitive hardware physically secure.
  - Relevant NVD records: https://nvd.nist.gov/vuln/detail/cve-2020-10135
  - Additional resources: https://ieeexplore.ieee.org/document/9152758

***

### What is the best protection against Bluetooth attacks?

The best protection against Bluetooth attacks is to turn Bluetooth off when not in use and to keep software and firmware updated. 
  - Disabling Bluetooth removes exposure to proximity scans, pairing traps and protocol exploits. 
  - Updates patch known vulnerabilities.

***

### How to prevent or defend against attacks that use Rogue Access Points?

The best defense against Rogue Access Point attacks is combining strict client connection habits with network-level monitoring and authentication.

**Individuals**

Individuals should protect themselves by verifying networks and encrypting traffic.
  - Disable auto-connect
  - Use a trusted VPN
  - Verify network names with a representative of the hosting organization
  - Stick to HTTPS websites
  - Use cellular data instead
  - Forget old public networks

**Organizations**

Organizations should combine automated detection, strong authentication, and physical controls to stop external spoofed hotspots and unauthorized APs plugged into office ports.

  - Deploy a Wireless Intrusion Detection and Prevention System (WIDPS) to scan the airspace and identfy unauthorized WLAN devices and automatcally contain or block rogue devices.
  - Isolate guest Wi-Fi into separate VLANs with strict firewall rules so unauthorized wireless traffic cannot reach internal corporate servers.
  - Train employees and enforce policies.

_Resources: https://pages.nist.gov/mobile-threat-catalogue/lan-pan-threats/LPN-0.html, https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-153.pdf_ 