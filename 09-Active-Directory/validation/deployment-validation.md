# Deployment validation

2026-12-14 — Build guide published on `main`. VMware, Windows 11, Wazuh and host-only networking are reported prerequisites. Project deployment is pending verification.

| Step | Milestone | Evidence required | Status |
|---|---|---|---|
| 01 | Server VM | Server edition and Desktop Experience screenshot | In progress |
| 02 | Static IP and hostname | Sanitized hostname and adapter output | Pending |
| 03 | AD DS role | Feature installation output | Pending |
| 04 | Domain controller | Domain and controller output | Pending |
| 05 | DNS | A record, SRV lookup and DNS test | Pending |
| 06 | Five OUs | ADUC tree | Pending |
| 07 | Ten fictional accounts | Sanitized user list | Pending |
| 08 | Security groups | Groups and nested Finance membership | Pending |
| 09 | Windows 11 join | Domain identity and secure channel | Pending |
| 10 | Three GPOs | Applied computer policies | Pending |
| 11 | SMB and NTFS | Authorized and denied tests | Pending |
| 12 | RDP | Authorized workstation session | Pending |
| 13 | Help desk tickets | At least eight validated write-ups | Pending |
| 14 | Wazuh | Active DC01 and correlated authentication evidence | Pending |
| 15 | GitHub evidence | Linked topology, configurations, screenshots and tickets | Pending |

## Progress log

For each milestone record the date, changes made, actual result, issue or fix, and a relative evidence link. Update a row to Verified only after checking its result. Document failures and retests in the same log.

- 2026-12-15 — VMware console screenshot shows the Windows Server desktop and Server Manager. Defender and Windows Security updates were downloading or installing. Edition (winver), successful update installation, and activation are pending verification.
