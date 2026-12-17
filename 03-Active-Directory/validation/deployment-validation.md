# Deployment validation

2026-12-14 — Build guide published on `main`. VMware, Windows 11, Wazuh and host-only networking are reported prerequisites. Project deployment is pending verification.

| Step | Milestone | Evidence required | Status |
|---|---|---|---|
| 01 | Server VM | Server edition and Desktop Experience screenshot | Verified |
| 02 | Static IP and hostname | Sanitized hostname and adapter output | Verified |
| 03 | AD DS role | Feature installation output | Verified |
| 04 | Domain controller | Domain and controller output | Verified |
| 05 | DNS | A record, SRV lookup and DNS test | Verified |
| 06 | Five OUs | ADUC tree | Verified |
| 07 | Ten fictional accounts | Sanitized user list | Verified |
| 08 | Security groups | Groups and nested Finance membership | Verified |
| 09 | Windows 11 join | Domain identity and secure channel | Verified |
| 10 | Three GPOs | Applied computer policies | Verified |
| 11 | SMB and NTFS | Authorized and denied tests | Verified |
| 12 | RDP | Authorized workstation session | Verified |
| 13 | Help desk tickets | At least eight validated write-ups | Verified |
| 14 | Wazuh | Active DC01 and correlated authentication evidence | Verified |
| 15 | GitHub evidence | Linked topology, configurations, screenshots and tickets | Verified |

## Progress log

For each milestone record the date, changes made, actual result, issue or fix, and a relative evidence link. Update a row to Verified only after checking its result. Document failures and retests in the same log.

- 2026-12-15 — VMware console screenshot shows the Windows Server desktop and Server Manager. Defender and Windows Security updates were downloading or installing. Edition (winver), successful update installation, and activation are pending verification.

- 2026-12-15 — Verified Step 01 from the VMware console screenshot. About Windows shows Windows Server 2025 Standard Evaluation, version 24H2, OS build 26100.34034. The desktop and Server Manager confirm Desktop Experience. Activation, update completion, and host-only networking remain pending verification.

- 2026-12-15 — Step 02 baseline: the server console shows one Ethernet adapter with a DHCP lease on the lab subnet and no default gateway. Windows still reports its generated hostname. Static IPv4, the DC01 hostname, and VMware VMnet assignment are pending verification.

- 2026-12-15 — Verified the Windows hostname is DC01 after reboot. Ethernet0 still uses DHCP and has no default gateway. Step 02 remains in progress pending static IPv4 verification.

- 2026-12-15 — Verified Step 02 from the server console. Windows hostname is DC01. Ethernet0 has static IPv4 192.168.168.20/24, DHCP disabled, and no default gateway. AD DNS validation is scheduled for Step 05.

- 2026-12-15 — Verified Step 03. PowerShell role installation on DC01 returned Success=True, Restart Needed=No, and Exit Code=Success after installing AD DS with management tools. Domain controller promotion is pending.

- 2026-12-15 — Verified Step 04. Get-ADDomain returned corp.example.test with NetBIOS name CORP. Get-ADDomainController returned DC01.corp.example.test at 192.168.168.20. DNS validation remains pending.

- 2026-12-15 — Verified Step 05. The A record resolved DC01 to 192.168.168.20 and the LDAP SRV record targeted dc01.corp.example.test. SYSVOL and NETLOGON were present. DCDiag passed DC01 connectivity and DNS tests and the enterprise DNS test for corp.example.test.

- 2026-12-15 — Verified Step 06 in Active Directory Users and Computers. Five top-level OUs are visible under corp.example.test: Contractors, Employees, Workstations, Groups, and Disable Accounts. The offboarding OU is spelled Disable Accounts in the lab and Disabled Accounts in the build guide.

- 2026-12-15 — Confirmed the offboarding OU was renamed to Disabled Accounts. All five top-level lab OUs now match the build guide.

- 2026-12-15 — Verified Step 07 in Active Directory Users and Computers. The Employees OU contains ten fictional users, Employee 01 through Employee 10. Employee 10 is disabled for the onboarding exercise.

- 2026-12-15 — Verified Step 08 group creation and Finance nesting from ADUC screenshots. Four security groups are visible in the Groups OU, and GG-Finance is a direct member of DL-Finance-Modify. Individual employee memberships were not shown.

