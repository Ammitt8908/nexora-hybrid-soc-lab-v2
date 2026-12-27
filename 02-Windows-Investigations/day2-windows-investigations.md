\# Day 2 Windows Investigation: Failed Logons \& Privilege Discovery



\## Overview

\- \*\*Endpoint:\*\* Windows-Lab (`192.168.31.46`, Agent ID `001`)

\- \*\*SIEM:\*\* Wazuh 4.14.5 (`wazuh-server`)

\- \*\*Date:\*\* December 24, 2026

\- \*\*Telemetry Sources:\*\* Windows Security Event Log \& Microsoft-Windows-Sysmon/Operational



\## Findings



\### 1. Failed Logon Attempts (Event ID 4625)

\- \*\*Observation:\*\* Multiple failed logon events were ingested from `Windows-Lab` and surfaced in the Wazuh dashboard.

\- \*\*Evidence:\*\* `../07-Screenshots/02-day2-windows-4625-alerts.png`

\- \*\*MITRE ATT\&CK:\*\* T1110 – Brute Force / Password Guessing (if repeated across accounts)



\### 2. Local Administrator Group Discovery (Sysmon Event ID 1 / Rule 92033)

\- \*\*Timestamp (UTC):\*\* `2026-12-24 14:20:48.230`

\- \*\*Rule Triggered:\*\* Wazuh Rule `92033` (Level 3) – \*Discovery activity spawned via powershell execution\*

\- \*\*Parent Process:\*\* `C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe`

\- \*\*Process Executed:\*\* `C:\\Windows\\System32\\net1.exe`

\- \*\*Command Line:\*\* `net1.exe localgroup administrators`

\- \*\*Hashes:\*\*

&#x20; - MD5: `158D8954503C803C0840DD424FB608FB`

&#x20; - SHA256: `8489DB35375D898314EB8F7CD9E0CBD3866475F4E252865F00F649B0`

\- \*\*Evidence:\*\* `../07-Screenshots/03-day2-sysmon-event1-process-creation.png`

\- \*\*MITRE ATT\&CK:\*\* T1069.001 – Permission Groups Discovery: Local Groups



\## Analyst Assessment \& Next Steps

\- In this lab exercise, the `net1.exe` discovery command was intentionally executed by `LabAdmin` to validate Sysmon-to-Wazuh alerting.

\- In a production environment, `net1.exe` spawning from `powershell.exe` to enumerate local administrators warrants checking the user's normal activity and reviewing surrounding authentication logs (Event IDs 4624/4625).

\- \*\*Recommended Tuning:\*\* Escalate alert severity if the same parent/child pattern occurs outside authorized admin accounts or alongside failed logon bursts.

