# MITRE ATT&CK® and Related Frameworks

## Overview

MITRE is a not-for-profit organization whose mission is "to solve problems for a safer world," conducting research across cyber security, artificial intelligence, healthcare, and space systems. Within cyber security, MITRE has produced a family of interconnected frameworks and tools that help both attackers (red teams) and defenders (blue teams) speak the same language when describing adversary behavior. The centerpiece is **MITRE ATT&CK®**, a globally-accessible knowledge base of adversary tactics and techniques based on real-world observations, first developed in 2013 to document and categorize the tactics, techniques, and procedures (TTPs) used by advanced persistent threat (APT) groups.

Around ATT&CK, MITRE has built a wider ecosystem: **CAR** (ready-made detection analytics), **D3FEND** (defensive countermeasures mapped to ATT&CK), **Caldera** (automated adversary emulation), the **Adversary Emulation Library**, and newer domain-specific matrices like **AADAPT** (digital asset/blockchain threats) and **ATLAS** (AI/ML system threats).

## Why It Matters

Security teams across the industry rely on ATT&CK and its companion frameworks to turn scattered threat information into structured, actionable defense. Together they help professionals to:

- Describe adversary behavior using consistent, industry-wide terminology and unique technique IDs
- Translate threat intelligence reports into real detection logic, SIEM queries, and playbooks
- Profile specific threat actors by mapping their known TTPs to the ATT&CK Matrix
- Identify defensive gaps and prioritize which controls to build or improve
- Practice and validate incident response and detection engineering in a safe, simulated environment

## Key Concepts

### What is a TTP?

TTP stands for Tactics, Techniques, and Procedures — the standard vocabulary for breaking down adversary behavior:

- **Tactic** — an adversary's goal or objective (the "why" of an attack)
- **Technique** — how the adversary achieves that goal
- **Procedure** — the specific real-world implementation of a technique

### ATT&CK Evolution

ATT&CK began in 2013 focused on the Windows platform and has since expanded into an **Enterprise matrix** covering Windows, macOS, Linux, cloud platforms, and more, alongside specialized matrices for **Mobile** and **Industrial Control Systems (ICS)**. It continues to grow through community contributions and is used by both defenders (to build detections) and red teams (to plan realistic attack simulations).

### The ATT&CK Matrix

The ATT&CK Matrix is a visual representation of every tactic and technique in the framework. Tactics run across the top; techniques are nested beneath each tactic and can expand into sub-techniques. The **ATT&CK Navigator** is the companion tool used to annotate and explore these matrices — for example, to visualize a threat group's known behavior, as shown below for the China-based group **Mustang Panda (G0129)**.

![Mustang Panda ATT&CK Navigator layer](images/mustang-panda-navigator.png)

Example walkthrough:
1. **Tactic:** an attacker wants to perform Reconnaissance (the goal)
2. **Technique:** they use Active Scanning (T1595) to achieve it
3. **Sub-technique:** Active Scanning breaks down further into Scanning IP Blocks, Vulnerability Scanning, or Wordlist Scanning

Each technique page also documents procedure examples (groups/software/campaigns that used it), mitigations, detections, and references.

### From CTI Report to ATT&CK Matrix

A core workflow in threat intelligence is mapping a narrative CTI report onto structured ATT&CK technique IDs, so the same intrusion can be compared across the industry using consistent identifiers rather than free text.

![CTI report mapped to ATT&CK technique IDs](images/cti-to-attack-matrix.png)

## The Wider MITRE Ecosystem

### 1. CAR — Cyber Analytics Repository
A knowledge base of ready-made detection analytics built directly on the ATT&CK adversary model, giving defenders validated, well-explained ways to detect specific adversary behaviors.

### 2. D3FEND — Detection, Denial, and Disruption Framework Empowering Network Defense
Where ATT&CK explains *how attacks happen*, D3FEND explains *how to stop them* — a structured, common language for describing defensive countermeasures, organized into seven tactics.

![D3FEND framework tactics](images/d3fend-tactics.png)

### 3. Caldera and Emulation Plans
Automated adversary emulation tooling and a free library of step-by-step emulation plans that mimic real-world threat group behavior for red/blue/purple team exercises.

![Caldera logo](images/caldera-logo.png)

### 4. AADAPT and ATLAS — Emerging Domain-Specific Matrices
New matrices extending the ATT&CK approach into digital asset/blockchain systems (AADAPT) and AI/ML systems (ATLAS).

![MITRE AADAPT and ATLAS logos](images/aadapt-atlas-logos.png)

## Important Terms

