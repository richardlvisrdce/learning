note: to make this actually a bit interesting, I added context and more details (quite a lot is my own research) to the original content. 

It felt like the content was written by a stoned high schooler during his lunch break on a greasy napkin.

## `Pyramid Of Pain`
= how painful it is for an attacker to change certain info (IP, domain name, host/net artifacts), tactics (TTPs) and tools

btw, this will revolve a bit around reports (eg. ransomware reports)

a good site for reading **actually interesting** reports is **[The DFIR Report](https://thedfirreport.com/)** (public reports are free)

The latest one on there is [CrushFTP Exploit Leads to Data Exfiltration and INC Ransomware](https://thedfirreport.com/2026/12/14/crushftp-exploit-leads-to-data-exfiltration-and-inc-ransomware/) (Dec 14, 2026). I really enjoyed skimming through it.

Tryhackme continuously gave us their own reports to skim through which were plain...

# Hash values (trivial)

takes like 5 seconds...

take your malware and put "hi mom" at the end of the file, then hash it again. The hash will be entirely different, but the malware will still work. 

anti-malware based on a hash - goes in the trash.

note: instead of checking the hash of the file, it would be better to check sequences of bytes for known malicious patterns or even better dynamic analysis (eg. sandboxing). None of these are 100%, but dynamic analysis is quite close to it.

# IP addresses (easy)

using VPN (or Tor) or better proxying through a compromised host and combining that with Tor routing or better yet, combined with something like Fast Flux

`Fast Flux` - the attacker uses a botnet to constantly change the IP address of their C2 server. This makes it hard to figure out where the C2 server is and blocking it is useless.

# Domain names (simple)

you heard of this from anti-phishing campaigns - lookalike domain names, typosquatting, homograph attacks, ...

`Punycode attack` = using unicode representations of characters to create lookalike domain names or bypass filters (or just fool people with benign-looking strings)

undetectable to users (especially on small screens)

nice source: [Exploting punycode](https://www.huntress.com/cybersecurity-101/topic/what-is-punycode-cybersecurity-guide)

eg. xn--pple-43d.com → аррӏе.com (fake “apple.com”)

# Host artifacts (annoying)

`Host artifacts` = traces/observables that attackers leave on the system

eg. registry values, suspicious process execution, attack patterns or IOCs

`IOC` = Indicator of Compromise

# Network artifacts (annoying)

**THM explanation was so bad I spent 5 minutes researching and wrote it myself...**

from attacker perspective, of course...

`Network artifacts` = observable traces, identifiers, and protocol metadata left behind by devices and traffic across a network

can be spoofed by:
 - forging header fields
 - manipulating protocol responses
 - impersonating trusted hosts
 - and more...

|Network artefact| How to spoof? |
|---|---|
|MAC address| change network interface card (NIC) via OS utilities or tools like `macchanger`|
|ARP cache entries| send fake ARP replies (eg. `arpspoof` or [Ettercap](https://www.ettercap-project.org/))|
| IPv4/IPv6 headers| forge packet headers (custom source IP, TTL) with tools like [Scapy](https://scapy.net/) or `hping3`|
|DNS queries & responses| intercepting requests and injecting forged responses before the real DNS server responds - eg. `dnsspoof`|
| HTTP headers & User-Agent strings| overriding headers with tools like `Burp Suite` or `OWASP ZAP` or custom HTTP cclient scripts|

# Tools (challenging)

back to THM explanation...

`detection signature` = a pattern that can be used to identify a tool or malware (eg. a hash, a sequence of bytes, a YARA rule, etc.)

you can get malware samples from many sources (eg. [MalwareBazzar](https://bazaar.abuse.ch/) or [Malshare](https://malshare.com/))

you can also utilize fuzzy hashing to detect similarities between malware samples

# `TTP`s (painful)

`TTP` = Tactics, Techniques, and Procedures

which steps the attacker takes to achieve their goal

[MITRE ATT&CK](https://attack.mitre.org/versions/v20/) is a great resource for TTPs

