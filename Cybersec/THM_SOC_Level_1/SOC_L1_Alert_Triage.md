# SOC L1 Alert Triage

### systems
`SIEM`
 - Security Information and Event Management system
 - alert management, used very often in SOCs

`EDR`
 - Endpoint Detection and Response system
 - used to monitor endpoints (computers, servers, ...) for suspicious activity

`SOAR`
 - Security Orchestration, Automation, and Response system
 - aggregates alerts from multiple sources, automates response actions, workflows, ...

`ITSM`
 - IT Service Management system
 - ticketing system, used to manage IT services, incidents, and requests

### `Alert` properties
 - **timestamp** (usually a few minutes after the event)
 - **name** (eg. "Suspicious login attempt")
 - **severity** (eg. low, medium, high, critical)
 - **status** (eg. new, in progress, resolved)
 - **verdict** (eg. true positive, false positive, unknown)
 - **owner** (eg. analyst name or team who is responsible)
 - **description** (why the alert was triggered, what was detected, ...)
 - **other fields** (eg. source IP, destination IP, username, file hash, )

### `triage` simplified
1) **in progress** - mark the alert as "in progress"
2) **true or false** - check the alert properties and details, determine if it is a true/false positive
3) **close or pass** - close the alert if FP or escalate it to L2 if true positive

# SOC L1 Alert Reporting

`alert reporting` = documenting the alert investigation and triage process (with details)

`alert escalation` = passing the alert to L2 analysts for further investigation and response

`DFIR` = Digital Forensics and Incident Response - the process of investigating and responding to security incidents

### `alert reporting` simplified
 - **who** (which user)
 - **what** (which actions/events)
 - **when** (start and end time)
 - **where** (which device, IP)
 - **why** (why alert, what was detected)

that's it.

here is an example of a simple L1 alert report using limited information:

```vb
who: DMZ-MSEXCHANGE-2013 (windows server)  
what: commands like whoami, net user  
when: Mar 27th 2025 at 19:56  
where: Windows Server 2012 R2  
why: probably a web shell on a compromised machine
```

this would be then classified as a **true positive** and escalated to L2 via teams, or some ticketing system.