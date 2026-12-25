# Ticket classification, priority and SLA implementation — 2026-12-25

**Checkpoint:** Completed in GLPI 12.0.3 at Root Entity in the isolated VMware lab. Four controlled retests (#12–15) show correct classification, matrix-consistent priorities, assigned SLA pairs and eight correct deadlines. These are configuration tests, not completed service-desk incidents.

## Configure categories

In Setup → Dropdowns → ITIL Categories, create six parents and 18 children. The [parent](../screenshots/150-glpi-parent-category-settings.webp) has incident/request/problem/change and simplified-interface visibility enabled; the [Password Reset child](../screenshots/151-glpi-child-category-settings.webp) demonstrates the hierarchy. Visibility of every other child was not independently inspected. No category-based routing is claimed yet.

| Parent | Children |
| --- | --- |
| Identity and Access | Password Reset; Account Lockout; Employee Onboarding; Employee Offboarding |
| Networking | Network Connectivity; DNS and Domain Discovery |
| Windows Support | Workstation Performance; Printer Support; Application Failure; Windows Update; Group Policy; Remote Desktop |
| Files and Permissions | Shared Folder Access; Disk Space |
| Linux Services | Service Unavailable |
| Security | Monitoring and Wazuh; Certificate and TLS; Suspicious Authentication |

![24-category hierarchy](../screenshots/152-glpi-itil-category-hierarchy.webp)

*Six parent categories and 18 subcategories recorded in the live application.*

## Priority matrix

Setup → General → Assistance: retain the [native urgency/impact matrix](../screenshots/153-glpi-priority-matrix.webp). GLPI priority names are mapped to the fictional P1–P4 service tiers rather than renamed. Major is a separate manual priority; it is not produced by the shown matrix.

| Urgency / Impact | Very High | High | Medium | Low | Very Low |
| --- | --- | --- | --- | --- | --- |
| Very High | Very High | Very High | High | Medium | Low |
| High | Very High | High | High | Medium | Low |
| Medium | High | High | Medium | Low | Low |
| Low | Medium | Medium | Low | Low | Very Low |
| Very Low | Low | Low | Low | Very Low | Very Low |

## Calendars and service levels

In Setup → Dropdowns → Calendars, create Corporate IT Business Hours with five saved time ranges, Monday–Friday 08:00–17:00. The Sunday 17:00–18:00 values visible in the add form are not saved ranges. No holiday closure is configured in this exercise. The 24/7 calendar applies to P1/P2. Use the GLPI displayed dates and calendar when checking deadlines; the application time zone was not independently verified.

![Business-hour calendar](../screenshots/154-glpi-business-hours-calendar.webp)

In Setup → Service Levels, create the [four SLM containers](../screenshots/155-glpi-four-service-level-tiers.webp), each with two SLA records. Time to Own (TTO) is an ownership/assignment objective, not proof of a human first reply. Time to Resolve (TTR) is a resolution objective. Use hours rather than days for business-hour targets.

| Tier | GLPI priority | TTO | TTR | Calendar | Evidence |
| --- | --- | --- | --- | --- | --- |
| P1 Critical | Very High or Major | 15 min | 4 h | 24/7 | [P1](../screenshots/156-glpi-p1-sla-targets.webp) |
| P2 High | High | 30 min | 8 h | 24/7 | [P2](../screenshots/157-glpi-p2-sla-targets.webp) |
| P3 Medium | Medium | 2 h | 24 h | Corporate IT Business Hours | [P3](../screenshots/158-glpi-p3-sla-targets.webp) |
| P4 Low | Low or Very Low | 4 h | 48 h | Corporate IT Business Hours | [P4 corrected](../screenshots/159-glpi-p4-sla-targets.webp) |

## Ticket business rules and corrective testing

Administration → Rules → Business Rules for Tickets. Create four active rules with **Use rule for = Add** (creation only). Set priority criteria as mapped above; select OR for P1 and P4 (two mutually exclusive values). P2 and P3 each have one criterion. For each matched tier, Assign both SLA Time to Own and SLA Time to Resolve to that tier's named records. The list's Add / Update filter is not the individual rule setting. No automatic SLA re-evaluation on priority updates was tested.

Initial issues:
- [Initial rule list](../screenshots/160a-glpi-inactive-sla-rules.webp) showed four SLA rules inactive. Activate each, leaving unrelated built-in location rules inactive.
- [Initial P4 SLA](../screenshots/159a-glpi-p4-initial-sla-name.webp) displayed N/A for the TTO name; corrected to P4 - Time to Own and verified in the final SLM list.
- Initial tickets #8–11 had no category and Medium urgency/impact; #8, #9 and #11 displayed priorities inconsistent with the matrix, and #11 was an Incident instead of a Request. [Representative initial #8](../screenshots/160b-glpi-initial-test-classification-redacted.webp) is retained as corrective-learning evidence, not a pass. Initial screenshots did not establish SLA assignment. Their later disposition is unverified; do not count them.
- [P1 settings](../screenshots/161-glpi-p1-rule-active-or.webp) and [P4 settings](../screenshots/162-glpi-p4-rule-active-or.webp) show Active Yes, OR, Add. Create fresh retests after activation, with appropriate type/category and urgency/impact; check the expected SLA names and calculated deadlines after saving. Do not select SLA targets manually when testing automatic assignment.

![All four SLA rules active](../screenshots/163-glpi-active-sla-rules.webp)

*All four final rules have green active indicators and matching two-action SLA assignments.*

## Retest acceptance results

All timestamps below are GLPI UI times, displayed to minute precision for deadlines. The new ticket IDs and opening times postdate the activation screenshot. The four final tickets are Processing (assigned) to the lab administrator; the tests do not establish category-based routing or ownership/response compliance.

| GLPI ID | Scenario / type | Category | Urgency / impact → priority | Opened (2026-12-25) | TTO deadline | TTR deadline | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 12 | Company-wide authentication outage / Incident | Networking > DNS and Domain Discovery | Very High / Very High → Very High | 19:40:38 | 2026-12-25 19:55 | 2026-12-25 23:40 | [Classification](../screenshots/165a-glpi-p1-test-classification-redacted.webp) · [SLA](../screenshots/165b-glpi-p1-test-sla-redacted.webp) |
| 13 | Department shared folder outage / Incident | Files and Permissions > Shared Folder Access | High / High → High | 19:42:03 | 2026-12-25 20:12 | 2026-12-26 03:42 | [Classification](../screenshots/166a-glpi-p2-test-classification-redacted.webp) · [SLA](../screenshots/166b-glpi-p2-test-sla-redacted.webp) |
| 14 | Employee application failure / Incident | Windows Support > Application Failure | Medium / Medium → Medium | 19:43:13 | 2026-12-28 10:00 | 2026-12-30 14:00 | [Classification](../screenshots/167a-glpi-p3-test-classification-redacted.webp) · [SLA](../screenshots/167b-glpi-p3-test-sla-redacted.webp) |
| 15 | Routine onboarding / Request | Identity and Access > Employee Onboarding | Low / Low → Low | 19:44:26 | 2026-12-28 12:00 | 2027-01-04 11:00 | [Classification](../screenshots/168a-glpi-p4-test-classification-redacted.webp) · [SLA](../screenshots/168b-glpi-p4-test-sla-redacted.webp) |

For P1/P2, add the target duration continuously from opening time. P3/P4 opened after Friday close; next work interval starts Monday Dec 28 at 08:00. P3: 24 business hours = 9 + 9 + 6 hours, ending Wednesday at 14:00. P4: 48 business hours = 45 hours over five weekdays plus 3 hours the following Monday, ending Jan 4 at 11:00. This lab calendar counts Jan 1 as a working day. TTO is Monday 10:00 and 12:00 respectively. **8/8 deadline calculations match observed values** (minute precision).

![SLA retest queue showing priority, category and TTR deadline](../screenshots/164-glpi-sla-test-queue-redacted.webp)

*Four retests and the separate RBAC ticket are visible; no solved or closed tickets.*

![P3 SLA detail demonstrating business-calendar deadlines](../screenshots/167b-glpi-p3-test-sla-redacted.webp)

*Both P3 SLA records and their deadlines are visible; administrator identifiers are masked.*

## Evidence limits and next steps

- Four priority results match the configured matrix, and assigned SLA pairs match the active creation rules; images show final fields and post-activation timing, not a recording of every creation action. No separate Major/Very Low or off-diagonal priority case tested.
- TTO and TTR deadline calculation is verified, not actual achievement. No first human response, technical fix, closure, SLA breach notification, pending-state pause/resume, automatic escalation, or rerouting was tested here.
- Exclude all RBAC and SLA-validation tickets (including initial attempts) from the 18 operational-ticket and 15 verified-resolution goals, and from operational compliance and performance statistics.
- Next: category-based L1/L2/Security assignments and escalation rules, then controlled routing tests and actual operational incident lifecycle exercises.

See [SLA policy](../policies/service-level-agreements.md), [ticket register](../tickets/README.md), and [validation ledger](../validation/project-validation.md).
