# Vulnerability Analysis – Chapter 5: Enumeration

**Technical report covering all 30 challenges**

- Course: IKB21403 – Vulnerability Analysis
- Target: Metasploitable 2 (`192.168.56.101`)
- Attacker: Kali Linux

## 1. Introduction

This report documents all 30 challenges in the supplied worksheet. The primary target was Metasploitable 2 (`192.168.56.101`). Where a challenge used a separate public test domain or directory, that distinction is stated explicitly. Negative and inconclusive results are preserved as observed rather than presented as successful findings.

## 2. Main Findings

- Linux/Unix identification is supported by TTL=64 and Linux/Debian/Ubuntu service banners; Nmap's direct OS guess was inconclusive.
- The full profile lists 23 open TCP ports.
- SMB enumeration exposed host, workgroup, account and share information; anonymous/guest requests were accepted in some tests.
- NFS exported `/` to `*` (all hosts).
- FTP identified vsFTPd 2.3.4; anonymous login succeeded, with an empty root listing.
- No LDAP service was confirmed on the target; a separate public test directory returned 15 entries using ldapsearch.
- SNMP, NTP, IKE and IPv6 checks include negative or inconclusive outcomes; these are not reported as confirmed target exposures.

## 3. Challenge-by-Challenge Results

### SECTION A – BASIC ENUMERATION

### Challenge 1 – NetBIOS Enumeration

**Objective and procedure**

The target machine was first checked to confirm that it was reachable. The NetBIOS query then returned the name METASPLOITABLE and the workgroup WORKGROUP. The <00> entry identifies the computer name, while <20> indicates that the SMB file-server service is available. The <03> entry identifies the Messenger service. These results show that the target is a Samba-based Linux machine providing Windows-compatible NetBIOS/SMB naming information.

**Result and interpretation**

Finding: METASPLOITABLE is the host name and WORKGROUP is the workgroup. SMB-related NetBIOS information is exposed.

**Security significance**

Exposing host and workgroup names can help an attacker identify systems and plan further SMB enumeration. Restrict unnecessary SMB/NetBIOS access to trusted networks.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_001_Challenge_01_01.png" alt="Figure 1. Challenge 1: NetBIOS Enumeration – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 1. Challenge 1: NetBIOS Enumeration – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_002_Challenge_01_02.png" alt="Figure 2. Challenge 1: NetBIOS Enumeration – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 2. Challenge 1: NetBIOS Enumeration – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_003_Challenge_01_03.png" alt="Figure 3. Challenge 1: NetBIOS Enumeration – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 3. Challenge 1: NetBIOS Enumeration – screenshot evidence 3.</em></p>

### Challenge 2 – Fast Nmap Scan

**Objective and procedure**

A fast Nmap scan was run against 192.168.56.101 to identify commonly used TCP ports without performing a full port scan. The scan found multiple services, including FTP, SSH, Telnet, SMTP, DNS, HTTP, RPC, SMB, NFS, MySQL, PostgreSQL, VNC, X11 and AJP. These open ports provide a useful starting point for the later challenges because each service can be investigated in more detail.

**Result and interpretation**

Finding: The target was online and exposed numerous TCP services. The complete port list is consolidated in the table in the report.

**Security significance**

A large number of exposed services increases the attack surface. Services that are not required should be disabled or restricted, and older services should be updated.

| Port | Service |
|---|---|
| 21/tcp | ftp |
| 22/tcp | ssh |
| 23/tcp | telnet |
| 25/tcp | smtp |
| 53/tcp | domain/DNS |
| 80/tcp | http |
| 111/tcp | rpcbind |
| 139/tcp | netbios-ssn |
| 445/tcp | microsoft-ds/SMB |
| 513/tcp | login |
| 514/tcp | shell |
| 2049/tcp | nfs |
| 2121/tcp | ccproxy-ftp |
| 3306/tcp | mysql |
| 5432/tcp | postgresql |
| 5900/tcp | vnc |
| 6000/tcp | X11 |
| 8009/tcp | ajp13 |

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_004_Challenge_02_01.png" alt="Figure 4. Challenge 2: Fast Nmap Scan – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 4. Challenge 2: Fast Nmap Scan – screenshot evidence 1.</em></p>

### Challenge 3 – DNS Records

**Objective and procedure**

DNS enumeration was performed against the public domain google.com using nslookup and dig. The A records returned IPv4 addresses, AAAA records returned IPv6 addresses, the MX record identified smtp.google.com as a mail exchanger, and the NS records listed Google's authoritative name servers. This demonstrates how different DNS record types reveal the addressing and mail-routing structure of a domain. These results relate to google.com, not to the Metasploitable target.

**Result and interpretation**

Finding: A, AAAA, MX and NS records were successfully retrieved for google.com.

**Security significance**

Public DNS records are normally intended to be discoverable. The security concern is whether sensitive internal hostnames or unnecessary records are exposed.

| Record | Returned value(s) | Meaning |
|---|---|---|
| A | 173.194.41.102, .113, .101, .138, .100, .139 | IPv4 addresses |
| AAAA | 2404:6800:4001:c01::65, ::64, ::8b, ::66 | IPv6 addresses |
| MX | 10 smtp.google.com. | Mail exchanger |
| NS | ns1.google.com, ns2.google.com, ns3.google.com, ns4.google.com | Authoritative name servers |

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_005_Challenge_03_01.png" alt="Figure 5. Challenge 3: DNS Records – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 5. Challenge 3: DNS Records – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_006_Challenge_03_02.png" alt="Figure 6. Challenge 3: DNS Records – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 6. Challenge 3: DNS Records – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_007_Challenge_03_03.png" alt="Figure 7. Challenge 3: DNS Records – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 7. Challenge 3: DNS Records – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_008_Challenge_03_04.png" alt="Figure 8. Challenge 3: DNS Records – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 8. Challenge 3: DNS Records – screenshot evidence 4.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_009_Challenge_03_05.png" alt="Figure 9. Challenge 3: DNS Records – screenshot evidence 5." width="720"></p>
<p align="center"><em>Figure 9. Challenge 3: DNS Records – screenshot evidence 5.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_010_Challenge_03_06.png" alt="Figure 10. Challenge 3: DNS Records – screenshot evidence 6." width="720"></p>
<p align="center"><em>Figure 10. Challenge 3: DNS Records – screenshot evidence 6.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_011_Challenge_03_07.png" alt="Figure 11. Challenge 3: DNS Records – screenshot evidence 7." width="720"></p>
<p align="center"><em>Figure 11. Challenge 3: DNS Records – screenshot evidence 7.</em></p>

