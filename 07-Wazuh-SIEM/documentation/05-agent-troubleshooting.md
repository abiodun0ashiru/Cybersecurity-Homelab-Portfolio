# Phase 05 – Wazuh Agent Troubleshooting and Root Cause Analysis

## Objective

Investigate and resolve Windows agent startup and enrollment failures using a structured troubleshooting methodology.

## Incident 01 – Windows Service Startup Failure

### Symptoms

Attempting to start the Wazuh agent returned:

<img width="1016" height="181" alt="12-agent-service-permission-error" src="https://github.com/user-attachments/assets/34b32bee-8f27-4730-a1f8-5b0306f29846" />

### Investigation

The error suggested that PowerShell lacked sufficient privileges to access and start the Windows service.

Administrative privileges were checked using:

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

### Remediation

PowerShell was reopened using Run as administrator.

The service was started and verified:

```powershell
Start-Service -Name WazuhSvc
Get-Service -Name WazuhSvc
```

Subsequent service checks were reported as successful.

### Outcome

The service startup issue was resolved without reinstalling the Windows agent.

---

## Incident 02 – Windows Agent Enrollment Failure

### Symptoms

The Wazuh Manager displayed only its local agent.

```bash
sudo /var/ossec/bin/agent_control -l
```

Observed result:

<img width="906" height="760" alt="04-agent-enrollment-error" src="https://github.com/user-attachments/assets/40f7a035-b0a6-4025-9548-cffd5442b045" />

*Figure 4: Wazuh agent log analysis revealing repeated enrollment failures (Error 1208) caused by communication attempts with an incorrect manager IP address.*

The Windows endpoint was absent from the registered agents list.

### Initial Hypotheses

Potential causes included:

- Agent service failure
- Network connectivity failure
- Firewall restrictions
- Incorrect manager address
- Enrollment service failure
- Agent version incompatibility

### Investigation Step 1 – Verify Agent Service

```powershell
Get-Service -Name WazuhSvc
```

The Windows agent service was reported as running.

### Investigation Step 2 – Verify Connectivity

```powershell
Test-NetConnection 192.168.168.10 -Port 1514
Test-NetConnection 192.168.168.10 -Port 1515
```

Both tests were reported as successful.

<img width="565" height="376" alt="14-tcp-connectivity-tests" src="https://github.com/user-attachments/assets/a008e6eb-3e6e-4835-b0d9-1f761968d656" />

This reduced the likelihood of a network connectivity or firewall issue involving the intended manager address.

### Investigation Step 3 – Verify Manager Listening Ports

```bash
sudo ss -lntp | grep -E ':(1514|1515)\b'
```

Observed results confirmed that wazuh-remoted and wazuh-authd were listening on their respective ports.

### Investigation Step 4 – Inspect Agent Configuration

```powershell
Select-String `
-Path "C:\Program Files (x86)\ossec-agent\ossec.conf" `
-Pattern "<client>" -Context 0,35
```

The following incorrect configuration was identified:

<img width="987" height="714" alt="05-incorrect-agent-configuration" src="https://github.com/user-attachments/assets/ecbfcdaa-f356-4786-9824-1f8e7d5ae807" />

*Figure 5: Inspection of the Windows agent configuration identifying an incorrect Wazuh Manager IP address (192.168.77.2) as the root cause of the enrollment failure.*

### Investigation Step 5 – Analyze Agent Logs

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 50
```

Observed error:

```text
INFO: Requesting a key from server: 192.168.77.2

ERROR: (1208): Unable to connect to enrollment service at '[192.168.77.2]:1515'
```

The error occurred repeatedly.

## Root Cause

The Windows Wazuh agent was configured to communicate with 192.168.77.2 instead of the correct Wazuh Manager host-only IP address, 192.168.168.10.

The incorrect address was consistent with a VMware NAT gateway address.

Although connectivity tests to the correct server were successful, the agent was attempting enrollment against a different destination.

The exact reason the incorrect address was originally configured was not established.

## Remediation

### Step 1 – Stop Agent Service

```powershell
Stop-Service -Name WazuhSvc
```

### Step 2 – Back Up Configuration

```powershell
Copy-Item `
"C:\Program Files (x86)\ossec-agent\ossec.conf" `
"C:\Program Files (x86)\ossec-agent\ossec.conf.bak"
```

### Step 3 – Correct Manager Address

```powershell
notepad.exe "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

The server address was changed from:

```text
192.168.77.2
```

To:

```text
192.168.168.10
```

Corrected configuration:

