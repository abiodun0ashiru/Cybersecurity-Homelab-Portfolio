# Service desk performance report

**Reporting period:** Not started. **Source:** Configuration checkpoints verified; no eligible operational ticket export or measured analytics yet.

| Indicator | Goal | Observed |
| --- | --- | --- |
| GLPI deployment | 1 functioning installation | 1 verified |
| Departments | 4+ | 4 verified |
| Technicians | 2+ | 3 fictional support accounts verified |
| Employees | 10 | 10 fictional employees verified |
| Documented GLPI tickets | 18 | 17 recorded (8 retrospective + 7 controlled technical incidents + 1 diagnostic case + 1 Wazuh availability case); no production cases |
| Resolutions with technical proof | 15+ | 8 prior technical outcomes linked; 7 controlled technical incident outcomes documented; 1 successful diagnostic validation without persistent fault reproduced; 1 Wazuh availability recovery with post-reboot telemetry; no production resolutions |
| Published GLPI knowledge articles | 10 | 0 verified |
| Service-level tiers | 4 | 4 configured; 8/8 deadline calculations verified in controlled tests |
| Assets registered in GLPI | 5+ | 6 verified — 3 servers, 3 workstations |
| Security escalation exercises documented in GLPI | 2+ | 0 verified |
| Time-to-own SLA compliance | Measure | N/A — no eligible operating data |
| Time-to-resolution SLA compliance | Measure | N/A |
| Mean time to resolve | Measure | N/A |

## Source distinction

Exclude RBAC ticket #2, initial SLA tests #8–11, and retests #12–15, routing tests #16–18, manual handoff #19, accelerated breach test #21, asset association test #22, eight retrospective cases #24–26, #28–32, controlled closure test #33, and lab cases #34–40, #42 and #43 and unplanned Employee05 authentication troubleshooting from all operational throughput, resolution and SLA measures. [SLA configuration evidence](../deployment/sla-configuration-runbook.md) verifies only calculated targets. Assignment is distinct from a human response; no compliance percentage is claimed.

Previous AD troubleshooting case files demonstrate **prior lab technical activity**. Eight were entered into GLPI retrospectively on December 27, 2026; the original work occurred on December 16. Their GLPI timestamps measure later documentation, not historical service performance. Consequently historical exercises must not be used to fabricate throughput or SLA achievement.

Once live cases exist, report: period and timezone, included/excluded tickets, resolved vs. opened counts, severity distribution, response/resolve distributions, breach count, escalation rate and supporting GLPI export/screenshots.

[Historical case and closure evidence](../tickets/historical-incidents-runbook.md). Seventeen of 18 planned scenarios have GLPI records (eight retrospective, seven controlled technical incidents, one diagnostic case and one Wazuh availability case). Ticket #33 verifies workflow only; neither it nor retrospective cases contribute to operating throughput, technical resolution counts or SLA compliance.


[Step 12.1–12.10 technical incident evidence](../tickets/step12-technical-incidents-runbook.md): nine requester-approved Closed tickets (#34–40, #42, #43), including one diagnostic case and one Wazuh availability case; separate Employee05 login recovery excluded from counts; supplemental diagnostic retests are not new incidents. No operational rates are calculated.

The supplementary Indexer troubleshooting is part of #39, not a separate ticket. Ticket timestamps do not establish outage duration or operating SLA attainment.

HD-010 #40 is a controlled certificate trust recovery. The supplemental Wazuh kernel watchdog observation is neither a separate ticket nor a verified technical resolution.


HD-012 #42 controlled P2 authentication investigation: elapsed opening-to-resolution 32m 05s, opening-to-closure 36m 02s, solution-to-closure 3m 57s, from GLPI displayed timestamps. Assignment was recorded at 18:32 (minute precision), before displayed TTO 19:01; resolution before displayed TTR Jan 2 02:31. No operating SLA rate or verified first human response claimed. [Case and audit](../case-studies/HD-012-suspicious-authentication-activity.md). Supplemental remoted recovery excluded from separate ticket count.

HD-013 #43 controlled P3 storage incident: opening-to-resolution 13m 01s, opening-to-closure 13m 45s, solution-to-closure 44s (GLPI displayed timestamps). Group route at 13:41 before displayed TTO Jan 4 10:00; resolution before displayed TTR Jan 6 14:00. Individual technician assignment is not established (actor-field discrepancy). No first human response or operating SLA rate claimed. VHDX remount is supplemental within #43. [Case and evidence](../case-studies/HD-013-insufficient-disk-space.md).
