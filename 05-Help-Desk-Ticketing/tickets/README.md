# Project 2 — Ticket register

**Register status: operational scenarios planned; controlled RBAC test executed.** The numbers below are **Project 2 target IDs**, not confirmed GLPI IDs. Existing legacy lab artifacts are linked only where known; do not count them as GLPI-processed or SLA-compliant.

| Target ID | Planned scenario | Legacy evidence | GLPI status |
| --- | --- | --- | --- |
| HD-001 | Forgotten password | [Project 1 reset](../../03-Active-Directory/troubleshooting/password-reset.md) | Not created / unverified |
| HD-002 | Locked user account | [Project 1 unlock](../../03-Active-Directory/troubleshooting/account-lockout.md) | Not created / unverified |
| HD-003 | Network connectivity failure | [DNS recovery](../../03-Active-Directory/troubleshooting/domain-login-failure.md) (partial) | Not created / unverified |
| HD-004 | Shared folder access denied | [Documented case](HD-004-finance-share-access.md) | Not created / unverified |
| HD-005 | Slow workstation | — | Not created / unverified |
| HD-006 | Printer not responding | — | Not created / unverified |
| HD-007 | Application fails to launch | — | Not created / unverified |
| HD-008 | Windows Update failure | — | Not created / unverified |
| HD-009 | Wazuh agent disconnected | [Legacy HD-009 case](../case-studies/HD-009-wazuh-agent-disconnected.md) (closure pending) | Not created / unverified |
| HD-010 | Untrusted TLS certificate | [Wazuh TLS notes](../../07-Wazuh-SIEM/README.md) (related) | Not created / unverified |
| HD-011 | New employee onboarding | [Project 1 onboarding](../../03-Active-Directory/troubleshooting/employee-onboarding.md) | Not created / unverified |
| HD-012 | Suspicious authentication activity | [AD event correlation](../../03-Active-Directory/README.md) | Not created / unverified |
| HD-013 | Insufficient disk space | — | Not created / unverified |
| HD-014 | Linux service unavailable | — | Not created / unverified |
| HD-015 | Domain authentication / DC discovery failure | [Documented case](HD-015-domain-discovery.md) | Not created / unverified |
| HD-016 | Group Policy not applying | [Project 1 GPO scope](../../03-Active-Directory/troubleshooting/group-policy-scope.md) | Not created / unverified |
| HD-017 | Remote Desktop connection failure | [Project 1 RDP authorization](../../03-Active-Directory/troubleshooting/remote-support.md) | Not created / unverified |
| HD-018 | Employee offboarding | [Project 1 offboarding](../../03-Active-Directory/troubleshooting/employee-offboarding.md) | Not created / unverified |

## Entry requirements for each case

Requester and impact · incident/service request classification · priority/SLA · assigned technician/group · dated diagnostic observations · cause (or uncertainty) · authorized fix · user/technical validation · communication · closure decision · screenshot/source evidence.

**Historical evidence handling:** Enter Project 1 work as `Retrospectively documented simulated incident`, retain original December 16, 2026 lab date where verified, and mark GLPI creation time separately.

## Separate controlled RBAC ticket (2026-12-25)

| GLPI ID | Title | Requester | Assigned group / technician | Observed status |
| --- | --- | --- | --- | --- |
| 2 | RBAC-TEST-01 - Requester access validation | employee01 | L1 - IT Service Desk / helpdesk01 | Processing (assigned) |

[Requester view](../screenshots/147-glpi-requester-own-test-ticket.png) · [Peer denial](../screenshots/148b-glpi-peer-requester-ticket-access-denied.webp) · [Assignment](../screenshots/149a-glpi-test-ticket-assignment-redacted.webp) · [Technician queue](../screenshots/149b-glpi-technician-assigned-ticket-queue.webp). Excluded from the 18 planned operational scenarios and 15 technical resolutions; no SLA or closure claimed. See the [RBAC runbook](../deployment/rbac-validation-runbook.md).
