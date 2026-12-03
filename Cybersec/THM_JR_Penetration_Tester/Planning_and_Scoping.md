
# What is Penetration Testing?

### Penetration Testing vs. Vulnerability Assessment
 - vuln assessment is broad but shallow, mainly automated, passive scanning for known vulnerabilities

 - penetration testing is narrow but deep, mainly manual, actively exploiting things

`Vulnerability assessment` = process of identifying, quantifying, and prioritizing vulnerabilities in a system

`Penetration testing` = simulated cyber attack against a system to identify vulnerabilities that could be exploited by attackers

### `PTES`
 - **= Penetration Testing Execution Standard**
 - penetration testing lifecycle framework
 - still commonly used in the industry + referenced a lot (eg. by PCI DSS)
 - seven phases
    - `Pre-engagement Interactions` = define scope, objectives, rules of engagement

    - `Intelligence Gathering` = passive + active reconnaissance

    - `Threat Modeling` = identify most valuable targets and most likely attack vectors
    
    - `Vulnerability Analysis` = identify weaknesses in the target system
    
    - `Exploitation` = attempt to exploit the confirmed vulnerabilities
    
    - `Post-Exploitation` = determine real-world impact, extract data, lateral movement
    
    - `Reporting` = executive summary + technical report (document findings, provide recommendations for remediation)

# Types and approaches

### types of penetration test
 - **network**: internal or external network
 - **web application**: websites and associated services, APIs
 - **wireless network**: Wi-FI, access points
 - **cloud**: cloud infrastructure and services (AWS, Azure, GCP)
 - **physical**: physical security controls, social engineering, tailgating

### knowledge-level
 - **white-box**: known environment testing, tester has full knowledge of the system (source code, architecture, etc.)
 - **gray-box**: partial knowledge testing, tester has limited knowledge of the system (balances realism and efficiency)
 - **black-box**: unknown environment testing, tester has no prior knowledge of the system (simulates real-world attack scenarios)

white-box usually requires more time and resources, but there are less vulnerabilities missed.

### position
 - **internal**: tester has access to the internal network (simulates insider threat)
 - **external**: tester targets internet-facing assets (simulates external attacker)

`red team engagement`
 - stealthy months-long engagement
 - tests the organization's detection and response capabilities

`penetration test`
 - short-term engagement, with defined scope and objectives
 - tests the organization's security standpoint and resilience (within scope)

# Scope
**=  boundaries of the engagement**

### Usual scope items
 - **IP ranges** (internal and/or external)
 - **Apps and services** (website URLs, APIs)
 - **wireless networks** (SSIDs, access point locations)
 - **cloud infra** (accounts, services like AWS, Azure, GCP)
 - **accounts and roles** (test accounts, privilege levels)

### Out-of-scope items (unless explicitly included)
 - **production systems**
 - **third-party systems**
 - **social engineering**
 - **physical security**

`too broad scope` - not enough time to cover everything, **complete waste of time**
`too narrow scope` - missed vulnerabilities in other areas

# Legal

### The Core Legal Documents

`NDA`
 - non-disclosure agreement
 - signed first, before any technical details are shared
 - protects sensitive information shared during the engagement

`MSA`
 - master service agreement
 - defines the overall terms and conditions of the engagement
 - includes liability, indemnification (compensation for loss or damage), and intellectual property rights

`SOW`
 - statement of work
 - defines the specific tasks, deliverables, and timelines for the engagement
 - includes scope, objectives, and any special requirements

`Authorization letter`
 - the reason you don't go to jail for hacking a company
 - explicit, written permission from the client to perform the penetration test
 - **IMPORTANT:** must be signed by someone with sufficient authority (not Joe from HR)

MSA x SOW
 - MSA sets the relationship rules (releationship between client and tester)
 - SOW details each specific test (specific pentest engagement details)

### no written permission = go to jail
 - **Computer Fraud and Abuse Act (CFAA)** = US law that criminalizes unauthorized access to computer systems (lot of countries have similar laws)

 - **General Data Protection Regulation (GDPR)** = EU regulation that governs data protection and privacy for individuals within the EU

 - **UK Computer Misuse Act (CMA)** = choose your jailtime: unauthorized access (up to 2 yrs), unauth. access with intent to commit further offences (up to 5 yrs), unauthorized modification of computer material (up to 10 yrs)

# Rules of Engagement (RoE)

```
what can be tested,
when testing can occur,
how the parties communicate,
what happens when something goes wrong
```

### Basic components of RoE

Timing and duration
 - start and end dates of the engagement
 - when the tests can be performed (business hours, after hours, weekends)

Communication protocols
 - how the tester and client will communicate during the engagement (point of contact)
 - emergency contact information for both parties
 - escalation procedures in case of critical issues (informational, urgent, critical)

Confidentiality and Data Handling
 - data minimization, encryption of evidence (eg. AES-256)
 - retention and destruction of sensitive data after the engagement

Permitted and Prohibited Activities
 - what types of techniques and tools are allowed
 - usually prohibited: DoS, social engineering, physical, uncontrolled exploitation

