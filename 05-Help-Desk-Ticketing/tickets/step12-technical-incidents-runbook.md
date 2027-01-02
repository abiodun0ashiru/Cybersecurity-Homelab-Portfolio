# Step 12 — Technical incident execution (through 12.10)

**Checkpoint: 2027-01-02.** Seven controlled homelab incidents, one diagnostic case and one prior Wazuh availability incident with fresh recovery verification on WIN11-HELPDESK, managed in GLPI via separate fictional employee and technician accounts. Technical execution and ticket lifecycle are documented separately from the eight retrospective AD records and earlier configuration/workflow tests. GLPI history timestamps below are as displayed (timezone not independently verified); later screenshots are supplemental retests, not newly created tickets or backdated audit entries.

## Step 12.1 — Baseline queue

The pre-execution queue showed 20 tickets, 11 assigned and nine closed (eight retrospective cases and the separate #33 closure test). This is a snapshot, not service-desk throughput. See [baseline queue](../screenshots/211-step12-baseline-queue.webp).

| Step | Incident | GLPI ID | Requester | Assigned group / technician | Final status |
| --- | --- | --- | --- | --- | --- |
| 12.2 | HD-003 Network Connectivity Failure | 34 | Employee01 | L2 Infrastructure / Infrastructure Technician | Closed |
| 12.3 | HD-005 Workstation Performance Degradation | 35 | Employee02 | L1 IT Service Desk / Help Desk Technician | Closed |
| 12.4 | HD-006 Printer Not Responding | 36 | Employee03 | L1 IT Service Desk / Help Desk Technician | Closed |
| 12.5 | HD-007 Application Fails to Launch | 37 | Employee04 | L1 IT Service Desk / Help Desk Technician | Closed |
| 12.6 | HD-008 Windows Update Failure | 38 | Employee05 | L1 IT Service Desk / Help Desk Technician | Closed |
| 12.7 | HD-009 Wazuh Agent Disconnected | 39 | Employee06 | Security / Security Analyst | Closed |
| 12.8 | HD-010 Untrusted TLS Certificate | 40 | Employee07 | Security / Security Analyst | Closed |
| 12.9 | HD-012 Suspicious Authentication Activity | 42 | Employee08 | Security / Security Analyst | Closed |
| 12.10 | HD-013 Insufficient Disk Space | 43 | Employee09 | L2 - Infrastructure / technician performed work; requester-field discrepancy | Closed |

The first seven are Medium-priority incidents linked to WIN11-HELPDESK; #34, #36, #37, #38, #39 and #40 show P3 SLA assignment/deadlines. HD-012 is High priority with P2 deadlines and the same linked workstation; HD-013 is Medium with P3 deadlines. The technical tests were controlled, not production outages.

## HD-003 — Network connectivity failure

**Step 12.2 · GLPI #34 · Networking > Network Connectivity**

- Reported symptom: workstation unable to communicate with internal lab resources; simulated incident.
- Diagnosis: `Get-NetAdapter`, `Get-NetIPAddress -AddressFamily IPv4` and `Test-NetConnection 192.168.168.30 -Port 443` showed both interfaces initially Up. TCP succeeded via Ethernet1 (192.168.168.129). Disabling Ethernet1 did **not** reproduce a full outage: Windows selected Ethernet0 (192.168.77.130), with TCP still successful.
- Original remediation: re-enable Ethernet1, verify both adapters Up and TCP/443 succeeds over Ethernet1. Technician documented the alternate path, submitted the solution and Employee01 accepted.
- Supplemental reproduction: from the local VM console, both interfaces were disabled, producing failed ping and TCP/443. On re-enabling both, Ethernet1 temporarily reported Dormant and ping succeeded while TCP still failed. After stabilization, both were Up and TCP/443 succeeded over Ethernet1. This validates loss/recovery of **TCP reachability**, not a successful HTTPS login or all internal services. The alternate path is not proof of an engineered high-availability design.
- GLPI audit (Dec 28): submitted 00:38; technician assigned and asset linked; technician follow-up 00:49; Processing → Solved 00:55; Employee01 accepted and Closed 00:56. Later outage reproduction is additional technical evidence, not part of the original closure history.

![Full adapter outage after both adapters disabled](../screenshots/212f-hd003-full-outage-redacted.webp)

*Supplemental simulation — both adapters disabled and TCP/443 failed.*

![Full network recovery](../screenshots/212h-hd003-full-recovery-redacted.webp)

*Both adapters Up and TCP/443 successful through Ethernet1.*

| Evidence | Capture date | What it verifies |
| --- | --- | --- |
| [212a](../screenshots/212a-hd003-alternate-path-redacted.webp) | 2026-12-27 | Baseline TCP/443 through Ethernet1; disabling Ethernet1 left TCP reachable through Ethernet0. |
| [212b](../screenshots/212b-hd003-single-adapter-recovery-redacted.webp) | 2026-12-27 | Ethernet1 re-enabled, both adapters Up, TCP/443 success via Ethernet1. |
| [212c](../screenshots/212c-hd003-classification-redacted.webp) | 2026-12-27 | Ticket #34 classification, L2 assignment, linked WIN11-HELPDESK and P3 deadlines. |
| [212d](../screenshots/212d-hd003-technician-investigation.webp) | 2026-12-27 | Infrastructure Technician follow-up records alternate interface and recovery. |
| [212e](../screenshots/212e-hd003-requester-accepted.webp) | 2026-12-27 | Employee01 accepted technician solution; ticket Closed. |
| [212f](../screenshots/212f-hd003-full-outage-redacted.webp) | 2026-12-28 | Both adapters Disabled; ping and TCP/443 fail in supplemental retest. |
| [212g](../screenshots/212g-hd003-initial-recovery-redacted.webp) | 2026-12-28 | Both re-enabled; Ethernet1 Dormant, ping succeeds, TCP/443 still fails. |
| [212h](../screenshots/212h-hd003-full-recovery-redacted.webp) | 2026-12-28 | Both adapters Up, original IPv4 addresses and TCP/443 success via Ethernet1. |
| [212i](../screenshots/212i-hd003-audit-redacted.webp) | 2026-12-28 | 20 history entries; technician Solved, Employee01 Closed. |

## HD-005 — Workstation performance degradation

**Step 12.3 · GLPI #35 · Windows Support > Workstation Performance**

- Reported symptom: reduced responsiveness during Windows activity.
- Investigation: Task Manager and a bounded two-minute PowerShell background job (`HD005-CPU-Test`) demonstrated resource contention on a VM with one virtual CPU and 4 GB RAM. Original ticket records that the job completed automatically and was removed; it does not show a forced termination.
- The initial investigation was entered as a solution and refused by the technician (not the requester); ticket returned to Processing. The corrected solution was submitted, accepted by Employee02, and closed.
- Dec 30 supplemental evidence: baseline CPU 18%; workload Running, total CPU 100%, PowerShell process group 90.8%; after workload, total CPU 16% in Processes and 10% in Performance. These are point-in-time observations, not a benchmark or sustained production performance improvement. Removal/termination of the Dec 30 job was not independently captured.
- GLPI audit (Dec 28): submitted 11:36; asset/technician linked 11:38; initial Solved then Processing 11:39; corrected Solved 11:40, updated 11:41; Employee02 Closed 11:42. December 30 audit capture shows the original history, not new ticket activity.

![High CPU process identified](../screenshots/213d-hd005-high-cpu-process.webp)

*Task Manager during the supplemental controlled workload: 100% total CPU and PowerShell consumes 90.8%.*

![CPU recovery](../screenshots/213g-hd005-cpu-recovery.webp)

*Post-workload CPU at 10% in Performance view.*

| Evidence | Capture date | What it verifies |
| --- | --- | --- |
| [213a](../screenshots/213a-hd005-technician-solved.webp) | 2026-12-28 | Original ticket #35 corrected solution; initial investigation was submitted as a solution and refused by technician. |
| [213b](../screenshots/213b-hd005-requester-accepted.webp) | 2026-12-28 | Employee02 accepted corrected solution; ticket Closed. |
| [213c](../screenshots/213c-hd005-cpu-baseline.webp) | 2026-12-30 | Normal baseline CPU 18%, 1 virtual CPU, 4 GB RAM. |
| [213d](../screenshots/213d-hd005-high-cpu-process.webp) | 2026-12-30 | CPU 100%; PowerShell process group consumes 90.8%. |
| [213e](../screenshots/213e-hd005-background-job.webp) | 2026-12-30 | Bounded two-minute PowerShell job HD005-CPU-Test Running. |
| [213f](../screenshots/213f-hd005-process-recovery.webp) | 2026-12-30 | Post-workload process view: total CPU 16%. |
| [213g](../screenshots/213g-hd005-cpu-recovery.webp) | 2026-12-30 | Post-workload performance view: CPU 10%. |
| [213h](../screenshots/213h-hd005-audit-redacted.webp) | 2026-12-30 | 24 history entries from Dec 28; initial correction, technician Solved and Employee02 Closed. |

## HD-006 — Printer not responding

**Step 12.4 · GLPI #36 · Windows Support > Printer Support**

- Reported symptom: Notepad cannot print using Microsoft Print to PDF.
- Investigation: `Get-Service Spooler` identifies the stopped Windows Print Spooler during a controlled fault. Dec 30 supplemental reproduction shows Running → Stopped and the Notepad print dialog error `0x800706ba` with Print disabled.
- Original remediation: `Start-Service Spooler`; `Get-Service Spooler` verified Running, and `Get-Printer | Select-Object Name, PrinterStatus` showed Microsoft Print to PDF Normal. A test document was successfully printed to PDF and opened; this validates the local virtual print path, not physical printer hardware or network printing.
- GLPI audit (Dec 28): submitted 11:54, linked technician/asset 11:57, follow-up and solution 11:59, Employee03 accepted and Closed 12:01.
- **Retest cleanup:** Dec 30 captures do not show the service being restarted after the supplemental stopped-spooler test. The [January 2 baseline](../screenshots/220a-hd013-baseline.webp) confirms Print Spooler Running after the retest; no new print job was verified. Original Dec 28 recovery remains evidenced. No need to reopen the historical ticket solely to capture a later retest.

![Notepad printing error](../screenshots/214h-hd006-printing-error.webp)

*Supplemental reproduction captures the user-facing error while the spooler is stopped.*

![Successful test PDF](../screenshots/214f-hd006-pdf-validation-redacted.webp)

*Original successful PDF output opened for validation.*

| Evidence | Capture date | What it verifies |
| --- | --- | --- |
| [214a](../screenshots/214a-hd006-classification-redacted.webp) | 2026-12-28 | Ticket #36 classification, L1/Help Desk Technician, WIN11-HELPDESK and P3 SLA. |
| [214b](../screenshots/214b-hd006-technician-investigation.webp) | 2026-12-28 | Technician follow-up identifies stopped Print Spooler. |
| [214c](../screenshots/214c-hd006-technician-solved.webp) | 2026-12-28 | Technician solution and Solved state after spooler restart and PDF validation. |
| [214d](../screenshots/214d-hd006-requester-accepted.webp) | 2026-12-28 | Employee03 accepted solution and ticket Closed. |
| [214e](../screenshots/214e-hd006-spooler-restored.webp) | 2026-12-28 | Original recovery: Spooler Running; Microsoft Print to PDF Normal. |
| [214f](../screenshots/214f-hd006-pdf-validation-redacted.webp) | 2026-12-28 | Original generated test PDF opened with sample text. |
| [214g](../screenshots/214g-hd006-spooler-stopped.webp) | 2026-12-30 | Supplemental test: service Running, then Stopped. |
| [214h](../screenshots/214h-hd006-printing-error.webp) | 2026-12-30 | Notepad print dialog shows configuration error 0x800706ba; Print disabled. |
| [214i](../screenshots/214i-hd006-audit-redacted.webp) | 2026-12-30 | 18 history entries from Dec 28; technician Solved, Employee03 Closed. |

## HD-007 — Application fails to launch

**Step 12.5 · GLPI #37 · 2026-12-31 · Windows Support > Application Failure**

- **Reported symptom:** Employee04 could not launch Notepad using the designated desktop shortcut on WIN11-HELPDESK. The controlled fault was a dedicated `HD007-Notepad-Test.lnk` pointing to a nonexistent executable, not a damaged application.
- **Classification and ownership:** Incident, Medium urgency/impact/priority, L1 - IT Service Desk / Help Desk Technician, asset WIN11-HELPDESK. Both P3 targets displayed: TTO 2027-01-01 08:21 and TTR 2027-01-05 12:21 (GLPI UI time). This confirms assignment, not independent SLA measurement.
- **Diagnosis:** The Missing Shortcut dialog identified `HD007-Notepad-Missing.exe`. PowerShell used `WScript.Shell.CreateShortcut()` to inspect TargetPath; `Test-Path` returned False for the invalid target. `Get-Command notepad.exe` resolved the legitimate executable in System32; `Test-Path` returned True. Direct `Start-Process "$env:WINDIR\System32\notepad.exe"` opened Notepad, ruling out a general launch failure of the tested executable. The direct-launch screenshot retains previous HD-006 text; it is evidence of launch, not the new text-entry test.
- **Remediation:** Set the test shortcut's TargetPath to `$env:WINDIR\System32\notepad.exe`, saved and re-read the shortcut, and confirmed `Test-Path` returned True. No application reinstall or system executable modification was needed.
- **Functional validation:** The repaired shortcut was used to launch Notepad with HD-007 text-entry validation visible. The GLPI technician recorded the investigation as a follow-up and a separate solution; Employee04 accepted the solution. This is a controlled shortcut-related launch failure, not an application crash or production incident.

![Missing Shortcut error](../screenshots/215a-hd007-application-launch-failure.webp)

*User-facing symptom: the intentionally invalid test shortcut target cannot be located.*

![Invalid target and legitimate executable validation](../screenshots/215c-hd007-shortcut-diagnostics.webp)

*PowerShell isolates the missing shortcut target while verifying the real application path.*

![Successful application recovery](../screenshots/215f-hd007-application-recovery.webp)

*Notepad displays the HD-007 functional validation text after the shortcut repair.*

**GLPI historical audit (UI date/time; timezone not independently verified):**

| Time (Dec 31) | Actor | Event |
| --- | --- | --- |
| 15:21 | Employee04 | Incident created; L1 group association and Processing assignment recorded |
| 15:23 | Administrator | Help Desk Technician and WIN11-HELPDESK associated |
| 15:34 | Help Desk Technician | Investigation follow-up added |
| 15:36 | Help Desk Technician | Solution added; Processing → Solved (resolution date 15:36:26) |
| 15:37 | Employee04 | Solution accepted; Solved → Closed; closing date recorded |

Opened 15:21:01; 18 audit entries displayed. Technician resolution and requester closure were role-separated. No production SLA compliance, throughput or measured operational recovery rate is claimed.

| Evidence | Capture date | What it verifies |
| --- | --- | --- |
| [215a](../screenshots/215a-hd007-application-launch-failure.webp) | 2026-12-31 | Missing Shortcut dialog searches for the deliberately nonexistent HD007-Notepad-Missing.exe. |
| [215b](../screenshots/215b-hd007-ticket-classification-redacted.webp) | 2026-12-31 | GLPI #37: Employee04, Incident, Windows Support > Application Failure, Medium/Medium/Medium, L1 / Help Desk Technician, WIN11-HELPDESK, P3 TTO/TTR. |
| [215c](../screenshots/215c-hd007-shortcut-diagnostics.webp) | 2026-12-31 | PowerShell reads the shortcut target; Test-Path False for the invalid target, Get-Command resolves notepad.exe and Test-Path True for the legitimate executable. |
| [215d](../screenshots/215d-hd007-direct-application-launch.webp) | 2026-12-31 | Start-Process launches Notepad directly; previous HD-006 test text is still displayed, confirming application launch rather than new text entry. |
| [215e](../screenshots/215e-hd007-shortcut-restored.webp) | 2026-12-31 | WScript.Shell shortcut target corrected and saved; re-read TargetPath is C:\Windows\System32\notepad.exe and Test-Path True. |
| [215f](../screenshots/215f-hd007-application-recovery.webp) | 2026-12-31 | Notepad displays HD-007 validation text with repaired test shortcut selected and PowerShell verification in background. |
| [215g](../screenshots/215g-hd007-technician-solved.webp) | 2026-12-31 | Technician follow-up and distinct solution, status Solved and recorded resolution date. |
| [215h](../screenshots/215h-hd007-requester-accepted.webp) | 2026-12-31 | Employee04 acceptance of technician solution, requester response and Closed status. |
| [215i](../screenshots/215i-hd007-historical-audit-redacted.webp) | 2026-12-31 | 18 audit events showing creation, L1 assignment, technician/asset association, follow-up, solution, Solved and requester Closed. |

## HD-008 — Windows Update failure

**Step 12.6 · GLPI #38 · 2026-12-31 · Windows Support > Windows Update**

- **Intake:** Employee05 reported a potential Windows Update functionality issue and requested verification. Medium urgency, impact and priority; L1 IT Service Desk and Help Desk Technician, WIN11-HELPDESK, P3 TTO/TTR.
- **Baseline and diagnostics:** PowerShell Windows Update Agent search (`Microsoft.Update.Session`, online software update search for uninstalled updates) returned ResultCode 2 and zero available updates. `Get-Service wuauserv` and `sc.exe qc wuauserv` confirmed Running / Manual (DEMAND_START). 
- **Controlled interruption:** A bounded try/finally test confirmed wuauserv Stopped / Disabled before the scan. The scan returned ResultCode 2, zero updates; immediately after it, the service was Running / Manual, before explicit restoration. The recovery mechanism was not established. Finally restored the original Manual startup configuration and confirmed Running. A persistent scan failure could not be reproduced; no further corrective action was required.
- **Validation:** The supplemental independent scan showed wuauserv Running / Manual, BITS Stopped / Manual, CryptSvc and UsoSvc Running / Automatic; ResultCode 2 and one available update. The earlier ticket solution correctly records zero updates at the earlier scan; the later result confirms detection still functions. No download, installation or patch compliance was verified.
- **Closure:** Technician documented the diagnostic result as a solution, Employee05 accepted and GLPI recorded Closed. No separate technician investigation follow-up is evidenced; the solution contains the investigation outcome. 

![Controlled service interruption and restoration](../screenshots/216c-hd008-interruption-and-recovery.webp)
*Stopped/Disabled before scan; successful scan and restoration verified.*

![Final successful update scan](../screenshots/216f-hd008-update-scan-recovery.webp)
*ResultCode 2; one available update detected on later retest.*

![Closed ticket and accepted solution](../screenshots/216g-hd008-ticket-closed.webp)
*Role-separated solution and requester acceptance.*

| Time (Dec 31, as displayed in GLPI) | Actor | Event |
| --- | --- | --- |
| 18:35 | Employee05 | Created #38, L1 assignment and Processing recorded (opened 18:35:02) |
| 18:36 | Administrator | Technician and WIN11-HELPDESK associated |
| 18:39 | Help Desk Technician | Solution added; Processing → Solved (18:39:17) |
| 18:40 | Employee05 | Acceptance follow-up and Solved → Closed (18:40:01) |

17 audit entries visible; timezone not independently verified. The troubleshooting and supplemental scan precede/follow ticket documentation respectively; ticket timestamps are not technical elapsed work or production SLA evidence.

| Evidence | Capture date | What it verifies |
| --- | --- | --- |
| [216a](../screenshots/216a-hd008-baseline-scan.webp) | 2026-12-31 | Successful baseline scan: ResultCode 2, zero available updates. |
| [216b](../screenshots/216b-hd008-service-configuration.webp) | 2026-12-31 | Windows Update service Running/Manual; sc.exe confirms DEMAND_START. |
| [216c](../screenshots/216c-hd008-interruption-and-recovery.webp) | 2026-12-31 | Controlled interruption: Stopped/Disabled before scan, successful result 2/0, Running/Manual after scan and after explicit restoration. |
| [216d](../screenshots/216d-hd008-classification-redacted.webp) | 2026-12-31 | Ticket #38, Employee05, Windows Update category, medium priority/urgency/impact, L1 and technician, asset and P3 TTO/TTR. |
| [216e](../screenshots/216e-hd008-requester-accepted.webp) | 2026-12-31 | Employee05 accepts technician solution and confirms scanning functionality. |
| [216f](../screenshots/216f-hd008-update-scan-recovery.webp) | 2026-12-31 | Final independent scan: Windows Update Running/Manual, BITS Stopped/Manual, CryptSvc and UsoSvc Running/Automatic; ResultCode 2, one available update. |
| [216g](../screenshots/216g-hd008-ticket-closed.webp) | 2026-12-31 | Technician view: solution accepted, Closed, opening/resolution/closing dates. |
| [216h](../screenshots/216h-hd008-historical-audit-redacted.webp) | 2026-12-31 | 17 audit entries: creation, L1 and technician assignment, workstation association, Solved and requester Closed. |

## Additional troubleshooting — Employee05 authentication recovery

During preparation for HD-008, the Employee05 login returned a generic unexpected error. The Super-Admin verified exactly one Self-Service authorization for Employee05 (ID 12) in Root Entity. On GLPI01, the existing SSH session was used to inspect `sudo tail -n 40 /var/www/glpi/files/_log/php-errors.log`. The log showed a PHP TypeError: `Auth::passwordIsOutdated()` expected a string hash but received null, with `connection_db`, `validateLogin` and `login` in the stack. This supports a local credential-state diagnosis, not an authorization failure; the stored hash and reason for the null value were not independently verified.

A local password reset was advised and the subsequent fresh Edge InPrivate session successfully loaded the Self-Service dashboard; the expanded profile explicitly identified 05 Employee and Root Entity. The successful login and subsequent #38 submission/acceptance verify restored access under the intended role. The exact corrective action was not captured or independently confirmed, so do not attribute recovery definitively to the reset. No password or hash is published. This is an unplanned lab troubleshooting case, not an additional planned ticket or a production incident.

![Employee05 login error](../screenshots/216x1-employee05-login-error.webp)
*Initial unexpected error.*

![PHP authentication exception](../screenshots/216x3-employee05-php-authentication-error-redacted.webp)
*Server-side evidence; privileged SSH identity masked.*

![Employee05 Self-Service login restored](../screenshots/216x4-employee05-successful-login-validation.webp)
*Identity and intended role verified in the fresh session.*

| Evidence | Capture date | What it verifies |
| --- | --- | --- |
| [216x1](../screenshots/216x1-employee05-login-error.webp) | 2026-12-31 | Generic unexpected GLPI login error. |
| [216x2](../screenshots/216x2-employee05-self-service-authorization.webp) | 2026-12-31 | Employee05 ID 12 has one Self-Service authorization in Root Entity. |
| [216x3](../screenshots/216x3-employee05-php-authentication-error-redacted.webp) | 2026-12-31 | GLPI PHP log shows null argument to Auth::passwordIsOutdated() in database authentication path. |
| [216x4](../screenshots/216x4-employee05-successful-login-validation.webp) | 2026-12-31 | Fresh InPrivate session, expanded profile identifies 05 Employee, Self-Service / Root Entity. |

## HD-009 — Wazuh agent disconnected

**Step 12.7 · GLPI #39 · 2026-12-31 · Security > Monitoring and Wazuh**

The reported prior endpoint monitoring interruption was investigated as an availability incident in a controlled homelab, not an attack. WIN11-HELPDESK (agent 001; 192.168.168.129) was associated with ticket #39; Employee06 requested support and Security / Analyst Security handled it. Medium impact, urgency and priority; P3 TTO Jan 1 2027 10:00 and TTR Jan 5 2027 14:00 as displayed.

### Diagnosis and corrective action

- Windows agent service Running/Automatic and TCP probes to manager 192.168.168.10 on 1514/1515 successful during the retest. Historical agent logs show connection refusals and communication timeouts, then successful reconnection at approximately 13:56:59 local time. Prior manager-side failure and remediation (4 to 8 GB guest RAM, startup timeout 45 to 300 seconds) are documented in the [original manager case](../../07-Wazuh-SIEM/documentation/05-agent-troubleshooting.md).
- A distinct Indexer startup timeout was found during infrastructure validation. Systemd reported Result=timeout with an effective three-minute start timeout. Journal and resource checks showed Java warnings, 7.7 GiB RAM (6.5 GiB available after failure), no swap, 28 GB available on root (46% used) and no matching OOM termination messages in the current boot's kernel journal. Neither memory pressure nor the underlying cause of slow initialization was proven.
- Applied a persistent systemd drop-in rather than editing the vendor unit: `/etc/systemd/system/wazuh-indexer.service.d/override.conf`, with `[Service]` and `TimeoutStartSec=300`. The vendor unit's 180-second startup limit became an effective five minutes; Result=success, ActiveState=active, SubState=running. See the [standalone Linux Indexer troubleshooting case](../../06-Linux-Administration/troubleshooting/wazuh-indexer-startup/README.md).

![Indexer effective override and successful startup](../screenshots/217g-indexer-startup-success.webp)

### Post-reboot and endpoint validation

Controlled reboot at 20:13 UTC (15:13 Eastern), December 31; uptime showed 18 minutes at 20:31 UTC. Manager, Indexer and Dashboard all active; manager and indexer each report effective five-minute startup deadline and success. TCP 1514/1515 listening; 9200 is loopback-bound. Both Windows agents (001 and DC01/002) Active on CLI and dashboard, zero disconnected. Post-reboot RAM 7.7 GiB total, 5.2 GiB used and 2.3 GiB available; no swap. No evidence of long-term stability beyond this observation.

![Post-reboot health and agent checks](../screenshots/217j-wazuh-post-reboot-services-redacted.webp)

### End-to-end event correlation

Windows logon auditing showed Success and Failure enabled, but the attempted `runas` test returned “Unable to acquire user password”; no local 4625 was found in the queried window and supplied dashboard searches returned no 4625. This does not prove failed-authentication detection nor a Security-channel collection fault.

Instead, compared naturally occurring Windows Application events from Microsoft-Windows-Security-SPP (Event ID **16384**) to Wazuh Rule **60642**, level 3, “Software protection service scheduled successfully.” Search: `agent.id: "001" AND rule.id: "60642"`, last hour. The three timestamps and corresponding description align:

| Windows local event time (Eastern) | Windows record ID | Wazuh alert time (Eastern) |
| --- | --- | --- |
| 14:50:35 | 3326 | 14:50:35 |
| 15:07:11 | 3328 | 15:07:11 |
| 15:41:13 | 3342 | 15:41:13 |

The 15:41 event occurred after the 15:13 reboot; this verifies fresh endpoint Application event collection, rule processing, indexing and dashboard visibility. Record IDs are from the local log; expanded indexed record IDs were not captured. This is routine software protection telemetry, not a failed-logon alert.

![Three matching alerts in Threat Hunting](../screenshots/217o-hd009-wazuh-event-correlation-redacted.webp)
![Windows Application event records and matching times](../screenshots/217p-hd009-windows-event-correlation.webp)

### Ticket lifecycle

| GLPI UI time (timezone not independently confirmed) | Actor | Evidence |
| --- | --- | --- |
| 20:10:17 | Employee06 | Created incident; Processing (assigned) |
| 20:11 | Administrator | Assigned Security Analyst; linked WIN11-HELPDESK |
| 20:51 | Security Analyst | Investigation follow-up |
| 20:53:42 | Security Analyst | Solution submitted; Solved |
| 20:55:22 | Employee06 | Accepted solution; Closed |

18 audit entries support role-separated closure. UI elapsed time approximately 43m25s to solution and 45m05s to closure, **not actual outage duration or operating SLA attainment**. Indexer troubleshooting is nested in #39, not a separate ticket or counted incident.

![Requester-approved closed ticket](../screenshots/217t-hd009-ticket-closed.webp)
![Historical audit showing lifecycle transitions](../screenshots/217u-hd009-history-redacted.webp)

### Evidence register

| Capture | What it verifies |
| --- | --- |
| [217a](../screenshots/217a-hd009-agent-connectivity.webp) | Windows agent service and TCP connectivity baseline |
| [217b](../screenshots/217b-hd009-agent-log-reconnection.webp) | Historical connection errors followed by successful reconnection |
| [217c](../screenshots/217c-indexer-startup-timeout.webp) | Indexer failed with systemd timeout |
| [217d](../screenshots/217d-indexer-journal.webp) | Indexer journal diagnostics and Java warnings |
| [217e](../screenshots/217e-indexer-resource-diagnostics.webp) | Memory, filesystem capacity and current-boot kernel OOM search |
| [217f](../screenshots/217f-indexer-systemd-override.webp) | Vendor 180-second timeout and persistent 300-second drop-in |
| [217g](../screenshots/217g-indexer-startup-success.webp) | Effective five-minute startup timeout, success and running state |
| [217h](../screenshots/217h-wazuh-services-agents-redacted.webp) | All three services, listeners and active agents after recovery |
| [217i](../screenshots/217i-hd009-intake-redacted.webp) | Ticket #39 classification, asset, assignment and P3 deadlines |
| [217j](../screenshots/217j-wazuh-post-reboot-services-redacted.webp) | Post-reboot manager/indexer effective timeout, listeners, active agents and RAM |
| [217k](../screenshots/217k-hd009-windows-agent-audit-redacted.webp) | Windows agent Running/Automatic; logon audit; failed runas password prompt |
| [217l](../screenshots/217l-wazuh-reboot-verification.webp) | Boot timestamp, uptime and three active services |
| [217m](../screenshots/217m-hd009-failed-logon-test.webp) | No local Security 4625 events following attempted test |
| [217n](../screenshots/217n-wazuh-endpoints-redacted.webp) | Dashboard shows two active Windows endpoints and zero disconnected |
| [217o](../screenshots/217o-hd009-wazuh-event-correlation-redacted.webp) | Three Rule 60642 matches for agent 001 |
| [217p](../screenshots/217p-hd009-windows-event-correlation.webp) | Local Application Event 16384 records with matching timestamps |
| [217q](../screenshots/217q-hd009-technician-followup.webp) | Security Analyst follow-up and investigation notes |
| [217r](../screenshots/217r-hd009-ticket-solved.webp) | Technician solution and Solved status |
| [217s](../screenshots/217s-hd009-requester-accepted.webp) | Employee06 acceptance from Self-Service |
| [217t](../screenshots/217t-hd009-ticket-closed.webp) | Closed status, solution and acceptance |
| [217u](../screenshots/217u-hd009-history-redacted.webp) | 18 historical audit entries and role-separated transitions |

## HD-010 — Untrusted TLS certificate

**Step 12.8 · GLPI #40 · 2026-12-31 · Security > Certificate and TLS**

- Reported browser privacy warning on WIN11-HELPDESK. Wazuh services and agents active; TCP/443 reachable despite ping failure. Both Windows root stores lacked the matching lab CA. Existing leaf certificate valid, correct IP SAN; OpenSSL server-purpose and IP verification OK with authorized CA.
- Exported public CA as DER, transferred via SCP, matched Linux and Windows SHA-256 hashes and imported into CurrentUser Root. Browser opened trusted HTTPS and authenticated; dashboard displayed two active endpoints. Strict Windows curl returned CRYPT_E_NO_REVOCATION_CHECK; a one-command best-effort revocation retest returned HTTP 302, not evidence of full revocation validation. No server certificate replacement or private key transfer evidenced.
- Technician submitted solution at 22:00:57; Employee07 approved and closed at 22:01:32 (GLPI displayed time). [Full case and all 21 captures](../case-studies/HD-010-untrusted-tls-certificate.md).

![Before: browser trust warning](../screenshots/218d-hd010-browser-trust-warning.webp)

![After: authenticated HTTPS and active endpoints](../screenshots/218n-hd010-trusted-dashboard-redacted.webp)

![Closed GLPI ticket](../screenshots/218t-hd010-ticket-closed.webp)

**Supplemental Wazuh kernel soft lockup:** watchdog reported CPU#0 stuck for 22 seconds. Subsequent service/agent check was healthy; cause, lasting remediation and recurrence are not established. [Standalone observation and future diagnostic plan](../../06-Linux-Administration/troubleshooting/wazuh-kernel-soft-lockup/README.md). Not a separate case or evidence of a cause for HD-009/HD-010.

## HD-012 — Suspicious authentication activity

**Step 12.9 · GLPI #42 · 2027-01-01 · Security > Suspicious Authentication**

- Before the test, actual remoted listener failure isolated to stale PID record/PID reuse; manager restart restored agent 001 connection. [Standalone investigation](../../06-Linux-Administration/troubleshooting/wazuh-remoted-stale-pid/README.md).
- Local Event 4625 record 100511 (13:36:41 EST) matched Wazuh rule 60122 level 5; 4624 record 100515 (13:37:24 EST) matched rule 60118 level 3. Controlled local incorrect password followed by successful authentication; no unauthorized access indicated by reviewed evidence.
- Health verified, Security Analyst solution and Employee08 acceptance; Closed 19:07:20 GLPI displayed time. [Case study and evidence](../case-studies/HD-012-suspicious-authentication-activity.md).

![Closed GLPI ticket](../screenshots/219n-hd012-closed.webp)

## HD-013 — Insufficient disk space

**Step 12.10 · GLPI #43 · 2027-01-02 · Files and Permissions > Disk Space**

- Created bounded VHDX test volume, diagnosed missing R: and detached disk image, remounted and verified NTFS and test folder access.
- Reproduced failure: 32 MiB free versus 64 MiB needed, 93.52% used; identified disposable 448.06 MiB fill file. Previewed exact deletion then recovered 448.06 MiB, leaving 480.06 MiB free.
- Retried copy and confirmed SHA-256 match, 416.06 MiB free after transfer. Both volumes healthy, Spooler/WazuhSvc Running, TCP 1514 reachable. Final VHDX Attached False.
- GLPI P3, L2 - Infrastructure group, linked WIN11-HELPDESK; separate technician follow-up/solution and Employee09 approval/closure. Technician mistakenly added as requester; original ticket numeric placeholders remain visible with clearly labeled post-capture correction. No individual assignment or operating SLA claim.

[HD-013 case study and evidence](../case-studies/HD-013-insufficient-disk-space.md).

![Measured cleanup](../screenshots/220k-hd013-safe-cleanup.webp)

## Checkpoint outcome and next gate

- Nine lab cases, all requester-approved and Closed; 17 of 18 planned cases now have GLPI records (eight retrospective, seven controlled technical incidents, one diagnostic case without persistent fault reproduction, one Wazuh availability case). The Indexer timeout is nested within #39. Separate test #33 and unplanned Employee05 authentication recovery are not counted.
- Technical evidence, group routing, technician actions, asset links, solutions, requester acceptance and audit trails documented; #43 individual actor-field discrepancy noted.
- Captures are dated as supplied; sensitive local identifiers are masked and redundant views omitted. No measured operating SLA compliance, production incident counts or throughput claimed.
- Proceed to Step 12.11 (HD-014 Linux Service Unavailable); remaining scenario, knowledge articles, security escalations and reporting are not complete.

[Back to project README](../README.md) · [Case register](README.md) · [Screenshot index](../screenshots/README.md) · [Validation register](../validation/project-validation.md)
