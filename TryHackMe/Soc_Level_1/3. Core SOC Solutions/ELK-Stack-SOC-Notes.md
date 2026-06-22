# Elastic Stack (ELK) for Log Analysis & SOC Investigations

## Overview
The Elastic Stack — commonly called **ELK** (Elasticsearch, Logstash, Kibana) — is a set of open-source tools used to collect, store, search, and visualize large volumes of data. While it wasn't originally built as a security tool, its powerful search and visualization capabilities have made it a popular alternative to traditional SIEM platforms in many Security Operations Centers (SOCs).

This note covers ELK's core components, how analysts navigate Kibana, how to query logs using KQL, and how to build visualizations and dashboards for investigations — using a VPN log analysis scenario as the working example.

## Why It Matters
SOC analysts spend much of their time digging through logs to spot anomalies, trace malicious activity, and understand user/network behavior. ELK gives analysts a centralized, searchable, and visual way to do this without needing deep engineering knowledge of how the backend works. Understanding ELK is a practical, transferable skill since many real-world organizations use it as their primary or supplementary log analysis platform.

## Key Concepts
- ELK is **not** a traditional SIEM, but it's used like one due to its indexing, searching, and dashboarding strengths.
- Data flows through a pipeline: **collection → processing/normalization → storage/indexing → visualization**.
- Each component has a distinct job, and together they form a complete log analysis pipeline.
- Logs must be normalized into searchable fields before they're useful — this happens via Logstash and index patterns.
- Analysts mainly interact with the **Discover**, **Visualize**, and **Dashboard** tabs in Kibana.
- **KQL (Kibana Query Language)** is the primary way to search and filter ingested data — either via free text or field-specific queries.

## Important Terms
| Term | Definition |
|------|------------|
| Elasticsearch | A distributed search and analytics engine that stores and indexes JSON documents, enabling fast search and correlation. |
| Logstash | A data processing pipeline that ingests data from various sources, transforms/normalizes it, and forwards it to a destination like Elasticsearch. |
| Beats | Lightweight, single-purpose agents installed on hosts that ship specific types of data (e.g., Winlogbeat for Windows logs, Packetbeat for network traffic) to Elasticsearch. |
| Kibana | The web-based visualization and exploration interface used to query, chart, and dashboard data stored in Elasticsearch. |
| Index Pattern | A definition telling Kibana which Elasticsearch index (or indices) and field structure to query against (e.g., `vpn_connections`). |
| KQL | Kibana Query Language — used to write search queries against indexed data, supporting free text, field-based syntax, and logical operators. |
| JSON | A lightweight, human-readable data format using key-value pairs, used as the standard document format in Elasticsearch. |
| API | A defined set of rules allowing software components to communicate; Elasticsearch exposes a RESTful API for data interaction. |

## Process / Methodology
**1. Data Collection**
Beats agents are deployed on endpoints/servers to collect specific data types (e.g., authentication logs, network flow, Windows events).

**2. Data Processing**
Logstash receives this raw data and applies three configuration stages:
- **Input** – defines where data comes from.
- **Filter** – normalizes/parses data into structured field-value pairs.
- **Output** – sends the processed data onward (commonly to Elasticsearch).

**3. Storage & Indexing**
Elasticsearch stores the normalized data, making it searchable and indexed for fast retrieval.

**4. Visualization & Investigation**
Kibana connects to Elasticsearch via index patterns and lets analysts:
- Browse raw logs in the **Discover** tab.
- Filter/search using KQL or field filters.
- Build charts/tables in **Visualize**.
- Combine everything into a **Dashboard** for ongoing monitoring.

**Typical Analyst Workflow:**
1. Select the relevant index pattern (e.g., `vpn_connections`).
2. Set a time range to scope the investigation.
3. Use the Fields Pane or search bar to filter on suspicious values.
4. Spot anomalies using the event timeline (spikes in activity).
5. Build a focused table/visualization of relevant fields.
6. Save searches/visualizations and assemble them into a dashboard.

## Real-World Examples
- **VPN Log Investigation:** Filtering VPN connection logs by date range, then identifying which source IP or username generated unusual traffic spikes — a common technique for spotting compromised credentials or brute-force activity.
- **Failed Login Analysis:** Building a table visualization of failed VPN attempts by user and IP to detect potential credential-stuffing or brute-force attacks.
- **Post-Termination Access Check:** Querying logs for VPN activity from a terminated employee's account after their termination date — a classic insider-threat/access-control check.

