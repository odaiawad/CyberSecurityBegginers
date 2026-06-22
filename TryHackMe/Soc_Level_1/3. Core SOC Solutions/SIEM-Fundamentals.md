# SIEM Fundamentals: Centralizing Security Visibility

## Overview
A Security Information and Event Management (SIEM) platform is the backbone of any SOC. It pulls in logs from every corner of a network, reshapes them into a common format, links related events together, and flags suspicious patterns automatically. Instead of an analyst hunting through dozens of machines for clues, the SIEM brings the evidence to them.

## Why It Matters
Modern networks generate enormous volumes of log data every second from endpoints, servers, firewalls, and applications. Without a way to consolidate and make sense of this data, real threats blend into the noise. SIEM platforms turn scattered, raw log entries into actionable intelligence — enabling faster detection, investigation, and response to security incidents.

## Key Concepts

- **Two broad log categories:**
  - **Host-centric logs** – generated on individual machines (login attempts, file access, process execution, registry changes, PowerShell activity).
  - **Network-centric logs** – generated as traffic moves between systems (SSH sessions, FTP transfers, web traffic, VPN access, file-share activity).

- **Problems with isolated logs:**
  - Too many sources producing too much data to check manually.
  - No single place to view everything — analysts must connect to each device separately.
  - Individual events lack context; a single log rarely tells the full story.
  - Manual review can't keep pace with volume, so threats slip through.
  - Inconsistent log formats across devices make cross-referencing painful.

- **What a SIEM actually does:**
  - **Collects** logs from many sources into one place.
  - **Parses** logs into structured fields.
  - **Normalizes** those fields into one consistent format across all sources.
  - **Correlates** events from different systems to reveal patterns invisible in isolated logs.
  - **Alerts** analysts automatically when predefined conditions are met.
  - **Visualizes** findings through dashboards for quick situational awareness.

## Important Terms

| Term | Definition |
|--------|--------|
| SIEM | Platform that aggregates logs, events, and alerts for centralized security monitoring |
| Parsing | Breaking a raw log into individual, labeled fields |
| Normalization | Converting parsed logs from different sources into one standard format |
| Correlation | Linking related events across sources to detect patterns indicating an attack |
| Detection Rule | A logical condition that, when matched, triggers an alert |
| IDS | System that detects unauthorized access or anomalies without blocking them |
| IPS | System that actively blocks detected threats before they reach the target |
| Syslog | Standard protocol for forwarding log data to a central collector |
| Agent/Forwarder | Lightweight software installed on a host to send logs to the SIEM |
| True Positive | An alert that correctly identifies real malicious activity |
| False Positive | An alert triggered by benign activity that resembles a threat pattern |

## Process / Methodology

**1. Log Generation** → Hosts, servers, and network devices produce raw logs continuously.

**2. Ingestion** → Logs reach the SIEM via:
   - Agents/forwarders installed on endpoints
   - Syslog forwarding
   - Manual upload of offline data
   - Port-forwarding (endpoint sends data to a SIEM-listened port)

**3. Parsing & Normalization** → Raw entries are split into fields and reformatted into a unified schema.

**4. Correlation** → The SIEM cross-references events (e.g., a VPN login from an unfamiliar IP + script execution + outbound traffic) to spot multi-step attack chains.

**5. Rule Matching & Alerting** → Predefined logical rules (e.g., "EventID 4688 AND process name contains whoami") fire alerts when conditions are satisfied.

**6. Analyst Triage** → Investigate the alert, confirm true/false positive, and act (tune the rule, escalate, isolate host, block IP, etc.).

## Real-World Examples

- A user logging in via VPN from a new IP, then opening shared documents, running PowerShell, and triggering an outbound connection — each step looks normal alone, but correlated together it resembles data exfiltration from compromised credentials.
- Windows Event ID 104 fires when an attacker clears event logs to cover their tracks — a classic anti-forensics technique a SIEM rule can catch instantly.
- Event ID 4688 paired with a process name like `whoami` suggests post-exploitation reconnaissance, a common step right after privilege escalation.

## Practical Notes

- Common Linux log locations: `/var/log/httpd` (web requests), `/var/log/cron` (scheduled jobs), `/var/log/auth.log` or `/var/log/secure` (authentication), `/var/log/kern` (kernel events).
- Windows logs are viewed and managed through **Event Viewer**, each tagged with a unique Event ID for easy filtering.
- Tools like **Splunk** and the **ELK stack** (Elasticsearch, Logstash, Kibana) are widely used SIEM/log-analysis platforms.
- Dashboards typically surface: failed login counts, top visited domains, triggered rules, ingestion volume, and system health alerts.

## Interview Notes

- Be ready to explain the difference between **parsing** and **normalization** — they're often confused but are distinct steps.
- Know how to describe **correlation** using a concrete multi-event scenario (interviewers like the VPN + PowerShell + outbound traffic example style).
- Understand the **alert lifecycle**: detection → triage → true/false positive determination → response action.
- Be able to name log ingestion methods: agent/forwarder, syslog, manual upload, port-forwarding.

## Exam Notes

- Registry activity = **host-centric**.
- VPN activity = **network-centric**.
- HTTP logs on Linux are stored in `/var/log/httpd` (or `/var/log/apache`).
- Event Log clearing maps to **Event ID 104**.
- A **false positive** is the alert type that typically requires rule tuning.

## Mind Map

```
                     SIEM
                      |
   ----------------------------------------
   |              |              |        |
Log Sources   Core Functions   Ingestion  Alerting
   |              |           Methods       |
Host-centric   Collect      Agent/Forwarder Rules
(Windows,      Parse        Syslog          (logic conditions)
 Linux,        Normalize    Manual Upload      |
 Registry)     Correlate    Port-Forward    Triggered Alert
Network-       Alert                            |
centric        Visualize                  Analyst Triage
(SSH, FTP,                                      |
 VPN, Web)                                True/False Positive
                                                 |
                                          Response Action
```

## Cheat Sheet

| Need to know | Quick Answer |
|---|---|
| Host vs Network log | Host = on the machine; Network = between machines |
| Parsing vs Normalization | Parsing = split fields; Normalization = unify format |
| Log clearing Event ID | 104 |
| Process execution Event ID | 4688 |
| Linux auth logs | `/var/log/auth.log` / `/var/log/secure` |
| Linux web logs | `/var/log/httpd` |
| Ingestion methods | Agent, Syslog, Manual Upload, Port-Forward |
| Alert outcomes | True Positive (investigate further) / False Positive (tune rule) |

## Key Takeaways

- Raw, scattered logs are nearly useless without centralization — context and correlation are what reveal real threats.
- SIEM solves the volume, format, and visibility problems that isolated log analysis can't handle.
- Detection rules are just structured logic checking field values — which is why normalized data matters so much.
- Every alert needs human judgment: true positive vs. false positive determines the next action.

## Related Topics

- Splunk fundamentals and search processing language (SPL)
- ELK Stack (Elasticsearch, Logstash, Kibana) for log analysis
- Incident handling and escalation workflows
- Threat intelligence integration with SIEM
- Endpoint Detection and Response (EDR) as a complementary tool

## What I Learned

Working through this material reinforced that security monitoring isn't about reading every log — it's about building systems that surface the *right* logs at the right time. The biggest insight is that **correlation, not collection**, is what turns data into detection. A single log entry rarely proves anything; it's the relationship between events across time and sources that exposes an attacker's footprint. This also clarified why normalization is a quiet but critical step — detection rules can't function reliably on inconsistent data, so the "boring" parsing/formatting work is what makes the "exciting" alerting work possible.
