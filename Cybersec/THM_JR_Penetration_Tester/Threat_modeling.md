[room link](https://tryhackme.com/room/threatmodelingforpentesters)


intel gathering -> **Threat modeling** -> vulnerability analysis -> ...

# What is threat modeling about?

### pop quiz: what do we do in threat modeling?
**A)** decompose the system and understand its architecture  
**B)** identify threats against each component  
**C)** act on the threats and mitigate/eliminate/transfer of accept them  
**D)** review your analysis and update it as the system evolves


<details>
  <summary>🔍 reveal answer</summary>

    yep, all of the above! These are the 4 essential steps of threat modeling.

</details>

### 3 frameworks every pentester should know about:

#### 1) `STRIDE`

```
6 threat types:  
Spoofing, Tampering, Repudiation,  
Information Disclosure, Denial of Service, Elevation of Privilege

main problem: prioritization
```

#### 2) `PASTA`

```
Process for Attack Simulation and Threat Analysis

7 stages, business-centric view of threat modeling

main problem: time-consuming
```

#### 3) `MITRE ATT&CK`

```
real world adversary (attacker) tactics and techniques, that have been observed in the wild

has specific techniques that groups used against your type of system (eg. financial services, healthcare, etc.)

main problem: requires established threat inteligence processes (TI "maturity")
```
---
---

# Building blocks: assets, data flows & trust boundaries

we will establish some foundational vocabulary and concepts...

### Assets

```
= anything we want to protect

data, systems, services, people, etc. - anything valuable to the org.
```

#### `Data assets` - credentials, PII, secret keys
 - stored, processed, or transmitted data
 - primary target of many attacks
 - `PII` = personally identifiable information (name, address, ...)
  
#### `System assets` - servers, databasess, APIs
 - hardware, software, and network components
 - often exploited as means to gain access to data assets

#### `Business process assets` - workflows, procedures, policies
 - workflows and operations that generate revenue or maintain compliance
 - ensure the organization operates efficiently and securely
 - mere disruption of these processes can have significant impact

### Data flow diagrams (DFDs)

```
= graphical representation of how data moves through a system

assets = WHAT to protect -vs- DFDs = HOW these assets interact
```


#### DFD: 5 element types

| Element         | Symbol    | Meaning               | Example |
|---              |---        |---                    |---|
| External entity | Rectangle | something outside our control | customer, 3rd party service |
| Process | Circle | component that processes data | web app, API gateway |
| Data store | Parallel lines | where data is stored | DB, log files |
| Data flow | Arrow | how data gets from A to B | HTTPS request, SQL query |
| Trust boundary | Dashed line | change in the level of trust | Internet <-> DMZ, DMZ <-> internal network |

