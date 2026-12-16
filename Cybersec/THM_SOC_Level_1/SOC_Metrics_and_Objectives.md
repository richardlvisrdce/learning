
### Important concepts (terms) to know

#### `SLA` = Service Level Agreement
 - document between SOC team and its company management
 - usually also sets requirements on MTTD, MTTA, MTTR and other metrics
#### `MTTD` = Mean Time To Detect
 - average time it takes for the SOC team to detect a threat after it has occurred
#### `MTTA` = Mean Time To Acknowledge
 - average time for L1 analysts to acknowledge an alert
#### `MTTR` = Mean Time To Respond
 - average time for the SOC team to respond to a threat after it has been detected

Scenario:
 - an alert on "Suspicious Login" is received 15 minutes after the login occurred
 - 10 minutes later, the L1 analyst acknowledges the alert and labels it "In Progress"
 - after 8 minutes, the alert was escalated to L2, which spent 20 minutes cleaning the system and stopping the threat

What is the MTTD, MTTA and MTTR?

<details>
<summary>click to reveal</summary>

 - MTTD = 15 minutes
 - MTTA = 10 minutes
 - MTTR = 38 minutes

</details>

### Core metrics

**Alerts Count** = total count of alerts received

**False Positive Rate** = false positives / total alerts

**Alert Escalation Rate** = alerts escalated / total alerts 

**Threat Detection Rate** = alerts detected / total alerts

>a week without alerts is not a good sign, it likely means threats were missed

>trying to reduce false positives can sometimes lead to missing threats, which can have **much worse** consequences than wasted time on FPs

### Improving SOC Metrics

|`Nr.`|   `Issue`           | `Usual cause`|
|-|---------------------|----------|
|1| **high** **false positive** rate| too much noise within alerts
|2| **high** mean time to **detect**| detection of threats has high latency
|3| **high** mean time to **acknowledge**| L1 analysts start triage with delay
|4| **high** mean time to **respond**|SOC team can't stopp threats in time

### How to identify + Possible solutions:

#### 1) high FP rate

indicators: false positive rate over 80%

possible solutions:
 - tune rules and aim to exclude trusted activities
 - consider automating alert triage for common alerts using scripts or SOAR tools

#### 2) high MTTD

indicators: MTTD over 30 min  
goal: 5 minutes

possible solutions:
 - faster detection rules
 - ensure SIEM logs are collected and parsed in real time (without delays)

#### 3) high MTTA

indicators: MTTA over 30 min  
goal: 10 minutes

possible solutions:
 - ensure analysts get alerts in real time
 - distrubute alerts evenly among analysts to avoid overload

#### 4) high MTTR

indicators: MTTR over 4 hours  
goal: 1 hour

possible solutions:
 - ensure flawless communication between L1 and L2 analysts for quick escalation
 - documentation and playbooks for common threats to speed up response

