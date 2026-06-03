# Defensive Security Notes

A simple reference for anyone learning Defensive Security on GitHub.

---

## 1. Introduction to Defensive Security

Defensive Security is the side of cybersecurity focused on protecting systems, networks, and users from attacks.

It has two main goals:

- Prevent intrusions before they happen.
- Detect intrusions when they happen and respond correctly.

Defensive Security is usually handled by the **Blue Team**, while Offensive Security is handled by **Red Teams** and penetration testers.

<p align="center">
  <img src="../Images/Screenshot%202026-06-03%20223919.png" width="750" alt="Security Operations Center Team">
</p>

---

## 2. Main Defensive Security Tasks

Important defensive security tasks include:

- **User Cybersecurity Awareness**
  - Training users to avoid phishing, malware, weak passwords, and unsafe behavior.

- **Asset Management**
  - Knowing all systems, devices, servers, and applications that need protection.

- **Updating and Patching**
  - Applying updates to fix known vulnerabilities.

- **Preventive Security Devices**
  - Using tools such as firewalls and Intrusion Prevention Systems.

- **Logging and Monitoring**
  - Collecting logs and watching for suspicious activity.

---

## 3. Firewall and IPS

A **firewall** is a hardware or software security tool used to filter network traffic.

It controls:

- Incoming traffic.
- Outgoing traffic.
- Allowed and blocked connections.

An **Intrusion Prevention System (IPS)** detects and blocks intrusion attempts before they reach the protected system.

<p align="center">
  <img src="../Images/Screenshot%202026-06-03%20224745.png" width="650" alt="Network Traffic Filtering">
</p>

---

## 4. Security Operations Center - SOC

A **Security Operations Center (SOC)** is a team of IT security professionals responsible for monitoring, preventing, detecting, investigating, and responding to threats inside a company's network and systems.

SOC analysts investigate:

- Vulnerabilities.
- Policy violations.
- Unauthorized activity.
- Network intrusions.
- Suspicious login attempts.
- Unknown IP addresses.
- Malware alerts.

---

## 5. Threat Intelligence

Threat Intelligence is the process of collecting and analyzing information about real or potential cyber threats.

It helps organizations understand:

- Who the attackers are.
- What they want.
- How they attack.
- Which systems may be targeted.
- How to prepare a better defense.

Threat intelligence data can come from:

- Network logs.
- Public sources.
- Forums.
- Security reports.
- Previous attacks.

The goal is to build a **threat-informed defense**.

---

## 6. Digital Forensics and Incident Response - DFIR

**DFIR** stands for:

- Digital Forensics
- Incident Response

Digital Forensics focuses on investigating digital evidence after an attack.

It can include analyzing:

- File systems.
- Deleted files.
- System memory.
- System logs.
- Network logs.
- Installed programs.
- Evidence left by attackers.

---

## 7. Incident Response Process

Incident Response is the organized method used to handle cyber incidents.

Its goal is to:

- Reduce damage.
- Stop the attack.
- Remove the threat.
- Recover systems quickly.
- Learn from the incident.

The four main phases are:

1. **Preparation**
   - Train the team and prepare tools, policies, and procedures.

2. **Detection and Analysis**
   - Detect the incident and understand how serious it is.

3. **Containment, Eradication, and Recovery**
   - Stop the incident from spreading, remove the threat, and restore systems.

4. **Post-Incident Activity**
   - Write reports, share lessons learned, and improve defenses.

<p align="center">
  <img src="../Images/Screenshot%202026-06-03%20224752.png" width="800" alt="Incident Response Process">
</p>

---

## 8. Malware Analysis

Malware means **malicious software**.

Common malware types include:

- **Virus**
  - Malicious code that spreads and can modify, delete, or damage files.

- **Trojan Horse**
  - A program that looks useful but hides malicious behavior.

- **Ransomware**
  - Malware that encrypts files and demands payment to restore access.

<p align="center">
  <img src="../Images/Screenshot%202026-06-03%20224800.png" width="750" alt="Malware Analysis">
</p>

---

## 9. Static vs Dynamic Malware Analysis

### Static Analysis

Static malware analysis means analyzing malware **without running it**.

It may include checking:

- File structure.
- Code.
- Strings.
- Metadata.
- Assembly instructions.

### Dynamic Analysis

Dynamic malware analysis means running malware in a **controlled environment**, such as a sandbox.

It helps analysts observe:

- What the malware does.
- What files it creates.
- What network connections it makes.
- What processes it starts.
- How it behaves while running.

---

## 10. SIEM

A **Security Information and Event Management - SIEM** system collects security information from different sources and displays it in one central platform.

A SIEM collects:

- Logs.
- Alerts.
- Events.
- Artifacts.
- Security information.

It helps SOC analysts perform near real-time monitoring and investigation.

<p align="center">
  <img src="../Images/Screenshot%202026-06-03%20224809.png" width="750" alt="SIEM Alerts Dashboard">
</p>

---

## 11. Practical SOC Example

Imagine you are a SOC analyst protecting a bank.

The SIEM may show alerts such as:

- A user failed login many times.
- A user logged in from a new location.
- A connection came from an unknown IP address.
- A suspicious file was executed.
- A login happened at an unusual time.

Not every alert is malicious. The analyst must investigate and decide whether the alert is normal or dangerous.

For example:

- Multiple failed logins may happen because a user forgot their password.
- A new IP address may be normal if the user is traveling.
- A file named `image.jpg.exe` is suspicious because it looks like an image but is actually an executable file.

---

## 12. Important Terms

| Term | Meaning |
|---|---|
| Defensive Security | Protecting systems by preventing, detecting, and responding to attacks |
| Blue Team | The team responsible for defending systems and networks |
| Firewall | A tool that filters incoming and outgoing network traffic |
| IPS | A tool that detects and blocks intrusion attempts |
| SOC | A team that monitors and responds to cyber threats |
| SIEM | A platform that collects logs, alerts, events, and security data |
| Threat Intelligence | Information about attackers, threats, and attack methods |
| DFIR | Digital Forensics and Incident Response |
| Static Analysis | Malware analysis without executing the malware |
| Dynamic Analysis | Malware analysis by running malware in a controlled sandbox |

---

## 13. Key Takeaways

- Defensive Security protects systems from cyber threats.
- Blue Teams focus on defense.
- SOC teams monitor, investigate, and respond to alerts.
- SIEM tools collect logs and generate security alerts.
- Firewalls and IPS tools help prevent attacks.
- Threat Intelligence helps organizations understand attackers.
- DFIR helps investigate incidents and recover from attacks.
- Malware Analysis helps understand malicious software.
- Static Analysis does not run malware.
- Dynamic Analysis runs malware safely in a controlled environment.
