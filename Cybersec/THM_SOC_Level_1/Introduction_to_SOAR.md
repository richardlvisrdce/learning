# SOC and its challenges

`SOAR` = Security Orchestration, Automation, and Response

### What SOC does

#### Monitoring and detection
 - continuous scanning and flagging of suspicious activities
 - mainly through SIEM (Security Information and Event Management) 
#### Recovery and remediation
 - first response, containment, and mitigation of threats
 - through EDR (Endpoint Detection and Response), firewalls, IAM (Identity and Access Management), etc.
#### Threat intelligence
 - gathering and analyzing latest feeds of threat data
#### Communication
 - coordinating with IT teams & management
 - ticketing and reporting incidents (eg. Jira)

### SOC challenges

#### Alert fatigue
 - overwhelming number of alerts
 - a lot of false positives, overshadowing serious security events
#### Disconnected tools
 - insufficient integration of security tools within the organization
 - leads to overload of tools
#### Manual processes
 - manual investigation and response to alerts
 - undocumented processes, inconsistent quality and response times
#### lack of skill
 - security moves fast and is sophisticated
 - alert overload, responsibilities and stuff ... often leads to less efficient work and no time to learn new skills
 - also known as "problem in skill"

# SOAR (Security Orchestration, Automation, and Response)

### Orchestration
unifies security tools in a SOC

SIEM, EDR, Firewall, and other security tools in **one place**

`playbooks` = automated workflows for security operations

### Automation
SOAR can automate the playbook workflows 

eg. SOAR gets an alert from SIEM, then automatically queries EDR for more information, and then blocks the malicious IP in the firewall

### Response
SOAR can also automate the response to security incidents (as we saw in the previous example)

this can help with alert fatigue and make containment faster

# Playbooks
playbooks are made by SOC analysts for a category of recurring alerts

eg. phishing response (via a playbook) can be automated to death

weird email **–>** check URLs + attachments **–>** compare hashes with threat intelligence feeds (+VirusTotal) **–>** block malicious URLs and attachments **–>** notify user and IT team

note that crucial decisions are still made by humans

# Practical

the practical task sucked, so I will not write it down here.