### Challenge 4 – SNMPwalk

**Objective and procedure**

The SNMPwalk utility was checked and an SNMP query was attempted against 192.168.56.101 using SNMP version 1 and the community string public. The command timed out and no SNMP management data was returned. Therefore, the evidence does not confirm that the public community string works or that system details were disclosed. A timeout may occur when the service is unavailable, filtered, or configured with a different community string.

**Result and interpretation**

Finding: No SNMP walk results were obtained; the request timed out.

**Security significance**

SNMP should be disabled when not required. If it is needed, use strong community strings or SNMPv3 and restrict access to trusted management hosts.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_012_Challenge_04_01.png" alt="Figure 12. Challenge 4: SNMPwalk – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 12. Challenge 4: SNMPwalk – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_013_Challenge_04_02.png" alt="Figure 13. Challenge 4: SNMPwalk – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 13. Challenge 4: SNMPwalk – screenshot evidence 2.</em></p>

### Challenge 5 – TTL OS Fingerprinting

**Objective and procedure**

A ping request was sent to 192.168.56.101 and the returned packet showed TTL=64. TTL values are commonly used as an initial operating-system clue: Linux and Unix systems often use an initial TTL of 64, while Windows commonly uses 128. The observed value therefore suggests Linux/Unix. This is an estimate rather than definitive proof, so it should be checked against service banners and other scan results.

**Result and interpretation**

Finding: Observed TTL was 64, which is consistent with the Linux operating system used by Metasploitable 2.

**Security significance**

TTL fingerprinting is useful for preliminary identification, but network paths and configuration can affect the value. Confirm OS identification using several independent indicators.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_014_Challenge_05_01.png" alt="Figure 14. Challenge 5: TTL OS Fingerprinting – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 14. Challenge 5: TTL OS Fingerprinting – screenshot evidence 1.</em></p>

### Challenge 6 – Anonymous LDAP Query

**Objective and procedure**

An anonymous LDAP query was first attempted against the target 192.168.56.101, but the connection failed because the target does not provide a reachable LDAP service. To demonstrate a successful LDAP query, ldapsearch was then used against the separate public test directory ldap.forumsys.com on port 389 with the base dc=example,dc=com. The query returned result 0 Success and 15 inetOrgPerson entries, including accounts such as newton, einstein, tesla, galileo and curie. This is a positive LDAP enumeration result for the test directory, not for the Metasploitable target.

**Result and interpretation**

Finding: The target did not expose LDAP. The separate test directory allowed an anonymous LDAP search and returned 15 user entries.

**Security significance**

Anonymous directory access can disclose usernames and directory attributes. Production LDAP servers should require appropriate authentication and limit anonymous read permissions.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_015_Challenge_06_01.png" alt="Figure 15. Challenge 6: Anonymous LDAP Query – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 15. Challenge 6: Anonymous LDAP Query – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_016_Challenge_06_02.png" alt="Figure 16. Challenge 6: Anonymous LDAP Query – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 16. Challenge 6: Anonymous LDAP Query – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_017_Challenge_06_03.png" alt="Figure 17. Challenge 6: Anonymous LDAP Query – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 17. Challenge 6: Anonymous LDAP Query – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_018_Challenge_06_04.png" alt="Figure 18. Challenge 6: Anonymous LDAP Query – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 18. Challenge 6: Anonymous LDAP Query – screenshot evidence 4.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_019_Challenge_06_05.png" alt="Figure 19. Challenge 6: Anonymous LDAP Query – screenshot evidence 5." width="720"></p>
<p align="center"><em>Figure 19. Challenge 6: Anonymous LDAP Query – screenshot evidence 5.</em></p>

### Challenge 7 – SMTP VRFY / EXPN

**Objective and procedure**

An SMTP session was opened to the target on port 25 to test the VRFY and EXPN commands. The server accepted VRFY requests for root and msfadmin with 252 responses, while fakeuser123 received a 550 User unknown response. This difference indicates that the server handled the two known-looking names differently from the nonexistent name, although a 252 response is deliberately non-committal and should not be treated as absolute proof that an account can log in. The EXPN command returned 502 because it was not recognized by this Postfix configuration.

**Result and interpretation**

Finding: VRFY responses differed for root/msfadmin and fakeuser123; EXPN was not supported.

**Security significance**

User verification responses can assist account discovery. Administrators should avoid revealing unnecessary account-validity information through SMTP commands.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_020_Challenge_07_01.png" alt="Figure 20. Challenge 7: SMTP VRFY / EXPN – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 20. Challenge 7: SMTP VRFY / EXPN – screenshot evidence 1.</em></p>

### Challenge 8 – NTP Enumeration

**Objective and procedure**

NTP enumeration was attempted against 192.168.56.101. The ntpq utility was initially unavailable, so the required NTP package was installed and the command was tried again. The query timed out, ntpdate reported no eligible servers, and the Nmap NTP script identified UDP port 123 as open|filtered without returning peer information. As a result, the target's NTP peers could not be enumerated from the available evidence.

**Result and interpretation**

Finding: NTP peer details were not returned; UDP/123 was reported as open|filtered and the query timed out.

**Security significance**

