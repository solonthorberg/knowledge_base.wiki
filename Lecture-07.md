# Lecture 07 - Computer Networks (Part 2)

## Lecture Notes

### IPv4 Address
- 32 bits, written as four decimal octets (0-255) separated by dots: 10.137.0.18.
- High end bits are network identifier, low end bits are the host address, the boundary is variable.

### NAT: One Public Address, Many Hosts
Router does Network Address Translation (NAT) for distinguishing devices by mapping ports to devices. The router replaces out coming packages with its own external IP address and assigns a free port which get written in the NAT table to identify devices.

### Remote Administration: Telnet vs SSH
Telnet is in clear-text, passwords included and SSH is the encrypted replacement.

### Hardening SSH
SSH runs on almost every server: guessing passwords and usernames is the cheapest attack there is.
- Keys, no passwords: PasswordAuthentication no - a key cannot be guessed.
- No root login: PermitRootLogin no - log in as yourself, then escalate deliberately.
- Only the accounts that need it: AllowUsers, and disable the rest.
- Slow the guessing down: fail2ban, rate limits, and a firewall rule for the addresses that administer the box.
- Expose less: bind to a management network or require a jump host, rather than listening on the public Internet.

### Virtual Private Networks (VPN)
- What it is: an encrypted tunnel to a gateway.
- Past that gateway, you are the gateway.
- Buys: privacy on the path — hotel Wi-Fi, the ISP.
- Buys: a different source address.
- Does not buy anonymity: the operator sees every destination.
- Does not fix a compromised laptop.
- “No logs” is a vendor claim.
- Trust moves; it does not disappear.

### Tor
Tor hides who is talking to whom from any single observer by routing through 3 relays with layered encryption, but an adversary who sees both ends can still correlate traffic, and the exit relay sees unencrypted content.

## Further Studies / QNA

### Further Studies
Trusting the inside: UPnP asks the NAT router for a forward and the mapping stays. Why does that make NAT not a firewall? What breaks when you switch UPnP off?

UPnP (Universal Plug and Play) is a service that allows devices on the same local network to discover each other and automatically connect through standard networking protocols. Some examples of UPnP devices are printers, gaming consoles, WiFi devices, IP cameras, routers, mobile devices, and Smart TVs. A device can use UPnP to ask the router to create a port mapping, and the mapping stays. NAT is not a firewall, so no security checks are done for mappings. Any device on the inside, even a compromised one, can open a port to the internet. If you switch off UPnP, you need to manually create mappings for devices that need inbound connections, such as gaming consoles, or they may not work properly. https://www.upguard.com/blog/what-is-upnp

Inspecting HTTPS: A corporate firewall reads TLS end-to-end encrypted traffic. How can it do that? I what way could this weaken security instead if increasing it?

A corporate firewall terminates a clients TLS session and establishes a separate TLS session for the destination server. It inserts itself as a man-in-the-middle that the client has been told to trust. It has increased security risks such as one point of attack with higher consequences and the client can no longer check the real server, instead you need to trust the firewall. https://www.networkershome.com/fundamentals/firewall-security/ssl-tls-decryption-firewalls-inspect-encrypted-traffic/

Poisoned names: A DNS resolver is lied to, so the bank’s domain name gets mapped to the attacker’s IP address. Can they read the session? What protects you against this attack? What do browsers do to protect users that don’t understand the technology?

DNS poisoning is corrupting the caches of resolvers with false records, so users are sent to the wrong IP address. What can protect from this kind of attack are certificates created by Certificate Authorities, DNSSEC signatures, and random source ports and transaction IDs in DNS queries. Browsers let people know if a site's certificate does not match the domain before letting them access it. https://www.logicmonitor.com/deep-dive/dns-monitoring/dns-poisoning-attacks?lmrd_id=try-it-free-cta&lmrd_variant=start-evaluating-variant&lmrd_session_id=1796298043272-0.5805632415552272

## Terminology
Man-in-the-middle (MITM): An attacker or device that secretly sits between two parties and relays or alters their communication.

Resolver (DNS lookup): The server that does the lookup work to convert a domain name into an IP address, using its cache to answer faster when it can.

DNS poisoning (cache poisoning): Corrupting a resolver's cache with false records so that domain names resolve to the attacker's IP address. Defenses include DNSSEC signatures, random source ports and transaction IDs, and browser certificate checks.

DNSSEC (DNS Security Extensions): Adds cryptographic signatures to DNS records so resolvers can verify that answers are authentic and unmodified.

Certificate Authority (CA): A trusted organization that issues digital certificates binding a domain name to a public key. Browsers warns you when a site's certificate does not match its domain.

## Tools and Commands
- ping: Sends ICMP echo Request to check if a host is online.
- traceroute: Maps the path packets take to the destination by incrementing TTL.
- ip addr: Shows network interfaces and the IP addresses.
- ip route: Shows the kernel routing table, meaning which interface and gateway packets take to reach a destination.
- ip neigh: Shows the neighbor table, which maps IPs to MAC addresses on the local link.
- ss: Dump socket statistics. Fast way to see listening ports.
- dig: detailed DNS lookup. Shows TTL, flags, and exact answer section.
- nslookup: simple name resolution.