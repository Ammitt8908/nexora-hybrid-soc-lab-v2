# Custom Wazuh Detection Rules (`nexora_rules.xml`)

Custom XML detection rules created for **NEXORA Hybrid SOC Lab v2** on `wazuh-server` (Wazuh 4.14.5) in `/var/ossec/etc/rules/nexora_rules.xml`.

## Rules Overview
- **Rule `100201` (Level 10) – Sensitive Path `sudo` Failures**
  - Parent rule: `5404`
  - Matches: `/root`, `/etc/shadow`, `/etc/sudoers`
  - MITRE ATT&CK: `T1548.003` (Abuse Elevation Control Mechanism: Sudo and Sudo Caching)
- **Rule `100202` (Level 10) – Monitored Directory File Drop**
  - Parent rule: `554`
  - Matches: Files added inside `/home/amit/fim-test/`
  - MITRE ATT&CK: `T1105` (Command and Control: Ingress Tool Transfer)

## Validation Evidence (Rule `100202`)
- **Agent:** `ubuntu-lab` (`192.168.31.159`, Agent `002`)
- **File Path:** `/home/amit/fim-test/custom_rule_test.txt`
- **Event / Mode:** `added` (`realtime`)
- **Timestamp:** `Dec 29, 2026 @ 18:27:45.641`
- **MD5:** `42e5b5c6fb9faac4cb6afc3184fd42b0`
- **Screenshot:** `../07-Screenshots/06-custom-rule-100202.png`

## Validation Evidence (Rule `100201`)
- **Agent:** `ubuntu-lab` (`192.168.31.159`, Agent `002`)
- **Command:** `/usr/bin/ls /root`
- **User:** `amit` → `root` (`tty1`)
- **Timestamp:** `Dec 29, 2026 @ 19:29:57.692`
- **Screenshot:** `../07-Screenshots/07-custom-rule-100201.png`