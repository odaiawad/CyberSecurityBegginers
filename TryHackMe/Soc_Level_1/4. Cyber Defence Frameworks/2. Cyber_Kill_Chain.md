# Cyber Kill Chain

## Overview
The Cyber Kill Chain is a framework created by Lockheed Martin in 2011, inspired by a military concept describing the stages of an attack: identifying a target, deciding to strike, and destroying it. Lockheed Martin adapted this idea to cybersecurity, breaking down a cyberattack into seven sequential phases. An adversary must successfully complete every phase to fully achieve their objective — which means defenders only need to break **one link** in the chain to stop the attack.

## Why It Matters
Understanding the Kill Chain helps defenders (SOC analysts, threat hunters, incident responders) to:
- Recognize intrusion attempts at an early stage.
- Understand what an attacker is trying to achieve at each step.
- Identify missing security controls in their own infrastructure.
- Build better defenses against ransomware, data breaches, and Advanced Persistent Threats (APTs).

## Key Concepts
The seven phases of the Cyber Kill Chain are:

1. **Reconnaissance** – gathering information about the target.
2. **Weaponization** – turning gathered intel into an actual attack tool (malware/payload).
3. **Delivery** – transmitting the weaponized payload to the target.
4. **Exploitation** – triggering the payload by exploiting a vulnerability.
5. **Installation** – establishing persistence on the compromised system.
6. **Command & Control (C2)** – setting up remote control over the victim machine.
7. **Actions on Objectives** – achieving the final goal (data theft, sabotage, etc.).

---

### 1. Reconnaissance
![Reconnaissance](images/1782571832120_image.png)

This is the information-gathering stage. The attacker studies the target's infrastructure, employees, technologies, and business processes — usually passively, without being detected.

A core technique here is **OSINT (Open-Source Intelligence)** — collecting data from public sources such as:
- Search engines
- News and online media
- Social media
- Forums and blogs
- Public record databases
- WHOIS / technical domain data

**Recon types:**
- **Passive Recon** – no direct contact with the target (e.g., WHOIS lookups, scraping social media, reviewing leaked breach data).
- **Active Recon** – direct interaction with the target (e.g., port scanning, banner grabbing, social engineering).

A common recon activity is **email harvesting** — collecting email addresses for use in phishing campaigns. Popular tools include:
- `theHarvester` – gathers emails, names, subdomains, IPs, and URLs from public sources.
- `Hunter.io` – finds contact info tied to a domain.
- `OSINT Framework` – a categorized directory of OSINT tools.

---

### 2. Weaponization
![Weaponization](images/1782573815377_image.png)

Here, the attacker converts the information gathered into an actual attack tool — crafting or acquiring malware and packaging it with an exploit to form a **payload**.

**Key terms:**
- **Malware** – software built to damage, disrupt, or gain unauthorized access to a system.
- **Exploit** – code that abuses a specific vulnerability.
- **Payload** – the malicious code that ultimately runs on the victim's system.

Less skilled attackers may buy ready-made malware from the dark web, while advanced/nation-state actors (APTs) often write custom malware to avoid detection.

**Common weaponization tactics:**
- Embedding malicious macros/VBA scripts in Office documents.
- Creating malware/worms and spreading them via infected USB drives.
- Setting up Command & Control (C2) infrastructure in advance.
- Building backdoors to bypass security controls later.
- Crafting convincing phishing templates or malicious OAuth consent apps.

---

### 3. Delivery
![Delivery](images/1782648076294_image.png)

This phase is about choosing **how** to get the payload to the target. Common delivery methods:

- **Phishing emails** – malicious links/attachments sent to one person (spear phishing) or many.
- **USB drops** – physically planting infected USB drives in public places, or even mailing branded USB devices to a company.
- **Watering hole attacks** – compromising a website the target frequently visits so that visitors unknowingly download malware (drive-by download), e.g. a fake browser extension popup.

---

### 4. Exploitation
![Exploitation](images/1782573576729_image.png)

This is the moment the malicious code actually executes by exploiting a vulnerability. Techniques include:

- **Malicious macro execution** – e.g., ransomware triggered when a victim opens a phishing attachment.
- **Zero-day exploits** – exploiting unknown, unpatched flaws (hard to detect early on).
- **Known CVEs** – exploiting publicly documented but unpatched vulnerabilities.

Once inside, attackers may escalate privileges or move laterally across the network.

**Warning signs of exploitation:**
- Unexpected processes spawning.
- Unusual registry changes or newly created services.
- Suspicious command-line activity in logs.

---

### 5. Installation
*(No dedicated image provided)*

After gaining access, the attacker wants to make sure they can come back — even if the initial access point is patched or removed. This is called **persistence**.

