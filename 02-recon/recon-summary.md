# Phase 2: Reconnaissance Summary

## Objective
Identify live hosts, open ports, services, and web technologies on the lab targets, and note weaknesses to verify in later phases.

## Scope
| Host | IP | Role |
|---|---|---|
| Kali Linux | 192.168.44.4 | Attacker |
| Metasploitable 2 | 192.168.44.3 | Network target |
| OWASP Juice Shop | localhost:3000 (Docker on Kali) | Web target |

All testing was done on an isolated host-only lab network on my own systems.

## Methodology
1. Host discovery: `nmap -sn 192.168.44.0/24`
2. Full TCP port scan: `nmap -p- -T4 192.168.44.3`
3. Service and version detection with default scripts: `nmap -sV -sC -p- 192.168.44.3`
4. Service checks: FTP anonymous login and SMB OS discovery
5. Web fingerprinting: `whatweb`
6. Web scanning and directory discovery: Nikto, dirb [FILL or delete]
7. Manual browsing of the web applications [FILL or delete]

## Results: Metasploitable 2 (192.168.44.3)
The full scan found **30 open TCP ports** (65,505 closed). The service scan took about 142 seconds.

| Port | Service | Version |
|---|---|---|
| 21 | ftp | vsftpd 2.3.4 |
| 22 | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 23 | telnet | Linux telnetd |
| 25 | smtp | Postfix smtpd |
| 53 | domain | ISC BIND 9.4.2 |
| 80 | http | Apache httpd 2.2.8 ((Ubuntu) DAV/2) |
| 111 | rpcbind | 2 (RPC #100000) |
| 139 | netbios-ssn | Samba smbd 3.X - 4.X (workgroup: WORKGROUP) |
| 445 | netbios-ssn | Samba smbd 3.0.20-Debian (workgroup: WORKGROUP) |
| 512 | exec | netkit-rsh rexecd |
| 513 | login | OpenBSD or Solaris rlogind |
| 514 | shell | Netkit rshd |
| 1099 | java-rmi | GNU Classpath grmiregistry |
| 1524 | bindshell | Metasploitable root shell |
| 2049 | nfs | 2-4 (RPC #100003) |
| 2121 | ftp | ProFTPD 1.3.1 |
| 3306 | mysql | MySQL 5.0.51a-3ubuntu5 |
| 3632 | distccd | distccd v1 ((GNU) 4.2.4 Ubuntu 4.2.4-1ubuntu4) |
| 5432 | postgresql | PostgreSQL DB 8.3.0 - 8.3.7 |
| 5900 | vnc | VNC (protocol 3.3), VNC Authentication |
| 6000 | X11 | (access denied) |
| 6667 | irc | UnrealIRCd |
| 6697 | irc | UnrealIRCd |
| 8009 | ajp13 | Apache Jserv (Protocol v1.3) |
| 8180 | http | Apache Tomcat/Coyote JSP engine 1.1 (Tomcat 5.5) |
| 8787 | drb | Ruby DRb RMI (Ruby 1.8) |
| 33736 | mountd | 1-3 (RPC #100005) |
| 42892 | nlockmgr | 1-4 (RPC #100021) |
| 53089 | java-rmi | GNU Classpath grmiregistry |
| 58872 | status | 1 (RPC #100024) |

Host details: hostname metasploitable.localdomain, OS Unix/Linux, Samba 3.0.20-Debian.

## Key Findings
- Anonymous FTP login is allowed on vsftpd 2.3.4 (FTP code 230). FTP control and data connections are plain text.
- Telnet (23), rexec (512), rlogin (513) and rsh (514) are open, so remote access is unencrypted.
- Port 1524 exposes a bindshell labelled "Metasploitable root shell".
- SMTP and PostgreSQL certificates expired in 2010, and SMTP supports SSLv2 with weak (MD5, export-grade) ciphers.
- SMB message signing is disabled (flagged by Nmap as dangerous, but default).
- Many services are very old: OpenSSH 4.7, ISC BIND 9.4.2, Apache 2.2.8, Samba 3.0.20, MySQL 5.0.51a, PostgreSQL 8.3.x, Tomcat 5.5.
- The web server runs on HTTP only. HTTPS (443) refused the connection.
- Database, NFS, RPC, VNC, Java RMI and Ruby DRb services are all reachable on the network.

## Web Findings
- Metasploitable web server: Apache 2.2.8 (Ubuntu) DAV/2, page title "Metasploitable2 - Linux".
- Additional web interface on port 8180 running Apache Tomcat 5.5.
- Nikto results: [FILL: 2 or 3 key lines, or delete]
- dirb results: [FILL: notable directories, or delete]
- Juice Shop: [FILL: technologies and pages seen, or delete]

## SMB and FTP Checks
- SMB: OS Unix (Samba 3.0.20-Debian), FQDN metasploitable.localdomain, message signing disabled.
- FTP: anonymous login allowed (FTP code 230).

## Potential Attack Paths (to verify in Phase 3 and test in Phase 4)
These are leads based on service versions. None are confirmed vulnerabilities yet.
- vsftpd 2.3.4 (21) with anonymous login, and ProFTPD 1.3.1 (2121)
- Samba 3.0.20 (445)
- Bindshell on port 1524
- distccd (3632)
- UnrealIRCd (6667, 6697): exact version to be checked
- Apache Tomcat 5.5 management interface (8180) and AJP (8009)
- Ruby DRb (8787) and Java RMI (1099, 53089)
- Telnet (23) and the r-services (512, 513, 514)
- VNC authentication (5900)

## Evidence
Screenshots are in this folder (`02-recon/`). Raw scan output files are listed below..

## Notes
- The target IP was re-checked at the start of each session because DHCP can reassign it after a reboot.
- Scan date: 27 November 2026.
