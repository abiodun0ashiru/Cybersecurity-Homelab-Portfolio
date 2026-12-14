# wazuh-windows-endpoint-monitoring 
# Wazuh SIEM/XDR – Windows Endpoint Security Monitoring

## 1. Project Overview

This project demonstrates the deployment and configuration of a Wazuh SIEM/XDR solution within a virtualized cybersecurity home lab using VMware Workstation.

The primary objective was to integrate a Windows 11 endpoint with a Wazuh Manager, establish secure communication, collect Windows security events and validate threat detection through simulated authentication failures.

The project also involved troubleshooting network connectivity, Windows service permissions, agent enrollment failures, SSL/TLS certificates and Windows security auditing.

## 2. Project Objectives

- Deploy and configure a centralized Wazuh security monitoring platform.
- Establish isolated communication between virtual machines.
- Configure secure HTTPS access to the Wazuh Dashboard.
- Install and register a Wazuh agent on a Windows 11 endpoint.
- Collect and analyze Windows security event logs.
- Troubleshoot agent connectivity and enrollment failures.
- Validate security monitoring through simulated failed authentication attempts.
- Establish a recoverable virtual machine baseline using VMware snapshots.

## 3. Technologies and Tools Used

| Technology | Purpose |
|---|---|
| VMware Workstation | Virtualization and network segmentation |
| Wazuh OVA | Centralized SIEM/XDR platform |
| Wazuh Manager v4.14.11 (rc2) | Security event analysis and agent management |
| Wazuh Indexer | Security data indexing and storage |
| Wazuh Dashboard | Security monitoring and alert investigation |
| Wazuh Windows Agent | Endpoint security data collection |
| Windows 11 | Monitored endpoint |
| Linux | Wazuh server operating environment |
| PowerShell | Windows administration and troubleshooting |
| Bash | Linux administration and troubleshooting |
| OpenSSL | SSL/TLS certificate generation and validation |
| SSH/SCP | Secure remote access and file transfer |
| Windows Event Viewer | Security event validation |
| Windows Audit Policy | Authentication event auditing |

## 4. Home Lab Architecture

The lab was designed using NAT and host-only network adapters to provide internet connectivity while maintaining isolated communication between virtual machines.

| Device | Role | IP Address |
|---|---|---|
| Physical Windows Host | SOC analyst workstation | 192.168.168.1 (VMnet1) |
| Wazuh OVA – eth0 | NAT interface | 192.168.77.131 |
| Wazuh OVA – eth1 | Host-only interface | 192.168.168.10 |
| WIN11-HELPDESK | Monitored Windows endpoint | VMnet1 subnet |
| Kali-Linux-HomeLab | Future security testing platform | Not yet integrated |

### Network Configuration

- **NAT:** Provides internet connectivity for software downloads and system updates.
- **Host-only (VMnet1):** Provides isolated communication between the Wazuh server, Windows host and monitored virtual machines.
- **Host-only subnet:** 192.168.168.0/24
- **Subnet mask:** 255.255.255.0

### Required Communication Ports

| Port | Protocol | Purpose |
|---|---|---|
| 443 | TCP | Wazuh Dashboard HTTPS access |
| 1514 | TCP | Wazuh agent communication |
| 1515 | TCP | Wazuh agent enrollment |
| 22 | TCP | SSH and secure file transfer |

## 5. Wazuh OVA Configuration

The Wazuh OVA was configured with two network interfaces:

- eth0 configured as NAT.
- eth1 configured as host-only with a static IP address of 192.168.168.10.

The static IP was selected to match the VMware VMnet1 subnet and provide a consistent destination for endpoint communication.

Network configuration was verified using:

```bash
ip addr
ip route
```

Wazuh services were verified using:

```bash
sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat
```

The Wazuh Manager version was confirmed using:

```bash
sudo /var/ossec/bin/wazuh-control info
```

Result:

```text
WAZUH_VERSION="v4.14.11"
WAZUH_REVISION="rc2"
WAZUH_TYPE="server"
```

The manager's communication and enrollment ports were verified using:

```bash
sudo ss -lntp | grep -E ':(1514|1515)\b'
```

Both TCP ports 1514 and 1515 were confirmed to be listening.

## 6. Securing Wazuh Dashboard Access