NTP services should only accept requests from approved systems. Restricting access reduces information disclosure and the risk of NTP abuse.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_021_Challenge_08_01.png" alt="Figure 21. Challenge 8: NTP Enumeration – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 21. Challenge 8: NTP Enumeration – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_022_Challenge_08_02.png" alt="Figure 22. Challenge 8: NTP Enumeration – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 22. Challenge 8: NTP Enumeration – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_023_Challenge_08_03.png" alt="Figure 23. Challenge 8: NTP Enumeration – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 23. Challenge 8: NTP Enumeration – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_024_Challenge_08_04.png" alt="Figure 24. Challenge 8: NTP Enumeration – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 24. Challenge 8: NTP Enumeration – screenshot evidence 4.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_025_Challenge_08_05.png" alt="Figure 25. Challenge 8: NTP Enumeration – screenshot evidence 5." width="720"></p>
<p align="center"><em>Figure 25. Challenge 8: NTP Enumeration – screenshot evidence 5.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_026_Challenge_08_06.png" alt="Figure 26. Challenge 8: NTP Enumeration – screenshot evidence 6." width="720"></p>
<p align="center"><em>Figure 26. Challenge 8: NTP Enumeration – screenshot evidence 6.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_027_Challenge_08_07.png" alt="Figure 27. Challenge 8: NTP Enumeration – screenshot evidence 7." width="720"></p>
<p align="center"><em>Figure 27. Challenge 8: NTP Enumeration – screenshot evidence 7.</em></p>

### Challenge 9 – FTP Banner

**Objective and procedure**

A direct connection was made to 192.168.56.101 on TCP port 21 to read the FTP service banner. The server returned 220 (vsFTPd 2.3.4), identifying the FTP software and version. Version information is valuable during vulnerability assessment because it allows the tester to compare the service against known security advisories. The banner alone does not prove that a vulnerability is exploitable on this instance.

**Result and interpretation**

Finding: FTP is running vsFTPd 2.3.4 on 192.168.56.101:21.

**Security significance**

The identified version is old and has a well-known historical security issue (CVE-2011-2523). It should not be exposed in a production environment; upgrade or remove it.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_028_Challenge_09_01.png" alt="Figure 28. Challenge 9: FTP Banner – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 28. Challenge 9: FTP Banner – screenshot evidence 1.</em></p>

### Challenge 10 – Anonymous FTP Login

**Objective and procedure**

An FTP connection was opened to the target and the username anonymous was accepted. The server returned 230 Login successful. The directory listing showed only the current and parent directory entries, so no files were visible in the anonymous root directory during this test. Even though the directory was empty, the successful unauthenticated login confirms that anonymous FTP access is enabled.

**Result and interpretation**

Finding: Anonymous FTP login succeeded, but the listed root directory contained no additional files.

**Security significance**

Anonymous access can expose files if content is later added. Disable it unless there is a clear business need and ensure any public directory contains only intended files.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_029_Challenge_10_01.png" alt="Figure 29. Challenge 10: Anonymous FTP Login – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 29. Challenge 10: Anonymous FTP Login – screenshot evidence 1.</em></p>

### SECTION B – INTERMEDIATE ENUMERATION

### Challenge 11 – SMB NSE Enumeration

**Objective and procedure**

Nmap's SMB scripts were used to examine the target's SMB services on ports 139 and 445. The output identified Samba 3.0.20-Debian and the workgroup WORKGROUP. It also listed SMB shares, including IPC$, ADMIN$, print$, tmp and opt. Some shares showed different access results, so the presence of a share should not be confused with permission to read or write it. The scan provides a useful view of the SMB configuration and available share names.

**Result and interpretation**

Finding: SMB/NetBIOS is exposed and the server identifies itself as METASPLOITABLE in WORKGROUP, with several shares listed.

**Security significance**

SMB shares should be limited to required users and networks. Review anonymous permissions and remove unnecessary or writable shares.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_030_Challenge_11_01.png" alt="Figure 30. Challenge 11: SMB NSE Enumeration – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 30. Challenge 11: SMB NSE Enumeration – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_031_Challenge_11_02.png" alt="Figure 31. Challenge 11: SMB NSE Enumeration – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 31. Challenge 11: SMB NSE Enumeration – screenshot evidence 2.</em></p>

### Challenge 12 – Enum4linux

**Objective and procedure**

Enum4linux was run against 192.168.56.101 to collect information from SMB and NetBIOS. The output identified the WORKGROUP workgroup, the METASPLOITABLE server name, Samba version information, a list of local accounts and several share names. The tool also reported that a null/anonymous session was accepted for some enumeration requests. Some share access checks were denied, which means that discovering a share does not automatically grant access to its contents.

**Result and interpretation**

Finding: Enum4linux disclosed host/workgroup information, account names and share information through SMB enumeration.

**Security significance**

Anonymous enumeration makes it easier to map accounts and network resources. Disable guest/null-session access where it is not needed and enforce least-privilege share permissions.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_032_Challenge_12_01.png" alt="Figure 32. Challenge 12: Enum4linux – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 32. Challenge 12: Enum4linux – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_033_Challenge_12_02.png" alt="Figure 33. Challenge 12: Enum4linux – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 33. Challenge 12: Enum4linux – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_034_Challenge_12_03.png" alt="Figure 34. Challenge 12: Enum4linux – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 34. Challenge 12: Enum4linux – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_035_Challenge_12_04.png" alt="Figure 35. Challenge 12: Enum4linux – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 35. Challenge 12: Enum4linux – screenshot evidence 4.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_036_Challenge_12_05.png" alt="Figure 36. Challenge 12: Enum4linux – screenshot evidence 5." width="720"></p>
<p align="center"><em>Figure 36. Challenge 12: Enum4linux – screenshot evidence 5.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_037_Challenge_12_06.png" alt="Figure 37. Challenge 12: Enum4linux – screenshot evidence 6." width="720"></p>
<p align="center"><em>Figure 37. Challenge 12: Enum4linux – screenshot evidence 6.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_038_Challenge_12_07.png" alt="Figure 38. Challenge 12: Enum4linux – screenshot evidence 7." width="720"></p>
<p align="center"><em>Figure 38. Challenge 12: Enum4linux – screenshot evidence 7.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_039_Challenge_12_08.png" alt="Figure 39. Challenge 12: Enum4linux – screenshot evidence 8." width="720"></p>
<p align="center"><em>Figure 39. Challenge 12: Enum4linux – screenshot evidence 8.</em></p>

### Challenge 13 – NFS Exports

**Objective and procedure**

The showmount command was used to request the NFS export list from 192.168.56.101. The returned export list showed the root path / exported to * (all hosts). This is broader than a dedicated /home export and means the export configuration allows all hosts covered by the wildcard to attempt access, subject to the NFS server's other controls. The Nmap scan also identified the NFS and RPC-related services.

**Result and interpretation**

