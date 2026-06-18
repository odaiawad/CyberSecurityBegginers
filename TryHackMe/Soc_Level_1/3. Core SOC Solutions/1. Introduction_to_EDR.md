# Endpoint Detection and Response (EDR)

## Overview

Endpoint Detection and Response (EDR) is an advanced security solution that continuously monitors endpoint devices — laptops, desktops, servers — for suspicious activity, detects threats in real time, and empowers security analysts to respond from a centralized console. Unlike legacy tools that only check files against known malware databases, EDR watches *how* everything behaves across the entire endpoint lifecycle.

---

## Why It Matters

The modern threat landscape has outgrown traditional perimeter defenses. With remote work now mainstream, endpoints frequently operate outside corporate network boundaries, making them prime attack targets. Advanced adversaries use legitimate system utilities, fileless techniques, and multi-stage attack chains specifically to fly under the radar of conventional antivirus tools.

EDR closes that gap by providing:

- Continuous visibility into every process, connection, file, and registry change
- Behavioral and anomaly-based detection that catches what signatures miss
- The ability to contain, investigate, and remediate threats without touching the physical device

For a SOC analyst, EDR is often the primary lens through which endpoint threats are investigated and resolved.

---

## Key Concepts

### The Three Pillars of EDR

**1. Visibility**
EDR agents collect rich, structured telemetry — process trees, network connections, registry changes, file modifications, and user actions — and present it with a complete activity timeline. This gives analysts deep context around every event, not just a raw alert.

**2. Detection**
EDR combines signature matching, behavioral analysis, anomaly detection, IOC correlation, MITRE ATT&CK mapping, and machine learning to catch threats that range from known malware to never-before-seen attack patterns, including fileless malware living entirely in memory.

**3. Response**
From the central console, analysts can isolate a host, kill a malicious process, quarantine a file, remotely access a shell, or collect forensic artifacts — all without physically touching the endpoint.

---

### EDR vs. Antivirus — The Core Difference

Think of it this way:

- **Antivirus (AV)** = a passport check at the airport border. It matches arrivals against a list of known criminals. Anyone not on the list walks in freely.
- **EDR** = security officers *inside* the airport, watching CCTV, monitoring behavior, and ready to act even after someone gets past the checkpoint.

| Capability | Antivirus | EDR |
|---|---|---|
| Signature-based detection | ✅ | ✅ |
| Behavioral detection | ❌ / Limited | ✅ |
| Fileless malware detection | ❌ | ✅ |
| Process injection detection | ❌ | ✅ |
| MITRE ATT&CK mapping | ❌ | ✅ |
| Historical telemetry / forensics | ❌ | ✅ |
| Remote response actions | ❌ | ✅ |
| Organization-wide visibility | ❌ | ✅ |

---

### How an EDR Works — Architecture Overview

```
Endpoints (Windows / Linux / Mac)
        │
        ▼
  [ EDR Agent / Sensor ]
  - Collects telemetry
  - Performs local detections
        │
        ▼ (real-time data stream)
  [ EDR Central Console ]
  - Correlates events
  - Applies ML & threat intel
  - Generates alerts
        │
        ▼
  [ SOC Analyst ]
  - Triages alerts
  - Investigates context
  - Takes response actions
```

**EDR Agents** (also called sensors) are lightweight software deployed on each endpoint. They are the eyes and ears of the system — silently recording everything and forwarding it upstream.

**The Central Console** is the brain. It correlates all incoming data, applies detection logic, enriches events with threat intelligence, and surfaces alerts with full context ready for analyst review.

---

## Important Terms

