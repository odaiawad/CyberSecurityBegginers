# Splunk SIEM Fundamentals

## Overview
Splunk is a widely used Security Information and Event Management (SIEM) platform that collects machine and network data, processes it, and makes it searchable in near real time. Security teams rely on it to spot suspicious activity, investigate incidents, and build dashboards that visualize what's happening across an environment. This note covers Splunk's core architecture, its interface, and how data flows from a source machine into something an analyst can query.

## Why It Matters
Without centralized logging, an analyst would have to manually check logs on every server, workstation, and device separately — slow and easy to miss things. Splunk solves this by pulling logs from many sources into one searchable system, which:
- Speeds up detection of malicious activity.
- Gives a single pane of glass across the whole network.
- Allows correlation between unrelated systems (e.g., a firewall alert plus a Windows login event).
- Supports building repeatable detection logic and reporting.

## Key Concepts
- **Three-tier architecture**: Splunk separates data collection, data processing, and data searching into distinct components, which makes it scalable.
- **Normalization**: Raw, messy logs are turned into structured field-value pairs so they can be searched consistently regardless of source format.
- **SPL (Search Processing Language)**: A dedicated query language used to filter, transform, and visualize indexed data.
- **Apps**: Splunk is modular — functionality (like the default Search & Reporting app) is delivered as installable apps.

## Important Terms
| Term | Definition |
|--------|--------|
| Forwarder | A lightweight agent installed on a monitored endpoint that gathers logs and ships them to the indexer, with minimal resource impact. |
| Indexer | The component that parses, normalizes, and stores incoming data as searchable events. |
| Search Head | The interface where users run SPL queries against indexed data and build visualizations. |
| SPL | Search Processing Language — Splunk's query syntax for searching and transforming data. |
| Event | A single normalized record of log data stored by the indexer, made up of field-value pairs. |
| Splunk Bar | The top navigation bar giving access to Messages, Settings, Activity, Help, and Find. |
| Apps Panel | The dashboard section showing installed Splunk apps, such as Search & Reporting. |

## Process / Methodology
How data moves through Splunk, end to end:

1. **Collection** – A forwarder is installed on a source system (web server, Windows host, Linux host, database, etc.) and continuously gathers relevant logs (e.g., Windows Event Logs, Sysmon, PowerShell logs, DB connection logs).
2. **Transmission** – The forwarder sends this raw data to the Splunk Indexer.
3. **Indexing** – The indexer parses the raw data, breaks it into field-value pairs, categorizes it, and stores it as searchable events.
4. **Searching** – Through the Search Head, an analyst writes SPL queries; the request goes to the indexer, which returns matching events.
5. **Visualization** – Results can be turned into tables, pie charts, bar charts, or column charts for easier interpretation and reporting.

## Real-World Examples
- A SOC analyst forwards Windows Sysmon logs from hundreds of endpoints into Splunk, then writes an SPL query to detect any process spawning `powershell.exe -enc` (a common sign of obfuscated malicious scripts).
- A web application's access logs are forwarded to Splunk so the team can build a dashboard tracking failed login attempts per hour, helping spot brute-force attacks.
- During an incident, an investigator correlates firewall logs and authentication logs within Splunk to trace how an attacker moved laterally across the network.

## Practical Notes
- The default Splunk app for searching is **Search & Reporting** — this is where most day-to-day querying happens.
- The **Add Data** feature (under Explore Splunk / Settings) is how you ingest new log sources, including options to upload files, monitor files/directories, or listen on network ports (e.g., TCP/UDP) for incoming data.
- Dashboards on the home screen are empty by default — you select or build them yourself; custom dashboards appear under a "Yours" tab.
- You can switch between installed apps either through the Apps Panel or directly from the Splunk Bar dropdown.

## Interview Notes
- Be ready to explain the **forwarder → indexer → search head** pipeline clearly and concisely; this is a very common SIEM architecture question.
- Know that **normalization into field-value pairs** is what makes searching fast and consistent across different log formats.
- Understand SPL is comparable to SQL in purpose (querying structured data) but built specifically for log/event data.
- Be able to name a couple of real log sources (Sysmon, PowerShell logs, web server logs) and why they matter for detection.

## Exam Notes
- Memorize the three components: **Forwarder, Indexer, Search Head** — and their single main function each.
- Remember: forwarder = collects/sends, indexer = parses/stores, search head = queries/visualizes.
- The tool used to ingest data from files and network ports is the **Add Data** feature.
- SPL = Search Processing Language (not "Splunk Programming Language").

## Mind Map
```
                     SPLUNK
                       |
        --------------------------------
        |               |               |
    FORWARDER        INDEXER       SEARCH HEAD
   (collects logs)  (parses &      (SPL queries,
   from endpoints,    stores as     visualizations,
   web/DB/Linux/       events)       dashboards)
   Windows sources)
        |
        v
   Sends raw data
   to Indexer
```

## Cheat Sheet
- **Forwarder** = collect + send
- **Indexer** = parse + normalize + store (as events)
- **Search Head** = query (via SPL) + visualize
- **SPL** = Splunk's query language
- **Add Data** = ingest logs from files/ports/uploads
- **Search & Reporting** = default app for querying
- **Splunk Bar** = Messages | Settings | Activity | Help | Find

## Key Takeaways
- Splunk's strength comes from separating collection, processing, and searching into dedicated components, which scales well for large environments.
- Normalized, field-value formatted data is what makes fast searching across diverse log types possible.
- SPL is the core skill needed to actually get value out of Splunk — knowing the architecture means little without query ability.
- The interface (Splunk Bar, Apps Panel, Add Data) is designed to get logs in and insights out with minimal friction.

## Related Topics
- Introduction to SIEM (prerequisite concepts)
- Splunk: Exploring SPL
- Incident Handling with Splunk
- Investigating With Splunk
- Sysmon and Windows Event Logging
- Log correlation and detection engineering

## What I Learned
Going through this material reinforced that a SIEM's value isn't just "collecting logs" — it's the structured pipeline (forwarder → indexer → search head) that turns scattered raw data into something searchable and actionable. I also learned that the real skill bottleneck in using Splunk effectively is SPL, not the architecture itself — understanding the components is just the entry point. Lastly, the interface details (Add Data, Search & Reporting app, dashboards) matter practically because that's where you actually start getting logs into the system in a real engagement.