Ways attackers achieve persistence:
- **Web shells** – malicious scripts (PHP, ASP, JSP, etc.) installed on a web server to maintain remote access. They're hard to detect because they often look like benign files.
- **Backdoors** – e.g., using Metasploit's **Meterpreter** payload to get an interactive remote shell.
- **Modifying Windows services** (MITRE ATT&CK technique T1543.003) – using tools like `sc.exe` or `Reg` to create/alter services, sometimes disguising them with legitimate-sounding names.
- **Registry Run Keys / Startup Folder** – adding entries so the payload runs every time a user logs in.
- **Timestomping** – modifying file timestamps (created/modified/accessed) to hide evidence from forensic investigators and make malware look like a normal system file.

---

### 6. Command & Control (C2)
![Command and Control](images/1782648513369_image.png)

Once persistence is set, the attacker opens a **C2 channel** to remotely control the infected machine. The compromised host regularly "checks in" with the attacker's server — this is called **beaconing**.

**Common C2 channels:**
- **HTTP/HTTPS (ports 80/443)** – blends with normal web traffic, helping evade firewalls.
- **DNS** – the infected machine sends constant DNS requests to an attacker-controlled DNS server (a.k.a. **DNS Tunneling**).

IRC used to be the classic C2 protocol but is now easily flagged by modern security tools.

---

### 7. Actions on Objectives (Exfiltration)
![Actions on Objectives](images/1782648409341_image.png)

This is the final payoff stage, where the attacker actively works towards their original goal:

- Harvesting user credentials.
- Privilege escalation (e.g., going from a workstation to domain admin).
- Internal reconnaissance (probing internal systems for more vulnerabilities).
- Lateral movement across the network.
- Exfiltrating sensitive data.
- Deleting backups / shadow copies to hinder recovery.
- Corrupting or overwriting data.

---

## Important Terms
| Term | Definition |
|------|------------|
| OSINT | Gathering and analyzing publicly available data for intelligence purposes. |
| Social Engineering | Manipulating people into revealing sensitive information. |
| IPS | Intrusion Prevention System — detects and blocks intrusion attempts in real time. |
| Malware | Software designed to damage, disrupt, or gain unauthorized system access. |
| Exploit | Code that takes advantage of a vulnerability. |
| Payload | The malicious code that actually runs on the compromised system. |
| APT | Advanced Persistent Threat — a stealthy, often state-sponsored actor that stays hidden in a network for a long time. |
| C2 (Command & Control) | Infrastructure used by attackers to communicate with and control infected machines. |
| Persistence | Techniques used by malware to keep running/access even after reboots or detection attempts. |
| Web Shell | A malicious script (PHP/ASP/JSP) used to maintain remote access to a compromised web server. |
| Meterpreter | A Metasploit payload providing an interactive, memory-resident remote shell. |
| Metasploit | An open-source penetration testing framework with exploits and post-exploitation tools. |
| MITRE ATT&CK | A knowledge base cataloging real-world adversary tactics and techniques. |
| DNS Tunneling | Using DNS requests as a covert C2 communication channel. |
| Shadow Copy | A Windows feature for creating backup snapshots of files/volumes. |
| Insider Threat | Risk posed by someone using authorized access to harm their own organization. |
| TTP | Tactics, Techniques, and Procedures — how an adversary operates. |

## Process / Methodology
```
Reconnaissance → Weaponization → Delivery → Exploitation 
→ Installation → Command & Control → Actions on Objectives
```
Breaking the chain at **any** single phase stops the entire attack — this is the core defensive principle behind the model.

## Real-World Examples
- **Phishing campaigns** use Delivery + Exploitation together (malicious attachment opened by a victim).
- **Ransomware** typically follows the full chain: recon on the target organization, a weaponized document, delivery via email, exploitation through macros, installation of the ransomware binary, and finally encryption (Actions on Objectives).
- **APT groups** often spend long periods in Reconnaissance and Installation (persistence) phases to remain undetected for months or years.

## Practical Notes
- Defenders should map their detection/prevention controls against each Kill Chain phase to spot coverage gaps.
- Recon is mostly passive — focus monitoring efforts on Delivery, Exploitation, and C2, where attacker activity becomes more visible.
- Watch for beaconing patterns (regular outbound traffic to unknown domains/IPs) as a sign of active C2.
- Persistence mechanisms (registry run keys, scheduled tasks, services) are good places to hunt for hidden malware.

