# Step 11 — Historical help desk cases and controlled closure validation

**Date:** December 27, 2026 · **Result:** Complete (defined lab checkpoint).

## Scope and evidence handling

Eight prior Project 1 technical exercises dated December 16, 2026 were entered into GLPI as retrospective simulations on December 27. The GLPI timestamps are documentation timestamps; they do not measure original response or resolution time. The cases are not new operating incidents. Prior [asset inventory](../asset-management/asset-inventory-runbook.md) and [routing/SLA controls](../deployment/routing-escalation-runbook.md) provide context.

[Baseline queue](../screenshots/199-step11-baseline-queue-redacted.webp) · [Eight closed records](../screenshots/209-eight-retrospective-cases-closed.webp). The operator reported deleting #23, a superseded HD-001 draft; #24 is the retained record. No duplicate counted. HD-003 is not separately counted as DC discovery was documented under HD-015.

## Retrospective record mapping

| Case / GLPI ID | Type | Priority / SLA | Requester / assigned group | Linked assets | Original technical proof and outcome | GLPI evidence |
| --- | --- | --- | --- | --- | --- | --- |
| HD-001 / #24 — Password reset | Request | Medium / P3 | Employee 02 / L1 | WIN11-AD-LAB | [Project 1 evidence](../../03-Active-Directory/troubleshooting/password-reset.md) — Reset and require change at next logon; successful domain sign-in confirmed. | [Closed record](../screenshots/200-hd001-password-reset-closed-redacted.webp) |
| HD-002 / #25 — Account lockout | Incident | Medium / P3 | Employee 03 / L1 | WIN11-AD-LAB; WINDC01 | [Project 1 evidence](../../03-Active-Directory/troubleshooting/account-lockout.md) — Fine-grained lockout policy, three failures, lockout and recovery verified. | [Closed record](../screenshots/201-hd002-account-lockout-closed-redacted.webp) |
| HD-004 / #26 — Finance shared folder access denied | Incident | Medium / P3 | Employee 04 / L1 | WINDC01; WIN11-AD-LAB | [Project 1 evidence](../../03-Active-Directory/troubleshooting/access-denied.md) — Temporary group-based access verified, then revoked and denied on retest. | [Closed record](../screenshots/202-hd004-finance-access-closed-redacted.webp) |
| HD-011 / #28 — Finance onboarding | Incident (as recorded) | Low / P4 | Employee 03 / L1 | WINDC01; WIN11-AD-LAB | [Project 1 evidence](../../03-Active-Directory/troubleshooting/employee-onboarding.md) — Account, nested group access, authentication and Finance file creation verified. | [Closed record](../screenshots/203-hd011-onboarding-closed-redacted.webp) |
| HD-015 / #29 — DC discovery failure | Incident | Medium / P3 | Employee 01 / L2 | WIN11-AD-LAB; WINDC01 | [Project 1 evidence](../../03-Active-Directory/troubleshooting/domain-login-failure.md) — DNS correction, domain discovery and sign-in verified. | [Closed record](../screenshots/204-hd015-domain-discovery-closed-redacted.webp) |
| HD-016 / #30 — Group Policy not applying | Incident | Medium / P3 | Employee 01 / L2 | WIN11-AD-LAB; WINDC01 | [Project 1 evidence](../../03-Active-Directory/troubleshooting/group-policy-scope.md) — Restored workstation OU, refreshed policy and verified expected GPOs. | [Closed record](../screenshots/205-hd016-group-policy-closed-redacted.webp) |
| HD-017 / #31 — Remote Desktop authorization | Incident | Medium / P3 | Help Desk Technician / L2 | WIN11-AD-LAB | [Project 1 evidence](../../03-Active-Directory/troubleshooting/remote-support.md) — Restored authorized group membership and verified remote account/host. | [Closed record](../screenshots/206-hd017-remote-desktop-closed-redacted.webp) |
| HD-018 / #32 — Offboarding and access revocation | Request | Low / P4 | Employee 03 / L1 | WINDC01; WIN11-AD-LAB | [Project 1 evidence](../../03-Active-Directory/troubleshooting/employee-offboarding.md) — Disabled account, moved OU, removed Finance membership and verified sign-in denial. | [Closed record](../screenshots/207-hd018-offboarding-closed-redacted.webp) |

