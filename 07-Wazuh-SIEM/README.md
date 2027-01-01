# Wazuh SIEM/XDR – Windows Endpoint Security Monitoring

## Project Overview

This project demonstrates the implementation of a Security Operations Center (SOC) home lab using Wazuh SIEM/XDR, VMware Workstation and Windows 11.

The objective was to establish a centralized security monitoring environment capable of collecting, analyzing and detecting security events from a Windows endpoint.

Throughout the project, I implemented network segmentation, configured secure dashboard access, deployed a Windows security agent, troubleshot enrollment failures and validated Windows authentication monitoring.

## Project Status

**Windows endpoint enrollment verified. Wazuh services recovered after a later outage; reboot persistence and fresh Windows Application telemetry verified in HD-009; trusted client HTTPS restored in HD-010; remoted stale PID recovered and matched Windows Security events verified in HD-012.**

## Objectives

- Deploy a centralized Wazuh SIEM/XDR environment.
- Establish isolated communication between virtual machines.
- Implement trusted SSL/TLS dashboard access.
- Deploy and register a Wazuh Windows agent.
- Collect Windows security telemetry.
- Detect and investigate failed authentication events.
- Apply structured troubleshooting and root cause analysis.

## Technologies Used

| Technology | Purpose |
|---|---|
| Wazuh SIEM/XDR | Centralized security monitoring |
| VMware Workstation | Virtualization and network segmentation |
| Windows 11 | Monitored endpoint |
| Linux | Wazuh server environment |
| PowerShell | Windows administration |
| Bash | Linux administration |
| OpenSSL | Certificate generation and validation |
| Windows Event Viewer | Security event analysis |
| Kali Linux | Planned security simulations |

## Lab Architecture

The environment uses NAT networking for internet connectivity and host-only networking for isolated security monitoring.

| System | Role | IP Address |
|---|---|---|
| Physical Windows Host | SOC analyst workstation | 192.168.168.1 |
| Wazuh OVA | SIEM/XDR server | 192.168.168.10 |
| WIN11-HELPDESK | Monitored endpoint | VMnet1 subnet |
| Kali Linux | Future security testing | Pending integration |

See the [Network Architecture](architecture/network-diagram.md) for additional details.

## Project Documentation

| Phase | Documentation |
|---|---|
| 01 | [Wazuh Server Setup](documentation/01-wazuh-server-setup.md) |
| 02 | [Network Configuration](documentation/02-network-configuration.md) |
| 03 | [SSL/TLS Certificate Remediation](documentation/03-ssl-tls-remediation.md) |
| 04 | [Windows Agent Installation](documentation/04-windows-agent-installation.md) |
| 05 | [Agent Troubleshooting](documentation/05-agent-troubleshooting.md) |
| 06 | [Authentication Monitoring](documentation/06-authentication-monitoring.md) |
| 07 | [Windows VM Network Connectivity Troubleshooting](documentation/07-windows-vm-network-connectivity-troubleshooting.md) |

[Screenshot gallery](screenshots/screenshots.md) · [Recovery evidence](screenshots/README.md)

## Security Monitoring Use Case

The initial detection scenario involved generating a failed Windows authentication attempt and investigating the corresponding Windows Security Event ID 4625 using Wazuh.

This exercise demonstrated the workflow of endpoint event generation, security log collection, centralized analysis and alert investigation.

See [Authentication Monitoring](documentation/06-authentication-monitoring.md).

## Challenges Resolved

| Challenge | Resolution |
|---|---|
| Dashboard SSL/TLS trust error | Created a dedicated Certificate Authority and trusted dashboard certificate |
| Certificate IP address mismatch | Configured the appropriate Subject Alternative Name |
| Windows service permission error | Used elevated PowerShell |
| Agent enrollment failure | Corrected the configured Wazuh Manager IP address |
| Authentication monitoring issue | Investigated Windows audit policies and security event logs |
| Audit policy command error | Corrected PowerShell command syntax |

## Skills Demonstrated

- SIEM/XDR administration
- Endpoint security monitoring
- Security log analysis
- Network segmentation
- TCP/IP troubleshooting
- Public Key Infrastructure
- Windows and Linux administration
- Root cause analysis
- Security alert investigation
- Configuration management and recovery planning

## Future Enhancements

- [ ] Microsoft Sysmon integration
- [ ] Microsoft Defender monitoring
- [ ] Advanced PowerShell logging
- [ ] File Integrity Monitoring
- [ ] Vulnerability detection
- [ ] Custom detection rules
- [ ] Controlled security simulations
- [ ] MITRE ATT&CK mapping
- [ ] Incident investigation reports

## References

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Microsoft Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/)
- [MITRE ATT&CK](https://attack.mitre.org/)

## Disclaimer

This project was conducted in an authorized cybersecurity home lab for educational purposes, defensive security monitoring and professional development.

## Next validation

Reboot and fresh Windows Application telemetry validation completed on December 31. Two Windows agents are Active. Targeted Security-channel failed and successful logons verified January 1. Continue file integrity monitoring, Sysmon collection and monitoring rules.


[HD-009 service desk case and event correlation](../05-Help-Desk-Ticketing/case-studies/HD-009-wazuh-agent-disconnected.md) · [Additional Indexer startup timeout](../06-Linux-Administration/troubleshooting/wazuh-indexer-startup/README.md).


## December 31 TLS trust validation and kernel observation

[HD-010 case study](../05-Help-Desk-Ticketing/case-studies/HD-010-untrusted-tls-certificate.md): existing dashboard certificate verified against authorized lab root and correct IP; public CA transfer hash matched; imported only into affected Windows user's Root store. Trusted browser access and two active agents verified; Windows curl revocation availability limitation documented. [Supplemental kernel watchdog soft lockup](../06-Linux-Administration/troubleshooting/wazuh-kernel-soft-lockup/README.md) recorded separately with later active service/agent snapshot; root cause and permanent remediation unverified.


## January 1 remoted recovery and authentication correlation

[Actual stale PID finding](../06-Linux-Administration/troubleshooting/wazuh-remoted-stale-pid/README.md): service status misleading, stale PID 6119 belonged to another process; manager restart restored remoted PID 8392 and TCP 1514. [HD-012](../05-Help-Desk-Ticketing/case-studies/HD-012-suspicious-authentication-activity.md) matched Windows Security Event 4625 record 100511 and Event 4624 record 100515 to Wazuh rules 60122 and 60118. Verified two agents active and fresh telemetry; separate requester-approved GLPI closure. Long-term recurrence and any link to kernel soft lockup unverified.
