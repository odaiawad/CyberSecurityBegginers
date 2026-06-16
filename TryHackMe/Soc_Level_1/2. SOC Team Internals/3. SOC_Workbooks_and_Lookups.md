# SOC Workbooks & Alert Triage — Knowledge Base

> **Category:** Blue Team / SOC Operations | **Level:** Beginner–Intermediate | **Source:** TryHackMe — SOC L1 Series

---

## Overview

When a Security Operations Center (SOC) analyst receives an alert, their job isn't just to react — it's to *investigate with context*. This means understanding **who** triggered the alert, **what system** was involved, **where** the traffic came from, and **whether the behavior is expected**. SOC Workbooks (also called playbooks or runbooks) formalize this process so that even junior analysts can triage alerts consistently and thoroughly.

---

## Why It Matters

- Alerts without context lead to **missed threats** or **false escalations**
- Junior analysts (L1) need structured guidance to avoid skipping critical steps
- Inconsistent triage creates blind spots that attackers exploit
- Well-built workbooks reduce mean time to detect (MTTD) and respond (MTTR)
- Identity and asset context transforms raw log data into actionable intelligence

---

## Key Concepts

### 1. Identity Inventory
A centralized catalogue of every user account, service account, and their associated metadata — including roles, departments, working hours, and access privileges.

**Why it matters:** When investigating a suspicious login or file access, knowing *who the user is* and *what they normally do* helps determine if the activity is expected.

**Common Sources:**

| Source | Examples | Notes |
|--------|----------|-------|
| Active Directory (AD) | On-prem AD, Microsoft Entra ID | Most common in enterprise environments |
| SSO Providers | Okta, Google Workspace | Cloud-based identity management |
| HR Systems | BambooHR, SAP, HiBob | Rich employee data but limited to humans only |
| Custom Solutions | CSV/Excel sheets | Simple but often outdated and unstructured |

---

### 2. Asset Inventory
A registry of all computing resources (servers, workstations, endpoints) in the organization's environment. Think of it as a *map of machines*.

**Why it matters:** Knowing what a server does (e.g., "stores financial records") immediately tells you whether access to it should be rare or routine.

**Common Sources:**

| Source | Examples | Notes |
|--------|----------|-------|
| Active Directory | On-prem AD, Entra ID | Tracks domain-joined computers |
| SIEM / EDR | Elastic, CrowdStrike | Agents report host metadata automatically |
| MDM Solutions | Microsoft Intune, Jamf | Purpose-built for managing endpoints |
| Custom Solutions | CSV/Excel | Flexible but requires manual upkeep |

---

### 3. Network Diagrams
Visual representations of the organization's network — showing subnets, zones, services, firewall boundaries, and how systems interconnect.

**Why it matters:** Without a network map, an IP address is just a number. With one, you can reconstruct attack paths, identify lateral movement, and understand what's normal traffic vs. anomalous scanning.

**Typical network zones you'll see:**
- **DMZ (Demilitarized Zone):** Hosts public-facing services (web, VPN, email)
- **Office Subnet:** Internal workstations and employee devices
- **Server/Database Subnet:** Sensitive backend systems
- **VPN Subnet:** IP range assigned to remote users after authentication

---

### 4. SOC Workbooks
A structured, step-by-step investigation guide tailored to a specific alert type. Created by senior analysts (L2/L3) for use by L1 analysts during triage.

**Anatomy of a typical workbook:**

```
[Alert Received]
       ↓
  ENRICHMENT STAGE
  - Identify the user (Identity Inventory)
  - Geolocate the IP (Threat Intelligence)
  - Check anonymization (VPN/Tor detection)
       ↓
  INVESTIGATION STAGE
  - Query SIEM logs for post-login actions
  - Check if IP is flagged as malicious
  - Verify login location vs. expected location
  - Review login time vs. user's normal pattern
       ↓
  ESCALATION STAGE
  - Contact the user if behavior is ambiguous
  - Escalate to L2 with full report if confirmed suspicious
  - Close as False Positive if all checks pass
```

---

## Important Terms

