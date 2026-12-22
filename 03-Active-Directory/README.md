# Active Directory & Windows Server Administration

**Status** Complete. Steps 01–15 are verified in a simulated VMware lab.

## Verified outcomes

| Case | Result |
|---|---|
| [Domain join and secure channel](validation/deployment-validation.md#screenshot-evidence) | Verified a domain employee sign-in and a healthy workstation trust relationship. |
| [Finance share access](troubleshooting/access-denied.md) | Verified denial, temporary group-based access, and revocation. |
| [DNS recovery](troubleshooting/domain-login-failure.md) | Corrected workstation DNS and restored domain controller discovery. |
| [Group Policy scope](troubleshooting/group-policy-scope.md) | Restored three policies by returning the workstation to the correct OU. |
| [Remote support](troubleshooting/remote-support.md) | Reproduced an authorization denial and verified a successful RDP retest. |
| [Wazuh event correlation](validation/deployment-validation.md#windows-authentication-event) | Matched a Windows Kerberos failure to a Wazuh alert. |

[Topology](architecture/network-topology.md) · [As-built configuration](configurations/as-built.md) · [Validation tracker](validation/deployment-validation.md) · [Eight help desk tickets](../05-Help-Desk-Ticketing/README.md#verified-active-directory-cases)

## Help desk workflow illustrations

- [Password reset](troubleshooting/password-reset.md#workflow-illustration)
- [Account lockout and recovery](troubleshooting/account-lockout.md#workflow-illustration)
- [Finance employee onboarding](troubleshooting/employee-onboarding.md#workflow-illustration)
- [Employee offboarding](troubleshooting/employee-offboarding.md#workflow-illustration)

## Lab build guide

## 01–02 | Build DC01 and configure networking

1. In VMware Virtual Network Editor, record the existing host-only VMnet, subnet, mask, DHCP range and Wazuh manager IP. In the Windows 11 VM run `winver` and `ipconfig /all`. Use a domain-join-capable edition such as Pro or Enterprise. Confirm a working local admin login and record the workstation's original adapter/DNS settings. Take a powered-off workstation snapshot before changes.
2. Download Windows Server 2022 or 2025 from Microsoft. Create a VMware VM with 2 vCPU, 4 GB RAM and 60 GB disk as a starting point. Attach the ISO and choose **Standard Evaluation (Desktop Experience)** if using evaluation media. Set a unique Administrator password. Use the same host-only VMnet as Windows 11 and Wazuh.
3. On DC01 open `ncpa.cpl` → adapter Properties → IPv4. Assign an unused static address outside VMware's DHCP pool. For example, use 192.168.168.20/24 only if your actual isolated subnet is 192.168.168.0/24 and .20 is free. Leave the gateway blank on host-only. In elevated Windows PowerShell run `Rename-Computer -NewName DC01 -Restart`. Record `hostname` and `ipconfig /all`. Stage installers through the host or use temporary NAT before promotion for updates, then remove that adapter from DC01.

## 03–05 | Install AD DS, promote DC01 and verify DNS

Run in elevated Windows PowerShell on DC01:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName 'corp.example.test' -DomainNetbiosName 'CORP' -InstallDNS
```

Set and privately store the prompted DSRM password. After the reboot, sign in as CORP\Administrator. In DNS Manager check the forward lookup zone and DC01's A record. Verify the server uses its own DNS (loopback is valid). Run:

```powershell
Get-ADDomain
Get-ADDomainController
dcdiag /test:dns
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.example.test
Get-SmbShare -Name SYSVOL,NETLOGON
```

Save the relevant output. On an isolated DC, investigate external-resolution failures separately from missing internal records.

## 06–08 | Create OUs, employees and groups

1. Open Server Manager → Tools → Active Directory Users and Computers. Right-click the domain → New → Organizational Unit. Create five top-level OUs: Employees, Contractors, Workstations, Groups and Disabled Accounts. Leave DC01 in the built-in Domain Controllers OU.
2. In Employees right-click → New → User. Create fictional Employee 01 through Employee 10 with sign-ins employee01 through employee10. Use unique temporary passwords and select **User must change password at next logon**. For the onboarding exercise, stage employee10 and enable it as part of the ticket.
3. In Groups create Global Security groups GG-Finance, GG-HR and GG-IT-Support. Add employees 01–03 to Finance, 04–06 to HR and 07–09 to IT Support. Keep employee10 for onboarding. Create Domain Local Security group DL-Finance-Modify and nest GG-Finance inside it. Keep these accounts out of privileged admin groups.

## 09 | Join Windows 11

Use the workstation console. For the join, connect its host-only adapter to the same VMnet and temporarily disconnect its NAT adapter to avoid competing DNS servers. Preserve the original NAT settings. Set the host-only adapter's DNS to DC01's actual IP and leave its gateway empty. DHCP addressing on host-only is fine if enabled.

```powershell
Resolve-DnsName dc01.corp.example.test
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.example.test
nltest /dsgetdc:corp.example.test
```

Confirm clocks are close. Run `sysdm.cpl` → Computer Name → Change → Domain → enter `corp.example.test` → authenticate with an authorized domain admin and restart. Move the computer object from Computers into Workstations in ADUC. Sign in as CORP\employee01, change the temporary password if prompted, then run `whoami` and `echo %LOGONSERVER%` in Command Prompt. From elevated PowerShell run `Test-ComputerSecureChannel -Verbose`. If internet access is needed later, plan an upstream DNS path through AD DNS and verify both domain discovery and internet resolution before relying on a dual-adapter setup.

## 10 | Apply three workstation GPOs

In Server Manager → Tools → Group Policy Management, create and link three GPOs to Workstations. Under Computer Configuration → Policies → Windows Settings → Security Settings configure:

| GPO | Location | Setting |
|---|---|---|
| Workstations - Inactivity Lock | Local Policies → Security Options | Interactive logon: Machine inactivity limit = 900 seconds |
| Workstations - Hide Last Sign-in | Local Policies → Security Options | Interactive logon: Don't display last signed-in = Enabled |
| Workstations - Logon Auditing | Advanced Audit Policy Configuration → Audit Policies → Logon/Logoff | Audit Logon = Success and Failure |

On the workstation run `gpupdate /force`, then `gpresult /scope computer /r` from an elevated prompt. Verify all three appear in Applied Group Policy Objects. Test sign-in behavior and inspect the workstation Security log for audit results.

## 11 | Configure and test SMB access

On DC01 create C:\LabShares\Finance. Folder Properties → Sharing → Advanced Sharing → share as Finance. Give DL-Finance-Modify Change and administrators Full Control. On the Security tab, disable inheritance and convert inherited entries, then remove broad user grants that would bypass the exercise. Keep SYSTEM and Administrators with Full Control and grant DL-Finance-Modify Modify. On Windows 11 open `\\dc01.corp.example.test\Finance` as employee01 and create a test file. Sign out and test as employee04, who should receive Access Denied. Use only fictional content.

## 12 | Practice authorized remote administration

Use a domain-joined Windows 11 Pro/Enterprise workstation as the RDP target. In Settings → System → Remote Desktop enable RDP with Network Level Authentication. Add a dedicated standard lab support account to the workstation's local Remote Desktop Users group. Keep the firewall enabled and scope RDP access to the lab source. From the VMware host on the host-only network, run `mstsc`, enter the workstation's host-only IP and sign in with the authorized account. Verify the destination hostname and session identity, then sign out. Use the workstation console for recovery if needed. Keep RDP off on DC01 for this exercise.

## 13 | Work nine help desk tickets

For each ticket record the request, symptom, checks, finding, action, verification and evidence. Use disposable data and lab accounts.

| Ticket | Exercise and closure evidence |
|---|---|
| Password reset | Reset a test user's password in ADUC, require change at next logon and verify the user can set a new password and sign in. |
| Account lockout | Check effective lockout policy. If needed, use a test-only fine-grained policy assigned to one user. Manually mistype that account's password up to the configured threshold. Inspect DC Security event 4740 when audited, unlock in ADUC and verify sign-in. |
| Onboarding | Finish provisioning employee10, assign approved group and verify access with a fresh sign-in. |
| Offboarding | Use a lab employee after access testing. Disable account, remove access groups, end active sessions and move the object to Disabled Accounts. Verify a fresh online sign-in is denied. |
| Access denied | Compare help desk ticket entitlement to current membership and share/NTFS permissions. Correct authorized membership and retest after sign-out/sign-in. |
| Domain login failure | From the console and with local admin recovery ready, temporarily misconfigure workstation DNS. Demonstrate failed DC discovery with the SRV query or nltest, restore DC DNS and verify secure channel and online sign-in. Cached sign-in may still work. |
| GPO missing | Temporarily move the workstation object out of Workstations. Compare gpresult before and after moving it back and refreshing policy. |
| Remote support | Test the authorized lab support account and document workstation name, session identity and closure. |
| Suspicious login | After Step 14, manually fail a lab network authentication against DC01 and correlate the Windows event and Wazuh record. Document time, source, account and disposition. |

## 14 | Monitor DC01 with Wazuh

1. In Wazuh dashboard open Agents management → Deploy new agent. Choose Windows, a package compatible with your manager, the actual host-only manager address and a unique agent name such as DC01. Stage the MSI on DC01 and run the dashboard installation command in an elevated shell. Keep any enrollment secrets private.
2. Check `Test-NetConnection <manager-ip> -Port 1514` and, for default automatic enrollment, repeat for 1515. Use your actual configured ports if customized. Run `Get-Service WazuhSvc` and verify DC01 is Active in the dashboard.
3. Confirm Windows Security event-channel collection. In DC01 Event Viewer → Windows Logs → Security verify a lab authentication event and its timestamp. For a failed network logon from the workstation, try opening the lab share with incorrect lab credentials in a session without an existing connection to that server. Check for 4625 on DC01 and inspect domain authentication events such as 4776 or 4771 when applicable and audited. Search Wazuh for DC01, event ID and matching time. If the event exists locally but no alert appears, check event-channel filters, agent logs, time range and rules. The alerts view shows events that triggered rules. Record the matching event or the remaining gap.

## 15 | Publish the evidence

Use architecture/ for a topology showing VMnet, roles and traffic flow, configurations/ for sanitized DNS, group, GPO and ACL settings, screenshots/ for numbered evidence and troubleshooting/ for ticket write-ups. Link each exhibit from the validation log. Use labels such as 01-server-desktop.png and 05-dns-srv-record.png. Crop credentials, enrollment secrets and host-specific details before uploading. Keep the project marked in progress until every completion target is verified.

### References

- [Microsoft AD DS deployment](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [Wazuh Windows agent deployment](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)
- [Wazuh Windows event collection](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/configuration.html)
