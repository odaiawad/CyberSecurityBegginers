<div align="center">

```
███████╗ ██████╗  ██████╗    ██████╗ ██╗     ██╗   ██╗███████╗
██╔════╝██╔═══██╗██╔════╝    ██╔══██╗██║     ██║   ██║██╔════╝
███████╗██║   ██║██║         ██████╔╝██║     ██║   ██║█████╗  
╚════██║██║   ██║██║         ██╔══██╗██║     ██║   ██║██╔══╝  
███████║╚██████╔╝╚██████╗    ██████╔╝███████╗╚██████╔╝███████╗
╚══════╝ ╚═════╝  ╚═════╝    ╚═════╝ ╚══════╝ ╚═════╝ ╚══════╝
             T E A M  —  D E F E N S I V E   O P S
```

<img src="https://img.shields.io/badge/TryHackMe-SOC%20Role%20in%20Blue%20Team-red?style=for-the-badge&logo=tryhackme&logoColor=white" />
<img src="https://img.shields.io/badge/Level-Easy-brightgreen?style=for-the-badge" />
<img src="https://img.shields.io/badge/Duration-30%20min-blue?style=for-the-badge&logo=clockify&logoColor=white" />
<img src="https://img.shields.io/badge/Students-140%2C935-orange?style=for-the-badge" />

<br/>

> 🛡️ **ملخص شامل لـ Room: SOC Role in Blue Team على TryHackMe**  
> *الهيكل التنظيمي، الأدوار الدفاعية، ومسارات الكاريير في الأمن السيبراني*

</div>

---

## 📋 Table of Contents

