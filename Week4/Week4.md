# Week 4 - Malicious Software

## 1. File Integrity Checker

I created several test files and generated SHA-256 hashes for each file using haslib library. The filenames, hashes and timestamps were stored in a CSV file to create a baseline for integrity monitoring.

## 2. Detecting Suspicious File Changes

I modified, deleted and added files to test if the system could detect the changes by comparing the current hashes against the original baseline.

- application.py, Unchanged
- config.txt, Modified
- document.txt, Unchanged
- notes.txt, Deleted
- unkown.txt, New file
All of the changes were detected

## 3. Signature Based Malware Detection

I created a scanner using regular expressions to identify suspicious patterns within the test files.

The scanner successfully detected suspicious signatures in four files, while the clean ones didnt produce any matches.

## 4. Worm Propagation Simulation

I simulated worm propagation across 100 fictional hosts and compared the different propagation rates and containment measures.

- Normal Propagation, 100 infected hosts after 5 rounds
- Increased Propagation, 100 infected hosts after 4 rounds
- 75% containment, 1 infected host

The simulation showed how containment measures can reduce the spread of malware.

## 5. COuntermeasures Design 

I combined file integrity monitoring, signature based detection and network anomaly detection into a monitoring prototype

Using the threshold of 50 outbound connections, the system detected two anomalous hosts:
- Host-03: 85 outbound connections
- Host-05: 120 outbound connections

The system generated two alerts successfully

## Reflection

This weeks lab helped me understand the different methods of detecting malwares and how combining them can improve the security of the system.

File integrity is extremely crucial and checking the files can identify unauthorised modification but it wont be able to determine if every modification is malicious. Signature based detection also has limits because legitimate programs can contain suspicious looking patterns which will lead to false positives.

The worm propagation simulation showed that it is important to have an early containment, but the model is using a simplified assumptions.

Combining multiple detection mechanisms showed that there is a defence in depth, as combining them all together makes it more secure than just having a single detection method.

## References:

- Goldsmiths, University of London - Networks and Systems Security, Week 4 Malicious Software
- https://docs.python.org/3/library/hashlib.html

