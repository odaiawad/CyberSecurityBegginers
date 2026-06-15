# SOC L1 — Alert Reporting, Escalation & Communication

## Overview

Once an L1 analyst triages an alert, the job isn't over. Depending on severity and complexity, analysts must **document their findings**, **escalate to senior analysts**, and **communicate** with other teams. This note covers those three pillars of SOC operations.

---

## Why It Matters

Most security incidents go unresolved — not because analysts lack skill, but because of poor documentation, missed escalations, or miscommunication. L1 analysts are the first line of defense, and how they handle alerts downstream determines whether a threat gets neutralized or ignored.

---

## Key Concepts

### 1. The Alert Funnel

Alerts flow through a tiered system:

```
SIEM / EDR / Ticket Platform
        ↓
   L1 Analyst Triage
        ↓
  False Positive → Closed
  True Positive  → Handled at L1 OR Escalated to L2
        ↓
   L2 Analyst → Remediation / Incident Response
```

### 2. Alert Reporting

Writing a structured report before closing or escalating an alert. It preserves investigation context and helps L2 analysts avoid starting from scratch.

**Why document at all?**
- SIEM raw logs are retained for 3–12 months, but alert records are kept indefinitely
- Reports force analysts to validate their own understanding
- Provides a paper trail for audits and post-incident reviews

**The 5 Ws Framework:**

| W | Question to Answer |
|---|---|
| **Who** | Which user, account, or entity was involved? |
| **What** | What action or event sequence occurred? |
| **When** | What were the start and end timestamps? |
| **Where** | Which host, IP address, or domain was involved? |
| **Why** | What is your reasoning behind the final verdict? |

### 3. Alert Escalation

Passing a True Positive alert to an L2 analyst when it exceeds L1 scope or requires deeper action.

**When to escalate:**
- The alert suggests a major cyberattack needing DFIR involvement
- Remediation actions are required (e.g., malware removal, host isolation, password reset)
- External communication is needed (customers, partners, law enforcement)
- You genuinely don't understand the alert — it's always better to ask

**How escalation typically works:**
1. Set alert status to **In Progress**
2. Conduct analysis and write your report
3. Set verdict (e.g., True Positive)
4. Reassign alert to the L2 on shift
5. Notify L2 via chat or in person
6. L2 reviews your report and takes over

### 4. SOC Communication

Communication extends beyond passing tickets. L1 analysts often need to coordinate with IT, HR, management, and even law enforcement.

---

## Important Terms

| Term | Definition |
|------|------------|
| **Alert Triage** | The process of analyzing and classifying incoming alerts |
| **True Positive (TP)** | A real security event or threat confirmed by investigation |
| **False Positive (FP)** | A benign event incorrectly flagged as malicious |
| **Escalation** | Passing an alert to a higher-tier analyst for deeper review |
| **Alert Report** | A structured document summarizing investigation findings |
| **5 Ws** | Who, What, When, Where, Why — a reporting framework |
| **DFIR** | Digital Forensics and Incident Response |
| **SIEM** | Security Information and Event Management platform |
| **EDR** | Endpoint Detection and Response tool |
| **L1 / L2 / L3** | SOC analyst tiers by experience and responsibility |
| **Crisis Communication** | Documented procedures for handling urgent or critical scenarios |
| **Incident Response** | Formal process to contain, eradicate, and recover from a breach |

---

## Process / Methodology

### Standard Alert Handling Flow

```
[Alert Received]
       ↓
[Investigate in SIEM/EDR]
       ↓
[Classify: FP or TP?]
       ↓
   FP → Add comment → Close alert
   TP → Write 5W Report → Decide on escalation
              ↓
    No escalation needed → Resolve at L1
    Escalation needed    → Assign to L2 + Notify
              ↓
         [L2 Takes Over]
              ↓
     Deeper investigation / Incident Response
```

### Writing a Good Alert Comment

A strong alert comment should:
- State **what triggered** the alert
- Describe **what was found** during investigation
- Include **relevant evidence** (log snippets, timestamps, hostnames, IPs)
- Give a **clear verdict** with reasoning (the "Why" W)
- Be readable by someone who has **zero prior context**

---

## Real-World Examples

### Scenario 1 — Phishing Email Alert

An alert fires on an email from `support@microsoft.com`. Investigation reveals:
- The sender domain doesn't match Microsoft's actual infrastructure
- The email contains a credential-harvesting link
- The target is a finance team employee

**Action:** Document with 5 Ws, classify as True Positive, escalate to L2 for user awareness and potential email gateway block.

### Scenario 2 — Sensitive Document Exfiltration

A DLP alert fires showing an internal document was sent to an external address. The 5W report captures the user, timestamp, file name, destination, and verdict.

**Action:** Escalate immediately — this may require HR involvement and legal notification.

### Scenario 3 — Slack Account Compromise

An alert suggests a compromised messaging account. The analyst needs to verify with the affected user.

**Critical rule:** Do NOT contact the user through the potentially compromised platform. Use a **phone call or alternative channel** instead.

