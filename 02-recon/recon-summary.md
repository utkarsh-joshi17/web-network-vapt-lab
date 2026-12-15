# Phase 2: Reconnaissance Summary

## Objective
Identify live hosts, open ports, services, and web technologies on the lab targets.

## Targets
| Host | IP | Role |
|---|---|---|
| Metasploitable 2 | 192.168.44.3 | Network target |
| OWASP Juice Shop | localhost:3000 | Web target |

## Methodology
Host discovery, full port scan, service/version detection, service checks, web recon, manual browsing.

## Results: Metasploitable 2
The full TCP scan found 30 open ports.

| Port | Service | Version |
|---|---|---|
| 21 | ftp | |
| 22 | ssh | |
| 23 | telnet | |
| 25 | smtp | |
| 80 | http | Apache 2.2.8 (Ubuntu) |
| 445 | microsoft-ds | |
| 3306 | mysql | |
| 5432 | postgresql | |

Other open ports: 53, 111, 139, 512, 513, 514, 1099, 1524, 2049, 2121, 3632, 5900, 6000, 6667, 6697, 8009, 8180, 8787, and four high ports.

## Web findings
- Metasploitable web server runs Apache 2.2.8 on Ubuntu over HTTP only (port 443 refused connection).
- Juice Shop runs in Docker on Kali at port 3000.

## SMB / FTP checks
- SMB discovery: FQDN metasploitable.localdomain
- FTP anonymous login: 

## Evidence
Screenshots are in `screenshots/`.
