# Lab 5: Vulnerability Analysis – Chapter 5: Enumeration

**Course:** IKB21403 Vulnerability Analysis  
**Platform:** Kali Linux / Metasploitable 2  
**Target:** Metasploitable 2 (`192.168.56.101`)  
**Student:** Najati Anati Binti Mohd Yunus (`5222610054`) (`L01-B02`)  
**Status:** Completed

---

## Overview

This repository contains the penetration testing and enumeration documentation for **Lab 5: Chapter 5 – Enumeration** using the Metasploitable 2 vulnerable virtual machine.

The objective of this lab was to perform systematic network and service enumeration to identify exposed ports, running services, operating system information, user accounts, network shares, and potential security weaknesses.

A total of **30 enumeration challenges** were completed using Kali Linux. Various tools and techniques were applied to examine the target machine, including Nmap scanning, SMB enumeration, DNS investigation, LDAP queries, NFS discovery, SMTP testing, and network traffic analysis.

The report also documents unsuccessful and inconclusive enumeration attempts to ensure that all findings accurately reflect the results obtained during testing.

---

## Lab Environment

| Component | Details |
|---|---|
| **Target Machine** | Metasploitable 2 |
| **Target IP Address** | `192.168.56.101` |
| **Attacker Machine** | Kali Linux |
| **Operating System Identified** | Linux / Debian / Ubuntu |
| **Open TCP Ports** | 23 identified ports |
| **Main Target Services** | FTP, SSH, Telnet, SMTP, DNS, HTTP, SMB, NFS, MySQL, PostgreSQL, VNC and others |
| **Tools Used** | Nmap, Enum4linux, smbclient, showmount, rpcinfo, ldapsearch, Windapsearch, SNMPwalk, Wireshark, dig, nslookup, ike-scan, netcat and Linux CLI utilities |

---

## Enumeration Methodology Summary

The lab followed a structured enumeration process consisting of three main sections:

1. **Basic Enumeration (Challenges 1–10):** Identified NetBIOS information, scanned common TCP ports, examined DNS records, tested SNMP, performed TTL-based OS fingerprinting, attempted LDAP queries, investigated SMTP responses, tested NTP, identified the FTP banner and checked anonymous FTP access.

2. **Intermediate Enumeration (Challenges 11–20):** Examined SMB services using Nmap NSE scripts and Enum4linux, identified NFS exports, tested SNMP scripts, attempted DNS zone transfers, detected service versions, performed OS detection, checked Finger and RPC services, and investigated DNSSEC.

3. **Advanced Enumeration (Challenges 21–30):** Tested Windapsearch, correlated enumeration findings, performed DNS cache snooping, inspected network packets using Wireshark, attempted IKE fingerprinting, consolidated the full enumeration profile, investigated IPv6 discovery, examined NTP tracing, tested SMTP enumeration using Nmap, and completed the final enumeration assessment.

---

## Summary of Key Findings

| Finding | Result |
|---|---|
| **Operating System** | Linux/Unix identification supported by TTL=64 and service banners. |
| **Open TCP Ports** | 23 open TCP ports identified. |
| **SMB Enumeration** | Host information, workgroup, accounts and shares were exposed. |
| **Anonymous SMB Access** | Anonymous/guest requests were accepted in some enumeration tests. |
| **NFS Configuration** | Root directory (`/`) was exported to `*` (all hosts). |
| **FTP Service** | vsFTPd 2.3.4 identified; anonymous login was successful. |
| **LDAP Enumeration** | No LDAP service was confirmed on the target. A separate public test directory returned 15 user entries. |
| **SNMP Enumeration** | No system description or process information was retrieved. |
| **DNS Zone Transfer** | AXFR request failed; no zone records were disclosed. |
| **SMTP Enumeration** | Manual VRFY responses differed, but automated enumeration did not confirm usernames. |
| **NTP Enumeration** | No target NTP peer information or usable trace chain was obtained. |
| **IPv6 Discovery** | No IPv6 address belonging to the target was confirmed. |

**Important note:** Some challenges used separate public test domains or directories, including `google.com`, `iana.org` and `ldap.forumsys.com`. Their results are documented separately and are not presented as vulnerabilities or services belonging to Metasploitable 2.

---

## Full Lab Report & Evidence

All 30 challenges, including their objectives, procedures, commands, results, interpretations, security significance and screenshot evidence, are documented in the Markdown report.

**[Full Lab 7 Report (`Lab_C5_Enumeration_Report.md`)](./Chapter5_Enumeration_Report.md)**

The screenshot evidence is organized in the following directory:

`Evidence/Figures/`

Each screenshot is referenced in the corresponding challenge section, with figure numbers and captions to make the evidence easier to identify and review.

---

## Conclusion

This lab provided practical experience in performing network and service enumeration against Metasploitable 2. The findings revealed several security weaknesses, particularly the exposure of legacy services, anonymous SMB enumeration, anonymous FTP access and the broad NFS root export configuration.

The 30 challenges also demonstrated the importance of validating enumeration results. Negative and inconclusive findings were recorded separately instead of assuming that every expected service or vulnerability was present.

Overall, the exercise strengthened practical knowledge of network reconnaissance, service identification, information gathering and vulnerability assessment using Kali Linux.