---

## Practical Notes

- Always fill in the alert comment **before** changing the status — save your work.
- When in doubt about severity, **ask L2**. It's not a weakness; it's professionalism.
- If SIEM logs are broken or unparseable, **don't skip the alert** — investigate what you can and report the technical issue.
- If you later realize you **misclassified an alert**, report it to L2 immediately. Threat actors can remain dormant for weeks before causing damage.
- During **alert floods**, triage by priority and inform your L2 — don't silently drown.
- If L2 is unreachable during a **critical incident**: call L2 → try L3 → escalate to manager. Know your emergency contacts before you need them.

---

## Interview Notes

- **"Walk me through what you do after triaging an alert."**
  → Classify it (FP/TP), write a structured report using the 5 Ws, decide whether to close, handle at L1, or escalate to L2 based on severity and complexity.

- **"When would you escalate an alert?"**
  → When it requires DFIR, remediation beyond L1 scope, external communication, or when I'm genuinely unsure of the verdict.

- **"How do you communicate during an active incident?"**
  → Follow the team's crisis communication procedures. Use alternative contact channels if primary ones are compromised. Escalate up the chain if senior analysts are unreachable.

- **"What's the purpose of an alert report?"**
  → It preserves investigation context, saves L2 analysis time, supports long-term record keeping, and forces analysts to clearly understand and articulate what happened.

---

## Exam Notes

- **Escalation** = Reassigning a TP alert to L2 for deeper review
- **Reporting** = Formally documenting alert findings
- **5 Ws** = Who, What, When, Where, Why (always include *Why* for verdict reasoning)
- Never contact a user through a **potentially compromised channel**
- SIEM logs: retained **3–12 months**; alert records: kept **indefinitely**
- If unsure → escalate; if you missed something → report it immediately

---

## Mind Map

```
                    SOC L1 Alert Handling
                            |
          ┌─────────────────┼─────────────────┐
          │                 │                 │
      REPORTING         ESCALATION       COMMUNICATION
          │                 │                 │
    ┌─────┴─────┐     ┌─────┴─────┐     ┌─────┴─────┐
    │           │     │           │     │           │
  5 Ws       Purpose When to   How to  Crisis    Cross-dept
Framework   Context  Escalate  Escalate Cases     Contact
    │       for L2       │         │       │
  Who       Records  Major TP  Assign  Alt channels
  What      Skills   Remediation Notify  Escalation
  When      Needed   Unsure    Report  chain
  Where             External   First
  Why               comms
```

---

## Cheat Sheet

```
ESCALATE WHEN:
  ✅ Major attack / DFIR needed
  ✅ Remediation required (isolate, reset, remove)
  ✅ External communication needed
  ✅ You're genuinely unsure

DON'T ESCALATE WHEN:
  ❌ Clear False Positive
  ❌ Simple L1-resolvable True Positive

REPORT TEMPLATE (5 Ws):
  Who:   [User / Account / Entity]
  What:  [Action / Event]
  When:  [Start - End Timestamps]
  Where: [Host / IP / Domain]
  Why:   [Your Verdict + Reasoning]

COMMUNICATION RULES:
  🔴 Compromised channel? → Use phone/alternative
  🔴 L2 MIA + critical alert? → L2 → L3 → Manager
  🔴 Missed an attack? → Report to L2 ASAP
  🔴 SIEM broken? → Investigate what you can, report issue
  🔴 Alert flood? → Prioritize + inform L2

ESCALATION STEPS:
  1. Set status → In Progress
  2. Investigate + write 5W report
  3. Set verdict (TP/FP)
  4. Reassign to L2 on shift
  5. Ping L2 (chat or in person)
```

---

## Key Takeaways

- The **5 Ws framework** is the gold standard for alert documentation — always include *Why*.
- A well-written report is a **gift to L2** — it eliminates redundant investigation time.
- Escalation is not failure. It's the correct operational response to complex threats.
- Communication must be **channel-aware** — compromised channels require alternative contact methods.
- Transparency beats silence. Whether you're overwhelmed, confused, or made a mistake — **speak up early**.

---

## Related Topics

- SOC L1 Alert Triage
- SIEM Fundamentals
- Incident Response Lifecycle
- Digital Forensics and Incident Response (DFIR)
- Threat Intelligence Basics
- Log Analysis
- Phishing Investigation
- Endpoint Detection and Response (EDR)

---

## What I Learned

- Alert handling doesn't end at classification. The **documentation and handoff** are just as critical as the investigation itself.
- The **5 Ws** give any report a clear, professional structure that any recipient — L2, DFIR, management — can quickly parse.
- Escalation has a formal process, but at its core it's about **knowing your limits** and trusting the team structure.
- Real SOC work involves messy situations: missed alerts, broken tools, unavailable colleagues. Having **communication protocols in advance** is what separates prepared teams from reactive ones.
- Writing reports **improves your own understanding** — if you can't explain an alert clearly, you probably don't fully understand it yet.
