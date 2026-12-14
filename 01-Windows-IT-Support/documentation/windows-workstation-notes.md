# Windows 11 Help Desk & Desktop Support Lab

**Status:** Windows VM deployed; foundational support exercises practiced. Additional validation evidence is planned.

## Project overview

Built a Windows 11 virtual workstation using VMware Workstation Pro to practice common entry-level IT support tasks in a controlled environment. The lab combines desktop administration, local account management, diagnostic utilities, and endpoint security troubleshooting.

**Relevant roles:** Help Desk Technician, IT Support Specialist, Service Desk Analyst, Desktop Support Technician.

## Environment

| Component | Technology |
|---|---|
| Workstation | Windows 11 virtual machine |
| Hypervisor | VMware Workstation Pro |
| Administration | Windows Settings, Command Prompt, PowerShell |
| Diagnostics | Task Manager, Device Manager, Computer Management, Event Viewer |
| Security monitoring | Wazuh Windows agent and Linux-based Wazuh server |

## Hands-on accomplishments

| Area | Work performed |
|---|---|
| Workstation deployment | Built and configured a Windows virtual machine for desktop support practice. |
| Local account administration | Created administrator and standard user accounts; practiced password management and enabling/disabling accounts. |
| Access management | Practiced local user permissions and the distinction between administrative and standard access. |
| Desktop troubleshooting | Practiced simulated performance, application, Windows Update and device-management issues using built-in diagnostic tools. |
| Endpoint support | Installed and troubleshot the Wazuh Windows agent as part of the separate security monitoring project. |
| Documentation | Recorded configuration changes, troubleshooting steps and technical findings. |

## Windows diagnostic toolkit

| Tool | Support application |
|---|---|
| Task Manager | Inspect processes, resource utilization and performance. |
| Device Manager | Investigate device status and driver-related issues. |
| Computer Management | Inspect local users, groups and administrative settings. |
| Event Viewer | Review system, application and security events. |
| Windows Settings / Command Prompt | Manage local accounts and inspect workstation configuration. |
| PowerShell | Perform elevated service administration and endpoint troubleshooting. |

## Documented troubleshooting case studies

The following cases were performed during the Wazuh integration and demonstrate transferable desktop support skills.

### Case 01 — Windows service permission error

- **Issue:** Administrative operations on the Wazuh Windows service encountered a permission error.
- **Diagnosis:** Investigated the privilege level of the command session.
- **Corrective action:** Used elevated PowerShell to manage the service.
- **Evidence:** [Agent troubleshooting documentation](../../07-Wazuh-SIEM/documentation/05-agent-troubleshooting.md).
- **Competencies:** Windows services, administrative privileges, command-line troubleshooting.

### Case 02 — Endpoint agent registration failure

- **Issue:** The Windows endpoint could not register correctly with the Wazuh manager.
- **Diagnosis:** Investigated agent configuration and server addressing.
- **Corrective action:** Corrected the configured manager IP address.
- **Evidence:** [Agent troubleshooting documentation](../../07-Wazuh-SIEM/documentation/05-agent-troubleshooting.md).
- **Competencies:** Application configuration, TCP/IP, endpoint connectivity, root-cause analysis.

### Case 03 — Browser certificate warning

- **Issue:** Accessing the Wazuh dashboard produced NET::ERR_CERT_AUTHORITY_INVALID.
- **Diagnosis:** Investigated certificate trust and the mismatch between the certificate identity and dashboard access address.
- **Corrective action:** Worked through local CA and dashboard certificate remediation, including appropriate subject alternative names.
- **Evidence:** [TLS remediation documentation](../../07-Wazuh-SIEM/documentation/03-ssl-tls-remediation.md).
- **Competencies:** HTTPS, certificate trust, browser troubleshooting, secure access.

### Case 04 — Windows authentication event visibility

- **Issue:** Investigated failed authentication events and their visibility in centralized monitoring.
- **Diagnosis:** Reviewed Windows audit policies and security event logs, including Event ID 4625.
- **Evidence:** [Authentication monitoring documentation](../../07-Wazuh-SIEM/documentation/06-authentication-monitoring.md).
- **Competencies:** Event Viewer, audit policies, security log analysis.

## Troubleshooting methodology

1. Identify symptoms and expected behavior.
2. Gather error messages, logs and configuration details.
3. Isolate the likely cause using relevant diagnostic tools.
4. Apply a controlled corrective action.
5. Validate functionality and record the result.
6. Document the resolution in a format another technician can follow.

## Evidence and validation

| Evidence | Status |
|---|---|
| Windows VM deployment and local account exercises | Recorded in original lab notes; standalone screenshots to be added |
| Desktop performance, update, application and device exercises | Practice recorded; individual ticket outcomes not yet documented |
| Wazuh endpoint integration and troubleshooting | [Implementation documentation](../../07-Wazuh-SIEM/documentation) |
| Wazuh technical screenshots | [Screenshot evidence](../../07-Wazuh-SIEM/screenshots/screenshots.md) |
| Original working notes | [Historical archive](../archive/windows-lab-original-notes.md) |

## Next steps

- [ ] Capture sanitized screenshots of Windows VM setup and local account management.
- [ ] Document individual help desk tickets for performance, application, update and device issues with actual findings and validation results.
- [ ] Practice and document NTFS permissions, password resets and account recovery.
- [ ] Expand into Windows Server, Active Directory, domain joining and Group Policy.

## Skills demonstrated

Windows 11 · VMware Workstation Pro · Desktop support · Local account administration · Windows diagnostic tools · PowerShell · Command Prompt · Endpoint troubleshooting · TCP/IP · Technical documentation

---

[Homelab overview](../README.md) · [Full Wazuh project](../../07-Wazuh-SIEM) · [Portfolio home](../../README.md)

*Independent educational homelab; not professional enterprise employment. No credentials or private keys are included.*