- [Learning Objectives](#-learning-objectives)
- [Prerequisites](#-prerequisites)
- [Security Hierarchy](#-security-hierarchy)
- [Security Departments](#-security-departments)
- [The Blue Team](#-meet-the-blue-team)
- [SOC Structure](#-security-operations-center-soc)
- [CIRT — The Firefighters](#-cyber-incident-response-team-cirt)
- [Specialized Roles](#-specialized-defensive-roles)
- [SOC Career Path](#-advancing-soc-career)
- [Internal SOC vs MSSP](#-internal-soc-vs-mssp)
- [Next Steps & Tips](#-next-steps--tips)
- [Room Tasks Summary](#-room-tasks-summary)

---

## 🎯 Learning Objectives

- Understand the concept and purpose of the **Blue Team**
- Explore the **place of the SOC** within the company structure
- Find out about your **career path** as a SOC L1 analyst

---

## ✅ Prerequisites

Before starting this room, complete:
- 🔗 [Junior Security Analyst Intro](https://tryhackme.com/room/jrsecanalystintrouxo)
- 🔗 [SOC Roles and Processes](https://tryhackme.com/room/socfundamentals)

---

## 🏢 Security Hierarchy

Cyber security priorities differ for every company:

| 🏭 Industry | 🎯 Security Priority |
|-------------|----------------------|
| ⚖️ Law Firms | Privacy of legal documents |
| 🏗️ Factories / Manufacturing | Availability of production lines |
| 🏥 Hospitals / Healthcare | Patient safety |

### Leadership Chain

```
┌────────────────────────────────────────────────────────┐
│  👔 CEO — Focuses on global business objectives        │
│     └── 🔒 CISO — Knows business needs, creates       │
│              suitable security departments             │
│              └── 👥 Department Managers               │
│                       └── 🖥️  Technical Employees     │
│                           (e.g. SOC Analysts)         │
└────────────────────────────────────────────────────────┘
```

> 💡 The **CISO** (Chief Information Security Officer) bridges business needs with security implementation — appointed by the CEO to oversee all security departments.

---

## 🏛️ Security Departments

| 🎯 Team | 🔍 Focus |
|---------|---------|
| 🔴 **Red Team** | Offensive security, pentesters & ethical hackers |
| 📋 **GRC Team** | Policies & compliance (e.g. PCI DSS) |
| 🔵 **Blue Team** | Defensive security — SOC analysts, engineers, incident responders |

> 📝 *In tiny companies, the IT department handles security. Small-medium companies may have one generic "Information Security" team. Larger companies have a CISO overseeing multiple specialized teams.*

---

## 🛡️ Meet the Blue Team

The **Blue Team** is about **defensive security** — constantly monitoring for attacks and responding quickly.

```
📊 Typical Team Size: 3 to 50 members (depends on company size & sector)
```

### Blue Team Sub-departments

```
🔵 BLUE TEAM
├── 🖥️  Security Operations Center (SOC)
├── 🚒  Cyber Incident Response Team (CIRT / CSIRT / CERT)
└── 🔬  Specialized Defensive Roles
```

---

## 🖥️ Security Operations Center (SOC)

The SOC is the **central hub** — the **first line of defense**. They work with various alerts and handle most attacks.

### SOC Roles

| Role | Description |
|------|-------------|
| 🟢 **L1 Analyst** | Junior members — triage alerts and pass complex cases to L2 |
| 🟡 **L2 Analyst** | Experienced members — investigate more advanced attacks |
| 🔵 **Engineer** | Experts in configuring security tools like **EDR** or **SIEM** |
| 🔴 **Manager** | Manages the whole SOC team |

```
Alert Flow:
[Incoming Alert] → L1 Triage ──→ [Simple?] → Close / Document
                                      │
                                   [Complex?]
                                      ↓
                                 L2 Investigation → Resolution
```

---

## 🚒 Cyber Incident Response Team (CIRT)

When SOC expertise is not enough or **an incident goes out of control**, you call the "firefighters" — CIRT.

> 💪 CIRT members handle breaches **without depending on tools like EDR or SIEM**. They require broad threat knowledge and are highly specialized.

### Real-World CIRT Examples

| Organization | Description |
|---|---|
| 🌏 [JPCERT](https://www.jpcert.or.jp/english) | Japan's CERT — handles nation-wide breaches |
| 🌐 [Mandiant](https://www.mandiant.com) | Private team responding to global cyber incidents |
| ☁️ [AWS CIRT](https://aws.amazon.com/security-incident-response) | Investigates security incidents of AWS customers |

---

## 🔬 Specialized Defensive Roles

Large companies, tech startups, and government agencies often require **narrow, highly specialized** roles — exciting but requiring deep expertise:

| 🔍 Role | 📌 Focus |
|---------|---------|
| 🕵️ **Digital Forensics Analyst** | Uncover hidden threats in disk and memory |
| 📡 **Threat Intelligence Analyst** | Gather data about emerging threat groups |
| 🧑‍💻 **AppSec Engineer** | Maintain a secure software development lifecycle |
| 🤖 **AI Researcher** | Study AI threats and how to defend against them |

---

## 🚀 Advancing SOC Career

### SOC Path — Step by Step

```
Step 1 ─── Gain core SOC skills & practice them
           └─ Related skills: red teaming, general IT

Step 2 ─── Be proactive!
           └─ CTFs, cyber news, SAL1 certification

Step 3 ─── Prepare & apply for jobs
           └─ Learn diff between Internal SOC vs MSSP

Step 4 ─── Advance to senior roles
           └─ L2, Engineer, Manager, or CIRT
```

> 🎓 Consider the [**SAL1 Certification**](https://tryhackme.com/certification/security-analyst-level-1) to boost your employability!

---

## ⚔️ Internal SOC vs MSSP

**MSSP** = Managed Security Services Provider — a company that delivers outsourced SOC services to clients.

| Feature | 🏦 Internal SOC | 🏢 MSSP |
|---------|----------------|---------|
| **Scenario** | Work in a bank's SOC team, protect only the bank's systems | Work for a global MSSP protecting 60 customers in Europe |
| **Working Pace** | Calm shifts, less time pressure | Shift starts with a queue of urgent alerts |
| **Security Tools** | Few tools, but need to know them **very well** | Work with 60+ diverse security tools & platforms |
| **Incident Practice** | Saw ~2 major attacks last year, deeper focus | Every week: attacks & breaches — rapid learning |

> 💡 *Apply for ANY open SOC position as your first job — both paths lead to great careers!*

---

## 📈 Next Steps & Tips

After L1, your most natural next step is **SOC L2**, but you're free to choose any direction:

```
L1 Analyst ──┬──→ L2 Analyst
             ├──→ SOC Engineer (if you love tools/config)
             ├──→ CIRT Member (if you love critical incidents)
             └──→ Manager → CISO (if leadership appeals to you)
```

### 4 Tips for Career Growth

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  🔍  Learn from EVERY alert — treat each as a lesson    │
│                                                          │
│  🧠  Think like an attacker to better defend            │
│                                                          │
│  ✔️   Verify everything — never trust blindly            │
│                                                          │
│  🔥  Get involved in incidents — gain real experience   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 📝 Room Tasks Summary

| Task | Title | Key Question |
|------|-------|-------------|
| 1️⃣ | Introduction | What is the SOC L1 role? |
| 2️⃣ | Security Hierarchy | Which senior role makes key security decisions? → **CISO** |
| 3️⃣ | Meet the Blue Team | Which dept handles urgent incidents? → **CIRT** |
| 4️⃣ | Advancing SOC Career | What company provides outsourced SOC? → **MSSP** |
| 5️⃣ | Final Challenge | Drag & drop roles to incidents as a CISO |
| 6️⃣ | Conclusion | Next Rooms: Humans & Systems as Attack Vectors |

---

## 🔗 Resources & Next Rooms

| 📌 Resource | 🔗 Link |
|-------------|---------|
| 🎓 This Room | [SOC Role in Blue Team](https://tryhackme.com/room/socroleinblueteam) |
| 📖 Prerequisite | [Junior Security Analyst Intro](https://tryhackme.com/room/jrsecanalystintrouxo) |
| 📖 Prerequisite | [SOC Fundamentals](https://tryhackme.com/room/socfundamentals) |
| ➡️ Next Room | [Humans as Attack Vectors](https://tryhackme.com/room/humansattackvectors) |
| ➡️ Next Room | [Systems as Attack Vectors](https://tryhackme.com/room/systemsattackvectors) |
| 🏅 Certification | [SAL1 — Security Analyst Level 1](https://tryhackme.com/certification/security-analyst-level-1) |

---

<div align="center">

**⭐ إذا استفدت من هذا الملخص — اعطه نجمة وشاركه مع مجتمع الأمن السيبراني! ⭐**

<br/>

![Blue Team](https://img.shields.io/badge/Blue_Team-Defend_Always-blue?style=flat-square)
![SOC](https://img.shields.io/badge/SOC-L1_Ready-green?style=flat-square)
![TryHackMe](https://img.shields.io/badge/TryHackMe-Room_Complete-red?style=flat-square&logo=tryhackme)

<br/>

*Made with 🛡️ for the cybersecurity community*

</div>