## Practical Notes
- Always normalize raw logs into index patterns before they're usable — unstructured data is hard to filter.
- The `+`/`-` icons in the Fields Pane are a fast way to add inclusion/exclusion filters without typing full KQL queries.
- The timeline histogram is one of the fastest ways to visually catch spikes that warrant deeper investigation.
- KQL only matches **whole terms** by default — use `*` wildcards for partial matches (e.g., `United*` matches "United States", "United Nations", etc.).
- Saving searches, visualizations, and tables makes repeat investigations and reporting much faster.
- Combine multiple saved visualizations into a single dashboard for ongoing monitoring rather than rebuilding each time.

## Interview Notes
- Be ready to explain **why ELK is used as a SIEM substitute** despite not being a true SIEM (its strength is search/visualization, not built-in correlation rules/alerting like a SIEM).
- Know the **data flow order**: Beats → Logstash → Elasticsearch → Kibana.
- Be able to explain the **three Logstash config blocks**: Input, Filter, Output.
- Understand the difference between **free text search** and **field-based search** in KQL.
- Be comfortable explaining logical operators (`AND`, `OR`, `NOT`) in a query context — this shows practical querying skill, not just theory.

## Exam Notes
- Logstash does **not** visualize data — that's Kibana's job. Logstash only processes/transforms data.
- Elasticsearch is **not limited to JSON-only formats in general**, but documents are stored and indexed as JSON.
- KQL field-based syntax: `field_name : value` (colon separator).
- Wildcards (`*`) are required for partial-word matches in KQL — whole-word matching is the default behavior.
- Remember each Beat is **single-purpose** (e.g., Winlogbeat ≠ Packetbeat).

## Mind Map
```
                ELK Stack
                   |
   ----------------------------------------
   |              |              |        |
Elasticsearch   Logstash       Beats    Kibana
(store/search) (process/      (collect  (visualize/
                normalize)     from      query)
                               hosts)
                                  |
                          Discover / Visualize / Dashboard
                                  |
                          KQL Queries (free text / field-based)
                                  |
                     Investigation (filters, timelines, anomalies)
```

## Cheat Sheet
- **Free text search:** `United States`
- **Wildcard search:** `United*`
- **AND:** `"United States" AND "Virginia"`
- **OR:** `"United States" OR "England"`
- **NOT:** `"United States" AND NOT ("Florida")`
- **Field-based search:** `Source_ip : 238.163.231.224 AND UserName : Suleman`
- **Data flow:** Beats → Logstash (Input/Filter/Output) → Elasticsearch → Kibana
- **Key Kibana tabs:** Discover (search/explore) → Visualize (charts/tables) → Dashboard (combine views)

## Key Takeaways
- ELK is a flexible, search-driven alternative to formal SIEM platforms, valued for its visualization and querying power.
- Each component (Elasticsearch, Logstash, Beats, Kibana) has a clear, separate role in the data pipeline.
- KQL is essential for efficient log investigation — mastering free text, wildcards, logical operators, and field-based queries dramatically speeds up analysis.
- Visualizations and dashboards transform raw logs into actionable, shareable insight for ongoing monitoring.
- Spike detection on timelines is a quick first step to flagging anomalies worth deeper investigation.

## Related Topics
- SIEM platforms (Splunk, QRadar, Microsoft Sentinel) for comparison
- Log normalization and parsing techniques
- Network traffic analysis (e.g., Packetbeat use cases)
- Insider threat detection methodologies
- Brute-force/credential-stuffing detection patterns
- Data visualization principles for security dashboards

## What I Learned
Working through ELK reinforced that effective log analysis isn't just about having data — it's about structuring and querying it efficiently. Learning KQL's free text vs. field-based search distinction, plus the use of logical operators and wildcards, showed me how much faster targeted investigations become compared to manually scanning raw logs. I also learned that visualization isn't just "nice to have" — turning a spike on a timeline into a clear table or chart is often what reveals a real anomaly (like a terminated user's VPN access or a brute-force pattern) versus normal noise. Overall, this reinforced that strong querying skills and visualization literacy are core, practical SOC analyst skills — not just theoretical knowledge.