for drawing it out, we can use [OWASP threat-dragon](https://github.com/OWASP/threat-dragon).


#### Trust boundaries

```

probably the most important concept in threat modeling.

this is where most vulnerabilities live.

user - we do not trust any user input  
internal network - we trust our internal network (but not blindly)

small misconfiguration can lead to full system compromise.
```

#### Attack surface

```
= the total set of points where an attacker can try to enter or extract data or interact with a system
```

# STRIDE

### Spoofing

*violates*: **authentication**  
*how*: attacker pretends to be someone else  
*example*: attacker steals credentials and logs in as a legitimate user

### Tampering

*violates*: **integrity**  
*how*: attacker modifies data in transit or at rest  
*example*: attacker intercepts and modifies a financial transaction

### Repudiation

*violates*: **non-repudiation**  
*how*: attacker performs an action and denies it, without a trace  
*example*: attacker deletes logs to cover their tracks

### Information Disclosure

*violates*: **confidentiality**  
*how*: attacker gains access to sensitive information  
*example*: attacker dumps a database with SQL injection

### Denial of Service

*violates*: **availability**  
*how*: attacker makes system unresponsive or completely unavailabe  
*example*: attacker uses a botnet to flood a web server with requests and crash it

### Elevation of Privilege

*violates*: **authorization**  
*how*: attacker escalates to higher privileges  
*example*: attacker exploits a vulnerability to gain root access on a server

---
### STRIDE and which DFD categories are susceptible
 - External entities: Spoofing, Repudiation
 - **Process**: all 6 STRIDE categories apply
 - Data flow: Tampering, Information Disclosure, Denial of Service
 - Data store: Tampering, (Repudiation), Information Disclosure, Denial of Service


# DREAD

**only very quickly, as it is not used much anymore**

more used: CVSS (Common Vulnerability Scoring System)
why: more objective, complex and detailed scoring system


### Five categories of risk, each scored from 0-10:
 - `Damage potential`: how severe impact upon successful attack?
 - `Reproducibility`: how easy is it to reproduce the attack?
 - `Exploitability`: what skills, access, tools are needed to launch the attack?
 - `Affected users`: how many users are affected by the attack?
 - `Discoverability`: how easy is it to find the vulnerability?

Risk Score = (Damage + Reproducibility + Exploitability + Affected Users + Discoverability) / 5

| Score Range	|Severity Rating
|---            |---
| 9.0 – 10.0	| Critical
| 7.0 – 8.9	    | High
| 4.0 – 6.9	    | Medium
| 1.0 – 3.9	    | Low


# PASTA

```
= Process for Attack Simulation and Threat Analysis

~ What does the business actually care about?

business advisor standpoint

start from business objectives, work towards technical threats
```

### 7 stages of PASTA

#### Stage 1: Define objectives
 - What does the business need to protect, and why?
 - compliance requirements, customer trust, revenue
 - pentest view: provides context

#### Stage 2: Define technical scope
 - What systems, components, and technologies are in play?
 - map out the architecture, identify assets and attack surface
 - pentest view: defines boundaries (scope, rules of engagement)

#### Stage 3: Application decomposition
 - How does data move through the system, and where are the trust boundaries?
 - create DFDs, identify processes, data stores, and external entities
 - pentest view: helps identify potential attack vectors

#### Stage 4: Threat analysis
 - What threats are realistic for this specific organization and industry?
 - threat intelligence specific to the client's industry, geography, and technology stack
 - pentest view: focuses engagement on the most relevant threats

#### Stage 5: Vulnerability analysis
 - What vulnerabilities exist in the system that could be exploited by the identified threats?
 - map known vulnerabilities to the threats found in stage 4
 - pentest view: focus on checking for vulnerabilities that are most likely to be present

#### Stage 6: Attack modeling
 - How do threats and vulnerabilities chain together into realistic attack paths?
 - build attack trees that model complete attack scenarios
 - pentest view: attack trees become the blueprint for the pentest

```
Goal: Exfiltrate customer payment data (financial sector example)
├── Path A: External exploitation
│   ├── Exploit SQL injection in web portal
│   └── Extract database contents directly
├── Path B: Credential-based access
│   ├── Phish an employee
│   ├── Harvest credentials
│   ├── Authenticate to VPN with stolen credentials
│   ├── Access admin dashboard
│   ├── Pivot to internal network
│   └── Query SQL Server database
└── Path C: Supply chain compromise
    ├── Compromise third-party payment processor integration
    └── Intercept or redirect transaction data
```

#### Stage 7: Risk and impact analysis
 - What is the potential impact of each attack path, and how can it be mitigated?
 - prioritize risks (likelihood and impact) + recommend mitigation strategies
 - pentest view: provides actionable recommendations (+ basis for executive summary)

# [MITRE ATT&CK](https://attack.mitre.org/)

```
= Adversarial Tactics, Techniques, and Common Knowledge

the practical framework


```


`tactic` = adversary's **goal** at a specific phase

`technique` = their **method** used to achieve that goal

`sub-technique` = specific **variant** of a technique

| adversary | example       
| ---    | ---
| tactic | initial access  
| technique | send a phishing email  
| sub-technique |spearphishing via attachment

---

### 14 tactics of the MITRE ATT&CK enterprise matrix

| #  | Tactic               | Adversary's Goal                                      | Pentest examples                                             |   |
|----|----------------------|-------------------------------------------------------|--------------------------------------------------------------|---|
| 1  | Reconnaissance       | Gather intel to plan the attack                 |        OSINT, target mapping and profiling       |   |
| 2  | Resource Development | Establish resources, used to support operations             | Setting up domains, obtaining tools, preparing accounts |
| 3 | Initial Access | Establish a foothold in the target environment | Phishing, vulnerable web apps, compromised accounts |
| 4 | Execution | Execute attacker-controlled code | Shell commands, scripts, scheduled tasks |
| 5 | Persistence | Retain access even after system or account changes | Startup entries, scheduled tasks, additional accounts |
| 6 | Privilege Escalation | Obtain permissions beyond the current access level | Vulnerable software, excessive permissions, token abuse |
| 7 | Defense Evasion | Bypass security mechanisms and remain undetected | Code obfuscation, disabling security tools, removing traces |

| #  | Tactic               | Adversary's Goal                                      | Pentest examples                                             |   |
|----|----------------------|-------------------------------------------------------|--------------------------------------------------------------|---|
| 8 | Credential Access | Obtain authentication secrets | Password hash extraction, keylogging, Kerberoasting |
| 9 | Discovery | Understand the compromised environment | Host discovery, user enumeration, mapping permissions |
| 10 | Lateral Movement | Access other systems within the environment | Pass-the-Hash, remote access services, SSH |
| 11 | Collection | Locate and gather valuable information | Screenshots, mailbox access, file collection |
| 12 | Command and Control | Remotely communicate with compromised hosts | Encrypted communication, HTTP/S channels, DNS tunneling |
| 13 | Exfiltration | Transfer collected data outside the environment | C2 channels, external services, removable media |
| 14 | Impact | Affect the availability or integrity of systems and data | Ransomware, website defacement, resource abuse |