| Term | Definition |
|---|---|
| **EDR** | Endpoint Detection and Response — a security solution providing deep visibility, detection, and response capabilities at the endpoint level |
| **Agent / Sensor** | Lightweight software installed on an endpoint that collects telemetry and sends it to the central EDR console |
| **Telemetry** | The raw endpoint data collected by the agent (processes, network events, file changes, etc.) — the "black box" of an endpoint |
| **IOC** | Indicator of Compromise — a forensic artifact (hash, IP, domain, registry key) that indicates a system has been breached or targeted |
| **Behavioral Detection** | Detecting threats by analyzing *how* software behaves rather than matching it against a known signature |
| **Anomaly Detection** | Flagging activity that deviates from an established baseline of normal endpoint behavior |
| **Fileless Malware** | Malware that runs entirely in memory, leaving no file on disk, making it invisible to file-scanning AV tools |
| **Process Injection** | A technique where an attacker injects malicious code into a legitimate running process (e.g., `svchost.exe`) to hide activity |
| **MITRE ATT&CK** | A globally recognized framework of adversary tactics, techniques, and procedures (TTPs) used to categorize and communicate threat behavior |
| **Persistence** | A technique used by malware to survive reboots, often via startup registry keys or scheduled tasks |
| **C2 / Command and Control** | A server operated by an attacker to communicate with and control compromised endpoints |
| **Quarantine** | Moving a suspicious file to an isolated location where it cannot execute, pending analyst review |
| **RTR (Real Time Response)** | A feature (e.g., in CrowdStrike Falcon) allowing analysts to remotely access and interact with an endpoint's shell |
| **False Positive** | An alert that flags legitimate activity as malicious — requires analyst judgment to dismiss |
| **True Positive** | A confirmed malicious detection that requires investigation and response action |
| **Lateral Movement** | An attacker's technique of pivoting from one compromised system to other systems within the same network |
| **SIEM** | Security Information and Event Management — a centralized platform that aggregates alerts and logs from tools like EDR, firewalls, and others |

---

## Process / Methodology

### EDR Alert Lifecycle

```
1. Telemetry collected by agent on endpoint
         ↓
2. Data streamed to central EDR console
         ↓
3. Detection logic applied (signatures, behavior, ML, IOC, anomaly)
         ↓
4. Alert generated with severity (Critical / High / Medium / Low / Info)
         ↓
5. SOC analyst triages alert (highest severity first)
         ↓
6. Analyst reviews full context: process tree, timeline, files, network, registry
         ↓
7. Analyst determines: False Positive → dismiss / True Positive → respond
         ↓
8. Response actions taken: isolate host, kill process, quarantine file, remote access
         ↓
9. Artifacts collected if forensic investigation or legal action required
```

---

## Real-World Examples

### Phishing → Macro → PowerShell → Payload Injection (Step-by-Step)

| Attack Step | What AV Does | What EDR Does |
|---|---|---|
| Phishing email with malicious Word doc arrives | Ignores it (no known signature) | Logs the file download and begins monitoring |
| User opens the document | Ignores it (winword.exe is legitimate) | Records execution of `winword.exe` |
| Macro silently spawns PowerShell | Ignores it (no signature match) | **Flags the unusual parent-child relationship** — Word spawning PowerShell is suspicious |
| PowerShell runs obfuscated download command | Typically misses obfuscated scripts | **Flags obfuscated script execution** |
| Payload injected into `svchost.exe` | Cannot detect in-memory injection | **Detects process injection** into a legitimate system process |
| Attacker gains remote access | May never trigger an alert | **Flags unexpected outbound connection** from `svchost.exe` and generates a full attack-chain alert |

**Verdict**: AV might mark this entire chain as clean. EDR generates a high-severity alert with the complete attack timeline, giving the analyst everything needed to investigate and respond.

---

### Behavioral Detection Example

`winword.exe` → spawns → `powershell.exe`

A Word document launching PowerShell is an abnormal parent-child relationship. EDR flags this even if neither file has a known malicious signature.

---

### MITRE ATT&CK Mapping Example

If EDR detects creation of a scheduled task:

- **Tactic**: Persistence
- **Technique**: Scheduled Task/Job (T1053)

This instantly tells the analyst *what stage of the attack lifecycle* they're looking at.

---

## Practical Notes