During initial dashboard access, Google Chrome displayed the following certificate error:

```text
NET::ERR_CERT_AUTHORITY_INVALID
```

Investigation also revealed that the original dashboard certificate did not contain the configured host-only IP address in its Subject Alternative Name (SAN).

### Remediation

- Backed up the original dashboard certificates and configuration.
- Created a dedicated private Certificate Authority using OpenSSL.
- Generated a new dashboard private key and certificate signing request.
- Configured the certificate SAN to include 192.168.168.10.
- Signed the dashboard certificate using the private CA.
- Updated the Wazuh Dashboard SSL certificate configuration.
- Preserved the original internal Wazuh certificate trust configuration.
- Restarted and verified the dashboard service.
- Transferred the public CA certificate to the Windows host using SCP.
- Imported the CA certificate into the Windows Trusted Root Certification Authorities store.
- Validated secure browser access.

Dashboard URL:

```text
https://192.168.168.10
```

A Windows curl revocation-check error was also encountered because the private CA did not provide CRL or OCSP information.

The connection was tested using:

```powershell
curl.exe --ssl-revoke-best-effort -I https://192.168.168.10
```

This allowed testing without globally disabling Windows certificate validation.

**Known limitation:** Certificate revocation infrastructure has not yet been implemented.

A VMware snapshot was created after establishing the working configuration.

## 7. Windows Endpoint Network Preparation

The Windows 11 virtual machine, WIN11-HELPDESK, was configured with NAT and host-only network connectivity.

The network configuration was verified using:

```powershell
ipconfig /all
```

Connectivity to the Wazuh Manager was tested using:

```powershell
ping 192.168.168.10
```

Agent communication and enrollment connectivity were verified using:

```powershell
Test-NetConnection 192.168.168.10 -Port 1514
```

```powershell
Test-NetConnection 192.168.168.10 -Port 1515
```

Both TCP connectivity tests were successful.

## 8. Wazuh Agent Installation

The Windows agent deployment was prepared using the Wazuh Dashboard agent deployment workflow.

### Deployment Parameters

| Parameter | Value |
|---|---|
| Operating system | Windows 11 |
| Manager address | 192.168.168.10 |
| Registration server | 192.168.168.10 |
| Intended agent name | WIN11-HELPDESK |
| Agent group | default |
| Communication protocol | TCP |
| Communication port | 1514 |
| Enrollment port | 1515 |

The following PowerShell commands illustrate the intended installation procedure using the matching manager version.

### Download the Windows Agent

```powershell
Invoke-WebRequest -Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi" -OutFile "$env:TEMP\wazuh-agent.msi"
```

### Install the Agent

```powershell
msiexec.exe /i "$env:TEMP\wazuh-agent.msi" /q WAZUH_MANAGER="192.168.168.10" WAZUH_REGISTRATION_SERVER="192.168.168.10" WAZUH_AGENT_NAME="WIN11-HELPDESK"
```

The installed agent package version was not independently verified. For reproducibility, the available installer and its compatibility with the manager should be confirmed before deployment.

### Start the Agent Service

```powershell
Start-Service -Name WazuhSvc
```

### Configure Automatic Startup

```powershell
Set-Service -Name WazuhSvc -StartupType Automatic
```

### Verify the Agent Service

```powershell
Get-Service -Name WazuhSvc
```

Expected service status:

```text
Running   WazuhSvc   Wazuh
```

## 9. Troubleshooting and Remediation

Several technical issues were encountered during the deployment process.

### Issue 1: Windows Service Permission Error

Attempting to start the Wazuh agent initially returned:

```text
Cannot open WazuhSvc service on computer '.'.
```

The issue was consistent with insufficient administrative privileges.

### Resolution

PowerShell was reopened with administrative privileges.

Administrative access was verified using:

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

The agent service was then started and its status verified.

### Issue 2: Windows Agent Not Registering

The Wazuh Manager initially displayed only its local agent.

```bash
sudo /var/ossec/bin/agent_control -l
```

Initial result:

```text
ID: 000, Name: wazuh-server (server),
IP: 127.0.0.1, Active/Local
```

The Windows agent was not listed.

### Root Cause Analysis

Network connectivity tests confirmed that TCP ports 1514 and 1515 were reachable.

