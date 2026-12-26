# GLPI ticket routing, escalation and cron validation

**Executed:** 2026-12-26 · GLPI 12.0.3 on Ubuntu GLPI01 · Windows 11 client · controlled enterprise ITSM simulation.

**Outcome:** Three category routes verified; one functional L1-to-L2 handoff verified; one accelerated automatic SLA breach escalation verified. Standard P2 escalation configured, not independently tested over eight hours. No technical incident resolution or SLA compliance claimed.

## 1. Category routing

Three support groups accept ticket assignment and tasks: [L1](../screenshots/169-glpi-l1-group-assignment-settings.webp), [L2](../screenshots/170-glpi-l2-group-assignment-settings.webp) and [Security](../screenshots/171-glpi-security-group-assignment-settings.webp). Each shows one group member. Enabled creation-only business rules assign Technician Group; 24 exact category values are divided as follows:

| Rule | Category values | Group |
| --- | --- | --- |
| ROUTE-L1 | Identity and Access (parent; Password Reset, Account Lockout, Employee Onboarding, Employee Offboarding); Windows Support (parent; Workstation Performance, Printer Support, Application Failure, Windows Update); Files and Permissions (parent; Shared Folder Access) | L1 - IT Service Desk |
| ROUTE-L2 | Networking (parent; Network Connectivity, DNS and Domain Discovery); Windows Support (Group Policy, Remote Desktop); Files and Permissions (Disk Space); Linux Services (parent; Service Unavailable) | L2 - Infrastructure |
| ROUTE-SEC | Security (parent; Monitoring and Wazuh, Certificate and TLS, Suspicious Authentication) | Security |

Evidence: [L1 criteria](../screenshots/172a-glpi-l1-routing-criteria.webp) / [action](../screenshots/172b-glpi-l1-routing-action.webp); [L2 criteria](../screenshots/173a-glpi-l2-routing-criteria.webp) / [action](../screenshots/173b-glpi-l2-routing-action.webp); [Security criteria](../screenshots/174a-glpi-security-routing-criteria.webp) / [action](../screenshots/174b-glpi-security-routing-action.webp); [enabled rules overview](../screenshots/175-glpi-routing-rules-active.webp). Standard P1–P4 creation rules still set TTO and TTR.

## 2. Controlled routing acceptance

| GLPI ID | Scenario | Assigned group | Priority / SLA | Result |
| --- | --- | --- | --- | --- |
| #16 | ROUTE-TEST-01 — Employee password reset | L1 - IT Service Desk | Medium / P3 | Pass |
| #17 | ROUTE-TEST-02 — Department DNS failure | L2 - Infrastructure | High / P2 | Pass |
| #18 | ROUTE-TEST-03 — Suspicious authentication activity | Security | High / P2 | Pass |

![Three correctly routed test tickets in GLPI queue](../screenshots/176-glpi-routing-test-queue-redacted.webp)
*All three controlled routing test tickets with correct assigned groups, priorities and SLA pairs.*

Filtered queue checks: [L1](../screenshots/177a-glpi-l1-queue-redacted.webp), [L2](../screenshots/177b-glpi-l2-queue-redacted.webp), [Security](../screenshots/177c-glpi-security-queue-redacted.webp). The Security view also includes a ticket requested by that analyst. These checks are **not proof of strict group-based isolation**; the shared Technician profile permits See all tickets. Individual administrator assignment and group assignment are separate fields.

## 3. Functional escalation: account lockout (#19)

ESC-TEST-01 simulates recurring employee account lockouts exceeding routine password reset/unlock scope. Initial L1 assignment and P2 SLA observed. L1 documented symptoms, impact, escalation reason and request for AD authentication investigation. Administrator removed L1 and added L2; L2 technician acknowledged responsibility.

| GLPI UI time (Dec 26) | Observed action |
| --- | --- |
| 11:58 | Ticket opened and L1 linked |
| 12:00 | L1 handoff follow-up |
| 12:02 | Administrator removed L1 and added L2 |
| 12:04 | L2 follow-up and acknowledgment |

[Initial L1/SLA](../screenshots/178a-glpi-manual-escalation-initial-redacted.webp) · [L2 assignment and handoff](../screenshots/178b-glpi-manual-escalation-handoff-redacted.webp) · [L2 acknowledgment](../screenshots/178c-glpi-l2-acknowledgment-redacted.webp) · [Audit history](../screenshots/178d-glpi-manual-escalation-history-redacted.webp). No investigation findings or technical fix verified; ticket remains Processing (assigned).

## 4. Standard P2 escalation configuration

