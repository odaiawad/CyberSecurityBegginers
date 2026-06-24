# Detection Engineering

## Overview
Detection engineering is the discipline of building, deploying, and continuously refining the analytics and processes that spot malicious activity or risky misconfigurations in an environment. It blends security analysis with software engineering practices so that detections can keep pace with a constantly shifting threat landscape.

## Why It Matters
Attackers evolve faster than static defenses can handle. Without a deliberate, repeatable process for creating and maintaining detections, security teams end up reactive, drowning in noisy alerts, or blind to new techniques. Detection engineering turns threat detection into an engineering discipline — measurable, testable, and improvable — rather than a collection of ad-hoc rules.

## Key Concepts

### Two Lenses on Detection
- **Environment-based detection** — looks for deviations from how systems are configured or normally behave.
  - *Configuration detection*: flags settings that don't match the expected/secure baseline (network, identity, asset configs).
  - *Modelling*: establishes a baseline of "normal" activity and flags deviations.
- **Threat-based detection** — looks for signs tied directly to attacker activity.
  - *Indicator detection*: matches known bad (or known good) artifacts — IPs, hashes, domains (IOCs).
  - *Threat behaviour detection*: matches attacker tactics/techniques/procedures (TTPs), independent of specific indicators.

Combining methods (e.g., pairing modelling with configuration checks) produces sturdier detection than relying on one alone.

### Detection as Code (DaC)
Treats detection logic like software: version-controlled, tested, and deployed through CI/CD-style pipelines.
- **Version control** — track and review changes to detection logic over time.
- **Automated testing/deployment** — push validated rules to production quickly and reliably.
- Benefits: vendor-agnostic rule languages (Sigma, YARA), test-driven detection quality, cross-team collaboration, and reusable detection logic.

### The Detection Engineering Lifecycle
1. **Detection Gap Analysis (Threat Modelling)** — figure out what to defend against.
   - *Reactive*: learn from past incidents.
   - *Proactive*: use frameworks like MITRE ATT&CK and threat intel to anticipate attacker TTPs.
2. **Data Source Identification & Log Collection** — determine what logs you need vs. what you have.
3. **Baseline Creation** — define "normal" for systems (high-level policy baselines and OS-specific technical baselines).
4. **Log Collection** — centralize logs/metadata (e.g., via SIEM, Sysmon, network sensors).
5. **Rule Writing** — write and test detection logic (Snort for network traffic, YARA for files, Sigma for generic log-based rules).
6. **Deployment, Automation & Tuning** — push to production, then continuously refine as attacker behavior and environments change.

### Major Frameworks
- **MITRE ATT&CK** — a knowledge base mapping real-world adversary tactics and techniques across platforms; central reference for gap analysis.
- **MITRE CAR (Cyber Analytics Repository)** — analytics for detecting behaviors, prioritized against ATT&CK.
- **Pyramid of Pain** — ranks indicator types by how costly/painful it is for an attacker to change them when detected (e.g., changing TTPs is far harder than changing an IP).
- **Cyber Kill Chain (Lockheed Martin)** — 7 sequential attack phases: Reconnaissance, Weaponisation, Delivery, Exploitation, Installation, Command & Control, Actions on Objectives.
- **Unified Kill Chain** — expands the Cyber Kill Chain (merged with ATT&CK-style thinking) into 18 phases for fuller attack coverage.
- **Palantir's ADS Framework (Alerting and Detection Strategy)** — a structured template for documenting a detection from goal to response, reducing alert fatigue.
- **Detection Maturity Level (DML) Model** (Ryan Stillions) — 9 levels (0–8) measuring how abstract vs. technical an organization's detection capability is, from no detection (0) to detecting adversary goals (8).

## Important Terms

| Term | Definition |
|------|------------|
| IPS | Intrusion Prevention System — proactively blocks intrusion attempts before they reach the target. |
| EDR | Endpoint Detection and Response — tools that monitor endpoint devices for threat indicators. |
| CI | Continuous Integration — automatically building/testing code changes. |
| CD | Continuous Deployment — automatically pushing validated code to production. |
| SIEM | Security Information and Event Management — centralizes logs/alerts for analysis. |
| OS | Operating System — the layer between hardware and applications. |
| Sysmon | Windows service/driver that logs detailed system activity for monitoring. |
| IOC | Indicator of Compromise — an artifact (IP, hash, domain) tied to malicious activity. |
| TTP | Tactics, Techniques, and Procedures — the "how" of an attacker's behavior. |
| DaC | Detection as Code — managing detections using software engineering practices. |

## Process / Methodology

**Detection Engineering Lifecycle (step-by-step):**
1. Identify gaps via reactive (incident review) or proactive (ATT&CK-driven) threat modelling.
2. Identify needed data sources and what logs exist vs. are missing.
3. Build baselines (high-level + technical) for normal behavior.
4. Collect and centralize logs.
5. Write detection rules (Sigma/Snort/YARA depending on data type).
6. Deploy, automate, and continuously tune based on real-world results.