- 2026-12-15 — Step 09 pre-join check: Windows 11 Ethernet1 had a lab-subnet IPv4 address, but the default DNS lookup for the domain controller LDAP SRV record timed out. Next checks are the adapter DNS configuration and a direct DNS query to DC01. Root cause and domain join remain pending.

- 2026-12-15 — Step 09 diagnosis: Ethernet1 was configured with IPv4 DNS server 192.168.168.1. A direct LDAP SRV lookup from Windows 11 against 192.168.168.20 succeeded and returned dc01.corp.example.test. Changing the workstation resolver to DC01 and retesting default DNS and domain discovery are pending.

- 2026-12-15 — Step 09 DNS retest passed. Ethernet1 now uses 192.168.168.20 for IPv4 DNS. The LDAP SRV lookup returned dc01.corp.example.test on port 389, and nltest successfully discovered DC01 for corp.example.test. Domain join and employee sign-in remain pending verification.

- 2026-12-15 — Step 09 is blocked on workstation edition. Settings confirms Windows 11 Home, which lacks on-premises AD domain join. DNS and DC discovery passed. Resume with a domain-join-capable Windows edition.

- 2026-12-15 — Step 09: ADUC on DC01 shows the new workstation computer object in the Workstations OU. Workstation secure channel and employee sign-in remain pending verification.

- 2026-12-15 — Verified Step 09. The separate WIN11-AD-LAB VM runs Windows 11 Enterprise Evaluation and joined corp.example.test. The computer object is in the Workstations OU. Employee sign-in returned corp\employee01 in whoami, and Test-ComputerSecureChannel returned True.

- 2026-12-15 — Step 10: Three enabled GPO links appear on the Workstations OU. The workstation computer policy report confirms OU placement and lists only Default Domain Policy under applied GPOs. Custom GPO settings, filtering, and client application remain under investigation.

- 2026-12-15 — Verified Step 10 GPO application. The WIN11-AD-LAB computer policy report lists Workstations - Inactivity Lock, Workstations - Hide Last Sign-in, and Workstations - Logon Auditing as applied from DC01, alongside Default Domain Policy. This verifies policy application; individual settings and behavior were not shown in the summary report.

- 2026-12-16 — Verified Step 11. DC01 shares `C:\LabShares\Finance` as Finance. `CORP\DL-Finance-Modify` has Change and Read on the share and Modify on the NTFS folder. Administrators have Full Control at both layers and SYSTEM has NTFS Full Control. On WIN11-AD-LAB, `whoami` confirmed each test identity. Employee 01 saved and opened the test file, and Employee 04 received a permission denial on the Finance share.

- 2026-12-16 — Step 12: RDP reached the lab workstation and returned a remote logon authorization denial. Local Remote Desktop Users membership and effective logon rights are pending verification.

- 2026-12-16 — Verified Step 12 after the earlier authorization denial. The RDP connection bar showed 192.168.168.131, `hostname` returned `DESKTOP-2HB1KMT`, and `whoami` returned `corp\rdp-support` inside the remote session.

- 2026-12-16 — Step 13 started. [Password reset](../troubleshooting/password-reset.md) verified by the workstation password-change confirmation and `whoami` output for `corp\employee02`.

- 2026-12-16 — Step 13 lockout test in progress. DC01 reported `badPwdCount = 18` and `LockedOut = False` for `employee03`. The displayed threshold was 0. Lockout and recovery have yet to be verified.

- 2026-12-16 — [Account lockout and recovery](../troubleshooting/account-lockout.md) verified. DC01 reported `LockedOut = True` after three failed attempts. A subsequent workstation sign-in returned `corp\employee03`. Two of eight required tickets are verified.

- 2026-12-16 — [Finance employee onboarding](../troubleshooting/employee-onboarding.md) verified. Employee 10 appeared in `GG-Finance`, signed in as `corp\employee10`, and the onboarding test file appeared on the Finance share. Three of eight required tickets are verified.

- 2026-12-16 — [Employee offboarding](../troubleshooting/employee-offboarding.md) verified. Employee 10 was moved to Disabled Accounts and removed from `GG-Finance`. The workstation rejected a fresh sign-in because the account was disabled. Four of eight required tickets are verified.