- **EDR is host-only** — it does not detect network-level threats. Pair it with a firewall or IDS/IPS for full coverage.
- EDR agents must be deployed on every endpoint you want monitored. Coverage gaps = blind spots.
- EDR integrates with SIEM so that endpoint alerts become part of the broader security picture alongside network and application events.
- Anomaly detection can produce false positives on endpoints with unusual but legitimate activity (e.g., developers running PowerShell scripts). Context is key.
- Isolating a host is a powerful containment action but should be weighed carefully — isolating a critical business server can cause operational disruption.
- Terminating a process can disrupt legitimate workloads. Always verify before acting.
- Quarantined files are not deleted — they can be reviewed, restored, or permanently removed.

**Popular EDR Solutions**: CrowdStrike Falcon, SentinelOne ActiveEDR, Microsoft Defender for Endpoint, Symantec EDR, OpenEDR

---

## Interview Notes

- **"What's the difference between AV and EDR?"** — AV uses signature-based detection on files at rest; EDR monitors behavior continuously in real time, detects fileless malware, maps to MITRE ATT&CK, and enables active response. EDR is a superset of AV.
- **"What is telemetry in EDR?"** — Telemetry is the raw data collected from endpoints: process executions, network connections, CLI activity, file/registry changes. It forms the foundation for all detection and investigation.
- **"How does an EDR detect fileless malware?"** — Through memory monitoring and behavioral analysis. Since fileless malware never touches disk, signature scanning is blind to it. EDR tracks in-memory process behavior instead.
- **"What response actions can an analyst take in an EDR?"** — Host isolation, process termination, file quarantine, remote shell access (RTR), and artifact collection for forensics.
- **"How does EDR integrate with other security tools?"** — EDR feeds into a SIEM alongside firewalls, DLP, email gateways, and IAM systems, creating a unified investigation platform for SOC analysts.
- **"What is MITRE ATT&CK and why does EDR use it?"** — MITRE ATT&CK is a framework of known adversary techniques. EDR maps detections to it so analysts immediately know the attack stage and can anticipate what might come next.

---

## Exam Notes

- EDR = three pillars: **Visibility**, **Detection**, **Response**
- EDR agent = also called a **sensor**
- Telemetry = data collected from endpoints sent to the EDR console
- Registry stores Windows configuration settings — a prime target for malicious persistence
- Network telemetry in EDR helps detect **C2 communications** (unusual outbound connections)
- Behavioral detection flags abnormal **parent-child process relationships** (e.g., `winword.exe` → `powershell.exe`)
- MITRE ATT&CK maps detections to adversary **Tactics and Techniques**
- IOC matching catches known threats; ML catches novel/evasive ones
- EDR is a **host-only** solution — network threats require additional tooling
- AV = immigration check (border only). EDR = security officers inside the building (continuous monitoring)

---

## Mind Map

```
                        ┌─────────────────────┐
                        │         EDR         │
                        └──────────┬──────────┘
            ┌──────────────────────┼──────────────────────┐
            ▼                      ▼                      ▼
      VISIBILITY             DETECTION               RESPONSE
      ─────────             ─────────               ────────
   Process Trees          Behavioral             Isolate Host
   Network Logs           Anomaly                Kill Process
   Registry Changes       IOC Matching           Quarantine File
   File Modifications     MITRE Mapping          Remote Shell (RTR)
   CLI Activity           Machine Learning       Artifact Collection
   User Actions           Signature-Based
            │                      │
            ▼                      ▼
        TELEMETRY            DETECTION ENGINE
        (Raw Data)           (Correlation + ML)
            │                      │
            └──────────┬───────────┘
                       ▼
                 EDR CENTRAL CONSOLE
                       │
                       ▼
                  SOC ANALYST
                  (Triage → Investigate → Respond)
                       │
                       ▼
                     SIEM
            (Broader Security Ecosystem)
```

---

## Cheat Sheet

