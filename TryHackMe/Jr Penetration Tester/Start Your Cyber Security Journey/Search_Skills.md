# Cybersecurity Research Resources

A quick reference guide for useful online resources in cybersecurity research, threat investigation, vulnerability analysis, and tool documentation.

Knowing **where to search** is just as important as knowing **what to search for**. These platforms are commonly used by security researchers, penetration testers, blue team analysts, and anyone learning cybersecurity.

---

## 1. Introduction

Cybersecurity professionals often rely on public resources to gather information, understand threats, analyze tools, and investigate vulnerabilities.

These resources can support both:

- **Offensive security**: penetration testing, vulnerability research, exploit discovery
- **Defensive security**: malware analysis, threat intelligence, incident response, detection engineering

Using the internet effectively is a critical cybersecurity skill.

---

## 2. Shodan

![Shodan](Images/Shodan.png)

**Shodan** is a search engine for internet-connected devices and services.

Unlike traditional search engines that index websites, Shodan scans the internet and collects information about exposed systems such as:

- Web servers
- Routers
- IoT devices
- Industrial control systems
- Cameras
- Cloud services
- Publicly exposed ports

### Why Shodan Is Useful

Shodan helps security professionals identify exposed services, software versions, open ports, and organizations using specific technologies.

For example, searching for:

```text
apache 2.4.1
```

can return servers that advertise that Apache version in their HTTP headers.

This can be useful during vulnerability assessments, especially if that version is linked to a known CVE.

### Useful Shodan Filters

| Filter | Description | Example |
|---|---|---|
| `country` | Restrict results to a specific country | `country:IE` |
| `port` | Search for a specific open port | `port:22` |
| `org` | Search within an organization or ASN | `org:Amazon` |
| `hostname` | Match a hostname or domain | `hostname:example.com` |

### Key Terms

**IoT** stands for **Internet of Things**. It refers to physical devices connected to the internet, such as smart cameras, thermostats, sensors, and industrial equipment.

**Apache** is a widely used open-source web server maintained by the Apache Software Foundation.

---

## 3. VirusTotal

![VirusTotal](Images/VirusTotal.png)

**VirusTotal** is a malware and threat intelligence platform.

It allows users to submit:

- Files
- URLs
- Domains
- IP addresses
- File hashes

VirusTotal checks submissions against many antivirus engines and security scanners.

### Why VirusTotal Is Useful

VirusTotal is commonly used by blue teams to quickly understand whether a file, link, or domain is suspicious or malicious.

It can help with:

- Malware investigation
- Suspicious file analysis
- URL reputation checks
- Threat intelligence gathering
- Hash lookups

### Important Note

VirusTotal is useful, but it is not perfect. A detection result should be treated as supporting evidence, not absolute proof.

A file may be:

- Malicious but not detected yet
- Benign but falsely flagged
- Detected differently by different vendors

---

## 4. CVE and Vulnerability Databases

![CVE Detail](Images/Vulnerabilities%20and%20Exposures%20%28CVE%29.png)

**CVE** stands for **Common Vulnerabilities and Exposures**.

It is a public naming system for known cybersecurity vulnerabilities.

Each confirmed vulnerability receives a unique identifier, such as:

```text
CVE-2026-1337
```

This allows researchers, vendors, tools, and security teams to refer to the same vulnerability clearly.

### Why CVEs Matter

CVE identifiers help organize vulnerability information across the cybersecurity industry.

They are used in:

- Security advisories
- Vulnerability scanners
- Patch management systems
- Exploit databases
- Research reports
- Threat intelligence platforms

### CVSS Score

Many vulnerabilities are scored using **CVSS**, which stands for **Common Vulnerability Scoring System**.

CVSS helps organizations prioritize vulnerabilities based on risk.

Common scoring factors include:

| Factor | Meaning |
|---|---|
| Impact | What damage can the vulnerability cause? |
| Complexity | How difficult is it to exploit? |
| Availability | How likely is exploitation? |
| Severity | How dangerous is the vulnerability overall? |

### Common Vulnerability Resources

- NVD
- ExploitDB
- Vendor advisories
- GitHub
- Security blogs
- Research reports

---

## 5. Exploit Databases

![Exploit Database](Images/Vulnerabilities%20and%20Exposures%20%28CVE%29%202.png)

Exploit databases collect vulnerability information and Proof-of-Concept exploit code.

These resources can help researchers understand how vulnerabilities work, how they are exploited, and how defenders can detect or prevent them.

### Examples of Exploit Resources

- ExploitDB
- NVD references
- Vendor advisories
- Security research blogs
- GitHub repositories

### Important Note

Exploit code should only be used in legal and authorized environments, such as labs, training platforms, or systems you have explicit permission to test.

---

## 6. Technical Documentation and MAN Pages

Official documentation is usually the most reliable source when learning how to use a tool or troubleshoot unexpected behavior.

Before relying on random tutorials, always check the official documentation first.

### Linux MAN Pages

Linux provides built-in manual pages known as **MAN pages**.

They explain how commands work, including syntax, options, and examples.

To open a manual page, use:

```bash
man <command>
```

Example:

```bash
man nc
```

This opens the manual page for `nc`, also known as **Netcat**.

### Netcat Example

Netcat is a tool used for TCP and UDP connections.

It can be used for:

- Opening network connections
- Listening on ports
- Transferring data
- Testing connectivity

Example command:

```bash
nc host.example.com 42
```

---

## 7. GitHub

![GitHub](Images/GitHub.png)

**GitHub** is one of the most important platforms for cybersecurity research.

Security researchers often publish:

- Proof-of-Concept code
- Exploit scripts
- Vulnerability scanners
- Detection rules
- Technical writeups
- Research reports
- Security tools

### Searching GitHub for CVEs

A common technique is searching for a CVE identifier directly on GitHub.

Example:

```text
CVE-2026-1337
```

This may reveal repositories containing:

- PoC exploit code
- Scanner scripts
- Vulnerability analysis
- Mitigation guidance
- Detection logic

### Be Careful with PoCs

Not every GitHub repository is safe or reliable.

Some Proof-of-Concept repositories may be:

- Incomplete
- Poorly written
- Outdated
- Intentionally fake
- Malicious

Before running any code from GitHub, always review it carefully.

---

## Proof of Concept

A **Proof of Concept**, often shortened to **PoC**, is a demonstration that proves an idea or vulnerability is possible.

In cybersecurity, PoCs are often used to show that a vulnerability can be exploited.

PoCs are useful for:

- Learning
- Testing
- Research
- Validation
- Detection development

However, PoCs should always be handled carefully because they may cause damage or contain malicious behavior.

---

## Safety Checklist Before Running GitHub Code

Before running any code from GitHub:

- Read the `README.md`
- Check the repository owner
- Review the source code
- Look at issues and comments
- Check commit history
- Avoid running unknown scripts on your main machine
- Use a virtual machine or sandbox
- Never run commands blindly

---

## Key Takeaways

- **Shodan** helps discover exposed internet-connected systems.
- **VirusTotal** helps analyze suspicious files, URLs, domains, and hashes.
- **CVE databases** provide standardized vulnerability references.
- **Technical documentation** explains how tools and commands work.
- **GitHub** is useful for finding PoCs, tools, and research.
- Always verify information before trusting or executing anything.

---

## Final Advice

Cybersecurity research is not just about using tools. It is about knowing how to verify information, compare sources, and make safe decisions.

Always research carefully, validate your findings, and never run unknown code without understanding what it does.
```