| Term | Definition |
|------|-----------|
| **Alert Triage** | The process of evaluating an alert to determine if it's a real threat or a false positive |
| **SOC Workbook** | A documented, repeatable investigation procedure for a specific alert type |
| **Identity Inventory** | A database of all user and service accounts and their attributes |
| **Asset Inventory** | A registry of all IT assets (servers, endpoints) and their purposes |
| **Enrichment** | Gathering contextual data (user info, IP reputation, location) to understand an alert |
| **Active Directory (AD)** | Microsoft's directory service used to manage users, computers, and policies on a network |
| **SIEM** | Security Information and Event Management — aggregates and analyzes logs centrally |
| **EDR** | Endpoint Detection and Response — monitors endpoints for suspicious behavior |
| **DMZ** | Demilitarized zone — a network buffer between the public internet and internal systems |
| **VPN** | Virtual Private Network — encrypted tunnel for secure remote access |
| **MDM** | Mobile/endpoint Device Management — manages and inventories corporate devices |
| **False Positive (FP)** | An alert that fires but represents legitimate, expected behavior |
| **True Positive (TP)** | A genuine security incident correctly identified by an alert |
| **Escalation** | Passing an alert to a higher-tier analyst (L2/L3) for deeper investigation |
| **SOAR** | Security Orchestration, Automation, and Response — automated version of workbooks |
| **Firewall** | Network security device that filters traffic based on defined rules |
| **IPS** | Intrusion Prevention System — actively blocks detected intrusion attempts |

---

## Process / Methodology

### Unusual Login Alert — Workbook Flow

```
Receive Alert
     │
     ▼
[ENRICHMENT STAGE]
     │
     ├─► Use BambooHR (or HR System) to find user's expected location/role
     ├─► Query Threat Intelligence for login IP reputation
     └─► Check anonymization services (Is the IP a VPN/Tor exit node?)
     │
     ▼
[INVESTIGATION STAGE]
     │
     ├─► Is the login IP confirmed malicious?
     │       ├─ YES ──────────────────────────────► Escalation Stage
     │       └─ NO
     │              ▼
     │        Use SIEM (e.g., Splunk) to list post-login user actions
     │              ▼
     │        Any suspicious actions? (e.g., MFA reset, mass download)
     │              ├─ YES ──────────────────────────► Escalation Stage
     │              └─ NO
     │                     ▼
     │               Run 90-day login history (Login Timeline dashboard)
     │                     ▼
     │               Login from VPN or atypical location?
     │                     ├─ YES ──────────────────► [See below]
     │                     └─ NO
     │                            ▼
     │                     Login time atypical for the user?
     │                            ├─ YES ──────────► Contact user → Escalate if needed
     │                            └─ NO ───────────► Close as False Positive
     ▼
[ESCALATION STAGE]
     │
     ├─► Contact the user, evaluate response
     ├─► Write alert report
     └─► Escalate to L2 analyst with full findings
```

---

## Real-World Examples

### Scenario 1 — File Sharing Investigation
> *Alert: G.Baker logged into HQ-FINFS-02 and shared "Financial Report US 2024.xlsx" with R.Lund.*

**Investigation steps:**
1. Check identity inventory → G.Baker is a Finance Manager; R.Lund is a US Financial Adviser
2. Check asset inventory → HQ-FINFS-02 stores financial records
3. Verdict: Both users have roles that justify this access → **False Positive / Expected Behavior**

---

### Scenario 2 — Suspicious Network Scanning
> *Alert chain: External IP brute-forces VPN → gets internal IP → scans internal subnets*

**Investigation steps:**
1. Look up TCP/10443 in network diagram → it maps to the VPN gateway
2. Check subnet of assigned internal IP (10.10.0.53) → VPN subnet
3. Observe scanning of 172.16.15.0/24 (Database Subnet) and 172.16.23.0/24 (Office Subnet)
4. Verdict: Classic post-VPN-compromise lateral movement → **True Positive / Escalate**

---

## Practical Notes

- **Always use workbooks in sequence** — enrichment → investigation → escalation; skipping enrichment leads to uninformed verdicts
- **Identity inventory ≠ HR records** — AD may have stale accounts; cross-reference HR systems for accuracy
- **Network diagrams go stale** — push your team to update them whenever infrastructure changes
- **BambooHR and similar HR tools** are the go-to for enriching user identity (expected location, work schedule, department)
- **Splunk** is commonly used as the SIEM for querying login timelines and post-login activity
- **90-day login history** is a standard baseline window to identify behavioral anomalies
- **Contact the user** before escalating in ambiguous cases — sometimes a VPN login from a new country is just a business trip

---

## Interview Notes