Finding: The NFS server exports / to * rather than showing a separate /home export.

**Security significance**

Exporting the root filesystem to all hosts is a serious access-control concern. Restrict exports to specific trusted client addresses and export only necessary directories.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_040_Challenge_13_01.png" alt="Figure 40. Challenge 13: NFS Exports – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 40. Challenge 13: NFS Exports – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_041_Challenge_13_02.png" alt="Figure 41. Challenge 13: NFS Exports – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 41. Challenge 13: NFS Exports – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_042_Challenge_13_03.png" alt="Figure 42. Challenge 13: NFS Exports – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 42. Challenge 13: NFS Exports – screenshot evidence 3.</em></p>

### Challenge 14 – SNMP NSE

**Objective and procedure**

Two Nmap NSE checks were run against UDP port 161: snmp-sysdescr and snmp-processes. The port was reported as open|filtered in both scans, but neither script returned system-description or process information. This state does not confirm that SNMP is responding; it means Nmap could not distinguish an open UDP service from packet filtering based on the response it received.

**Result and interpretation**

Finding: UDP/161 was open|filtered, but no SNMP system description or process list was retrieved.

**Security significance**

Do not assume SNMP is vulnerable solely because the port is open|filtered. Verify the service safely and restrict SNMP access to authorized management hosts.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_043_Challenge_14_01.png" alt="Figure 43. Challenge 14: SNMP NSE – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 43. Challenge 14: SNMP NSE – screenshot evidence 1.</em></p>

### Challenge 15 – DNS Zone Transfer

**Objective and procedure**

A DNS zone-transfer request was sent to the target DNS server for metasploitable.localdomain using dig axfr. The server returned Transfer failed, so no zone records were disclosed through AXFR. The dnsrecon attempt did not complete because the installed tool raised a FancyURLopener AttributeError in this Kali environment. The working dig result was therefore used to document the test outcome.

**Result and interpretation**

Finding: The AXFR request failed and no DNS zone records were exposed. dnsrecon also encountered a local tool error.

**Security significance**

A failed zone transfer is the expected secure outcome. DNS administrators should permit AXFR only to approved secondary name servers.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_044_Challenge_15_01.png" alt="Figure 44. Challenge 15: DNS Zone Transfer – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 44. Challenge 15: DNS Zone Transfer – screenshot evidence 1.</em></p>

### Challenge 16 – Version Detection

**Objective and procedure**

Nmap service-version detection was performed against 192.168.56.101. The results identified several outdated services, including vsftpd 2.3.4, OpenSSH 4.7p1, Postfix, ISC BIND 9.4.2, Apache httpd 2.2.8, Samba 3.x–4.x, MySQL 5.0.51a-3ubuntu5 and PostgreSQL 8.3.x. The scan also identified RPC/NFS, remote-shell services, VNC, X11, UnrealIRCd and Tomcat-related services. These banners provide a clearer picture of the target than a port scan alone.

**Result and interpretation**

Finding: Multiple legacy service versions were identified across the target's exposed ports.

**Security significance**

Outdated software may contain known vulnerabilities. Prioritize patching or isolating legacy services, and disable services that are not required.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_045_Challenge_16_01.png" alt="Figure 45. Challenge 16: Version Detection – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 45. Challenge 16: Version Detection – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_046_Challenge_16_02.png" alt="Figure 46. Challenge 16: Version Detection – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 46. Challenge 16: Version Detection – screenshot evidence 2.</em></p>

### Challenge 17 – OS Detection

**Objective and procedure**

Nmap OS detection was attempted using -O and an additional aggressive guess. The scan did not identify an exact operating-system match and produced several low-confidence guesses, including virtual gateway or virtualization-related devices. Nmap also warned that the conditions were not ideal because it did not find a suitable closed TCP port. However, the service banners identify Debian/Ubuntu Linux software, and the earlier TTL result was 64. Combining these independent findings supports Linux as the most likely operating system, even though Nmap's direct OS guess was inconclusive.

**Result and interpretation**

Finding: Nmap's OS guess was unreliable; service banners and TTL=64 support a Linux identification.

**Security significance**

OS fingerprinting should be interpreted alongside service versions, TTL and other evidence. Do not report a low-confidence automated guess as a confirmed OS.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_047_Challenge_17_01.png" alt="Figure 47. Challenge 17: OS Detection – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 47. Challenge 17: OS Detection – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_048_Challenge_17_02.png" alt="Figure 48. Challenge 17: OS Detection – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 48. Challenge 17: OS Detection – screenshot evidence 2.</em></p>

### Challenge 18 – Finger Enumeration

**Objective and procedure**

The finger command was used to query 192.168.56.101. The connection was refused, which indicates that the Finger service was not accepting connections on the target (port 79 was closed or not listening). No logged-in user information was returned. This is a negative enumeration result and shows that this legacy user-query service was unavailable during testing.

**Result and interpretation**

Finding: The Finger query was refused and did not disclose user information.

**Security significance**

Keeping legacy user-query services disabled reduces unnecessary information disclosure and the number of exposed services.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_049_Challenge_18_01.png" alt="Figure 49. Challenge 18: Finger Enumeration – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 49. Challenge 18: Finger Enumeration – screenshot evidence 1.</em></p>

### Challenge 19 – RPC Info

**Objective and procedure**

The rpcinfo command queried the RPC services registered on 192.168.56.101. The output listed portmapper, NFS, mountd, status and nlockmgr, with both TCP and UDP mappings and their associated versions and ports. This confirms that several RPC components support the target's NFS functionality and provides information about the services available for further assessment.

**Result and interpretation**

Finding: RPC portmapper, NFS, mountd, status and nlockmgr were identified.

**Security significance**

RPC services should be restricted to trusted networks. Review whether NFS and related RPC functions are necessary and limit client access.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_050_Challenge_19_01.png" alt="Figure 50. Challenge 19: RPC Info – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 50. Challenge 19: RPC Info – screenshot evidence 1.</em></p>

### Challenge 20 – DNSSEC Enumeration

**Objective and procedure**

The DNSSEC enumeration test used Nmap's dns-nsec-enum script against iana.org. The output did not reveal an NSEC chain or additional DNS names. The scan also showed the domain's accessible web-related ports. Since no NSEC data was returned, the test did not demonstrate that the zone exposes names through NSEC enumeration. The tested domain was iana.org, not the local Metasploitable host.

