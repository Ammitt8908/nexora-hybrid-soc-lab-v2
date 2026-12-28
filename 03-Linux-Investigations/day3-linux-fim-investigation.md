\# Day 3 – Linux File Integrity Monitoring (FIM) Investigation



\## Setup

\- \*\*Machine:\*\* `ubuntu-lab` (`192.168.31.159`, Wazuh Agent `002`)

\- \*\*SIEM:\*\* Wazuh 4.14.5 (`wazuh-server`)

\- \*\*Date:\*\* December 28, 2026

\- \*\*Monitored Folder:\*\* `/home/amit/fim-test` (`realtime="yes"`)

\- \*\*Log Source:\*\* `syscheck` (`syscheck\_new\_entry`)



\## What Happened

While testing Linux File Integrity Monitoring (FIM) on `ubuntu-lab`, I noticed `/etc` wasn't set to real-time monitoring in `ossec.conf`, but `/home/amit/fim-test` was. I created a test file (`/home/amit/fim-test/test1.txt`), and Wazuh detected it right away and fired \*\*Rule 554\*\*.



\## Alert Details

\- \*\*Rule ID:\*\* `554`

\- \*\*Rule Description:\*\* File added to the system.

\- \*\*Rule Level:\*\* `5`

\- \*\*Rule Groups:\*\* `ossec`, `syscheck`, `syscheck\_entry\_added`, `syscheck\_file`

\- \*\*File Path:\*\* `/home/amit/fim-test/test1.txt`

\- \*\*Event / Mode:\*\* `added` (`realtime`)

\- \*\*Owner / Permissions:\*\* `amit` (`uid 1000` / `gid 1000`), `rw-rw-r--`

\- \*\*Size:\*\* `26` bytes

\- \*\*MD5:\*\* `bb316fc9dfdfa9beb21dbbc481cccf47`

\- \*\*SHA1:\*\* `ec6217bdf2f47d2b7e5beeaea23d06774e4ad689`

\- \*\*Timestamp:\*\* `Dec 28, 2026 @ 19:48:23.726`

\- \*\*Screenshot:\*\* `../07-Screenshots/05-day3-linux-fim-file-added.png`



\## Notes \& Takeaway

This confirmed real-time FIM works properly on `ubuntu-lab` when a folder has `realtime="yes"` configured in `ossec.conf`. In a real environment, Rule `554` helps catch unauthorized scripts, backdoors, or unexpected files dropped into sensitive folders right as they happen.

