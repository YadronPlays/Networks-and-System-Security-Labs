# Week 6 - Penetration Testing

## 1. WHOIS Domain lookup

I used Python's socket and request libraries to gather publicly available domain and IP information for example.com

- IP Address: 104.20.23.154
- Organisation: Cloudfare
- City: San Francisco
- Country: USA

The original ipapi.co API returned an HTTP 429 rate limiting error, i got around this by changing to ipinfo.io.

## 2. Black Box Reconnaissance

I performed HTTP header reconnaissance against my local OWASP Juice Shop application.

- Status Code: 200
- Server: Unknown
- Content Type: text/html; charset=UTF-8

The server header was unavailable, limiting the information gathered about the server.

Black box testing uses limited internal knowledge, White box testing gives access to the internal information.

## 3. Python Port Scanner

I developed a basic TCP port scanner using Python's socket library.

I scanned ports 22, 80, 443, 8080 and 3000 on localhost, only port 3000 was identified to be open which matched the running Juice Shop app

## 4. Nmap Scanning

I used python-nmap to perform more detailed scanning.

The initial scans of port 1-10 returned with only closed ports, the second scan confirmed that port 3000 was open.

## Reflection:

This weeks lab helped me understand the initial stages of penetration testing, specially the reconnaissance, scanning and enumeration.

I identified multiple limitations, such as API rate limit, unavailable HTTP headers and inaccurate service identification.

This shows why penetration tester should combine multiple technique and not rely only on the automated tests but manually review them.

## References

- Goldsmiths, University of London - Networks and Systems Security, Week 6 Penetration Testing
- https://nmap.org/
- https://pypi.org/project/python-nmap/