**Result and interpretation**

Finding: No NSEC chain or additional DNS records were returned by the enumeration script.

**Security significance**

The absence of returned NSEC data is not proof that a domain has no DNSSEC configuration. DNSSEC and zone disclosure should be assessed using appropriate authoritative DNS evidence.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_051_Challenge_20_01.png" alt="Figure 51. Challenge 20: DNSSEC Enumeration – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 51. Challenge 20: DNSSEC Enumeration – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_052_Challenge_20_02.png" alt="Figure 52. Challenge 20: DNSSEC Enumeration – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 52. Challenge 20: DNSSEC Enumeration – screenshot evidence 2.</em></p>

### SECTION C – ADVANCED ENUMERATION

### Challenge 21 – Windapsearch LDAP

**Objective and procedure**

Windapsearch was attempted against the Metasploitable target, but the connection failed because the Linux VM does not provide an LDAP/Active Directory service. The tool was also tested against ldap.forumsys.com; the LDAP port was reachable, but Windapsearch did not find the Active Directory defaultNamingContext it expects because the test server uses OpenLDAP. A separate ldapsearch query against that public test directory succeeded and returned 15 user entries. This demonstrates LDAP enumeration with a compatible query, while keeping the external test-directory results separate from the target's findings.

**Result and interpretation**

Finding: No LDAP service was available on the target. Windapsearch was incompatible with the OpenLDAP test directory, but ldapsearch successfully enumerated 15 test-directory entries.

**Security significance**

Directory enumeration can reveal account names and attributes. Require authentication and restrict anonymous directory searches in real environments.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_053_Challenge_21_01.png" alt="Figure 53. Challenge 21: Windapsearch LDAP – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 53. Challenge 21: Windapsearch LDAP – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_054_Challenge_21_02.png" alt="Figure 54. Challenge 21: Windapsearch LDAP – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 54. Challenge 21: Windapsearch LDAP – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_055_Challenge_21_03.png" alt="Figure 55. Challenge 21: Windapsearch LDAP – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 55. Challenge 21: Windapsearch LDAP – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_056_Challenge_21_04.png" alt="Figure 56. Challenge 21: Windapsearch LDAP – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 56. Challenge 21: Windapsearch LDAP – screenshot evidence 4.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_057_Challenge_21_05.png" alt="Figure 57. Challenge 21: Windapsearch LDAP – screenshot evidence 5." width="720"></p>
<p align="center"><em>Figure 57. Challenge 21: Windapsearch LDAP – screenshot evidence 5.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_058_Challenge_21_06.png" alt="Figure 58. Challenge 21: Windapsearch LDAP – screenshot evidence 6." width="720"></p>
<p align="center"><em>Figure 58. Challenge 21: Windapsearch LDAP – screenshot evidence 6.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_059_Challenge_21_07.png" alt="Figure 59. Challenge 21: Windapsearch LDAP – screenshot evidence 7." width="720"></p>
<p align="center"><em>Figure 59. Challenge 21: Windapsearch LDAP – screenshot evidence 7.</em></p>

### Challenge 22 – Correlation Table

**Objective and procedure**

The correlation table combines evidence from at least three independent sources: SMB/NetBIOS enumeration, NFS/RPC enumeration and Nmap service-version detection. Because the target is a Linux Metasploitable VM rather than an Active Directory domain, the table records the actual accounts, services and access context found instead of inventing domain groups. This makes the correlation accurate and shows how separate tools contribute to one overall host profile.

**Result and interpretation**

Finding: Three sources were correlated: SMB, NFS/RPC and Nmap version detection. The combined evidence identifies guest/anonymous SMB access, a broadly exported NFS root path and Linux service daemons.

**Security significance**

Correlating results helps identify relationships between exposed accounts, shares and services. Validate each entry against its original scan and avoid treating service accounts as confirmed interactive users.

| Source | Username / identity | Group / scope | Notes |
|---|---|---|---|
| SMB (139/tcp, 445/tcp) | guest / anonymous | WORKGROUP | Samba enumeration identified the host/workgroup and SMB share information. |
| NFS / RPC (111/tcp, 2049/tcp) | root / unauthenticated mount | * (all hosts) | showmount and rpcinfo identified the root export and related NFS/RPC services. |
| Nmap version scan | service daemons | Linux / Ubuntu | vsftpd, Apache and MySQL banners helped identify the target platform and services. |

> Evidence note: No separate screenshot was embedded for this challenge in the supplied task document. The result is documented using the supplied text/table evidence; no screenshot has been invented.

### Challenge 23 – DNS Cache Snooping

**Objective and procedure**

DNS cache snooping was tested using the +norecurse option, which asks the DNS server to answer without performing a new recursive lookup. Queries for example.com returned no A-record answer from the tested servers. A separate query for google.com against resolver 10.36.116.32 returned six A records with a remaining TTL of about 118 seconds. That positive response indicates that google.com was present in the resolver's cache at the time of testing. The results therefore include both negative and positive cache observations.

**Result and interpretation**

Finding: example.com returned no cached A-record answer in the two initial tests; google.com returned six cached A records from 10.36.116.32.

**Security significance**

Cache snooping can reveal which domains users or systems have recently requested. Restrict recursive resolver access and avoid exposing cache contents to untrusted clients.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_060_Challenge_23_01.png" alt="Figure 60. Challenge 23: DNS Cache Snooping – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 60. Challenge 23: DNS Cache Snooping – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_061_Challenge_23_02.png" alt="Figure 61. Challenge 23: DNS Cache Snooping – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 61. Challenge 23: DNS Cache Snooping – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_062_Challenge_23_03.png" alt="Figure 62. Challenge 23: DNS Cache Snooping – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 62. Challenge 23: DNS Cache Snooping – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_063_Challenge_23_04.png" alt="Figure 63. Challenge 23: DNS Cache Snooping – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 63. Challenge 23: DNS Cache Snooping – screenshot evidence 4.</em></p>

### Challenge 24 – Wireshark OS Detection

**Objective and procedure**

