# Project 2 — Ticket register

**Register status:** Seventeen of 18 planned cases are Closed in GLPI: eight retrospective, seven controlled technical incidents, one diagnostic case and one Wazuh availability case; remaining scenarios are planned. Target IDs (HD-xxx) are distinct from GLPI IDs. Separate controlled tests are not operational incidents or SLA evidence.

| Target ID | Planned scenario | Legacy evidence | GLPI status |
| --- | --- | --- | --- |
| HD-001 | Forgotten password | [Project 1 reset](../../03-Active-Directory/troubleshooting/password-reset.md) | [#24](../screenshots/200-hd001-password-reset-closed-redacted.webp) — Closed (retrospective) |
| HD-002 | Locked user account | [Project 1 unlock](../../03-Active-Directory/troubleshooting/account-lockout.md) | [#25](../screenshots/201-hd002-account-lockout-closed-redacted.webp) — Closed (retrospective) |
| HD-003 | Network connectivity failure | [Step 12 case](step12-technical-incidents-runbook.md#hd-003--network-connectivity-failure) | [#34](../screenshots/212e-hd003-requester-accepted.webp) — Closed (controlled technical incident) |
| HD-004 | Shared folder access denied | [Documented case](HD-004-finance-share-access.md) | [#26](../screenshots/202-hd004-finance-access-closed-redacted.webp) — Closed (retrospective) |
| HD-005 | Slow workstation | [Step 12 case](step12-technical-incidents-runbook.md#hd-005--workstation-performance-degradation) | [#35](../screenshots/213b-hd005-requester-accepted.webp) — Closed (controlled technical incident) |
| HD-006 | Printer not responding | [Step 12 case](step12-technical-incidents-runbook.md#hd-006--printer-not-responding) | [#36](../screenshots/214d-hd006-requester-accepted.webp) — Closed (controlled technical incident) |
| HD-007 | Application fails to launch | [Step 12 case](step12-technical-incidents-runbook.md#hd-007--application-fails-to-launch) | [#37](../screenshots/215h-hd007-requester-accepted.webp) — Closed (controlled technical incident) |
| HD-008 | Windows Update failure | [Step 12 case](step12-technical-incidents-runbook.md#hd-008--windows-update-failure) | [#38](../screenshots/216g-hd008-ticket-closed.webp) — Closed (diagnostic case; no persistent fault reproduced) |
| HD-009 | Wazuh agent disconnected | [Step 12 case](step12-technical-incidents-runbook.md#hd-009--wazuh-agent-disconnected) | [#39](../screenshots/217t-hd009-ticket-closed.webp) — Closed (post-reboot telemetry verified) |
| HD-010 | Untrusted TLS certificate | [Case study](../case-studies/HD-010-untrusted-tls-certificate.md) | [#40](../screenshots/218t-hd010-ticket-closed.webp) — Closed (trusted HTTPS restored) |
| HD-011 | New employee onboarding | [Project 1 onboarding](../../03-Active-Directory/troubleshooting/employee-onboarding.md) | [#28](../screenshots/203-hd011-onboarding-closed-redacted.webp) — Closed (retrospective) |
| HD-012 | Suspicious authentication activity | [Case study](../case-studies/HD-012-suspicious-authentication-activity.md) | [#42](../screenshots/219n-hd012-closed.webp) — Closed (controlled authentication investigation) |
| HD-013 | Insufficient disk space | [Case study](../case-studies/HD-013-insufficient-disk-space.md) | [#43](../screenshots/220r-hd013-closed-ticket-annotated.webp) — Closed (controlled disk capacity recovery) |
| HD-014 | Linux service unavailable | — | Not created / unverified |
| HD-015 | Domain authentication / DC discovery failure | [Documented case](HD-015-domain-discovery.md) | [#29](../screenshots/204-hd015-domain-discovery-closed-redacted.webp) — Closed (retrospective) |
| HD-016 | Group Policy not applying | [Project 1 GPO scope](../../03-Active-Directory/troubleshooting/group-policy-scope.md) | [#30](../screenshots/205-hd016-group-policy-closed-redacted.webp) — Closed (retrospective) |
| HD-017 | Remote Desktop connection failure | [Project 1 RDP authorization](../../03-Active-Directory/troubleshooting/remote-support.md) | [#31](../screenshots/206-hd017-remote-desktop-closed-redacted.webp) — Closed (retrospective) |
| HD-018 | Employee offboarding | [Project 1 offboarding](../../03-Active-Directory/troubleshooting/employee-offboarding.md) | [#32](../screenshots/207-hd018-offboarding-closed-redacted.webp) — Closed (retrospective) |

## Entry requirements for each case

Requester and impact · incident/service request classification · priority/SLA · assigned technician/group · dated diagnostic observations · cause (or uncertainty) · authorized fix · user/technical validation · communication · closure decision · screenshot/source evidence.

**Historical evidence handling:** Enter Project 1 work as `Retrospectively documented simulated incident`, retain original December 16, 2026 lab date where verified, and mark GLPI creation time separately.

## Separate controlled RBAC ticket (2026-12-25)

| GLPI ID | Title | Requester | Assigned group / technician | Observed status |
| --- | --- | --- | --- | --- |
| 2 | RBAC-TEST-01 - Requester access validation | employee01 | L1 - IT Service Desk / helpdesk01 | Processing (assigned) |

[Requester view](../screenshots/147-glpi-requester-own-test-ticket.png) · [Peer denial](../screenshots/148b-glpi-peer-requester-ticket-access-denied.webp) · [Assignment](../screenshots/149a-glpi-test-ticket-assignment-redacted.webp) · [Technician queue](../screenshots/149b-glpi-technician-assigned-ticket-queue.webp). Excluded from the 18 planned operational scenarios and 15 technical resolutions; no SLA or closure claimed. See the [RBAC runbook](../deployment/rbac-validation-runbook.md).

## Separate controlled SLA tests (2026-12-25)

The initial attempts (#8–11) did not demonstrate correct classification/automatic SLA assignment. New tickets #12–15 were created after rule activation. All final tickets are Processing (assigned) to the lab administrator; they are not resolved operational cases.

| GLPI ID | Controlled scenario | Tier | TTO deadline | TTR deadline |
| --- | --- | --- | --- | --- |
| 12 | SLA-TEST-01 — Company-wide authentication outage | P1 | Dec 25 19:55 | Dec 25 23:40 |
| 13 | SLA-TEST-02 — Department shared folder outage | P2 | Dec 25 20:12 | Dec 26 03:42 |
| 14 | SLA-TEST-03 — Employee application failure | P3 | Dec 28 10:00 | Dec 30 14:00 |
| 15 | SLA-TEST-04 — Routine onboarding request | P4 | Dec 28 12:00 | Jan 4 2027 11:00 |

[Final queue](../screenshots/164-glpi-sla-test-queue-redacted.webp) · [Detailed validation, exact opening times and individual evidence](../deployment/sla-configuration-runbook.md#retest-acceptance-results). Dates shown in GLPI UI time; time zone not independently confirmed. All eight deadlines matched configured targets; no ownership achievement, actual technical resolution or SLA compliance claimed. Exclude every controlled test from the operational targets and performance statistics.


## Separate controlled routing and escalation tests (2026-12-26)

| GLPI ID | Scenario | Observed outcome |
| --- | --- | --- |
| #16 | Password reset | L1, Medium/P3 |
| #17 | Department DNS failure | L2, High/P2 |
| #18 | Suspicious authentication | Security, High/P2 |
| #19 | Account lockout handoff | L1 to L2 manual transfer; L2 acknowledges investigation |
| #21 | Automated SLA breach | L2 added by cron at 13:50 after 13:49 lab TTR; L1 retained |

[Routing and escalation evidence](../deployment/routing-escalation-runbook.md). All five are controlled tests, excluded from operational throughput, resolution and compliance measures.

## Separate controlled asset association test (2026-12-27)

| GLPI ID | Title | Requester | Group | Priority / SLA | Associated asset |
| --- | --- | --- | --- | --- | --- |
| 22 | ASSET-TEST-01 — Ticket-to-asset association | Employee 01 | L1 - IT Service Desk | Medium / P3 | WIN11-AD-LAB (GLPI computer ID 3; LAB-WS-001) |

[Ticket Items view](../screenshots/197-glpi-ticket-asset-association-redacted.webp) shows one associated computer; [asset Tickets view](../screenshots/198-glpi-asset-linked-ticket-history-redacted.webp) shows the same ticket #22. Displayed P3 TTO: Dec 28 10:00; TTR: Dec 30 14:00 (GLPI UI time; timezone not independently verified). No resolution or SLA attainment claimed; excluded from operational metrics. [Asset inventory runbook](../asset-management/asset-inventory-runbook.md).

## Historical cases and controlled closure (2026-12-27)

[Step 11 runbook](historical-incidents-runbook.md) records all eight mappings, original Project 1 technical evidence, classification, assignees and assets. Historical timestamps refer to documentation, not live response or resolution duration. The operator reported deleting the superseded draft #23; #24 is the retained HD-001 record.

| GLPI ID | Test | Requester | Assignment | Result |
| --- | --- | --- | --- | --- |
| 33 | CLOSURE-TEST-01 — Technician Solution and Requester Approval | Employee 02 | L1 / Help Desk Technician | Closed after requester acceptance, as verified by the audit |

[Technician solution (Solved)](../screenshots/210d-closure-technician-solved.webp) · [Requester acceptance](../screenshots/210f-closure-requester-accepted.webp) · [Role-separated audit](../screenshots/210g-closure-role-separated-audit-redacted.webp). Not an operational technical incident; excluded from performance measures.


## Step 12 technical incidents (through 12.10)

[Diagnostic walkthrough and evidence](step12-technical-incidents-runbook.md) covers #34–40, #42 and #43, separate technician solutions and requester approvals, and later retests. All nine are lab cases, excluded from production performance measures. The [Employee05 authentication recovery](step12-technical-incidents-runbook.md#additional-troubleshooting--employee05-authentication-recovery) is unplanned and not part of the 18-case count.


The additional Indexer startup timeout is nested within HD-009, not a separate ticket. Seventeen of 18 planned scenarios are documented. The [kernel soft lockup](../../06-Linux-Administration/troubleshooting/wazuh-kernel-soft-lockup/README.md) is a supplemental observation, not a separate ticket or verified resolution.

[Stale PID recovery](../../06-Linux-Administration/troubleshooting/wazuh-remoted-stale-pid/README.md) is a supplemental infrastructure finding, not a separate counted ticket.

[HD-013 VHDX access and remount troubleshooting](../case-studies/HD-013-insufficient-disk-space.md#supplemental-troubleshooting--vhdx-access-and-remount) is nested within #43, not another counted ticket.
