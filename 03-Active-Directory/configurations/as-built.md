# As-built configuration

| Area | Configuration | Evidence |
|---|---|---|
| Domain | Windows Server 2025 Standard Evaluation with Desktop Experience. DC01 hosts AD DS and DNS for `corp.example.test` (`CORP`). DC diagnostics, A and LDAP SRV records, SYSVOL and NETLOGON were verified. | [Deployment checks](../validation/deployment-validation.md) |
| Workstation | VMware label WIN11-AD-LAB. Windows hostname DESKTOP-2HB1KMT. Windows 11 Enterprise Evaluation, joined to CORP and placed in Workstations. Its DNS points to DC01. | [Sign-in and secure channel](../validation/deployment-validation.md#screenshot-evidence) |
| Directory | Five lab OUs (Employees, Contractors, Workstations, Groups, Disabled Accounts), ten fictional employee accounts, and four security groups (GG-Finance, GG-HR, GG-IT-Support, DL-Finance-Modify). | [Deployment checks](../validation/deployment-validation.md) |
| Group Policy | Workstations links the Inactivity Lock (900 seconds), Hide Last Sign-in, and Logon Auditing (success and failure) GPOs. Their application was verified with gpresult. | [GPO retest](../troubleshooting/group-policy-scope.md) |
| Finance share | `C:\LabShares\Finance` is shared as Finance. GG-Finance is nested in DL-Finance-Modify, which has SMB Change and NTFS Modify. | [Access and revocation](../troubleshooting/access-denied.md) |
| Remote support | The standard lab account `CORP\rdp-support` was tested with workstation Remote Desktop Users membership. | [Authorization retest](../troubleshooting/remote-support.md) |
| Monitoring | Wazuh 4.14.11 shows DC01 agent 002 active. Windows Security event 4771 matched Wazuh rule 60104 at level 5. | [Event correlation](../validation/deployment-validation.md#windows-authentication-event) |
