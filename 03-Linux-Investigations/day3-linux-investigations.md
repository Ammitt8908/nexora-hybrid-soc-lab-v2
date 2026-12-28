\# Day 3 – Linux Failed Sudo Investigation



\## Setup

\- \*\*Machine:\*\* `ubuntu-lab` (`192.168.31.159`, Wazuh Agent `002`)

\- \*\*SIEM:\*\* Wazuh 4.14.5 (`wazuh-server`)

\- \*\*Date:\*\* December 28, 2026

\- \*\*Log Source:\*\* `journald` (decoded by `sudo`)



\## What Happened

While checking Linux alert logging from `ubuntu-lab`, I ran `sudo ls /root` as the user `amit` and typed the wrong password three times in a row. Wazuh picked up the logs from `journald` and fired \*\*Rule 5404\*\*.



\## Alert Details

\- \*\*Rule ID:\*\* `5404`

\- \*\*Rule Description:\*\* Three failed attempts to run sudo

\- \*\*Rule Groups:\*\* `syslog`, `sudo`

\- \*\*User:\*\* `amit` trying to run as `root`

\- \*\*Command Attempted:\*\* `/usr/bin/ls /root`

\- \*\*Terminal / Directory:\*\* `tty1` from `/home/amit`

\- \*\*Log Timestamp:\*\* `Dec 28 12:34:28`

\- \*\*Raw Log:\*\* `Dec 28 12:34:28 ubuntu-lab sudo\[2279]: amit : 3 incorrect password attempts ; TTY=tty1 ; PWD=/home/amit ; USER=root ; COMMAND=/usr/bin/ls /root`

\- \*\*Screenshot:\*\* `../07-Screenshots/04-day3-linux-sudo-failed-auth.png`



\## Notes \& Takeaway

In this lab, the three failed password attempts were intentional to make sure `ubuntu-lab` was sending logs to Wazuh properly. In a real workplace environment, seeing Rule `5404` means someone tried to get `root` access and failed three times—I would check if that user actually has `sudo` access, look at recent logins around the same time, and reach out to the user if anything looks off.

