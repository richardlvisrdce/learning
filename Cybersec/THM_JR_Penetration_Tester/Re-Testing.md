Re-Testing.md

put IP to hosts: `10.114.182.205 target`

# Re-Testing

### What is a Re-test?
 - = remediation verification/validation
 - "Are the findings in the original report fixed?"
 - test findings from the original report only
 - uses the original report and PoC notes as baseline
 - sometimes included as part of a pentest (defined in Statement of Work)


### Full reassessment
 - Covers full attack surface defined in scope.
 - used after a major change happened
 - "What vulnerabilities exist now?"
 - Completely new report, treats environment as new
 
# keep in mind

### `remediation window`
 - the time the client has to implement fixes
 - agreed period between original report and re-test
 - typical lengths
 	- critical temporary fixes - 15-30d
	- findings requiring many changes - 90+ days

### new stuff found that was not in the original report
 - document it, report it separately
 - !! do not engage out of scope
 
### `risk acceptance`
 - client says: "we did not fix this for whatever reason"
 - **this is a completely valid and legitimate business decision**
 - record it in the re-test report as "Risk Accepted"
 - if the client did some alternative control, record that instead
 
### `"fixed"`
 - root cause has to be adressed
 - "fixed" means that the original PoC was blocked + obvious variants aswell
 - in report, fixed = pass, not fixed = fail

### verifying a fix
 - try original payload
 - try encoding variations and alternative parameter paths against the endpoint
 - architectural changes - map new architecture, confirm attack path no longer exists
 
# common pitfalls in re-testing

### new vocab break (to retain attention)

#### `insecure deserialization`
 -> app takes untrusted or user controlled data
 -> does not verify or restrict what the data was passed
 -> reconstructs this data into a live data object/structure
 -> now we have an object in memory, which is user-controlled and can cause havoc!
 

thanks for your time! Vocab break is over.

### testing symptoms, and not the root cause
 - most common failure pattern
 - e.g.: fixing specific SQLi string (and forgetting about other variants)

real example
 - SAP released a patch for unauthenticated file upload (CVSS 10.0)
 - after patch, researchers found something out...
 - insecured deserialization persisted (required privileged attacker), and combined with the file upload vulnerability, the payload executes (oopsies)

the problem
 - original issue was seemingly fixed, but just a small tweak made it resurface
 - combination of "almost fixed" vulnerabilities was enough to do a full exploit
 
 
### Check similar places
 - A finding that exists in one place usually exists in similar places
 - e.g. SQL injection in one login form is probably also present in other login forms
 - e.g. default creds in admin panel might also work for an API endpoint (or somewhere else)
 
### I found 0 vulnerabilities! Oops that was testing environment
 - check that you're in the correct environment or version
 - also check that your patch is applied to the correct place and not some staging env
 - verify you're fixing the in-scope environemnt and not other versions/systems