```xml
<server>
  <address>192.168.168.10</address>
  <port>1514</port>
  <protocol>tcp</protocol>
</server>
```

### Step 4 – Restart the Agent

```powershell
Start-Service -Name WazuhSvc
Get-Service -Name WazuhSvc
```

### Step 5 – Verify Enrollment

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 30
```

From the Wazuh Manager:

```bash
sudo /var/ossec/bin/agent_control -l
sudo /var/ossec/bin/agent_control -lc
```

Successful monitoring operation was subsequently reported.

## Troubleshooting Summary

| Diagnostic Area | Finding |
|---|---|
| Windows agent service | Operational after elevated administration |
| TCP 1514 connectivity | Passed |
| TCP 1515 connectivity | Passed |
| Manager listening ports | Confirmed |
| Agent manager address | Incorrect |
| Agent logs | Enrollment Error 1208 |
| Root cause | Invalid manager destination |
| Remediation | Corrected IP address and restarted agent |

## Project Evidence

Include sanitized screenshots of:

- Windows service permission error
- Initial manager agent list
- Incorrect ossec.conf configuration
- Repeated enrollment Error 1208
- Manager listening ports
- Corrected configuration
- Successful active agent registration

## Outcome

The registration problem was resolved through targeted configuration remediation.

Agent reinstallation, disabling endpoint protection and unnecessary firewall changes were avoided.

## Lessons Learned

An application can fail to communicate even when its destination network is reachable.

Effective troubleshooting requires comparing the intended configuration against actual application settings and observed log messages.

This incident demonstrated structured diagnostics, elimination of hypotheses, root cause identification and controlled remediation.

[Previous: Windows Agent Installation](04-windows-agent-installation.md) | [Next: Authentication Monitoring](06-authentication-monitoring.md)

## Incident 03 – Agent communication after VMware network recovery (2026-12-07)

**Status: Investigation in progress.** Following restoration of VMware NAT/DHCP, DNS, default routing and a successful TCP/1514 test, elevated PowerShell resolved protected agent log access. `Get-Service -Name WazuhSvc` confirmed Running. Agent logs show attempts to the intended manager `192.168.168.10`, with Error 1216 (connection refused on TCP/1514), Error 1208 (enrollment connection failure on TCP/1515), and Warning 4101 (waiting for server reply). Visible errors extend through approximately 20:14:36. Their relationship to the successful TCP test remains unverified; the version warning alone does not establish incompatibility.

Next diagnostics: timestamped TCP tests on both ports, manager service/process status, listening sockets, manager logs, registered agents and version. No reinstallation, firewall changes or registration deletion performed. Agent reconnection and fresh telemetry remain unverified.

![Successful TCP/1514 probe and Windows agent log errors](../screenshots/wazuh-tcp-1514-and-agent-log-access-errors.png)

*TCP/1514 succeeded over Ethernet1 at the time of this test. Separate PowerShell attempts to read the agent log returned path and access errors.*

Evidence: administrator PowerShell log access and running service with connection errors (screenshots pending upload).

### Incident 03 – Manager-side fault isolation

Timestamped Windows tests at 20:28:50 local time on December 7 confirmed ICMP reachability from Ethernet1 (192.168.168.129) to 192.168.168.10, but TCP/1514 and TCP/1515 both failed. Linux interface inspection confirmed eth0 192.168.77.131/24 and eth1 192.168.168.10/24. Manager version v4.14.11, revision rc2, was verified.

`systemctl status wazuh-manager` reported `failed (Result: timeout)` since December 8 01:09:52 UTC, with ExecStart terminated by SIGTERM. `wazuh-control status` showed remoted, authd, db, analysisd and other core processes stopped while apid remained running. `ss` returned no matching listeners on 1514 or 1515. Manager logs and agent_control reported unavailable `queue/db/wdb` socket. Agent ID 001 remained listed with Unknown status.

**Immediate cause:** manager startup timeout and unavailable communication services. Underlying reason for the timeout remains unconfirmed; database corruption and version mismatch are not established. Next steps: inspect RAM, CPU, disk, systemd startup timeout, boot journal, kernel OOM events and indexer/dashboard status before remediation. Recovery and fresh telemetry remain pending.

#### Resource and service diagnostics

Follow-up inspection recorded 3.8 GiB RAM, 2.9 GiB used, 701 MiB available, no swap, four logical CPUs, and 33 GB available on the 50 GB root filesystem (36% used). The kernel journal search returned no matching OOM messages. Manager result remained `timeout`; indexer and dashboard were active. The configured timeout duration was not returned by the initial query. Limited memory headroom is a working hypothesis, not a confirmed root cause. Proposed next step: verify physical host capacity, increase Wazuh VM RAM to 8 GB if feasible, and validate service startup, listeners and agent reconnection. Recovery remains pending.

#### Host capacity assessment

Windows PowerShell (`Get-CimInstance Win32_ComputerSystem`) reported 15.81 GiB of physical host memory. Proposed remediation is to test an 8 GiB Wazuh VM allocation with the other guests powered off, retaining four vCPUs and existing network settings. Host memory headroom must be monitored before restarting other guests. The allocation change and service recovery have not yet been verified.

#### Post-upgrade validation — partial recovery

After increasing guest RAM, `free -h` reported 7.7 GiB total and 2.4 GiB available. The indexer and dashboard were active; TCP 1514 and 1515 were listening, and agent 001 appeared Active. However, systemd still reported `failed (Result: timeout)` for the manager, with its startup script terminated by SIGTERM and several child processes remaining operational. Full recovery is not yet verified. Next steps: inspect the effective `TimeoutStartUSec` and unit configuration, consider a reversible five-minute startup timeout override if the current value is shorter, perform a controlled restart, and validate service status and fresh event ingestion. Memory pressure remains a possible contributing factor rather than a proven root cause.

![Wazuh agent Active and manager ports listening during partial recovery](../screenshots/wazuh-agent-active-and-manager-ports-listening.png)

*Agent 001 appeared Active and TCP/1514 and TCP/1515 were listening after the RAM increase. The manager unit still reported a startup timeout at this checkpoint.*

#### Startup timeout remediation — successful startup result

The vendor unit specifies `TimeoutSec=45`. A persistent systemd drop-in at `/etc/systemd/system/wazuh-manager.service.d/override.conf` sets `[Service]` and `TimeoutStartSec=300`. Effective properties show `TimeoutStartUSec=5min`, `TimeoutStopUSec=45s`, and `Result=success`. Logs show successful indexer connector initialization, vulnerability scanner startup and completed SCA evaluation. The immediate failure mechanism was the startup deadline; the underlying reason for slow initialization remains unconfirmed. A later review of the restart capture verified the manager, indexer and dashboard were all active. Post-remediation endpoint connectivity, fresh event ingestion and reboot persistence remain to be validated.

![Wazuh Manager systemd startup override and successful result](../screenshots/wazuh-systemd-startup-timeout-validation.png)

*Systemd reported a five-minute startup timeout, a 45-second stop timeout, and Result=success after applying the drop-in.*

### Related portfolio evidence

- [SIEM agent connection and enrollment logs](../troubleshooting/telemetry-recovery/README.md)
- [Incident triage and verified service recovery](../../08-Threat-Detection-and-Incident-Response/incident-reports/monitoring-service-outage/README.md)
- [Host and VM resource diagnostics and the systemd override](../../06-Linux-Administration/troubleshooting/wazuh-startup/README.md)


### Final verification — 2026-12-31 (Step 12.7)

The previous pending checks are now verified: following an additional Indexer startup timeout and its persistent 180 → 300-second override, the controlled reboot at 20:13 UTC left Manager, Indexer and Dashboard active, communication ports listening and both enrolled agents Active. Manager and Indexer both reported a five-minute effective start timeout and successful result. Windows Application Event 16384 at 15:41:13 Eastern was matched to Rule 60642 in Threat Hunting after the reboot. The failed-logon test did not generate local 4625 and is not claimed as a successful detection. GLPI #39 was solved by Security Analyst and closed by Employee06. [Full case and timestamped evidence](../../05-Help-Desk-Ticketing/tickets/step12-technical-incidents-runbook.md#hd-009--wazuh-agent-disconnected) · [Indexer-specific troubleshooting](../../06-Linux-Administration/troubleshooting/wazuh-indexer-startup/README.md).


## Incident 04 — Missing remoted TCP listener despite active manager (2027-01-01)

Agent 001 disconnected with TCP 1514 refused. Manager status reported remoted running despite no process or listener; stale PID record 6119 referenced actual wazuh-execd process. Manager restart restored remoted PID 8392, TCP 1514 and existing agent connectivity; fresh Windows Security events verified. [Full Linux troubleshooting case](../../06-Linux-Administration/troubleshooting/wazuh-remoted-stale-pid/README.md) · [HD-012 correlation](../../05-Help-Desk-Ticketing/case-studies/HD-012-suspicious-authentication-activity.md). Origin of stale file and relationship to previous kernel stall not established.