- Be ready to explain the difference between **L1 and L2 analyst roles** — L1 follows workbooks; L2 performs deeper, unstructured investigation
- Know what **enrichment** means: adding context to raw alert data using TI, identity, and asset lookups
- Understand why **false positives matter** — excessive FPs cause alert fatigue, leading analysts to miss real threats
- Be able to describe how a **network diagram helps during a lateral movement investigation**
- Explain the three stages of alert triage: **Enrichment → Investigation → Escalation**

---

## Exam Notes

- SOC Workbook = Playbook = Runbook = Workflow (all mean the same thing in this context)
- **L1 analysts** are the primary users of workbooks
- **Enrichment** = gathering context (TI lookups, identity/asset lookups)
- **BambooHR** is an HR system used for identity enrichment
- **Splunk** is used for SIEM log investigation (login timelines, post-login actions)
- A **DMZ** sits between the internet and internal network — it hosts public-facing services
- **SOAR** is the automated, code-driven evolution of manual workbooks

---

## Mind Map

```
                    SOC ALERT TRIAGE
                          │
          ┌───────────────┼───────────────┐
          │               │               │
    CONTEXT TOOLS    WORKBOOKS      NETWORK CONTEXT
          │               │               │
   ┌──────┴──────┐   ┌────┴────┐    ┌────┴────┐
Identity    Asset   Enrichment  Investigation  Diagrams
Inventory  Inventory    │           │           │
   │           │    TI Lookup   SIEM Logs   Subnets
   │           │    HR Lookup   Log Review  Zones
  AD/HR       AD/     Geo-IP    Timeline    Services
  Okta       EDR/    Anon-IP    Actions     Firewalls
  SSO         MDM    Check      Verdict
```

---

## Cheat Sheet

```
ENRICHMENT CHECKLIST
□ Who is the user? (BambooHR / AD / Okta)
□ What is their expected location / working hours?
□ Is the login IP malicious? (Threat Intelligence)
□ Is the IP an anonymizer? (VPN/Tor detection service)

INVESTIGATION CHECKLIST
□ Is the IP flagged malicious? → YES = Escalate immediately
□ What did the user do after logging in? (SIEM: Splunk)
□ Any suspicious post-login actions? (MFA reset, mass download) → YES = Escalate
□ 90-day login history — is this location/time typical?
□ VPN or atypical location? → YES = Dig deeper
□ Atypical login time? → YES = Contact user

ESCALATION CHECKLIST
□ Contact user → document response
□ Write formal alert report
□ Escalate to L2 with full findings and verdict
□ Or close as False Positive with documented reasoning

VERDICT CRITERIA
✅ False Positive  = Expected user + expected location + expected time + no suspicious actions
⚠️  Needs Review   = Ambiguous — contact user
🚨 True Positive  = Malicious IP OR suspicious post-login actions OR user denies activity
```

---

## Key Takeaways

1. **Context is everything** — an alert without identity/asset/network context is nearly impossible to triage accurately
2. **Workbooks standardize quality** — they ensure junior analysts follow the same rigorous process as seniors
3. **Three-stage structure works** — Enrich → Investigate → Escalate prevents premature or uninformed verdicts
4. **Network diagrams map the battlefield** — they're essential for understanding lateral movement and attack paths
5. **Close FPs with documented reasoning** — never just dismiss an alert; document why it's benign
6. **SOAR extends workbooks** — automation can handle repetitive enrichment steps, freeing analysts for higher-level thinking

---

## Related Topics

- [SOC L1 Alert Triage](https://tryhackme.com/room/socl1alerttriage)
- [SOC L1 Alert Reporting](https://tryhackme.com/room/socl1alertreporting)
- SOAR Playbook Design
- Threat Intelligence Enrichment
- SIEM Log Analysis (Splunk / Elastic)
- Active Directory Fundamentals
- Network Security Architecture
- Incident Response Lifecycle

---

## What I Learned

- **Workbooks are not optional hand-holding** — they're a professional standard that ensures consistent, high-quality triage regardless of analyst experience level
- **Identity and asset inventory are the first tools to reach for**, not the last — enrichment before investigation saves time and prevents wrong verdicts
- **Network diagrams bridge the gap between raw IPs and meaningful context** — they turn a confusing chain of firewall logs into a clear attack story
- **The False Positive / True Positive decision must be evidence-based** — never make a verdict before completing the enrichment and investigation stages
- **Building workbooks is a core L1 skill** — understanding how to decompose an investigation into modular, logical steps is what separates reactive analysts from structured ones

---

*Last Updated: June 2026 | Author: Personal Knowledge Base | Platform: TryHackMe SOC L1 Path*