The agent configuration was inspected using:

```powershell
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.conf" -Pattern "<client>" -Context 0,35
```

The configuration revealed an incorrect manager IP address:

```xml
<server>
  <address>192.168.77.2</address>
  <port>1514</port>
  <protocol>tcp</protocol>
</server>
```

The agent was attempting to communicate with an address believed to be the VMware NAT gateway instead of the Wazuh Manager.

The agent logs were inspected using:

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 50
```

The logs repeatedly displayed:

```text
INFO: Requesting a key from server: 192.168.77.2

ERROR: (1208): Unable to connect to enrollment service at '[192.168.77.2]:1515'
```

This confirmed that the agent was attempting enrollment using the wrong destination.

### Resolution

The agent service was stopped:

```powershell
Stop-Service -Name WazuhSvc
```

The original configuration was backed up:

```powershell
Copy-Item "C:\Program Files (x86)\ossec-agent\ossec.conf" "C:\Program Files (x86)\ossec-agent\ossec.conf.bak"
```

The configuration file was opened:

```powershell
notepad.exe "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

The incorrect manager address was replaced with the Wazuh server's host-only static IP address.

Corrected configuration:

```xml
<server>
  <address>192.168.168.10</address>
  <port>1514</port>
  <protocol>tcp</protocol>
</server>
```

The agent service was restarted:

```powershell
Start-Service -Name WazuhSvc
```

The configuration and agent logs were checked again.

This remediation corrected the destination used for agent communication and enrollment without requiring agent reinstallation, firewall changes or modifications to the Wazuh Manager.

## 10. Agent Enrollment and Monitoring Validation

The registered agents were checked from the Wazuh server using:

```bash
sudo /var/ossec/bin/agent_control -l
```

Active agents were checked using:

```bash
sudo /var/ossec/bin/agent_control -lc
```

The Windows endpoint was also checked through:

**Wazuh Dashboard → Agents management → Summary**

Successful deployment was reported following remediation.

The agent was able to communicate with the centralized Wazuh monitoring platform.

## 11. Windows Security Event Monitoring

The Windows agent configuration was inspected to confirm collection of Windows event channels, including Security and Application logs.

Authentication monitoring was selected as the initial security detection use case.

### Test Scenario: Failed Windows Authentication

| Attribute | Description |
|---|---|
| Test objective | Validate failed authentication detection |
| Endpoint | WIN11-HELPDESK |
| Log source | Windows Security Event Log |
| Windows Event ID | 4625 |
| Event description | An account failed to log on |
| Monitoring platform | Wazuh |
| Test environment | Authorized isolated home lab |

An initial failed authentication test was performed using:

```powershell
runas /user:.\WazuhTestNonexistent cmd.exe
```

The failed login event was not initially observed, requiring further troubleshooting.

## 12. Windows Audit Policy Troubleshooting

The Windows authentication audit policy was investigated using:

```powershell
auditpol /get /subcategory:"Logon"
```

An initial syntax error occurred because an extra space was inserted after the subcategory parameter.

```text
Error 0x00000057 occurred:
The parameter is incorrect.
```

The command syntax was corrected by removing the extra space.

If failure auditing is disabled, it can be enabled using:

```powershell
auditpol /set /subcategory:"Logon" /failure:enable
```

The audit policy can then be verified again:

```powershell
auditpol /get /subcategory:"Logon"
```

The actual final audit policy output was not retained in the documented results.

### Generate and Verify Failed Authentication Events

A failed Windows password authentication attempt can be generated in the isolated lab.

The Windows Security log was queried using:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} -MaxEvents 5 | Format-List TimeCreated,Id,Message
```

Recent failed authentication events can also be filtered using:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625; StartTime=(Get-Date).AddMinutes(-10)} -MaxEvents 5 | Format-List TimeCreated,Id,Message
```

### Validate Wazuh Alert Generation

The Wazuh Manager alert log can be searched using:

```bash
sudo grep '"eventID":"4625"' /var/ossec/logs/alerts/alerts.json | tail -n 5
```

### Investigate the Event in Wazuh

Navigate to:

**Wazuh Dashboard → Threat hunting**

Set the appropriate time range and apply the following search filter:

```text
data.win.system.eventID: "4625"
```