- 2026-12-16 — Finance access troubleshooting in progress. WIN11-AD-LAB initially showed a permission denial for the Finance share. The successful retest showed `whoami` returning `corp\employee04` and `employee04-access-retest` listed as a text document on the share. Removal of temporary Finance access and the final denial are pending verification.

- 2026-12-16 — [Finance share access troubleshooting](../troubleshooting/access-denied.md) verified. The workstation showed denial, successful access for Employee 04, and denial again on the final retest. Five of eight required tickets are verified.

- 2026-12-16 — [Domain controller discovery recovery](../troubleshooting/domain-login-failure.md) verified. Forced discovery went from error 1355 to finding DC01 at 192.168.168.20. The post-fix workstation session returned `corp\employee01`. Six of eight required tickets are verified.

- 2026-12-16 — [Group Policy scope recovery](../troubleshooting/group-policy-scope.md) verified. Only Default Domain Policy applied in Computers. All three workstation GPOs appeared again after the computer was returned to Workstations and policy refreshed. Seven of eight required tickets are verified.

- 2026-12-16 — [Remote support authorization](../troubleshooting/remote-support.md) verified using Step 12 evidence. Eight of eight required tickets are verified.

- 2026-12-16 — Step 14 precheck: Wazuh OVA banner reports 4.14.11 and the host-only interface uses 192.168.168.10. From DC01 at 192.168.168.20, TCP 1514 succeeded and TCP 1515 failed. Enrollment listener and firewall checks are pending.

- 2026-12-16 — Manager-side check confirmed wazuh-manager is active and wazuh-remoted listens on TCP 1514. No TCP 1515 listener was present even though the on-disk auth block enables enrollment on 1515. The filtered current log returned no authd or 1515 matches. Enrollment remains pending.

- 2026-12-16 — Dashboard reported it was not ready. Service checks showed wazuh-indexer failed while wazuh-dashboard and wazuh-manager were active. The manager restart reported starting wazuh-authd, but TCP 1515 was not yet reverified. The visible indexer journal contained Java warnings without a decisive failure cause.

- 2026-12-16 — Indexer status showed a startup timeout (exit status 143). Disk usage was 42%. A manual `systemctl start wazuh-indexer` brought the indexer to `active`. The underlying cause of the timeout, dashboard readiness, and TCP 1515 reachability from DC01 remain unverified.


## Screenshot evidence

![The workstation session ran under the domain employee account.](../screenshots/domain-sign-in.jpg)

The workstation session ran under the domain employee account.

![The workstation secure-channel check returned True.](../screenshots/secure-channel.jpg)

The workstation secure-channel check returned True.

## Step 14 enrollment evidence

On December 16, 2026, Wazuh showed DC01 (agent 002) as Active on version 4.14.11. This also confirms dashboard access after indexer recovery. Matching a local Windows authentication event with its Wazuh record remains pending.

![DC01 listed as Active in Wazuh](../screenshots/dc01-wazuh-active.png)

### Windows authentication event

DC01 recorded Security event 4771 for `employee01` at 7:08:22 PM on December 16, 2026, with failure code `0x18`. The expanded Wazuh record matched the Windows event ID, account, failure code, client address and source port. Its Windows system timestamp, `2026-12-17T00:08:22.3994890Z`, matches December 16 at 7:08:22 PM Eastern. Wazuh classified it as Windows audit failure event, rule `60104`, level `5`.

![DC01 Security event 4771 with SID and client address redacted](../screenshots/dc01-kerberos-4771.png)

![Wazuh event 4771 details with IP addresses and SID redacted](../screenshots/wazuh-4771-1.png)

![Windows event timestamp and Wazuh rule classification](../screenshots/wazuh-4771-2.png)

## Step 15 portfolio publication

December 17, 2026. Published the [network topology](../architecture/network-topology.md), [as-built configuration](../configurations/as-built.md), and [verified outcomes](../README.md#verified-outcomes). The [ticket index](../../05-Help-Desk-Ticketing/README.md#verified-active-directory-cases) links all eight cases. Steps 01–15 are complete.
