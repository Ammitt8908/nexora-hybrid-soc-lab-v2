# NEXORA Hybrid SOC Lab v2 — Architecture & Telemetry Flow

~~~mermaid
flowchart LR
    subgraph Endpoints["Monitored Endpoints (VirtualBox)"]
        WIN["Windows-Lab (Sysmon Telemetry)"]
        LIN["ubuntu-lab | 192.168.31.159 | Agent 002"]
    end

    subgraph SIEM["SIEM and Detection Engine"]
        WAZ["wazuh-server (Wazuh 4.14.5) - nexora_rules.xml"]
    end

    subgraph Output["Analyst Triage and Reporting"]
        DASH["Wazuh Discover (Level 10 Alerts)"]
        IR["Incident Report: NEXORA-IR-2026-001"]
    end

    WIN -->|Sysmon Events| WAZ
    LIN -->|journald / syscheck| WAZ
    WAZ -->|Enriched Alerts| DASH
    DASH -->|Timeline and Evidence| IR
~~~

## Component Summary
- **SIEM Server:** `wazuh-server` (Wazuh 4.14.5 OVA, `192.168.31.144`)
- **Windows Endpoint:** `Windows-Lab` with Sysmon telemetry
- **Linux Endpoint:** `ubuntu-lab` (`192.168.31.159`, Agent ID `002`)
- **Custom Ruleset:** `04-Detection-Rules/nexora_rules.xml` (`100201`, `100202`)
- **Incident Report:** `05-Incident-Response/incident-report-ubuntu-lab.md`