| Term | Definition |
|---|---|
| MITRE ATT&CK | Knowledge base of real-world adversary tactics, techniques, and sub-techniques |
| Tactic | The adversary's goal or objective ("why") |
| Technique | How the adversary achieves that goal |
| Sub-technique | A more specific implementation of a technique |
| Procedure | The real-world execution of a technique by a specific actor |
| ATT&CK Navigator | Tool for annotating, filtering, and visualizing ATT&CK matrices/layers |
| CAR | Cyber Analytics Repository — ready-made ATT&CK-based detection analytics |
| D3FEND | MITRE's framework of defensive countermeasures mapped to digital artifacts and ATT&CK |
| Caldera | Automated adversary emulation platform built on ATT&CK |
| Adversary Emulation Library | CTID-maintained collection of step-by-step threat-group emulation plans |
| AADAPT | Matrix covering threats to digital asset/blockchain/payment technologies |
| ATLAS | Matrix covering threats to artificial intelligence and machine learning systems |
| CTI | Cyber Threat Intelligence — collecting/analyzing adversary information to improve defense |
| APT | Advanced Persistent Threat — a sophisticated, typically long-term threat actor/group |

## Process / Methodology

### Who Uses ATT&CK and How

| Role | Their Goal | How They Use ATT&CK |
|---|---|---|
| CTI Teams | Improve organizational security posture | Map observed threat actor behavior to TTPs to build actionable profiles |
| SOC Analysts | Investigate and triage alerts | Link activity to tactics/techniques for context and prioritization |
| Detection Engineers | Design and improve detections | Map SIEM/EDR rules to ATT&CK to close coverage gaps |
| Incident Responders | Investigate and respond to incidents | Map incident timelines to tactics/techniques to visualize the attack |
| Red & Purple Teams | Emulate adversaries to test defenses | Build emulation plans aligned to known techniques and group behavior |

### Working with CAR Analytics

Each CAR analytic (e.g. *CAR-2020-09-001: Scheduled Task – File Access*) provides:
- A plain-language description of the adversary behavior being detected
- Mapped ATT&CK tactics/techniques
- **Pseudocode** — a human-readable outline of the detection logic
- Tool-specific implementations (e.g. Splunk, LogPoint queries)
- Optional Unit Tests to validate the analytic works as intended

![CAR-2020-09-001 analytic overview](images/car-2020-09-001-overview.png)
![CAR-2020-09-001 pseudocode and Splunk implementation](images/car-2020-09-001-implementation.png)

CAR also has its own ATT&CK Navigator layer, mapping which techniques currently have published analytics coverage.

### Working with D3FEND

Each D3FEND technique page (e.g. **Credential Rotation, D3-CRO**) explains the defensive concept, how it works in practice, and its relationships to specific **digital artifacts** (such as Passwords, Credentials, and Certificates) — connecting the attacker's move to the defender's countermeasure.

![D3FEND Credential Rotation technique and digital artifact relationships](images/d3fend-credential-rotation.png)

## Real-World Examples

- **Threat Group Profiling — Mustang Panda (G0129):** A China-based APT group that has targeted government entities, non-profits, and NGOs for years. Mapped to ATT&CK, its known behavior shows a preference for phishing for initial access, persistence via scheduled tasks, defense evasion through file obfuscation, and command-and-control via ingress tool transfer — illustrating how a full attacker profile can be built purely from public ATT&CK mappings.
- **CTI-to-Detection Workflow:** A CTI report describing five stages of an intrusion (Reconnaissance → Initial Access → Persistence → Defense Evasion → Collection) is mapped directly onto specific ATT&CK technique IDs (e.g. T1595, T1190, T1136, T1564, T1560), which a detection engineer can then use to pull matching CAR analytics or write custom SIEM rules.

## Practical Notes

