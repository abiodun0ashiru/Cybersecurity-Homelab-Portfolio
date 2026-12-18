# Fictional service-level agreement (SLA)

**State:** Policy defined; **not yet configured or measured in GLPI.**

| Business tier | Impact / example | First response | Resolution |
| --- | --- | --- | --- |
| P1 Critical | Organization-wide service outage | 15 minutes | 4 hours |
| P2 High | Department-wide disruption | 30 minutes | 8 hours |
| P3 Medium | One employee unable to perform core tasks | 2 hours | 24 hours |
| P4 Low | Routine, scheduled service request | 4 hours | 48 hours |

Implement response as **Time to Own** and resolution as **Time to Resolve**, with explicit business-hours vs. 24×7 calendars and pause rules. Map business tiers to the installed GLPI priority matrix and verify the automated association of each SLA.

### Measurement safeguards

- All targets are invented for the simulated organization, not employer standards.
- Measure SLA metrics **only** using tickets actually processed after GLPI deployment.
- Exclude Project 1 tickets entered retrospectively from operational response-time/SLA calculations.
- Report counts and time ranges transparently; never populate benchmark percentages before data exists.
