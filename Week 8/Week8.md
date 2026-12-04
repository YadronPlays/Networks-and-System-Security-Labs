# Week 8 -  Binary Analysis & Symbolic Execution

## 1. Hash Calculation

I analysed Microsoft's Process Monitor executable using Python and generated MD5, SHA-1 and SHA-256 hashes.

I also demonstrated the avalanche effect by changing a single bit in a copy of the file, which created a different SHA-256 hash without changing the original executable.

## 2. String Executable

I used regular expressions to extract printable ASCII strings from the executable.

A total of 26,852 strings were extracted, including DLL names, Microsoft URls, certificate references and app configuration information.

## 3. PE Header Inspection

I used the pefile library to analyse the structure of the executable

| Property | Result |
| :--- | :--- |
| File size | 4,260,144 bytes |
| Entry point (RVA) | 0xaaa30 |
| Image base | 0x400000 |
| Imported DLLs | 16 |
| PE sections | 5 |

I also examined the entropy of the PE section to identify any differences in byte level randomness.

## 4. YARA Analysis

I created a YARA rule called ContainsHTTP to detect HTTP related strings in a file.

The rule matched Procmon.exe and a HTTP test sample, while the clean test produced no matches.

## 5. Complete Static Triage Workflow

I combined hash calculation, string extraction, PE inspection, IOC extraction and YARA analysis into a single automated workflow.
The system completed the static analysis successfully without executing the windows executable.

## Reflection

This week's lab helped me understand how static analysis can be used to investigate executable files without actually running them.

There is a limitation, which is that suspicious looking string dont actually mean that it is malicious behaviour. The YARA rule matched a legitimate Microsfot application because it contained HTTP references.

The IOC extraction also identified values such as 2.0.0.0 and 6.0.0.0 as IP addresses, although they appear to be software version numbers.

This shows the importance of manually reviewing the results to avoid false positives.

## References:

- Goldsmiths, University of London - Networks and Systems Security, Week 6 Binary Analysis & Symbolic Execution
- https://github.com/VirusTotal/yara-python
- https://github.com/VirusTotal/yara-python
