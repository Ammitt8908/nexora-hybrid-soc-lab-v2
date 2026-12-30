\# Incident Response Report: Unauthorized File Drop \& Privilege Escalation Attempts



\- \*\*Incident ID:\*\* `NEXORA-IR-2026-001`

\- \*\*Date:\*\* December 29, 2026

\- \*\*Affected Host:\*\* `ubuntu-lab` (`192.168.31.159`, Agent ID `002`)

\- \*\*Monitoring Platform:\*\* `wazuh-server` (Wazuh 4.14.5)

\- \*\*Severity:\*\* High (Custom Rules Level 10)

\- \*\*Status:\*\* Contained / Validated (Lab Simulation)



\## Executive Summary

On December 29, 2026, two high-severity custom detections triggered on `ubuntu-lab`. First, a new file was dropped into a monitored directory (`/home/amit/fim-test/`), triggering real-time File Integrity Monitoring (\*\*Rule `100202`\*\*). Roughly an hour later, repeated failed `sudo` authentication attempts targeted the restricted `/root` directory (\*\*Rule `100201`\*\*). Both events were triaged via Wazuh Discover, correlated against `syscheck` and `journald` telemetry, and confirmed as controlled SOC lab validation activity.



\## Attack Timeline (UTC / Lab Local)



| Timestamp (Dec 29, 2026) | Rule ID | Level | MITRE ATT\&CK | Event Summary |

| :--- | :--- | :--- | :--- | :--- |

| `18:27:45.641` | \*\*`100202`\*\* | `10` | `T1105` (Ingress Tool Transfer) | New file `/home/amit/fim-test/custom\_rule\_test.txt` added (`realtime` mode). MD5: `42e5b5c6fb9faac4cb6afc3184fd42b0`. |

| `19:29:57.692` | \*\*`100201`\*\* | `10` | `T1548.003` (Sudo \& Sudo Caching) | Repeated failed `sudo` attempts by user `amit` on `tty1` executing `/usr/bin/ls /root` (`dstuser: root`). |



\## Triage \& Containment Actions

1\. \*\*Verified Alert Telemetry:\*\* Inspected both alerts in Wazuh Discover (Table view) to confirm source host, user context (`amit`), exact command, and file hashes.

2\. \*\*Checked File Integrity:\*\* Confirmed `/home/amit/fim-test/custom\_rule\_test.txt` contained benign test text (`NEXORA custom rule test`).

3\. \*\*Validated Rule Logic:\*\* Confirmed custom XML rules (`nexora\_rules.xml`) properly enriched parent rules `554` and `5404` with MITRE ATT\&CK tags and elevated severity to Level `10`.

4\. \*\*Recommended Hardening (Production):\*\*

&#x20;  - Restrict `sudo` privileges to least-privilege commands in `/etc/sudoers`.

&#x20;  - Enable automated active-response blocking or alerting on repeated Level 10+ `nexora` group events.

&#x20;  - Monitor `/home/\*/fim-test/` and sensitive system directories continuously for unexpected tool drops.



\## Evidence

\- \*\*Rule `100202` Alert:\*\* \[`../07-Screenshots/06-custom-rule-100202.png`](../07-Screenshots/06-custom-rule-100202.png)

\- \*\*Rule `100201` Alert:\*\* \[`../07-Screenshots/07-custom-rule-100201.png`](../07-Screenshots/07-custom-rule-100201.png)

