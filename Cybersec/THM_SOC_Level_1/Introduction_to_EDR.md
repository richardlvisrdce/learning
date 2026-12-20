
`EDR` = Endpoint Detection and Response

three main features/pillars of EDR:

>visibility -> detection -> response

### visibility
 - EDR provides detailed visibility into endpoint activities
 - details, process tables, process trees, graphs, event timeline, ...

### detection
 - with modern machine learning capabilities, any deviation from normal behavior can be insta-flagged
 - EDR combines signature-based detections and behavior-based detections

### response
 - good EDR let's analysts respond to threats in real-time in many ways
 - still in EDR, you can remote connect to the host, isolate endpoints, kill processes, quarantine files, run scripts, and more

## EDR vs traditional antivirus
 - EDR is more advanced than traditional antivirus solutions
 - it also keeps track of processes, network connections, cli commands, file changes and registry modifications

but mainly...

`traditional antivirus`
 - primarily focuses on preventing **known** malware from executing

`EDR`
 - can detect and respond to **new threats**
 - data is collected from multiple endpoints and can be cross-correlated to detect **unknown** threats or sophisticated **hidden/obfuscated** threats


### detection
 - behavioral
 - anomaly
 - `IoC` (Indicators of Compromise) matching (good for known vulnerabilities)
 - MITRE ATT&CK mapping
 - `ML` (Machine Learning) based detections

### response
 - isolate endpoint
 - kill process
 - quarantine file
 - remote access (+ run scripts on the endpoint)
 - collect artifacts (memory dump, disk image, event logs, ...)

