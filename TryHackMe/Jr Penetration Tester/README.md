
<div align="center">

# Jr Penetration Tester Learning Path

### A structured roadmap for developing practical junior penetration testing skills

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Penetration%20Testing-0f172a?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Junior%20Pentester-2563eb?style=for-the-badge)
![Author](https://img.shields.io/badge/Written%20By-Odai%20Awad-16a34a?style=for-the-badge)

</div>

---

## Overview

The **Jr Penetration Tester Learning Path** covers the fundamental skills required to succeed as a junior penetration tester.

By completing this path, learners develop practical skills for performing security assessments against **web applications**, **enterprise networks**, and **Active Directory environments**. The path combines theory, guided exercises, hands-on labs, and end-to-end practical challenges.

---

## Prerequisites

<div align="center">

| Area | Requirement |
|---|---|
| Computing Fundamentals | Basic understanding of computers, operating systems, and networking |
| Cyber Security Awareness | Broad understanding of different areas of cyber security |
| Recommended Preparation | Pre-Security Pathway and Cyber Security 101 Pathway |
| Study Approach | Consistent hands-on practice and note-taking |

</div>

---

## Learning Roadmap

```mermaid
flowchart TD
    A["Jr Penetration Tester Path"] --> B["Foundation Stage"]
    A --> C["Reconnaissance and Scanning"]
    A --> D["Web Application Security"]
    A --> E["Exploitation and Privilege Escalation"]
    A --> F["Enterprise and Specialized Domains"]
    A --> G["Scripting, Methodology, and Reporting"]
    A --> H["Final Challenges and Certification"]

    B --> B1["Start Your Cyber Security Journey"]
    B1 --> B2["Offensive Security Intro"]
    B1 --> B3["Defensive Security Intro"]
    B1 --> B4["Search Skills"]
    B --> B5["Penetration Testing Foundations"]

    C --> C1["Network Reconnaissance"]
    C1 --> C2["Passive Reconnaissance"]
    C1 --> C3["Active Reconnaissance"]
    C1 --> C4["Protocols and Servers"]
    C1 --> C5["Protocols and Servers 2"]
    C --> C6["Nmap"]

    D --> D1["Web Application Security Fundamentals"]
    D --> D2["Burp Suite"]
    D --> D3["Web Application Vulnerabilities I"]
    D --> D4["Web Application Vulnerabilities II"]
    D --> D5["OWASP Top 10"]
    D --> D6["Vulnerability Knowledge"]

    E --> E1["Password Attacks"]
    E --> E2["Metasploit and Exploitation"]
    E --> E3["Privilege Escalation"]

    F --> F1["Active Directory Security Testing Basics"]
    F --> F2["Specialized Domains"]

    G --> G1["Python Scripting Basics"]
    G --> G2["Pentesting Methodologies and Reporting"]

    H --> H1["Jr Pentester Challenges"]
    H --> H2["Jr. Penetration Tester Certification PT1"]
```

---

## Path Structure

<div align="center">

| Stage | Modules | Main Focus |
|---|---|---|
| Foundation | Start Your Cyber Security Journey, Penetration Testing Foundations | Build the base knowledge needed for ethical hacking and security assessments |
| Reconnaissance | Network Reconnaissance, Passive Reconnaissance, Active Reconnaissance, Protocols and Servers, Nmap | Gather target information and identify exposed services |
| Web Security | Web Application Security Fundamentals, Burp Suite, Web Vulnerabilities I and II, OWASP Top 10 | Understand, test, and exploit common web application vulnerabilities |
| Exploitation | Password Attacks, Metasploit and Exploitation, Privilege Escalation | Exploit systems, gain access, and escalate privileges |
| Enterprise Security | Active Directory Security Testing Basics | Understand domain attacks, lateral movement, and enterprise environments |
| Specialized Areas | Wireless, Mobile, Cloud, LLM Pentesting, Defense, DevSecOps | Explore advanced and specialized cyber security domains |
| Professional Practice | Python Scripting, Methodologies, Reporting | Automate tasks and document professional penetration tests |
| Final Validation | Jr Pentester Challenges, PT1 Certification | Apply the full skill set in realistic end-to-end challenges |

</div>

---

## Modules Summary

### Start Your Cyber Security Journey

Introduces offensive and defensive cyber security through interactive exercises. It also builds essential search skills for finding technical information, reading documentation, and investigating security topics.

### Penetration Testing Foundations

Covers core penetration testing concepts, guided engagements, and the frameworks that shape real-world security assessments.

### Network Reconnaissance

Focuses on gathering intelligence about a target using both passive and active methods, then exploring the network services commonly used in modern infrastructure.

### Passive Reconnaissance

Covers information gathering without directly interacting with the target, using tools and techniques such as WHOIS, DNS lookups, `nslookup`, and `dig`.

### Active Reconnaissance

Introduces direct interaction with targets using tools such as `ping`, `traceroute`, `telnet`, and web browsers to collect useful technical information.

### Protocols and Servers

Explains common protocols such as HTTP, FTP, POP3, SMTP, and IMAP, including how they work and where security weaknesses may appear.

### Protocols and Servers 2

Explores password-based attacks, cleartext traffic risks, and defensive options such as SSH and SSL/TLS.

### Nmap

Teaches how to use Nmap to discover live hosts, identify open ports, enumerate services, and apply basic and advanced scanning options.

### Web Application Security Fundamentals

Explains how modern web applications are built, how to find hidden endpoints, and how to identify common web server weaknesses.

### Burp Suite

Introduces Burp Suite as a core tool for web application testing, including intercepting, analyzing, and modifying HTTP traffic.

### Web Application Vulnerabilities I

Covers major web vulnerabilities such as SQL Injection and IDOR, with hands-on exploitation practice.

### Web Application Vulnerabilities II

Goes deeper into vulnerabilities such as broken authentication, command injection, and API security flaws.

### Vulnerability Knowledge

Teaches how to research vulnerabilities using public databases, industry tools, scanners, and real-world systems.

### OWASP Top 10

Covers the most critical web application security risks, including how to identify, exploit, and remediate them through practical labs.

### Password Attacks

Explores password attack techniques, including phishing concepts, online attacks, offline cracking, and practical challenge scenarios.

### Metasploit and Exploitation

Covers Metasploit, manual exploitation concepts, scanning, post-exploitation, shells, and payload creation.

### Privilege Escalation

Teaches privilege escalation techniques across Linux and Windows environments, including enumeration, automation, and live challenges.

### Active Directory Security Testing Basics

Introduces Active Directory attacks, domain compromise, lateral movement, and practical enterprise-style security testing.

### Specialized Domains

Provides exposure to specialized cyber security areas such as wireless security, mobile security, cloud security, LLM pentesting, defense, and DevSecOps.

### Python Scripting Basics

Builds Python fundamentals and shows how scripting can support practical penetration testing work.

### Pentesting Methodologies and Reporting

Covers professional penetration testing methodology, including scoping, threat modeling, testing, documentation, reporting, and re-testing fixes.

### Jr Pentester Challenges

End-to-end practical challenges that test the full penetration testing process and simulate real-world engagements.

### Jr. Penetration Tester Certification PT1

A practical offensive security certification designed to validate junior penetration testing skills and support career readiness.

---

## Core Skills Developed

<div align="center">

<table>
<tr>
<td align="center"><b>Reconnaissance</b><br>Collect information and enumerate targets</td>
<td align="center"><b>Network Scanning</b><br>Identify hosts, ports, and services</td>
<td align="center"><b>Web Testing</b><br>Analyze and exploit web application flaws</td>
</tr>
<tr>
<td align="center"><b>Exploitation</b><br>Use tools and manual techniques to gain access</td>
<td align="center"><b>Privilege Escalation</b><br>Escalate access on Linux and Windows</td>
<td align="center"><b>Active Directory</b><br>Understand domain attacks and lateral movement</td>
</tr>
<tr>
<td align="center"><b>Scripting</b><br>Automate tasks using Python</td>
<td align="center"><b>Reporting</b><br>Document findings professionally</td>
<td align="center"><b>Certification Readiness</b><br>Prepare for practical junior pentesting assessment</td>
</tr>
</table>

</div>

---

## Tools and Topics Covered

<div align="center">

| Category | Examples |
|---|---|
| Reconnaissance | WHOIS, DNS lookup, nslookup, dig, ping, traceroute |
| Network Scanning | Nmap |
| Web Testing | Burp Suite, HTTP analysis, endpoint discovery |
| Vulnerability Research | Public vulnerability databases and scanners |
| Exploitation | Metasploit, payloads, shells, post-exploitation |
| Password Security | Password attacks, cracking, cleartext traffic risks |
| Scripting | Python |
| Enterprise Security | Active Directory attacks and lateral movement |
| Reporting | Pentest reports, scoping, re-testing, documentation |

</div>

---

## Estimated Duration

<div align="center">

| Total Estimated Time | Suggested Study Pace |
|---|---|
| **94 hours 25 minutes** | **7 hours per week** |

</div>

---

## Certification

<div align="center">

| Certification | Purpose |
|---|---|
| **PT1 Professional Certification** | Validates practical offensive security skills for junior penetration testing roles |

</div>

---

## Folder Purpose

This folder is used to organize the learning journey toward becoming a **Junior Penetration Tester**.

<div align="center">

| Notes | Labs | Commands | Tools | Reports | Challenges |
|---|---|---|---|---|---|
| Summaries and concepts | Practical exercises | Useful syntax | Tool usage | Findings and writeups | End-to-end practice |

</div>

---

## Legal Notice

<div align="center">

> This repository is for educational purposes only.  
> All security testing must be performed only in legal, authorized, and controlled environments.

</div>
````