## Interview Notes
- Be ready to explain **all 7 phases in order** and give a one-line description of each.
- Know the difference between **passive vs active recon**.
- Be able to explain **why breaking one phase stops the whole attack** (this is the model's main defensive value).
- Know the limitations of the model (see Key Takeaways) — interviewers often ask about its weaknesses, not just its phases.

## Exam Notes
- Memorize the 7 phases **in exact order**.
- Key tools to recall: `theHarvester`, `Hunter.io`, `OSINT Framework`, `Meterpreter`.
- Know that **Timestomping** = manipulating file timestamps (MITRE T1070.006).
- Know that **T1543.003** = creating/modifying Windows services for persistence.
- The Kill Chain was published in **2011** and has **not been updated since**.

## Mind Map
```
                     Cyber Kill Chain
                           |
   ----------------------------------------------------
   |        |         |          |          |         |
 Recon   Weapon-   Delivery   Exploit    Install   C2 & Actions
         ization                                   on Objectives
   |        |         |          |          |         |
 OSINT   Malware   Phishing   Macro/CVE  Backdoor   Beaconing
 Email   Exploit    USB drop  Zero-day   Web shell  Data theft
 harvest Payload   Watering   Privesc    Registry   Lateral move
                    hole                 keys       Exfiltration
```

## Cheat Sheet
| Phase | Goal | Common Technique |
|-------|------|-------------------|
| Reconnaissance | Gather info | OSINT, email harvesting |
| Weaponization | Build the attack tool | Malicious macro, infected USB |
| Delivery | Get payload to target | Phishing, USB drop, watering hole |
| Exploitation | Trigger the payload | Macro execution, zero-day, known CVE |
| Installation | Stay persistent | Web shell, backdoor, registry run keys |
| Command & Control | Remote control | HTTP/S beaconing, DNS tunneling |
| Actions on Objectives | Achieve the goal | Data exfiltration, lateral movement, sabotage |

## Key Takeaways
- The Cyber Kill Chain breaks an attack into 7 clear phases, useful for both attackers (planning) and defenders (detection/prevention).
- Defenders only need to disrupt **one** phase to stop an attack.
- The model is **outdated** (last updated in 2011) and was built primarily around malware delivery and perimeter defense.
- It does **not** account well for **insider threats**, since it assumes an external attacker.
- For a more modern, complete approach, combine it with **MITRE ATT&CK** and the **Unified Kill Chain**.

## Related Topics
- MITRE ATT&CK Framework
- Unified Kill Chain
- Windows Persistence Techniques
- Phishing & Social Engineering
- Advanced Persistent Threats (APTs)
- Incident Response & Threat Hunting

## What I Learned
Studying the Cyber Kill Chain helped me understand that a cyberattack isn't a single event — it's a sequence of dependent stages, and each one is a potential point of failure for the attacker. This reframes defense: instead of trying to block "the attack" as a whole, I can focus on detecting specific behaviors at each phase (e.g., spotting beaconing traffic in the C2 phase, or catching persistence mechanisms in the Installation phase). I also learned that no single framework is perfect — the traditional Kill Chain is great for malware-based external attacks but weak against insider threats, which is why pairing it with MITRE ATT&CK gives a more complete picture.

---

## 🔗 Reference Links (All Sources Used)
- Original Source: [TryHackMe – Cyber Kill Chain Room](https://tryhackme.com/room/cyberkillchain)
- [Varonis – What is OSINT?](https://www.varonis.com/blog/what-is-osint/)
- [theHarvester (GitHub)](https://github.com/laramies/theHarvester)
- [Hunter.io](https://hunter.io/)
- [OSINT Framework](https://osintframework.com/)
- [Kaspersky – What Is the Dark Web?](https://www.kaspersky.com/resource-center/threats/deep-web)
- [Offensive Security – Persistent Backdoors](https://www.offensive-security.com/metasploit-unleashed/persistent-backdoors/)
- [TryHackMe – Windows Local Persistence Room](https://tryhackme.com/room/windowslocalpersistence)
- [Microsoft Security Blog – Web Shell Attacks Continue to Rise](https://www.microsoft.com/security/blog/2021/02/11/web-shell-attacks-continue-to-rise/)
- [Offensive Security – Meterpreter Backdoor](https://www.offensive-security.com/metasploit-unleashed/meterpreter-backdoor/)
- [MITRE ATT&CK – T1543.003 (Windows Service)](https://attack.mitre.org/techniques/T1543/003/)
- [MITRE ATT&CK – Reg Software (S0075)](https://attack.mitre.org/software/S0075/)
- [MITRE ATT&CK – T1036 (Masquerading)](https://attack.mitre.org/techniques/T1036/)
- [MITRE ATT&CK – T1547.001 (Registry Run Keys / Startup Folder)](https://attack.mitre.org/techniques/T1547/001/)
- [MITRE ATT&CK – T1070.006 (Timestomping)](https://attack.mitre.org/techniques/T1070/006/)
- [MITRE ATT&CK Framework (Home)](https://attack.mitre.org/)
- [Unified Kill Chain](https://unifiedkillchain.com/)
- [CISA – Defining Insider Threats](https://www.cisa.gov/defining-insider-threats)
