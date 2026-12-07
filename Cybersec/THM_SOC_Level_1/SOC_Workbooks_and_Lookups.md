### The main things to keep track of in SOC:

basics: who, what, where, when, why

but we need to have some structure and minimum required info to do triage:

#### `identity` should include:
 - full name
 - username (login, handle, ...)
 - email (if applicable)
 - role (position, title, ...)
 - location (if applicable)
 - access (eg. VPN, certain parts of the network, ...)

#### `asset` should include:
 - hostname
 - location
 - IP address
 - OS (operating system)
 - Owner (user, department, ...)
 - Purpose (what it does = how important it is)

### SOC Workbooks

```

= how seniors make sure junior analysts (L1) do the job as properly as possible.

general workflow: triage -> investigation -> escalation/remediation


gather info + can we get more information from other sources?

is the alert a true positive (TP) or false positive (FP)?

what will be done to remediate/continue solving the issue?
```

`enrichment` = adding more info to the alert (eg. who is the user, what is the asset, ...)

`investigation` = using the enriched info and other sources to determine if the alert is a TP or FP

`escalation` = if the alert is a TP, escalate to L2 for remediation