# Abiodun Ashiru | IT & Cybersecurity Homelab

CompTIA Security+ certified IT support candidate with 3+ years of customer-facing experience and 99% customer satisfaction at Nike. I document how I diagnose faults, restore service and verify the outcome across Windows, Linux and VMware.

**Target roles** Help desk, service desk, desktop and technical support, junior systems administration, and entry-level cybersecurity.

## Featured evidence

- [GLPI technical incident walkthroughs — Steps 12.1–12.10](05-Help-Desk-Ticketing/tickets/step12-technical-incidents-runbook.md) — seven controlled technical incidents (including HD-013 disk capacity recovery), a Windows Update diagnostic case and HD-009 Wazuh monitoring recovery; nine requester-approved closures, post-reboot telemetry and separate troubleshooting evidence.
- [HD-013 disk-space recovery](05-Help-Desk-Ticketing/case-studies/HD-013-insufficient-disk-space.md) — isolated VHDX attachment failure, recovered 448.06 MiB safely, retried the 64 MiB file transfer and verified SHA-256 integrity; P3 ticket closed after requester acceptance.
- [HD-012 authentication investigation](05-Help-Desk-Ticketing/case-studies/HD-012-suspicious-authentication-activity.md) — matched Windows 4625/4624 event record IDs with Wazuh alerts, verified endpoint health, and closed a P2 lab incident after requester acceptance. [Actual Wazuh stale PID recovery](06-Linux-Administration/troubleshooting/wazuh-remoted-stale-pid/README.md) — isolated misleading service status, restored TCP 1514 and confirmed fresh telemetry.
- [HD-010 certificate trust recovery](05-Help-Desk-Ticketing/case-studies/HD-010-untrusted-tls-certificate.md) — Windows trust-store diagnosis, verified public CA transfer, OpenSSL validation and trusted HTTPS restoration. [Supplemental Linux kernel soft lockup finding](06-Linux-Administration/troubleshooting/wazuh-kernel-soft-lockup/README.md) (cause unresolved).
- [GLPI historical case register and requester-approved closure test](05-Help-Desk-Ticketing/tickets/historical-incidents-runbook.md) — eight closed retrospective AD cases plus a separate role-separated technician solution and requester acceptance audit.
- [GLPI asset inventory and ticket-to-asset association](05-Help-Desk-Ticketing/asset-management/asset-inventory-runbook.md) — six manually verified VMware assets, ownership and bidirectional ticket linkage.

- [GLPI ticket routing, manual escalation and automated SLA breach validation](05-Help-Desk-Ticketing/deployment/routing-escalation-runbook.md) — three routed test tickets, Linux cron remediation and automated audit evidence.

- [Completed Active Directory project](03-Active-Directory/README.md) brings together eight verified help desk cases, Windows Server and workstation administration, and a correlated Wazuh authentication alert.

- [Finance share permissions](03-Active-Directory/troubleshooting/access-denied.md) shows denied access, temporary group-based access, and verified revocation.
- [Domain discovery recovery](03-Active-Directory/troubleshooting/domain-login-failure.md) shows how correcting workstation DNS restored discovery of DC01.
- [Remote Desktop authorization](03-Active-Directory/troubleshooting/remote-support.md) shows an authorization denial followed by a verified support session.

- [Windows VM network recovery](02-Networking-and-Diagnostics/windows-vm-connectivity-troubleshooting/README.md) explains how I restored DHCP, DNS, routing and external TCP connectivity.
- [Wazuh SIEM](07-Wazuh-SIEM/README.md) documents Windows enrollment, dashboard TLS remediation and manager recovery. Post-reboot service health and fresh Windows Application telemetry verified; [Indexer startup timeout case](06-Linux-Administration/troubleshooting/wazuh-indexer-startup/README.md).
- [Windows IT support](01-Windows-IT-Support/README.md) includes the workstation notes and a roadmap for support exercises.

## Project index

| Project | Skills or focus | Status |
|---|---|---|
| [Homelab Infrastructure](00-Homelab-Infrastructure/README.md) | VMware provisioning and lab topology | Operational |
| [Windows IT Support](01-Windows-IT-Support/README.md) | Windows VM and local-account practice; storage troubleshooting, safe cleanup and SHA-256 verification | In Progress |
| [Networking and Diagnostics](02-Networking-and-Diagnostics/README.md) | VMware DHCP, DNS, routing and TCP recovery | Operational |
| [Active Directory](03-Active-Directory/README.md) | Windows Server, AD DS, DNS and Group Policy | Complete |
| [PowerShell Automation](04-PowerShell-Automation/README.md) | Read-only Windows inventory and diagnostics | Planned |
| [Help Desk Ticketing & ITSM — Project 2](05-Help-Desk-Ticketing/README.md) | GLPI deployment and hardening, 7 groups, 13 fictional accounts, RBAC, 24 categories, 4 SLA tiers, 8 verified deadlines, 3 verified routing tests, controlled manual/automatic escalation, 6 registered assets, bidirectional ticket-to-asset linkage, 8 retrospective cases, a separate requester-approved closure test and 7 controlled technical incidents, 1 Windows Update diagnostic case, 1 Wazuh availability case with supplemental Indexer recovery, and separate Employee05 login recovery; 17/18 planned cases recorded | In Progress — through Step 12.10 |
| [Linux Administration](06-Linux-Administration/README.md) | systemd, journal and resource diagnostics; kernel watchdog finding recorded; remoted stale PID recovery verified | In Progress |
| [Wazuh SIEM](07-Wazuh-SIEM/README.md) | Windows enrollment, TLS, service recovery and matched Security event records | Operational |
| [Threat Detection and Incident Response](08-Threat-Detection-and-Incident-Response/README.md) | Windows logon auditing and operational incident documentation | In Progress |
| [Vulnerability Management](09-Vulnerability-Management/README.md) | Asset inventory, risk prioritization and patch validation | Planned |

## Environment and troubleshooting

[Architecture and inventory](00-Homelab-Infrastructure/README.md) cover VMware Workstation, Windows 11, Kali Linux and the Wazuh appliance. Demonstrated work includes PowerShell network probes, Linux shell and systemd diagnostics, DHCP and DNS recovery, Windows service checks, endpoint enrollment and technical documentation. The Active Directory lab includes eight verified support scenarios.

I identify the symptom and impact, collect evidence, isolate the cause, choose and apply a correction, verify recovery, document the result, and record preventive follow-up.

**Certifications** CompTIA Security+ and Google AI Professional Certificate.

[Development roadmap](ROADMAP.md) · [Screenshot index](screenshots/README.md) · [GitHub profile](https://github.com/abiodun0ashiru)

## Screenshot privacy and publishing policy

Before every screenshot commit, review original evidence, permanently mask sensitive values and identifying host paths on a separate copy, strip unnecessary metadata, and visually verify the redacted copy. Never publish passwords, passphrases, recovery codes, API tokens, session cookies, private keys, client/customer data, or real personal identifiers. Preserve relevant fictional lab names, private lab addresses and public certificate metadata when needed to understand the exercise. Use a sanitized replacement when it provides the same proof; do not add redundant captures merely to increase the count. Keep unredacted originals private. If a secret was already publicly committed, redaction alone is insufficient; treat it as exposed and rotate or revoke it as appropriate.
