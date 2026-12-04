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