P2 - Unresolved L1 Ticket Escalation is active on P2 Time to Resolve (8 hours, 24/7), executes at TTR with AND conditions: status Processing (assigned) and technician group L1. Action adds L2 rather than removing L1. [Settings](../screenshots/179a-glpi-p2-escalation-settings.webp) · [criteria](../screenshots/179b-glpi-p2-escalation-criteria.webp) · [action](../screenshots/179c-glpi-p2-escalation-action.webp). Standard eight-hour runtime not independently validated.

## 5. Linux scheduler troubleshooting

The GLPI slaticket automatic action was configured for CLI, scheduled every minute during 0–24, with zero consecutive errors at capture. Configuration alone did not establish unattended execution.

- [Missing schedule](../screenshots/181a-glpi-cron-missing-entry.webp): sudo crontab -u www-data -l returned comments only.
- [Diagnosis](../screenshots/181b-glpi-cron-diagnosis.webp): searched system cron files, confirmed /var/www/glpi/front/cron.php exists, cron service active/enabled.
- Corrected the www-data crontab to invoke the GLPI PHP runner every minute:
  ```cron
  * * * * * /usr/bin/php /var/www/glpi/front/cron.php
  ```
- [Corrected crontab](../screenshots/182a-glpi-cron-corrected-entry.webp) confirms entry; [Linux journal](../screenshots/182b-glpi-cron-journal-verification.webp) shows consecutive launches as www-data from 13:20–13:24; [GLPI action settings](../screenshots/180-glpi-slaticket-cli-settings.webp) confirm CLI scheduling.

## 6. Accelerated SLA breach test (#21)

Dedicated LAB - Escalation Test service level contains LAB - TTR Escalation Test (Time to Resolve, **10 minutes**, **24/7**). LAB - Automatic L2 Escalation duplicates P2 criteria/action, runs at TTR and is active. [10-minute SLA](../screenshots/183a-glpi-lab-ten-minute-sla.webp) · [escalation settings](../screenshots/183b-glpi-lab-escalation-settings.webp) · [criteria](../screenshots/183c-glpi-lab-escalation-criteria.webp) · [action](../screenshots/183d-glpi-lab-escalation-action.webp).

A temporary creation-only exact-title rule for ESC-TEST-03 - Automatic SLA breach escalation assigns LAB TTR at position 10, after standard SLA assignment. Original P2 TTO preserved. [Active title rule](../screenshots/184-glpi-temporary-sla-rule-active.webp).

| Event | GLPI UI time (Dec 26) | Observation |
| --- | --- | --- |
| Ticket creation | 13:39:58 | Application Failure; High priority; L1 assigned |
| TTR deadline | 13:49 (13:49:58 calculated) | LAB TTR; P2 TTO 14:09 |
| Escalation | 13:50 | cron_slaticket adds L2; history ID 1489 |
| After breach | 13:56 capture | L1 and L2 assigned; L1 retained |
| Cleanup | 13:59 | Temporary title rule disabled |

![Ticket #21 before the test SLA expired](../screenshots/185a-glpi-automatic-escalation-before-redacted.webp)
*Ticket #21 before breach: L1, LAB TTR 13:49, normal P2 TTO 14:09.*

![Ticket #21 after automatic L2 assignment](../screenshots/185b-glpi-automatic-escalation-after-redacted.webp)
*Ticket #21 after breach: both L1 and L2 remain assigned.*

![System actor cron_slaticket records the group addition](../screenshots/185c-glpi-automatic-escalation-audit-redacted.webp)
*History entry 1489 by cron_slaticket adds L2 at 13:50.*

![GLPI automatic action processes one item at 13:50](../screenshots/185d-glpi-slaticket-processed-log.webp)
*13:50 execution processed one item; nearby runs show zero.*

[Temporary rule disabled](../screenshots/186-glpi-temporary-sla-rule-disabled.webp). The 13:50 automatic action processed one item; nearby executions report no processing required. System actor confirms automated group addition, not manual reassignment. Linux logs are UTC; GLPI UI times align with them and the workstation clock is five hours behind. No human acknowledgment of the automatic test or technical resolution claimed.

## 7. Acceptance and remaining scope

- **PASS:** 3/3 sampled category routes; functional handoff and receiver acknowledgment; repaired cron schedule; accelerated automatic SLA breach escalation; temporary rule deactivated.
- **Configured only:** standard P2 eight-hour escalation; not independently exercised for full duration.
- **Pending:** operational ticket investigation, authorized remediation, user validation, closure, knowledge base, inventory, security evidence linkage and measured reporting.
- All controlled tests excluded from the 18 operational tickets / 15 verified resolutions target and SLA/throughput statistics. Real administrator names masked in screenshots; fictional lab accounts, group names and timestamps retained.

[Project README](../README.md) · [Ticket register](../tickets/README.md) · [Evidence index](../screenshots/README.md).
