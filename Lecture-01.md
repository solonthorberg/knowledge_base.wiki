# Introduction

## Attack Surface 

Attack surface is all the potential vulnerabilities in a system that an attacker could exploit to interfere with the system (all possible ways attacker could attack a system)

## Three types of Attack Surface 

### 1. Digital surface (Software and Networks)
* Public Facing websites / APIs
* Open network ports
* Unpached OS vulnerabilities
* Software supply chain

### 2. Physical Surface (Hardware and Access)
* Laptops
* Mobile devices
* removable media 
* loT sensors
* Open ports
* Physical access to servers

### 3. Human Surface (People and Procedures)
* phishing
* weak password habits
* insider threats
* third party vendors

## History of Attacks

## Creeper (1971)
* Developed by Bob Thomas at BBN Technologies.
* Considered the first computer worm.
* Used the TENEX operating system.
* Travelled between computers on ARPANET (the predecessor of the internet).
* Displayed the message: “I'm the Creeper, catch me if you can.”
* Attempted to print something before moving to another computer.
* Did not delete files or steal personal information.

## North Kores's First Cyber Warriors (1986)
* North Korea invested resources in developing cyber capabilities despite economic sanctions.
* Hired 25 Russian instructors to train cyber-warriors.
* Training took place at Mirim Command Automation College, now known as Kim Il Military College.
* The Korea Computer Center was established in 1990 and expanded internationally.

## Morris Worm (1988)
* Created by Robert T. Morris, a Cornell University graduate student.
* Intended to spread across as many computers as possible.
* Spread much faster than expected and became uncontrollable.
* Used passwords obtained and decoded without permission.
* Disabled approximately 6,000 internet-connected computers.

## Citibank Attack (1994)
* Russian hackers broke into Citibank's electronic money transfer system.
* Stole more than $10 million.
* Transferred money to bank accounts around the world.
* Exploited Citibank's cash management system, which allowed corporate customers to transfer money internationally.

## Melissa Email Worm (1999)
* Microsoft Word 97 macro virus that also acted as a worm.
* Spread through infected Word documents and emails.
* Read 50 entries from a Microsoft address book and emailed itself to them.
* Caused major disruptions to email services.
* Some organisations temporarily shut down their email systems to stop it spreading.

## Aurora Generator Test (2007)
* Microsoft Word 97 macro virus that also acted as a worm.
* Spread through infected Word documents and emails.
* Read 50 entries from a Microsoft address book and emailed itself to them.
* Caused major disruptions to email services.
* Some organisations temporarily shut down their email systems to stop it spreading.

## Ukrainian Power Grid Attack (2015)
* Occurred on 23 December 2015.
* Suspected attacker: Sandworm group.
* Phishing was used to obtain administrator credentials.
* BlackEnergy malware was involved.
* KillDisk wiped systems and prevented rebooting.
* TDoS overwhelmed the telephone call centre.
* Around 225,000 consumers lost electricity for 1–6 hours.

TDoS : overwhelming telephone services so that real users cant get through.

## Mirai Botnet (2016)
* Mirai scanned the internet for IoT devices using factory-default login credentials.
* Infected devices became part of a botnet.
* The botnet launched record-breaking DDoS attacks.
* Caused outages affecting Amazon, Twitter, Netflix, GitHub, Spotify, PayPal, Reddit and Airbnb.

DDoS : multiple devices overwhelm a system so that it is unusable

## Malware mechanisms
* Worm - malware that spreads across computers and networks
* Trojan - Malware hidden inside software 
* Ransomware - Malware that encrypts data and demands payment 
* Persistent - Malware that survives reboot via services, tasks or rootkits
* Command and control - Malware that remote control of compromised machines.

Detection methods
* Signature-based detection : recognises malware using previous identified patterns
* Behaviour-based detection : identifies sus behaviour and detects new and perviously unknown malware.

## Cyber Defence

What is Cyber defence? it is acting in anticipation to oppose an attack through cyber and cognitive domains.

## Three aspects
* Anticipation 
Identify vulnerabilities.
Monitor threat intelligence (information about existing potential threats)
Intercept adversaries (attackers).

* Cyber domain
Protect technical infrastructure.
Use threat hunting (actively searching for threats within system) , deception and honeypots (system designed to attract attackers and detect their activity).

* Cognitive domain
Protect human decision-making.
Defend against social engineering and disinformation.


Notes:
Firewall: A security mechanism that controls network traffic according to security rules.

## Main aspects
* Prevention 
* Detection
* Response
* Containment - limit the damage and prevent spreading
* Recovery

## CIA : three goals of computer security

* C - confidentiality. Preventing unauthorized disclosure of info, only authorized people can have access.

* I - Integrity. prevent unauthorized modification, info should be accurate and trustworthy.

* A - availability. The systems need to be usable when available, authorized users should be able to access services.

Notes:
The CIA model is simplified and doesnt cover authenticity, non repudiation, accountability and privay.

## Design Principles 

* Least Priviledge - give each user or process only the access it needs to, only for as long as it needs to

* Fail-Safe defaults - deny access at dfault, only allow what is really required.

* Defense in depth - use multiple layers of security, assuming any of them can fail.

## Computer Security Threats

* Unauthorized access
* Unauthorised modification
* Unauthorized disclosure (reveal)
* Denial of authorized access
* Forgery (creating fake information or documents)
* Repudiation ( action/integrity can be disputed for example someone does an action then later denies it)
* Spoofing ( pretending to be a real entity like for example attacker pretends to be a real bank)

## Other forms of Attack 

* Denial of Service - Interrupting a company's operation
* Modify information - Changing school grades or medical records
* Physical Destruction - Changing school grades or medical records
* Infastructure Attack - Attacking infrastructure such as power station control systems
* Ransomware - Encrypting a hard drive or files.
* Masquerading as a victim - Credit card fraud or illegal darknet activities using another person's identity.
* Adding files - Inserting malicious content
* Corporate espionage - Stealing confidential business information
* Information warfare - Using information to manipulate or harm an opponent.

## Political Manipulation

news article about a UK politician resigning following a scandal involving material found on an office computer

## The bugged Embassy Case 

In 1969, the US and Soviet Union agreed to build new embassy complexes. Soviet construction workers installed spying equipment inside the American embassy in Moscow. The building became unusable. Surveillance equipment could transmit written and verbal communications outside the building. The US spent $23 million on the building and more than twice that investigating the surveillance equipment.

## Attack Surface Reduction or ASR

it is a goal to reduce the potential for attacks which makes monitoring and defense easier.

like : 
* Eliminate Unused Assets
* Network segmentation 
* Principle of Least Priviledge
* Endpoint and code hardening 
* Security awareness training 

## Computer Security Evolution 

it is about doing high quality programming, secure system design and testing for vulnerabilities

----------------------------------------------------------------------------

Further Studies 

## WannaCry
WannaCry was a ransomware worm attack developed by North Korea according to the US and UK and utilized unpatched Microsoft Windows versions. The attack involved encrypting user data on their system. The attack demanded paying them in crypto for getting access to their files again. Once on one machine, WannaCry scanned the local network and Internet for other computers with port 445 (SMB) open. It used EternalBlue, an exploit for a remote code execution bug in Microsoft SMBv1 file-sharing protocol, to run itself on those machines with no user action. Each new victim then repeated the scan, so it spread fast through unpatched networks.
https://en.wikipedia.org/wiki/WannaCry_ransomware_attack