Wireshark was used to inspect captured network packets associated with communication involving 192.168.56.101. The screenshots show packet-list and packet-detail views, including TCP handshake information and header fields such as TTL and TCP window information. These fields can help estimate the operating system, but the capture should be interpreted carefully: a packet's observed TTL may have been reduced by routing, and window-size values can vary with operating-system settings. The evidence is therefore used as packet-level fingerprinting rather than as a standalone definitive OS identification.

**Result and interpretation**

Finding: The packet capture provided TCP and IP header details suitable for OS fingerprinting. The overall host identification remains Linux based on the corroborating TTL and service-banner evidence.

**Security significance**

Packet-based OS detection is an estimate. Correlate packet characteristics with active scan results and service banners before drawing a conclusion.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_064_Challenge_24_01.png" alt="Figure 64. Challenge 24: Wireshark OS Detection – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 64. Challenge 24: Wireshark OS Detection – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_065_Challenge_24_02.png" alt="Figure 65. Challenge 24: Wireshark OS Detection – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 65. Challenge 24: Wireshark OS Detection – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_066_Challenge_24_03.png" alt="Figure 66. Challenge 24: Wireshark OS Detection – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 66. Challenge 24: Wireshark OS Detection – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_067_Challenge_24_04.png" alt="Figure 67. Challenge 24: Wireshark OS Detection – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 67. Challenge 24: Wireshark OS Detection – screenshot evidence 4.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_068_Challenge_24_05.png" alt="Figure 68. Challenge 24: Wireshark OS Detection – screenshot evidence 5." width="720"></p>
<p align="center"><em>Figure 68. Challenge 24: Wireshark OS Detection – screenshot evidence 5.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_069_Challenge_24_06.png" alt="Figure 69. Challenge 24: Wireshark OS Detection – screenshot evidence 6." width="720"></p>
<p align="center"><em>Figure 69. Challenge 24: Wireshark OS Detection – screenshot evidence 6.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_070_Challenge_24_07.png" alt="Figure 70. Challenge 24: Wireshark OS Detection – screenshot evidence 7." width="720"></p>
<p align="center"><em>Figure 70. Challenge 24: Wireshark OS Detection – screenshot evidence 7.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_071_Challenge_24_08.png" alt="Figure 71. Challenge 24: Wireshark OS Detection – screenshot evidence 8." width="720"></p>
<p align="center"><em>Figure 71. Challenge 24: Wireshark OS Detection – screenshot evidence 8.</em></p>

### Challenge 25 – IKE Scan VPN Fingerprinting

**Objective and procedure**

The ike-scan command was run against 192.168.56.101 to check for an IKE/IPsec VPN response. The scan reported zero returned handshakes and zero returned notifications. A separate Nmap UDP scan reported ports 500 and 4500 as open|filtered, but this does not prove that an IKE service is running or that a particular authentication or encryption method is supported. No PSK/RSA, hash or encryption proposal could be identified from the available output.

**Result and interpretation**

Finding: No IKE handshake was received; authentication and encryption parameters could not be fingerprinted.

**Security significance**

Do not infer VPN configuration from open|filtered UDP ports alone. If VPN service is required, expose it intentionally and review its authentication and cryptographic settings.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_072_Challenge_25_01.png" alt="Figure 72. Challenge 25: IKE Scan VPN Fingerprinting – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 72. Challenge 25: IKE Scan VPN Fingerprinting – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_073_Challenge_25_02.png" alt="Figure 73. Challenge 25: IKE Scan VPN Fingerprinting – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 73. Challenge 25: IKE Scan VPN Fingerprinting – screenshot evidence 2.</em></p>

### Challenge 26 – Full Enumeration Profile

**Objective and procedure**

The full enumeration profile brings the earlier results together for 192.168.56.101. It includes the open TCP ports, Linux OS indicators, service versions, SMB shares and users, DNS details, LDAP status, NFS exports, SNMP and NTP outcomes, and RPC services. The profile shows that the host exposes many legacy services and that several tests returned negative or inconclusive results. Recording both successful and unsuccessful checks gives a balanced view of the target rather than presenting every expected vulnerability as confirmed.

**Result and interpretation**

Finding: The target has 23 identified open TCP ports, multiple legacy services, SMB shares, an NFS root export, and several services that were open|filtered or not confirmed.

**Security significance**

The combined profile indicates a large attack surface. Prioritize reducing exposed services, restricting SMB/NFS access and updating legacy software.

| Profile area | Consolidated result |
|---|---|
| Open ports | 23 TCP ports identified: 21, 22, 23, 25, 53, 80, 111, 139, 445, 512, 513, 514, 1099, 1524, 2049, 2121, 3306, 5432, 5900, 6000, 6667, 8009 and 8180. |
| OS fingerprint | Linux/Unix; hostname metasploitable.localdomain. Nmap -O was inconclusive, but TTL and banners support Linux. |
| Service versions | vsftpd 2.3.4; OpenSSH 4.7p1; Postfix; BIND 9.4.2; Apache 2.2.8; Samba 3.0.20-Debian; MySQL 5.0.51a; PostgreSQL 8.3.x and other legacy services. |
| SMB users/shares | Anonymous/guest requests were accepted; shares included print$, tmp, opt, IPC$ and ADMIN$. |
| DNS architecture | ISC BIND 9.4.2 on port 53; target AXFR failed. Kali resolver configuration is separate from the target. |
| LDAP users/groups | No Active Directory LDAP service was confirmed on the target; LDAP ports were filtered. |
| NFS exports | Root filesystem / exported to * (all hosts). |
| SNMP information | UDP/161 open|filtered; no system description or process output. |
| NTP topology | UDP/123 open|filtered; no target peer list returned. |
| RPC services | portmapper, status, NFS, nlockmgr and mountd identified. |

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_074_Challenge_26_01.png" alt="Figure 74. Challenge 26: Full Enumeration Profile – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 74. Challenge 26: Full Enumeration Profile – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_075_Challenge_26_02.png" alt="Figure 75. Challenge 26: Full Enumeration Profile – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 75. Challenge 26: Full Enumeration Profile – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_076_Challenge_26_03.png" alt="Figure 76. Challenge 26: Full Enumeration Profile – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 76. Challenge 26: Full Enumeration Profile – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_077_Challenge_26_04.png" alt="Figure 77. Challenge 26: Full Enumeration Profile – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 77. Challenge 26: Full Enumeration Profile – screenshot evidence 4.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_078_Challenge_26_05.png" alt="Figure 78. Challenge 26: Full Enumeration Profile – screenshot evidence 5." width="720"></p>
<p align="center"><em>Figure 78. Challenge 26: Full Enumeration Profile – screenshot evidence 5.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_079_Challenge_26_06.png" alt="Figure 79. Challenge 26: Full Enumeration Profile – screenshot evidence 6." width="720"></p>
<p align="center"><em>Figure 79. Challenge 26: Full Enumeration Profile – screenshot evidence 6.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_080_Challenge_26_07.png" alt="Figure 80. Challenge 26: Full Enumeration Profile – screenshot evidence 7." width="720"></p>
<p align="center"><em>Figure 80. Challenge 26: Full Enumeration Profile – screenshot evidence 7.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_081_Challenge_26_08.png" alt="Figure 81. Challenge 26: Full Enumeration Profile – screenshot evidence 8." width="720"></p>
<p align="center"><em>Figure 81. Challenge 26: Full Enumeration Profile – screenshot evidence 8.</em></p>

