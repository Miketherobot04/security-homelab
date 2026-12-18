# security-homelab
Hands-on blue-team labs, all running on virtual machines.

| Lab | Tools | Skills shown |
|---|---|---|
| [01 SOC Analyst Lab](01-soc-analyst-lab/) | Splunk, Sysmon, Atomic Red Team | Log ingestion, detection engineering, MITRE ATT&CK |
| [02 Vulnerability Management Lab](02-vuln-management-lab/) | Nessus Essentials | Scanning, triage, remediation, rescanning |
| [03 Compliance Lab](03-compliance-lab/) | DISA STIGs, Nessus | Hardening, audit, evidence |
| [AI Agents](ai-agents/) | Claude API | Automated alert/vuln triage |

## Lab environment
- Hypervisor: VirtualBox or VMware (host-only/NAT network, isolated from home LAN)
- VMs: Windows 10/11 (target), Ubuntu Server (Splunk), Kali (optional attacker)
