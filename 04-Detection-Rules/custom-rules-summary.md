\# Custom Wazuh Detection Rules (`nexora\_rules.xml`)



Custom XML detection rules created for \*\*NEXORA Hybrid SOC Lab v2\*\* on `wazuh-server` (Wazuh 4.14.5) in `/var/ossec/etc/rules/nexora\_rules.xml`.



\## Rules Overview

\- \*\*Rule `100201` (Level 10) – Sensitive Path `sudo` Failures\*\*

&#x20; - Parent rule: `5404`

&#x20; - Matches: `/root`, `/etc/shadow`, `/etc/sudoers`

&#x20; - MITRE ATT\&CK: `T1548.003` (Abuse Elevation Control Mechanism: Sudo and Sudo Caching)

\- \*\*Rule `100202` (Level 10) – Monitored Directory File Drop\*\*

&#x20; - Parent rule: `554`

&#x20; - Matches: Files added inside `/home/amit/fim-test/`

&#x20; - MITRE ATT\&CK: `T1105` (Command and Control: Ingress Tool Transfer)



\## Validation Evidence (Rule `100202`)

\- \*\*Agent:\*\* `ubuntu-lab` (`192.168.31.159`, Agent `002`)

\- \*\*File Path:\*\* `/home/amit/fim-test/custom\_rule\_test.txt`

\- \*\*Event / Mode:\*\* `added` (`realtime`)

\- \*\*Timestamp:\*\* `Dec 29, 2026 @ 18:27:45.641`

\- \*\*MD5:\*\* `42e5b5c6fb9faac4cb6afc3184fd42b0`

\- \*\*Screenshot:\*\* `../07-Screenshots/06-custom-rule-100202.png`