### Challenge 27 – IPv6 Discovery

**Objective and procedure**

IPv6 discovery was performed to identify responding IPv6 addresses and check for IPv6-enabled services. The evidence identified the Kali interface's link-local address and virtual router/gateway neighbor addresses, but did not identify an IPv6 address belonging to Metasploitable 2. Nmap could not make a reliable OS guess for the gateway because all scanned TCP ports were filtered, and no open IPv6 services were confirmed on the target. These neighbor addresses should not be incorrectly reported as the victim's IPv6 address.

**Result and interpretation**

Finding: No IPv6 address or IPv6-enabled service was confirmed for 192.168.56.101; the responding addresses belonged to the Kali interface or virtual network gateway.

**Security significance**

IPv6 should be included in network assessments because it may expose services independently of IPv4. Apply equivalent firewall and service controls to both protocol versions.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_082_Challenge_27_01.png" alt="Figure 82. Challenge 27: IPv6 Discovery – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 82. Challenge 27: IPv6 Discovery – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_083_Challenge_27_02.png" alt="Figure 83. Challenge 27: IPv6 Discovery – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 83. Challenge 27: IPv6 Discovery – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_084_Challenge_27_03.png" alt="Figure 84. Challenge 27: IPv6 Discovery – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 84. Challenge 27: IPv6 Discovery – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_085_Challenge_27_04.png" alt="Figure 85. Challenge 27: IPv6 Discovery – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 85. Challenge 27: IPv6 Discovery – screenshot evidence 4.</em></p>

### Challenge 28 – NTP Trace

**Objective and procedure**

The ntptrace command was used to trace the NTP hierarchy for 192.168.56.101, but it returned no usable chain. The target's UDP/123 service was previously reported as open|filtered, and the available queries did not receive a usable response. A separate ntpq query to the Kali machine itself showed upstream peers at stratum 2 and stratum 3. This local Kali peer table demonstrates the meaning of stratum levels, but it is not evidence of the target's NTP topology.

**Result and interpretation**

Finding: No NTP trace chain was obtained from the target. The peer table shown belongs to the Kali host, not Metasploitable 2.

**Security significance**

NTP servers should be configured to respond only to authorized clients and should use reliable upstream sources. Keep target and attacker-host results clearly separated.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_086_Challenge_28_01.png" alt="Figure 86. Challenge 28: NTP Trace – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 86. Challenge 28: NTP Trace – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_087_Challenge_28_02.png" alt="Figure 87. Challenge 28: NTP Trace – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 87. Challenge 28: NTP Trace – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_088_Challenge_28_03.png" alt="Figure 88. Challenge 28: NTP Trace – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 88. Challenge 28: NTP Trace – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_089_Challenge_28_04.png" alt="Figure 89. Challenge 28: NTP Trace – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 89. Challenge 28: NTP Trace – screenshot evidence 4.</em></p>

### Challenge 29 – SMTP Enumeration via Nmap

**Objective and procedure**

Nmap's smtp-enum-users and smtp-open-relay scripts were run against port 25 on 192.168.56.101. The user-enumeration script did not confirm any usernames because the server returned a status code that the script could not handle for its RCPT method. The open-relay tests all failed, indicating that the server did not appear to accept the tested relay attempts. This is consistent with the earlier manual SMTP session, but the automated script did not independently confirm specific usernames.

**Result and interpretation**

Finding: No usernames were confirmed by smtp-enum-users, and the server did not appear to be an open relay.

**Security significance**

SMTP servers should reject unauthorized relay attempts and avoid responses that disclose unnecessary account information.

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_090_Challenge_29_01.png" alt="Figure 90. Challenge 29: SMTP Enumeration via Nmap – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 90. Challenge 29: SMTP Enumeration via Nmap – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_091_Challenge_29_02.png" alt="Figure 91. Challenge 29: SMTP Enumeration via Nmap – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 91. Challenge 29: SMTP Enumeration via Nmap – screenshot evidence 2.</em></p>

### Challenge 30 – Final CTF Enumeration

**Objective and procedure**

The final CTF enumeration combines the main findings from the lab. The target was identified as a Linux/Ubuntu-Debian Metasploitable 2 host with 23 open TCP ports. SMB guest/anonymous enumeration and an NFS export of / to all hosts were confirmed. Other expected findings—such as SNMP public access, DNS zone transfer, anonymous LDAP on the target, IKE PSK support, an IPv6 address on the victim, and an NTP upstream chain—were not confirmed by the evidence. The NFS export was / rather than a separate /home entry. The final result therefore distinguishes confirmed findings from negative or inconclusive checks.

**Result and interpretation**

Finding: Confirmed categories include Linux OS identification, numerous open ports, SMB guest/anonymous access and the NFS root export. Several other expected categories were not confirmed.

**Security significance**

The target presents significant exposure through legacy services and broad file-sharing configuration. Remediation should focus on reducing the attack surface, tightening SMB/NFS permissions and replacing unsupported software.

