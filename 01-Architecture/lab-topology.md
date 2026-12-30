\# NEXORA Hybrid SOC Lab v2 — Architecture \& Telemetry Flow



```mermaid

flowchart LR

&#x20;   subgraph Endpoints\["Monitored Endpoints (VirtualBox Host-Only / Bridged LAN)"]

&#x20;       WIN\["Windows-Lab<br/>(Sysmon Telemetry)"]

&#x20;       LIN\["ubuntu-lab<br/>192.168.31.159 | Agent 002<br/>(journald + Realtime FIM)"]

&#x20;   end



&#x20;   subgraph SIEM\["SIEM \& Detection Engine"]

&#x20;       WAZ\["wazuh-server (Wazuh 4.14.5 OVA)<br/>192.168.31.144<br/>Custom Rules: nexora\_rules.xml<br/>• Rule 100201 (T1548.003)<br/>• Rule 100202 (T1105)"]

&#x20;   end



&#x20;   subgraph Output\["Analyst Triage \& Reporting"]

&#x20;       DASH\["Wazuh Dashboard / Discover<br/>(Level 10 Alert Triage)"]

&#x20;       IR\["Incident Response Report<br/>NEXORA-IR-2026-001"]

&#x20;   end



&#x20;   WIN -->|Sysmon Events| WAZ

&#x20;   LIN -->|journald / syscheck| WAZ

&#x20;   WAZ -->|Enriched Alerts| DASH

&#x20;   DASH -->|Timeline \& Evidence| IR

```



\## Component Summary

\- \*\*SIEM Server:\*\* `wazuh-server` (Wazuh 4.14.5 OVA, `192.168.31.144`)

\- \*\*Windows Endpoint:\*\* `Windows-Lab` with Sysmon telemetry

\- \*\*Linux Endpoint:\*\* `ubuntu-lab` (`192.168.31.159`, Agent ID `002`)

\- \*\*Custom Ruleset:\*\* `04-Detection-Rules/nexora\_rules.xml` (`100201`, `100202`)

\- \*\*Incident Report:\*\* `05-Incident-Response/incident-report-ubuntu-lab.md`

