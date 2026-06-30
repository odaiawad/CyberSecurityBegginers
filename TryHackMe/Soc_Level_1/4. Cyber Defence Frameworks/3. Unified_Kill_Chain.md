# Unified Kill Chain (UKC)

## Overview

The Unified Kill Chain is a cybersecurity framework created by Paul Pols in 2017 (later updated in 2022) that maps out, step by step, how an attacker moves from the very first scouting activity all the way through to achieving their final goal inside a victim's network. Instead of treating "hacking" as a single event, the UKC breaks it down into **18 distinct phases**, grouped into three broad stages:

- **In** — gaining an initial foothold on a system
- **Through** — spreading deeper into the network
- **Out** — accomplishing the attacker's real objective (stealing data, causing damage, etc.)

The framework is designed to *complement*, not replace, other well-known models such as Lockheed Martin's Cyber Kill Chain and MITRE ATT&CK. Each UKC phase is mapped to a corresponding MITRE ATT&CK tactic, which makes it easy to cross-reference real-world technique data.

![Cyber Kill Chain Overview](images/ukc-cyber-kill-chain.png)

## Why It Matters

Security teams can't defend against what they don't understand. By breaking an attack into clear phases, the UKC gives defenders a shared language to:

- Reconstruct what happened during an incident, phase by phase
- Spot where a defensive control could have stopped the attacker earlier
- Prioritize which gaps in the environment need fixing first
- Support **threat modelling** — the practice of identifying what needs protecting, what could go wrong, and how to reduce that risk

Threat modelling generally follows four steps: identify critical assets, assess how they could be attacked, build a remediation plan, and put policies in place (like security training or a secure development lifecycle) to stop the same issues recurring. Frameworks like **STRIDE**, **DREAD**, and **CVSS** are commonly used alongside the UKC for this purpose.

## Key Concepts

### What is a "Kill Chain"?

Borrowed from military terminology, a kill chain describes the sequence of steps an attacker follows to reach and compromise a target — for example: scan a system, exploit a vulnerability, then escalate privileges. Understanding this sequence lets defenders interrupt the chain at any link to stop the attack.

### Why the UKC over older frameworks?

| Advantage | Comparison to Older Frameworks |
|---|---|
| Released in 2017, refreshed in 2022 | MITRE's original framework dates to 2013, a very different threat landscape |
| 18 detailed phases | Older frameworks typically cover only a handful of stages |
| Covers the entire attack lifecycle, including the attacker's underlying motive | Many frameworks stop at the exploitation stage |
| Reflects that attackers loop back through phases (e.g., re-running reconnaissance after pivoting to a new host) | Other models assume a strictly linear, one-way progression |

### The Three Strategic Goals

![18 Phases of the UKC](images/ukc-18-phases-table.png)

#### 1. In — Initial Foothold
The attacker's goal here is simply to get a working entry point into the target environment.

#### 2. Through — Network Propagation
![Through Phase](images/ukc-through-phase.png)

Once inside, the attacker expands their access, escalates privileges, and works toward systems that hold real value.

#### 3. Out — Action on Objectives
![Out Phase](images/ukc-out-phase.png)

The attacker fulfills the actual purpose of the intrusion — usually compromising one or more parts of the **CIA triad** (Confidentiality, Integrity, Availability).

## Important Terms

| Term | Definition |
|---|---|
| Kill Chain | The sequence of stages an attacker moves through to compromise a target |
| Threat Modelling | A structured process for identifying, assessing, and reducing security risk in a system |
| Asset | Any piece of software or hardware within an IT environment |
| CVSS | Common Vulnerability Scoring System — a standard for rating the severity of vulnerabilities |
| DREAD | A Microsoft-developed model for assessing the risk of a given threat |
| STRIDE | A threat classification model: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege |
| MITRE ATT&CK | A knowledge base cataloguing real-world adversary tactics and techniques |
| C2 (Command & Control) | Infrastructure an attacker uses to remotely control compromised systems |
| Pivoting | Using a compromised system as a launch point to reach other internal systems |
| CIA Triad | Confidentiality, Integrity, Availability — the three pillars of information security |

## Process / Methodology

### Stage 1 — In (Initial Foothold)