| Expected category | Assessment |
|---|---|
| Linux OS | Confirmed from service banners and TTL evidence. |
| 23 open TCP ports | Confirmed by the scans and full profile. |
| SMB guest/anonymous access | Confirmed for enumeration/share listing; permissions varied by share. |
| SNMP public community | Not confirmed; UDP/161 was open|filtered without returned data. |
| DNS zone transfer | Not confirmed; AXFR failed. |
| Anonymous LDAP on target | Not confirmed; target LDAP ports were filtered/no LDAP service. |
| NFS export | Confirmed as / exported to *, not a separate /home entry. |
| SMTP VRFY valid users | Manual responses differed, but Nmap did not confirm usernames; interpret 252 responses cautiously. |
| IKE PSK support | Not confirmed; no IKE handshake returned. |
| IPv6 on victim | Not confirmed; discovered IPv6 addresses belonged to Kali or virtual gateway. |
| NTP upstream chain | Not confirmed for target; no usable ntptrace chain returned. |

**Screenshot evidence**

<p align="center"><img src="Evidence/Figures/Figure_092_Challenge_30_01.png" alt="Figure 92. Challenge 30: Final CTF Enumeration – screenshot evidence 1." width="720"></p>
<p align="center"><em>Figure 92. Challenge 30: Final CTF Enumeration – screenshot evidence 1.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_093_Challenge_30_02.png" alt="Figure 93. Challenge 30: Final CTF Enumeration – screenshot evidence 2." width="720"></p>
<p align="center"><em>Figure 93. Challenge 30: Final CTF Enumeration – screenshot evidence 2.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_094_Challenge_30_03.png" alt="Figure 94. Challenge 30: Final CTF Enumeration – screenshot evidence 3." width="720"></p>
<p align="center"><em>Figure 94. Challenge 30: Final CTF Enumeration – screenshot evidence 3.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_095_Challenge_30_04.png" alt="Figure 95. Challenge 30: Final CTF Enumeration – screenshot evidence 4." width="720"></p>
<p align="center"><em>Figure 95. Challenge 30: Final CTF Enumeration – screenshot evidence 4.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_096_Challenge_30_05.png" alt="Figure 96. Challenge 30: Final CTF Enumeration – screenshot evidence 5." width="720"></p>
<p align="center"><em>Figure 96. Challenge 30: Final CTF Enumeration – screenshot evidence 5.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_097_Challenge_30_06.png" alt="Figure 97. Challenge 30: Final CTF Enumeration – screenshot evidence 6." width="720"></p>
<p align="center"><em>Figure 97. Challenge 30: Final CTF Enumeration – screenshot evidence 6.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_098_Challenge_30_07.png" alt="Figure 98. Challenge 30: Final CTF Enumeration – screenshot evidence 7." width="720"></p>
<p align="center"><em>Figure 98. Challenge 30: Final CTF Enumeration – screenshot evidence 7.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_099_Challenge_30_08.png" alt="Figure 99. Challenge 30: Final CTF Enumeration – screenshot evidence 8." width="720"></p>
<p align="center"><em>Figure 99. Challenge 30: Final CTF Enumeration – screenshot evidence 8.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_100_Challenge_30_09.png" alt="Figure 100. Challenge 30: Final CTF Enumeration – screenshot evidence 9." width="720"></p>
<p align="center"><em>Figure 100. Challenge 30: Final CTF Enumeration – screenshot evidence 9.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_101_Challenge_30_10.png" alt="Figure 101. Challenge 30: Final CTF Enumeration – screenshot evidence 10." width="720"></p>
<p align="center"><em>Figure 101. Challenge 30: Final CTF Enumeration – screenshot evidence 10.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_102_Challenge_30_11.png" alt="Figure 102. Challenge 30: Final CTF Enumeration – screenshot evidence 11." width="720"></p>
<p align="center"><em>Figure 102. Challenge 30: Final CTF Enumeration – screenshot evidence 11.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_103_Challenge_30_12.png" alt="Figure 103. Challenge 30: Final CTF Enumeration – screenshot evidence 12." width="720"></p>
<p align="center"><em>Figure 103. Challenge 30: Final CTF Enumeration – screenshot evidence 12.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_104_Challenge_30_13.png" alt="Figure 104. Challenge 30: Final CTF Enumeration – screenshot evidence 13." width="720"></p>
<p align="center"><em>Figure 104. Challenge 30: Final CTF Enumeration – screenshot evidence 13.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_105_Challenge_30_14.png" alt="Figure 105. Challenge 30: Final CTF Enumeration – screenshot evidence 14." width="720"></p>
<p align="center"><em>Figure 105. Challenge 30: Final CTF Enumeration – screenshot evidence 14.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_106_Challenge_30_15.png" alt="Figure 106. Challenge 30: Final CTF Enumeration – screenshot evidence 15." width="720"></p>
<p align="center"><em>Figure 106. Challenge 30: Final CTF Enumeration – screenshot evidence 15.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_107_Challenge_30_16.png" alt="Figure 107. Challenge 30: Final CTF Enumeration – screenshot evidence 16." width="720"></p>
<p align="center"><em>Figure 107. Challenge 30: Final CTF Enumeration – screenshot evidence 16.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_108_Challenge_30_17.png" alt="Figure 108. Challenge 30: Final CTF Enumeration – screenshot evidence 17." width="720"></p>
<p align="center"><em>Figure 108. Challenge 30: Final CTF Enumeration – screenshot evidence 17.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_109_Challenge_30_18.png" alt="Figure 109. Challenge 30: Final CTF Enumeration – screenshot evidence 18." width="720"></p>
<p align="center"><em>Figure 109. Challenge 30: Final CTF Enumeration – screenshot evidence 18.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_110_Challenge_30_19.png" alt="Figure 110. Challenge 30: Final CTF Enumeration – screenshot evidence 19." width="720"></p>
<p align="center"><em>Figure 110. Challenge 30: Final CTF Enumeration – screenshot evidence 19.</em></p>

<p align="center"><img src="Evidence/Figures/Figure_111_Challenge_30_20.png" alt="Figure 111. Challenge 30: Final CTF Enumeration – screenshot evidence 20." width="720"></p>
<p align="center"><em>Figure 111. Challenge 30: Final CTF Enumeration – screenshot evidence 20.</em></p>

