# NEXORA - Hybrid SOC Lab v2: Architecture

## 1. Lab Overview
A multi-OS hybrid Security Operations Center (SOC) lab built in Oracle VirtualBox using Bridged Networking (persistent DHCP leases), preparing to integrate AWS CloudTrail, IAM, and Security Group logs into Wazuh SIEM.

## 2. Environment Inventory (Verified Dec 20, 2026)
| Machine Name | Role | OS / Software | IP Address | Wazuh Agent ID | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Wazuh Manager | SIEM Server | Wazuh v4.14.5 OVA | 192.168.31.144 | 000 (Internal) | Active |
| Windows-Lab | Windows Endpoint | Windows 11 Enterprise Eval + Sysmon | 192.168.31.46 | 001 | Active |
| ubuntu-lab | Linux Endpoint | Ubuntu 24.04.5 LTS | 192.168.31.159 | 002 | Active |
| Kali Linux | Attacker VM | Kali Linux | TBD (DHCP) | N/A | Standby |

## 3. Repository Structure
- `01-Architecture/` — Lab inventory, network layout, and validation notes
- `02-Windows-Investigations/` — Brute-force and PowerShell investigations
- `03-Linux-Investigations/` — SSH attack and auth log analysis
- `04-AWS-Security/` — CloudTrail, IAM, and Security Group investigations
- `05-Multi-Source-Incident/` — Correlated cross-platform attack timeline
- `06-Detection-Rules/` — Custom Wazuh XML rules
- `07-Screenshots/` — Evidence screenshots (`01-day1-endpoints-active.png`)
- `08-Incident-Reports/` — Final incident reports

## 4. Day 1 Validation Evidence
- Both `Windows-Lab` (001) and `ubuntu-lab` (002) confirmed **Active** in Wazuh v4.14.5 (`07-Screenshots/01-day1-endpoints-active.png`).