To filter by the intended endpoint name:

```text
agent.name: "WIN11-HELPDESK" AND data.win.system.eventID: "4625"
```

Successful operation was reported after authentication monitoring troubleshooting.

## 13. Security Monitoring Workflow

The implemented security monitoring workflow consists of:

1. Windows generates a security event.
2. The Wazuh agent collects the Windows event.
3. The agent forwards security telemetry to the Wazuh Manager.
4. The manager analyzes the event against security detection rules.
5. Matching alert-generating events are forwarded to the Wazuh Indexer.
6. The Wazuh Dashboard provides centralized alert visualization and investigation.

This demonstrates the fundamental workflow used in Security Operations Centers for endpoint security monitoring and alert investigation.

## 14. Project Results

- [x] Configured VMware virtual networking.
- [x] Established a static Wazuh Manager IP address.
- [x] Secured Wazuh Dashboard HTTPS access.
- [x] Created a VMware recovery snapshot.
- [x] Installed the Windows Wazuh agent.
- [x] Troubleshot Windows service permissions.
- [x] Verified agent communication and enrollment ports.
- [x] Diagnosed incorrect agent manager configuration.
- [x] Corrected agent enrollment connectivity.
- [x] Established Windows endpoint monitoring.
- [x] Troubleshot Windows authentication auditing.
- [x] Reported successful failed authentication monitoring.

## 15. Skills Demonstrated

### Security Operations

- SIEM/XDR deployment and administration
- Endpoint security monitoring
- Security event collection
- Windows authentication monitoring
- Security alert investigation
- Log analysis
- Root cause analysis
- Security configuration troubleshooting

### Networking

- TCP/IP networking
- Static IP addressing
- Subnetting
- NAT and host-only networking
- Network segmentation
- TCP port verification
- Network connectivity troubleshooting

### System Administration

- Linux administration
- Windows administration
- PowerShell scripting
- Bash command-line operations
- Windows service management
- Configuration file management
- Windows audit policy management
- Virtual machine snapshot management

### Cryptography and Secure Communication

- Public Key Infrastructure (PKI)
- SSL/TLS certificate generation
- Certificate Authority management
- Certificate chain validation
- Subject Alternative Name configuration
- Windows certificate trust management
- Secure Shell and SCP

## 16. Lessons Learned

- Static IP addresses must be compatible with the configured network subnet.
- Successful network connectivity does not guarantee successful application communication.
- Incorrect manager addresses can prevent Wazuh agent enrollment even when required ports are accessible.
- Windows service administration requires appropriate privileges.
- Endpoint security monitoring depends on the availability of relevant operating system telemetry.
- Windows audit policies influence which authentication events are generated.
- Configuration backups and VMware snapshots provide useful recovery mechanisms.
- Troubleshooting should follow a structured, evidence-based process before modifying infrastructure.
- A trusted HTTPS certificate does not automatically provide certificate revocation capabilities.

## 17. Future Enhancements

- [ ] Create updated snapshots following successful endpoint deployment.
- [ ] Install and integrate Microsoft Sysmon.
- [ ] Configure Microsoft Defender event monitoring.
- [ ] Enable advanced PowerShell logging.
- [ ] Customize File Integrity Monitoring.
- [ ] Validate vulnerability detection.
- [ ] Develop custom Wazuh detection rules.
- [ ] Perform controlled security simulations using Kali Linux.
- [ ] Map detected activities to MITRE ATT&CK techniques.
- [ ] Develop incident investigation reports.
- [ ] Review network exposure and firewall restrictions.
- [ ] Implement certificate revocation infrastructure.
- [ ] Verify agent package version and review release-candidate compatibility.

## 18. References

- [Wazuh Official Documentation](https://documentation.wazuh.com/)
- [Wazuh Windows Agent Installation](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)
- [Wazuh Windows Deployment Variables](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/deployment-variables/deployment-variables-windows.html)
- [Microsoft Windows Security Auditing – Event ID 4625](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

## Disclaimer

This project was conducted within an authorized cybersecurity home lab for educational purposes, defensive security monitoring and professional development.

## Captured architecture diagram

![Wazuh network architecture](mermaid-diagram.png)

*The diagram shows the Windows endpoint and Wazuh appliance in the VMware lab.*
