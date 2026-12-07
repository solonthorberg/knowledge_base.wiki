# Introduction

## Pages 16-18 in lecture : Attack Surface 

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

Note: Attacker doesn't need to hack a software, they can exploit people and other things to be an attacker.

## Pages 19-28 in lecture : History of Attacks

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

## Pages 29-39 in lecture : Cyber Defence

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

CONTINUE TOMORROW IM AT PAGE 34/48