- ATT&CK, CAR, and D3FEND are designed to be used **together**: ATT&CK identifies the adversary behavior, CAR provides detection logic for it, and D3FEND supplies the corresponding defensive countermeasure.
- The ATT&CK framework can feel overwhelming at first purely due to its scale — approaching it one tactic/technique at a time, using the Navigator, makes it manageable.
- Not every CAR analytic includes the same implementation examples (some have Splunk/LogPoint queries and Unit Tests, others don't) — always check what's actually provided on each analytic's page.
- Emerging matrices like AADAPT and ATLAS show that the ATT&CK "tactics → techniques → sub-techniques" structure is now being reused well beyond traditional enterprise IT, extending into blockchain and AI/ML security.

## Interview Notes

- Be ready to define TTP (Tactic/Technique/Procedure) and give a one-line example chain (Reconnaissance → Active Scanning → Vulnerability Scanning).
- Know the difference in purpose between ATT&CK (describes attacker behavior), CAR (provides detection analytics), and D3FEND (describes defensive countermeasures) — and that they're meant to be used together.
- Be able to explain how a CTI report gets turned into actionable detections via ATT&CK mapping.
- Understand what Caldera does (automated adversary emulation) versus the Adversary Emulation Library (manual, step-by-step emulation plans).
- Be aware that ATT&CK now extends beyond Enterprise IT into Mobile, ICS, and newer domain-specific matrices (AADAPT for digital assets, ATLAS for AI/ML).

## Exam Notes

- MITRE ATT&CK was created in **2013**.
- TTP = **Tactics, Techniques, Procedures**.
- CAR = **Cyber Analytics Repository**.
- D3FEND = **Detection, Denial, and Disruption Framework Empowering Network Defense**.
- D3FEND's matrix is organized into **seven tactics**.
- AADAPT = **Adversarial Actions in Digital Asset Payment Technologies**.
- ATLAS = **Adversarial Threat Landscape for Artificial-Intelligence Systems**.
- The tool used to visualize/annotate ATT&CK matrices is the **ATT&CK Navigator**.

## Mind Map

```
                        MITRE CYBER SECURITY FRAMEWORKS
                                     |
        -----------------------------------------------------------
        |            |            |            |                  |
     ATT&CK         CAR         D3FEND       Caldera /       AADAPT / ATLAS
   (attacker        (detection   (defensive   Emulation      (blockchain /
    behavior)        analytics)  countermeasures) Library     AI-ML threats)
        |               |            |            |                  |
   Tactics          Pseudocode   7 Tactics    Automated        Domain-specific
   Techniques       SIEM/Splunk  Digital      + step-by-step   matrices, same
   Sub-techniques   queries      Artifacts    emulation plans  tactic/technique
   Navigator        Unit Tests   mapped to                     structure
                                 ATT&CK
```

## Cheat Sheet

- **ATT&CK** = knowledge base of real adversary TTPs, built 2013, Enterprise/Mobile/ICS matrices
- **Tactic** = why → **Technique** = how → **Procedure** = specific real-world execution
- **Navigator** = tool to visualize/annotate ATT&CK matrices and layers
- **CAR** = ready-made detection analytics tied to ATT&CK (pseudocode + SIEM queries)
- **D3FEND** = defensive countermeasures framework, 7 tactics, mapped to digital artifacts
- **Caldera** = automated adversary emulation tool built on ATT&CK
- **AADAPT** = digital asset/blockchain threat matrix
- **ATLAS** = AI/ML system threat matrix

## Key Takeaways

1. ATT&CK gives the security community one shared vocabulary for adversary behavior, replacing inconsistent naming across vendors and reports.
2. CAR and D3FEND complete the picture: CAR turns ATT&CK techniques into detection logic, while D3FEND turns them into defensive countermeasures.
3. Tools like Caldera and the Adversary Emulation Library let teams practice against realistic, ATT&CK-aligned attacker behavior in a safe environment.
4. The ATT&CK approach — tactics, techniques, sub-techniques — has proven flexible enough to extend into entirely new domains like blockchain (AADAPT) and AI/ML (ATLAS).
5. Whether you're in CTI, SOC, detection engineering, incident response, or red teaming, ATT&CK is the common thread linking your work back to real-world adversary behavior.

## Related Topics

- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [MITRE ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/)
- [MITRE CAR Knowledge Base](https://car.mitre.org/)
- [MITRE D3FEND](https://d3fend.mitre.org/)
- [MITRE Caldera](https://caldera.mitre.org/)
- [Center for Threat-Informed Defense (CTID) Adversary Emulation Library](https://ctid.mitre.org/resources/adversary-emulation-library/)
- [MITRE AADAPT](https://aadapt.mitre.org/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- Unified Kill Chain (UKC) — complementary attack-lifecycle framework
- Lockheed Martin Cyber Kill Chain

## What I Learned

Going through MITRE's ecosystem made clear that ATT&CK is really the hub connecting everything else: CTI teams use it to profile attackers, detection engineers use CAR to turn those techniques into real queries, and defenders use D3FEND to design countermeasures against them — all using the same tactic/technique vocabulary. Seeing a real group like Mustang Panda mapped onto the matrix also made the framework feel much less abstract, since every phase of a real intrusion (phishing, scheduled-task persistence, file obfuscation, ingress tool transfer) lines up with a specific, documented technique ID. It was also interesting to see the same "tactics → techniques → sub-techniques" structure now being applied to newer domains like blockchain (AADAPT) and AI/ML (ATLAS), which suggests this way of organizing adversary knowledge is becoming a general-purpose model, not just a Windows-era artifact.

---

**Source Material:** TryHackMe — *MITRE* room
**Frameworks Covered:** MITRE ATT&CK®, CAR, D3FEND, Caldera, Adversary Emulation Library, AADAPT, ATLAS