| Phase | MITRE Tactic | Description |
|---|---|---|
| Reconnaissance | [TA0043](https://attack.mitre.org/tactics/TA0043/) | Passive or active research to learn about the target — exposed services, employee lists, leaked credentials, network layout |
| Weaponization | [TA0001](https://attack.mitre.org/tactics/TA0001/) | Building the attack infrastructure: C2 servers, payload delivery systems, reverse-shell listeners |
| Social Engineering | [TA0001](https://attack.mitre.org/tactics/TA0001/) | Manipulating people — phishing emails, fake login pages, pretexting over phone/in person |
| Exploitation | [TA0002](https://attack.mitre.org/tactics/TA0002/) | Abusing a vulnerability to achieve code execution, e.g. uploading a web shell or hijacking a script |
| Persistence | [TA0003](https://attack.mitre.org/tactics/TA0003/) | Planting a way to regain access later — malicious services, C2 enrollment, conditional backdoors |
| Defense Evasion | [TA0005](https://attack.mitre.org/tactics/TA0005/) | Slipping past firewalls, antivirus, and intrusion detection systems |
| Command & Control | [TA0011](https://attack.mitre.org/tactics/TA0011/) | Establishing a live communication channel to issue commands, steal data, or pivot further |
| Pivoting | [TA0008](https://attack.mitre.org/tactics/TA0008/) | Using an already-compromised, internet-facing system to reach internal systems that aren't directly reachable |

### Stage 2 — Through (Network Propagation)

After establishing a foothold, the attacker uses the compromised host as a staging point to dig deeper into the network.

| Phase | MITRE Tactic | Description |
|---|---|---|
| Pivoting | [TA0008](https://attack.mitre.org/tactics/TA0008/) | The compromised host becomes a tunnel between the attacker's C2 and the rest of the victim network, and a distribution point for further tools |
| Discovery | [TA0007](https://attack.mitre.org/tactics/TA0007/) | Mapping out user accounts, permissions, installed software, browser history, file shares, and system configuration |
| Privilege Escalation | [TA0004](https://attack.mitre.org/tactics/TA0004/) | Using discovered misconfigurations or vulnerable accounts to gain higher-level access (SYSTEM/root, local admin, or a privileged service account) |
| Execution | [TA0002](https://attack.mitre.org/tactics/TA0002/) | Running malicious code on the pivot host — trojans, scripts, scheduled tasks — to keep the foothold alive |
| Credential Access | [TA0006](https://attack.mitre.org/tactics/TA0006/) | Harvesting usernames and passwords (keylogging, credential dumping) to blend in using legitimate logins |
| Lateral Movement | [TA0008](https://attack.mitre.org/tactics/TA0008/) | Using stolen credentials and elevated rights to jump to other machines, ideally without triggering alerts |

### Stage 3 — Out (Action on Objectives)

This is the payoff stage where the attacker accomplishes their actual goal.

| Phase | MITRE Tactic | Description |
|---|---|---|
| Collection | [TA0009](https://attack.mitre.org/tactics/TA0009/) | Gathering valuable data from drives, browsers, email, audio/video sources — this is where confidentiality is broken |
| Exfiltration | [TA0010](https://attack.mitre.org/tactics/TA0010/) | Compressing and encrypting stolen data, then moving it out over the existing C2 channel to avoid detection |
| Impact | [TA0040](https://attack.mitre.org/tactics/TA0040/) | Disrupting integrity/availability — disk wipes, ransomware encryption, account lockouts, defacement, or denial of service |
| Objectives | — | The attacker's ultimate strategic goal — financial gain via ransom, reputational damage through leaks, espionage, etc. |

## Real-World Examples

- **Phishing → Web Shell → Ransomware**: An attacker researches employees on LinkedIn (Reconnaissance), sends a malicious attachment (Social Engineering/Delivery), gains code execution when it's opened (Exploitation), installs a backdoor service (Persistence), harvests domain admin credentials (Credential Access), spreads across file servers (Lateral Movement), then encrypts everything and demands payment (Impact/Objectives).
- **Public-Facing Web Server as a Pivot**: An attacker compromises an internet-exposed web application, then uses that server as a jump box to reach internal-only databases that were never meant to be reachable from outside (Pivoting).

## Practical Notes

- The UKC is **not strictly linear** — real attackers loop back through earlier phases constantly (e.g., running Discovery again after each Lateral Movement hop).
- Mapping an incident to UKC phases is extremely useful for **post-incident reports**, since it shows exactly which control could have stopped the chain.
- Because each phase ties to a MITRE ATT&CK tactic, you can pull real technique IDs and detection guidance straight from the ATT&CK matrix for any UKC phase.
- Defense Evasion deserves special attention during analysis — it tells defenders exactly which existing controls were bypassed and need improvement.

## Interview Notes

- Be ready to explain the difference between the UKC, the Lockheed Martin Cyber Kill Chain, and MITRE ATT&CK — UKC is broader (18 phases) and complements both rather than competing.
- Know the three strategic groupings (In / Through / Out) and be able to name at least 2–3 phases in each.
- Understand *why* attackers loop back through phases — this is a key differentiator of the UKC versus older linear models.
- Be able to give a one-line definition of CIA triad and connect it to the "Out" stage.

## Exam Notes

- UKC was released in **2017**.
- The UKC defines **18 phases** total.
- The phase about evading detection = **Defense Evasion**.
- The phase about removing data from a network = **Exfiltration**.
- The phase where the attacker achieves their goal = **Objectives**.
- Three grouped stages: **In**, **Through**, **Out**.

## Mind Map

```
                         UNIFIED KILL CHAIN
                                 |
        -------------------------------------------------
        |                       |                       |
       IN                    THROUGH                    OUT
 (Initial Foothold)      (Network Propagation)    (Action on Objectives)
        |                       |                       |
 Reconnaissance            Pivoting                 Collection
 Weaponization              Discovery                Exfiltration
 Delivery                  Privilege Escalation      Impact
 Social Engineering        Execution                 Objectives
 Exploitation              Credential Access
 Persistence                Lateral Movement
 Defense Evasion
 Command & Control
 Pivoting
```

## Cheat Sheet

- **In** = get a foothold → Recon → Weaponize → Deliver → Social Engineer → Exploit → Persist → Evade Defenses → C2 → Pivot
- **Through** = spread internally → Pivot → Discover → Escalate Privileges → Execute → Steal Creds → Move Laterally
- **Out** = cash in the access → Collect → Exfiltrate → Impact → Objectives
- Threat modelling helpers: **STRIDE**, **DREAD**, **CVSS**
- UKC released: **2017** | Phases: **18**

## Key Takeaways

1. The UKC turns a vague concept ("the attacker hacked us") into a structured, 18-step narrative that's far easier to analyze and defend against.
2. It complements existing frameworks like MITRE ATT&CK rather than replacing them — each phase maps directly to a MITRE tactic ID.
3. Real attacks are not a straight line; phases repeat as attackers pivot deeper into a network.
4. The three-stage grouping (In / Through / Out) is a useful mental shortcut for quickly communicating where an attack is in its lifecycle.
5. Threat modelling and frameworks like the UKC work together to proactively reduce organizational risk, not just react after a breach.

## Related Topics

- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- Lockheed Martin Cyber Kill Chain
- [Principles of Security (TryHackMe)](https://tryhackme.com/room/principlesofsecurity)
- [Pentesting Fundamentals (TryHackMe)](https://tryhackme.com/room/pentestingfundamentals)
- [Cyber Kill Chain (TryHackMe)](https://tryhackme.com/room/cyberkillchainzmt)
- STRIDE / DREAD / CVSS threat modelling frameworks

## What I Learned

Working through the UKC reinforced that real-world attacks are rarely a single clean line from point A to point B — attackers constantly loop back to earlier phases (especially Reconnaissance and Discovery) as they pivot deeper into a network. I also came away with a clearer picture of how the UKC and MITRE ATT&CK reinforce each other: the UKC gives the big-picture narrative arc of an attack, while ATT&CK supplies the granular technique-level detail for each phase. That combination makes incident reconstruction and defensive planning much more actionable than relying on either framework alone.

---

**Source Material:** TryHackMe — *Unified Kill Chain* room
**Original Author of Framework:** Paul Pols (2017)
