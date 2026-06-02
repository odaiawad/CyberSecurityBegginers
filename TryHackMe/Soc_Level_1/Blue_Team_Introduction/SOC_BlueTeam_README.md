<div align="center">

```
███████╗ ██████╗  ██████╗    ██████╗ ██╗     ██╗   ██╗███████╗
██╔════╝██╔═══██╗██╔════╝    ██╔══██╗██║     ██║   ██║██╔════╝
███████╗██║   ██║██║         ██████╔╝██║     ██║   ██║█████╗  
╚════██║██║   ██║██║         ██╔══██╗██║     ██║   ██║██╔══╝  
███████║╚██████╔╝╚██████╗    ██████╔╝███████╗╚██████╔╝███████╗
╚══════╝ ╚═════╝  ╚═════╝    ╚═════╝ ╚══════╝ ╚═════╝ ╚══════╝
          T E A M    —    D E F E N S I V E    O P S
```

<img src="https://img.shields.io/badge/TryHackMe-SOC%20Role%20in%20Blue%20Team-red?style=for-the-badge&logo=tryhackme&logoColor=white" />
<img src="https://img.shields.io/badge/Level-Beginner-brightgreen?style=for-the-badge" />
<img src="https://img.shields.io/badge/Domain-Cyber%20Defense-blue?style=for-the-badge&logo=shield&logoColor=white" />
<img src="https://img.shields.io/badge/Role-SOC%20Analyst-orange?style=for-the-badge" />

<br/>

