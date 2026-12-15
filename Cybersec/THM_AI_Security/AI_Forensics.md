### `DFIR` and it's challenges

`DFIR` = Digital Forensics and Incident Response

1) `data processing`

forensics is about going through a very large amount of data and finding the 1% that matters

2) `anomaly detection`

needle in a haystack - recognizing patterns on a large scale

3) `scalability`

cloud computing, remote endpoints, network data, ...

the key data is always scattered across different environments and formats

#### AI can do all these well:
 - process a lot of data quickly (eg. triage, log analysis, reconstructing timelines)
 - detect anomalies and patterns
 - detect malicious activity (compare to known malicious pattern database)

#### AI limitations
 - AI is probabilistic - it can make mistakes and produce different results each time
 - 

`accuracy` = how many correct predictions vs total predictions

`precision` = how many positive predictions are actually correct (against false positives)

`recall` = how many true positives were detected

### What AI can do in DFIR

analyse
 - phishing detection (NLP, AI is incredibly good at this)
 - chat analysis (eg. threat intel, social engineering, keyword spotting)

automate
 - timeline reconstruction
 - anomaly detection (identidy patterns)

malware
 - file classification (malware/benign)
 - classification (eg. ransomware, trojan, ...)
 - detection (AI as part of EDR, SIEM, ...)
 - dynamic analysis

image/video forensics
 - CNNs (Convolutional Neural Networks) can detect tampering, deepfakes, ...
 - sentiment analysis (emotions, facial recognition, ...)

### legal implications

AI has often trouble explaining its reasoning, which can be a decisive problem in court (black box problem)

accountability: who is responsible for the AIs activities? the developer, the user, the AI itself?

privacy + data protection: always a huge problem, eg. GDPR - EU citizen's data have some rights VS we often don't know who's data we are processing, training on, etc.

federated learning: a way to train AI models without sharing raw data, but rather sharing model updates - this can help with privacy concerns (you just need to share the model weights, not the training data itself)