**ADS Framework stages** (Goal → Categorisation → Strategy Abstract → Technical Context → Blind Spots/Assumptions → False Positives → Validation → Priority → Response) provide a documentation template for any individual detection rule, ensuring it's well-understood, testable, and maintainable.

## Real-World Examples
- A SIEM correlation rule flagging PowerShell loaded into an unusual host process (unmanaged PowerShell) — documented end-to-end using the ADS framework, including a validation script to safely trigger a true positive.
- Using Sigma rules to write vendor-agnostic detections deployable across multiple SIEM/EDR platforms.
- Mapping an organization's existing detections against MITRE ATT&CK to visualize coverage gaps.

## Practical Notes
- Don't rely on a single detection type — combine configuration, modelling, indicator, and behavior-based detection to reduce blind spots and false positives.
- Indicator-based detections age quickly (attackers change IPs/domains easily); behavior-based detections age more slowly (TTPs are harder to change) — this is the logic behind the Pyramid of Pain.
- Always validate a detection rule by deliberately triggering it in a test environment before trusting it in production.
- Treat detections like code: version control them, test them, and review changes as part of a pipeline.

## Interview Notes
- Be ready to explain the difference between environment-based and threat-based detection, with examples.
- Know how to articulate the Pyramid of Pain and why behavior-based detections are more resilient than IOC-based ones.
- Be able to walk through the ADS Framework stages from memory — interviewers like to test structured thinking.
- Understand why "alert fatigue" happens and how Detection as Code / ADS frameworks address it.

## Exam Notes
- Memorize the 4 detection sub-types: Configuration, Modelling, Indicator, Threat Behaviour.
- Know the Cyber Kill Chain's 7 phases and that the Unified Kill Chain has 18 phases.
- Know DML levels are numbered 0 (none) to 8 (goals) — direction matters (higher = more abstract/intel-driven).
- ADS Framework has 9 documented stages — be able to list them in order.

## Mind Map
```
                 Detection Engineering
                        |
   -------------------------------------------------
   |              |               |                |
Detection      Lifecycle      Frameworks        DaC (Detection
Types                                            as Code)
   |              |               |                |
 Config       Gap Analysis    ATT&CK/CAR        Version
 Modelling    Data Sources    Pyramid of Pain    Control
 Indicator    Baselines       Kill Chain(s)      CI/CD
 Behaviour    Log Collection  ADS Framework      Automation
              Rule Writing    DML Model
              Deploy & Tune
```

## Cheat Sheet
- **Config detection** → static environments, knowledge-based, breaks with frequent changes.
- **Modelling** → baseline + deviation, no threat context.
- **Indicator detection** → fast but reactive, decays with attacker IP/domain churn.
- **Behaviour detection** → resilient, scalable, needs more data and tuning upfront.
- **Pyramid of Pain (bottom→top)**: Hash → IP → Domain → Network/Host Artifacts → Tools → TTPs (hardest to change).
- **Kill Chain phases**: Recon → Weaponize → Deliver → Exploit → Install → C2 → Actions on Objectives.
- **DML levels (low→high)**: None → Atomic Indicators → Host/Network Artefacts → Tools → Procedures → Techniques → Tactics → Strategy → Goals.
- **ADS stages**: Goal → Categorisation → Strategy Abstract → Technical Context → Blind Spots → False Positives → Validation → Priority → Response.

## Key Takeaways
- Detection engineering is a continuous, iterative process — not a one-time setup.
- No single detection method is sufficient; layered approaches are stronger.
- Behavior-based detection (TTPs) is more durable against attacker adaptation than indicator-based detection.
- Frameworks (ATT&CK, Pyramid of Pain, Kill Chain, ADS, DML) give structure and shared language for building and maturing detections.
- Treating detections as code (DaC) brings reliability, scalability, and collaboration benefits from software engineering into security operations.

## Related Topics
- MITRE ATT&CK Framework
- Sigma, Snort, and YARA rule writing
- SIEM architecture and log management
- Threat Intelligence and IOC lifecycle
- Incident Response and Threat Hunting
- CI/CD pipelines applied to security operations

## What I Learned
Detection isn't just about writing rules — it's a structured engineering discipline with its own lifecycle, frameworks, and maturity model. The most valuable insight is that indicator-based detections are fast but fragile, while behavior-based detections (TTPs) cost more to build but are far more resistant to attacker adaptation — this is the core idea behind the Pyramid of Pain. Frameworks like ADS and DML aren't just theory; they're practical tools for documenting detections clearly and benchmarking how mature an organization's detection capability really is. Applying software engineering discipline (version control, testing, automation) to detections — Detection as Code — is what makes this all sustainable at scale.
