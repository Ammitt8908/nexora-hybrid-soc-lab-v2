# NEXORA Hybrid SOC Lab v2

A hands-on hybrid Windows and Linux Security Operations Center (SOC) home lab built with **Wazuh 4.14.5 SIEM** and **Sysmon** to practice log ingestion, threat detection, alert triage, and incident reporting.

## Lab Architecture
- **SIEM Server:** Wazuh 4.14.5 OVA (`wazuh-server`) running on Oracle VirtualBox
- **Windows Endpoint:** `Windows-Lab` with Sysmon telemetry
- **Linux Endpoint:** `ubuntu-lab` (`192.168.31.159`, Agent ID `002`)
- **Documentation:** See [`01-Architecture/`](./01-Architecture)

## Completed Investigations

### Windows Investigations ([`02-Windows-Investigations/`](./02-Windows-Investigations))
- **Day 2 Report:** [`day2-windows-investigations.md`](./02-Windows-Investigations/day2-windows-investigations.md)
  - Failed Logon analysis (Windows Event ID `4625`)
  - Sysmon telemetry alert (Rule `92033`)

### Linux Investigations ([`03-Linux-Investigations/`](./03-Linux-Investigations))
- **Day 3 – Failed `sudo` Authentication:** [`day3-linux-investigations.md`](./03-Linux-Investigations/day3-linux-investigations.md)
  - Triggered and triaged **Rule `5404`** (*Three failed attempts to run sudo*) via `journald`
- **Day 3 – Real-Time File Integrity Monitoring (FIM):** [`day3-linux-fim-investigation.md`](./03-Linux-Investigations/day3-linux-fim-investigation.md)
  - Validated real-time `syscheck` monitoring on `/home/amit/fim-test` (`realtime="yes"`)
  - Captured **Rule `554`** (*File added to the system.*) with full metadata and file hashes

### Custom Detection Engineering ([`04-Detection-Rules/`](./04-Detection-Rules))
- **Custom Rules File:** [`nexora_rules.xml`](./04-Detection-Rules/nexora_rules.xml)
- **Validation Summary:** [`custom-rules-summary.md`](./04-Detection-Rules/custom-rules-summary.md)
  - **Rule `100201` (Level 10):** Repeated failed `sudo` attempts targeting sensitive paths (`/root`, `/etc/shadow`, `/etc/sudoers`) — mapped to MITRE **`T1548.003`**
  - **Rule `100202` (Level 10):** Real-time file drops in `/home/amit/fim-test/` — mapped to MITRE **`T1105`**

### Incident Response & Timeline ([`05-Incident-Response/`](./05-Incident-Response))
- **Incident Report:** [`incident-report-ubuntu-lab.md`](./05-Incident-Response/incident-report-ubuntu-lab.md) (`NEXORA-IR-2026-001`)
  - Reconstructed end-to-end attack timeline correlating **Rule `100202`** (`T1105`) and **Rule `100201`** (`T1548.003`) on `ubuntu-lab` with triage steps, hashes, and hardening recommendations

## Evidence & Screenshots
All alert screenshots and dashboard views are stored in [`07-Screenshots/`](./07-Screenshots).

## Key Skills Demonstrated
- Deploying and managing a hybrid Windows/Linux Wazuh SIEM lab in VirtualBox
- Investigating Windows Event IDs, Sysmon telemetry, and Linux `journald` logs
- Configuring and testing real-time File Integrity Monitoring (`syscheck`)
- Writing concise, structured SOC investigation reports and maintaining a version-controlled portfolio on GitHub