```
EDR Architecture
─────────────────────────────────────────────
Endpoint  →  Agent/Sensor  →  Central Console  →  SOC Analyst

Core Detection Techniques
─────────────────────────────────────────────
Behavioral Detection    → Abnormal process/parent-child relationships
Anomaly Detection       → Deviation from baseline behavior
IOC Matching            → Known hashes, IPs, domains, registry keys
MITRE Mapping           → Tactic + Technique classification
Machine Learning        → Complex/novel attack pattern recognition

Key Telemetry Types
─────────────────────────────────────────────
Process Executions      → Detect malicious child processes, payloads
Network Connections     → Detect C2 comms, data exfiltration
CLI Activity            → Detect obfuscated PowerShell, malicious commands
File/Folder Changes     → Detect ransomware, staging, dropper activity
Registry Modifications  → Detect persistence mechanisms

Response Actions (from console)
─────────────────────────────────────────────
Isolate Host            → Cut from network, contain threat spread
Terminate Process       → Kill a specific malicious process
Quarantine File         → Move to sandbox, prevent execution
Remote Shell (RTR)      → Access endpoint shell for deep investigation
Collect Artifacts       → Memory dump, event logs, registry hives, folders

EDR vs AV — Quick Reference
─────────────────────────────────────────────
AV     → Signature matching on files, limited scope
EDR    → Behavioral + anomaly + ML + IOC, full context, active response
```

---

## Key Takeaways

1. EDR monitors *behavior*, not just file signatures — this is the fundamental leap over traditional AV.
2. The EDR agent (sensor) is the data collector; the central console is the brain that detects and alerts.
3. Telemetry is the foundation of everything — without rich data collection, detection and investigation are severely limited.
4. EDR enables analysts to act remotely on any enrolled endpoint without physical access.
5. MITRE ATT&CK mapping transforms raw alerts into meaningful intelligence about attack stage and adversary intent.
6. EDR is powerful but not omniscient — it is host-focused and must be paired with network-level tools for comprehensive security coverage.
7. False positives are inevitable with anomaly detection — analyst judgment and full context remain essential.

---

## Related Topics

- **SIEM** — Security Information and Event Management; aggregates EDR alerts with broader telemetry
- **SOAR** — Security Orchestration, Automation and Response; automates response workflows triggered by EDR alerts
- **Threat Hunting** — Using EDR's historical telemetry to proactively search for hidden threats
- **MITRE ATT&CK Framework** — The adversary behavior taxonomy EDR detections map to
- **Digital Forensics & Incident Response (DFIR)** — Uses EDR artifact collection as a core investigative input
- **Phishing & Social Engineering** — Common initial access vector that EDR behavioral detection is built to catch downstream
- **Fileless Malware** — A class of threat specifically requiring memory-based detection that EDR provides
- **Network Detection and Response (NDR)** — The network-layer complement to endpoint-focused EDR
- **Zero Trust Architecture** — A security model that EDR supports by enforcing endpoint verification regardless of network location

---

## What I Learned

Working through this material made several things click that weren't immediately obvious:

**EDR as a behavioral surveillance system, not a scanner.** The mental model shift from "scan files for known bad signatures" to "watch everything that happens and flag deviations" is fundamental. AV is reactive; EDR is continuous. Understanding *why* that matters — especially against fileless and LOLBin (Living off the Land Binaries) attacks — makes the value proposition very concrete.

**Context is the killer feature.** An isolated event like PowerShell running is harmless. PowerShell being spawned by `winword.exe`, downloading an external file, injecting into `svchost.exe`, and then making an outbound connection is an attack chain. EDR stitches that context together automatically. Without it, a SOC analyst would spend hours manually correlating logs.

**The analyst is still the decision-maker.** EDR doesn't replace human judgment — it amplifies it. The system generates alerts with context, but determining false positive vs. true positive, and choosing the right containment action (especially when a critical business process is involved), requires experience and critical thinking.

**EDR is not a silver bullet.** It's host-only. It can't see network-layer attacks that never touch an endpoint. Building a complete SOC means understanding how EDR, SIEM, NDR, and other tools complement each other — not treating any single tool as the whole picture.
