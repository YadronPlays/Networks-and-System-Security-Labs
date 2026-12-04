# Week 5 - Web Security

## 1. Setting Up

I installed Wapiti, a web app vulnerability scanner, and used Docker to run OWASP Juice Shop locally. This gave me a controlled and authorised environment for security testing.

## 2. Vulnerability Scanning

I did a vulnerability scan using Wapiti to identify potential security weaknesses in the application

The scanner looked at eight pages and executed several testing modules, including SQL injection, cross site scripting, command injection and file inclusion.

## 3. Vulnerability Report

The scan successfully generated an HTML report containing two security findings

- Content Security Policy Configurations, found 1
- Unencrypted Channels, found 1

The missing content security policy reduces the protection against attacks like XSS and malicious content injection.

The app also used HTTP without redirecting to HTTPS, meaning communication is not encrypted, but this was expected as its running locally and its for educational purposes only.

The solution is to configure the content security policy using HTTPS


## Reflection

This weeks lab helped me understand how automated vulnerabilities scanners can identify security weaknesses without needed access to the apps source code.

However, the scanner didnt detect every potential vulnerabilities within the Juice Shop. This shows that even the automated scanning has limitation and not having the reported vulnerabilities doesnt mean that the app is 100% secure.

Automated scanning should be combined with manual security testing and code reviews to get the best of both worlds.

This lab highlighted the importance of ethical security testing and only testing the systems where the permission has been granted.

## References

- Goldsmiths, University of London - Networks and Systems Security, Week5 Web Security
- https://wapiti-scanner.github.io/
- https://owasp.org/projects/juice-shop
- https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html
  