> 🛡️ **A comprehensive summary of the SOC Role in Blue Team room on TryHackMe**  
> *Organizational structure, defensive roles, and career paths in Cyber Security*

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Security Hierarchy](#-security-hierarchy--organizational-priorities)
- [The Blue Team Ecosystem](#-the-blue-team-ecosystem)
- [SOC Structure](#-security-operations-center-soc)
- [CIRT — The Firefighters](#-cyber-incident-response-team-cirt)
- [Specialized Roles](#-specialized-defensive-roles)
- [SOC Career Path](#-career-development--soc-path)
- [Internal SOC vs MSSP](#-internal-soc-vs-mssp)
- [Pro Tips for Growth](#-pro-tips-for-professional-growth)
- [Key Takeaways](#-key-takeaways)

---

## 🔭 Overview

Cyber security strategies are **not universal** — they are shaped by the specific business objectives and risk profile of each organization. This room introduces how security teams are structured, what defensive roles exist, and how to navigate a career path starting from the SOC.

```
CEO → CISO → Department Managers → SOC Analysts / Specialists
```

---

## 🏢 Security Hierarchy & Organizational Priorities

Different industries prioritize different security goals:

| 🏭 Industry | 🎯 Security Priority |
|-------------|----------------------|
| ⚖️ Law Firms | Privacy of legal documentation |
| 🏗️ Manufacturing / Factories | Availability & uptime of production lines |
| 🏥 Healthcare / Hospitals | Patient safety |

### Leadership Structure

```
┌─────────────────────────────────────────────────────────┐
│  👔 CEO — Global business objectives                    │
│     └── 🔒 CISO — Bridges business needs & security    │
│              └── 👥 Department Managers                 │
│                       └── 🖥️  SOC Analysts / Teams      │
└─────────────────────────────────────────────────────────┘
```

> 💡 The **CISO** (Chief Information Security Officer) is appointed by the CEO to translate business objectives into security strategies and oversee specialized security departments.

---

## 🛡️ The Blue Team Ecosystem

The **Blue Team** is the defensive backbone of any security organization. It operates through **constant monitoring** and **rapid response** to active threats.

```
📊 Team Size Range: 3 to 50+ members (depending on org scale)
```

### Core Defensive Units

```
🔵 BLUE TEAM
├── 🖥️  Security Operations Center (SOC)
├── 🚒  Cyber Incident Response Team (CIRT / CSIRT / CERT)
└── 🔬  Specialized Defensive Roles
```

---

## 🖥️ Security Operations Center (SOC)

The SOC is the **central hub** and **first line of defense**. It handles alert triage, IT cooperation, and detection rule development.

### SOC Roles & Responsibilities

| Role | Level | Responsibilities |
|------|-------|-----------------|
| **L1 Analyst** | 🟢 Junior | Initial alert triage — escalates complex cases to L2 |
| **L2 Analyst** | 🟡 Mid | Deeper investigation into advanced attacks |
| **SOC Engineer** | 🔵 Specialist | Configuration & maintenance of EDR, SIEM tools |
| **SOC Manager** | 🔴 Leadership | Oversees team operations and performance |

```
Alert Flow:
[Incoming Alert] → L1 Triage → [Complex?] → L2 Investigation → Resolution
                                    ↓ No
                                Quick Close
```

---

## 🚒 Cyber Incident Response Team (CIRT)

CIRT (also known as **CSIRT** or **CERT**) acts as the "firefighters" for critical incidents that **exceed SOC capacity**.

> 💪 CIRT teams handle breaches with broad knowledge and **without heavy reliance on automated tools**.

### Real-World CIRT Examples

```
🌏  JPCERT      ─── Nation-wide breach response in Japan
🌐  Mandiant    ─── Private-sector global incident response
☁️  AWS CIRT    ─── Specialized AWS customer incident investigation
```

---

## 🔬 Specialized Defensive Roles

In larger organizations, niche security roles emerge to address advanced threats:

| 🔍 Role | 📌 Focus Area |
|---------|--------------|
| **Digital Forensics Analyst** | Deep-dive disk & memory investigations |
| **Threat Intelligence Analyst** | Research on emerging threat groups |
| **AppSec Engineer** | Security across the software development lifecycle |
| **AI Researcher** | Intersection of AI threats & defensive measures |

---

## 🎯 Career Development & SOC Path

> 🚀 The **SOC L1 Analyst** role is the most common starting point for a cybersecurity career.

It provides:
- ✅ Broad awareness of the security landscape
- ✅ Real-world exposure to live attacks
- ✅ Foundation for specialization in any direction

---

## ⚔️ Internal SOC vs MSSP

| Feature | 🏦 Internal SOC | 🏢 MSSP |
|---------|----------------|---------|
| **Scope** | Protecting ONE organization (e.g., a bank) | Protecting **dozens** of diverse customers |
| **Pace** | Generally calm, less time pressure | High-pressure — shifts start with queued alerts |
| **Tools** | Deep mastery of a **limited** toolset | **Wide variety** of tools across clients |
| **Incidents** | Fewer major attacks, deeper context | **Frequent** attacks — rapid learning environment |
| **Best For** | Depth & specialization | Speed & breadth |

---

## 📈 Pro Tips for Professional Growth

To advance from **L1 → L2** or into **CIRT / Management**:

```
┌──────────────────────────────────────────────────────┐
│                                                      │
│  🔍  Analyze EVERY alert — treat each as a lesson   │
│                                                      │
│  🧠  Adopt an attacker's mindset (think offensive)  │
│                                                      │
│  ✔️   Rigorous verification — never take data at     │
│       face value                                     │
│                                                      │
│  🔥  Seek involvement in MAJOR incidents for        │
│       high-stakes real experience                    │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 💡 Key Takeaways

```
1. 🏢 Security priorities differ by industry — context always matters
2. 🔗 The CISO bridges business objectives with security implementation
3. 🛡️ Blue Team = SOC + CIRT + Specialized Roles
4. 🖥️  SOC L1 is the ideal entry point into cybersecurity
5. 🚀 MSSP = fast growth; Internal SOC = deep expertise
6. 🧠 Thinking like an attacker makes you a better defender
```

---

## 🔗 Resources

| Resource | Link |
|----------|------|
| 🎓 TryHackMe Room | [SOC Role in Blue Team](https://tryhackme.com/room/socroleinblueteam) |
| 📖 TryHackMe Platform | [tryhackme.com](https://tryhackme.com) |

---

<div align="center">

**⭐ If this helped you — star the repo and share it with fellow blue teamers! ⭐**

<br/>

![Blue Team](https://img.shields.io/badge/Defend-Always-blue?style=flat-square&logo=shield)
![SOC](https://img.shields.io/badge/SOC-Ready-green?style=flat-square)
![TryHackMe](https://img.shields.io/badge/TryHackMe-Learning-red?style=flat-square&logo=tryhackme)

<br/>

*Made with 🛡️ for the cybersecurity community*

</div>