L1 = L1 - IT Service Desk / Help Desk Technician. L2 = L2 - Infrastructure / Infrastructure Technician. All eight have a visible solution, follow-up/validation summary and linked asset(s). HD-011 was recorded as Incident although onboarding is normally a service request; report the observed classification rather than silently correcting it. No new live fix or SLA attainment claimed.

[HD-001 audit](../screenshots/208a-hd001-admin-audit-redacted.webp) shows New → Processing (assigned) → Solved → Closed under the Super-Admin account, with a solution and follow-up. The historical screenshots show administrator acceptance, not independent requester approval; [Employee 02 self-service view](../screenshots/208b-hd001-requester-visibility-redacted.webp) proves visibility only. Preserve these historical records as closed rather than reopening them merely for screenshots.

![Eight closed retrospective cases](../screenshots/209-eight-retrospective-cases-closed.webp)
*Closed filter before the separate controlled test: 8 Closed, 11 Assigned, 19 tickets total.*

## Controlled technician solution and requester approval — CLOSURE-TEST-01 (#33)

**Purpose:** Validate distinct user roles across the full GLPI lifecycle without introducing a technical fault. Employee 02 requested confirmation of WIN11-AD-LAB's inventory information; Help Desk Technician verified the asset name, LAB-WS-001 inventory reference and In Service status (consistent with Step 10 inventory). No technical remediation was required.

| Stage | Account / evidence | Observed result |
| --- | --- | --- |
| Intake | [Employee 02 self-service](../screenshots/210a-closure-requester-submission.webp) | Request submitted, ID 33. |
| Triage | [Super-Admin classification and assignment](../screenshots/210b-closure-classification-assignment-redacted.webp) | Request, Windows Support, Low urgency/impact/priority, Processing (assigned); L1 and Help Desk Technician; WIN11-AD-LAB linked. |
| Investigation | [Technician follow-up](../screenshots/210c-closure-technician-investigation.webp) | Technician documented verified asset details. |
| Solution | [Technician solution](../screenshots/210d-closure-technician-solved.webp) | Technician submitted solution; status Solved at 21:30:21 GLPI UI time. |
| Review | [Requester approval form](../screenshots/210e-closure-requester-review.webp) | Employee 02 sees Approve and Refuse options. |
| Acceptance | [Requester acceptance](../screenshots/210f-closure-requester-accepted.webp) | Employee 02 accepted, added confirmation, and ticket displayed closed icon. |
| Audit | [Historical audit](../screenshots/210g-closure-role-separated-audit-redacted.webp) | Technician changed Processing (assigned) → Solved at 21:30; requester changed Solved → Closed at 21:32, with closing date and follow-up. |

![Technician solution with Solved status](../screenshots/210d-closure-technician-solved.webp)
*The Technician profile submitted an actual GLPI solution and left it Solved for requester review.*

![Requester accepted solution](../screenshots/210f-closure-requester-accepted.webp)
*Employee 02 explicitly accepted the solution and provided a confirmation comment.*

![Role-separated audit](../screenshots/210g-closure-role-separated-audit-redacted.webp)
*The audit identifies the technician as the solution author and Employee 02 as the closing actor. Administrator identifiers are masked. The first 15 of 22 history rows are shown; visible rows establish both transitions.*

## Acceptance and limitations

- **Pass:** Eight retrospective records registered, classified, assigned, asset-linked and Closed with source evidence; historical outcomes retained.
- **Pass:** Separate controlled request submitted by employee, assigned by administrator, solved by technician and closed through requester approval. No manual administrator closure substitution on #33.
- **Limitations:** HD-011 classification discrepancy is retained; historical cases were administratively documented/accepted and cannot establish independent requester approvals or real SLA attainment. #33 is a workflow-only information request. GLPI timestamps are displayed UI time; timezone not independently confirmed. No direct technician asset-detail screenshot or second audit page required for the observed transitions; no independent verification beyond supplied screenshots and linked prior work claimed.
- **Reporting:** Keep historical cases and #33 out of operating throughput, resolution rate and SLA compliance. See [performance report](../reports/service-desk-performance.md).

**Next:** Step 12 — additional live simulated technical scenarios with captured diagnostics, controlled remediation, validation, solution and requester approval.
