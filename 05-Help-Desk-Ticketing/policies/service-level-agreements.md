# Fictional service-level agreement (SLA)

**State:** Configured and deadline-tested on 2026-12-25; actual compliance not measured. [Implementation and acceptance evidence](../deployment/sla-configuration-runbook.md).

| Business tier | Impact / example | Native priority | Time to Own (TTO) | Time to Resolve (TTR) | Calendar |
| --- | --- | --- | --- | --- | --- |
| P1 Critical | Organization-wide service outage | Very High or Major | 15 minutes | 4 hours | 24/7 |
| P2 High | Department-wide disruption | High | 30 minutes | 8 hours | 24/7 |
| P3 Medium | One employee unable to perform core tasks | Medium | 2 hours | 24 hours | Mon–Fri 08:00–17:00 |
| P4 Low | Routine, scheduled service request | Low or Very Low | 4 hours | 48 hours | Mon–Fri 08:00–17:00 |

TTO tracks ownership/assignment, not necessarily human first response. TTR tracks the resolution objective. P3/P4 use Corporate IT Business Hours (no holiday closures configured); P1/P2 use continuous time. Four active Add-only ticket rules assign the two SLAs for the matched native priority tier. Priority changes after creation, pending-state pauses, breach escalations, and holiday behavior beyond the configured lab calendar have not been tested.

### Measurement safeguards

- All targets are invented for the simulated organization, not employer standards.
- All eight generated deadlines matched their targets across tickets #12–15; this is configuration validation, not a compliance rate.
- Measure SLA metrics only on eligible, actually processed operational GLPI tickets; distinguish assignment/ownership from first human response.
- Exclude RBAC tests, initial SLA test attempts, SLA retests, and retrospective Project 1 records from operational response-time/SLA calculations.
- Report counts, time zones, and time ranges transparently; never populate benchmark percentages before eligible data exists.
