# this is the whole first module (4 30-min rooms)


# Junior security analyst intro

### What does the SOC team do?

#### 1) security analyst
 - monitors security alerts and events
#### 2) SOC engineer
 - builds and maintains the SOC infrastructure and tools
#### 3) SOC manager
 - manages the SOC team and operations
#### 4) incident responder
 - responds to security incidents and breaches (major ones)

### security analyst
 - reviews security alerts and events
 - investigates potential security incidents (false positives, true positives, etc.)
 - escalates incidents if necessary
 - works with other teams (IT, DevOps, ...) and discusses security issues and solutions
 - keeps up to date with the latest security threats and trends

# SOC Roles in Blue Team


### team structure (SOC)

`CISO` = Chief Information Security Officer (head of security - responsible for important decisions)

`L1 Analysts`: juniors who monitor alerts and events, investigate basic attacks, and escalate incidents if necessary

`L2 Analysts`: experienced analysts who investigate more complex attacks

`engineers`: build and configure security tools and infrastructure

`managers`: manage the SOC team and operations

### general knowledge

`CSIRT`: Computer Security Incident Response Team - responds to major security incidents and breaches

`MSSP`: Managed Security Service Provider - a company that provides security services to other organizations ("SOC as a service")

MSSP is of course much more stressful than an internal SOC, resolving critical incidents for multiple clients with different environments and ... (not for the weak).

if you a scar on your soul, go work for an MSSP before trying internal SOC

# Humans as Attack Vectors

**Humans are much easier to hack than computers.**

note: my rant kind of covers the main idea of the room

### my thoughts on this (more interesting than the room content haha):

Mr.Robot - Elliot Alderson (S1,E5):
```bash
"People always make the best exploits. I've never found it hard to hack most people. If you listen to them, watch them, their vulnerabilities are like a neon sign screwed into their heads."
```

humans are like a key to a computer system - if you can "hack" the human, you can hack the system. 

If you can really really convince someone, they will do very illogical decisions and fight against people trying to help them (imagine a person scared for their money is battling against a bank employee trying to help them not send money to a scammer).

anyone who is proficient in social engineering can hack almost any system, regardless of how secure it is - through people.

a **100** dollars spent on security awareness training is worth **1000** dollars spent on security tools and can save **hundreds of thousands** of dollars spent on potential incident response and recovery.

### how to prevent this?

**security awareness training of course is the #1 way (by far)**

everything else is just detection and mitigation

also:
 - antivirus, EDR
 - phishing detection (before users notice)

For most organizations, the order of importance is:

awareness is the most important thing, then system policies, then antivirus/EDR/phishing detection and other tools 

# Systems as Attack Vectors

systems are harder to hack, but still, a breach of a sensitive system can be catastrophic (up to national security level)

### How systems are hacked

1) `compromised credentials` (leaked or weak passwords, tokens, etc.) - the most common way to hack systems

2) `vulnerabilities in software` (unpatched systems, misconfigurations, etc.) - common as nowadays AI is discovering new vulnerabilities every day

3) `supply chain attacks` (compromising a third-party software or service that the target organization uses)

