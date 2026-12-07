# Lecture 07 - Computer Networks (Part 2)

### Remote Administration: Telnet vs SSH
Telnet is in clear-text, passwords included and SSH is the encrypted replacement.

### Hardening SSH
SSH runs on almost every server: guessing passwords and usernames is the cheapest attack there is.
- Keys, no passwords: PasswordAuthentication no - a key cannot be guessed.
- No root login: PermitRootLogin no - log in as yourself, then escalate deliberately.
- Only the accounts that need it: AllowUsers, and disable the rest.
- Slow the guessing down: fail2ban, rate limits, and a firewall rule for the addresses that administer the box.
- Expose less: bind to a management network or require a jump host, rather than listening on the public Internet.


### Tor
Tor hides who is talking to whom from any single observer by routing through 3 relays with layered encryption, but an adversary who sees both ends can still correlate traffic, and the exit relay sees unencrypted content.

## Lecture Notes

## Further Studies / QNA

### Further Studies
Trusting the inside: UPnP asks the NAT router for a forward and the mapping stays. Why does that make NAT not a firewall? What breaks when you switch UPnP off?

UPnP (Universal Plug and Play) is a service that allows devices on the same local network to discover each other and automatically connect through standard networking protocols. Some examples of UPnP devices are printers, gaming consoles, WiFi devices, IP cameras, routers, mobile devices, and Smart TVs. A device can use UPnP to ask the router to create a port mapping, and the mapping stays. NAT is not a firewall, so no security checks are done for mappings. Any device on the inside, even a compromised one, can open a port to the internet. If you switch off UPnP, you need to manually create mappings for devices that need inbound connections, such as gaming consoles, or they may not work properly. https://www.upguard.com/blog/what-is-upnp

Inspecting HTTPS: A corporate firewall reads TLS end-to-end encrypted traffic. How can it do that? I what way could this weaken security instead if increasing it?

A corporate firewall terminates a clients TLS session and establishes a separate TLS session for the destination server. It inserts itself as a man-in-the-middle that the client has been told to trust. It has increased security risks such as one point of attack with higher consequences and the client can no longer check the real server, instead you need to trust the firewall. https://www.networkershome.com/fundamentals/firewall-security/ssl-tls-decryption-firewalls-inspect-encrypted-traffic/

Poisoned names: A DNS resolver is lied to, so the bank’s domain name gets mapped to the attacker’s IP address. Can they read the session? What protects you against this attack? What do browsers do to protect users that don’t understand the technology?

DNS poisoning is corrupting the caches of resolvers with false records, so users are sent to the wrong IP address. What can protect from this kind of attack are certificates created by Certificate Authorities, DNSSEC signatures, and random source ports and transaction IDs in DNS queries. Browsers let people know if a site's certificate does not match the domain before letting them access it. https://www.logicmonitor.com/deep-dive/dns-monitoring/dns-poisoning-attacks?lmrd_id=try-it-free-cta&lmrd_variant=start-evaluating-variant&lmrd_session_id=1796298043272-0.5805632415552272

## Terminology

## Tools and Commands
- ping: Sends ICMP echo Request to check if a host is online.
- traceroute: Maps the path packets take to the destination by incrementing TTL.
- ip addr: Shows network interfaces and the IP addresses.
- ip route: Shows the kernel routing table, meaning which interface and gateway packets take to reach a destination.
- ip neigh: Shows the neighbor table, which maps IPs to MAC addresses on the local link.
- ss: Dump socket statistics. Fast way to see listening ports.
- dig: detailed DNS lookup. Shows TTL, flags, and exact answer section.
- nslookup: simple name resolution.