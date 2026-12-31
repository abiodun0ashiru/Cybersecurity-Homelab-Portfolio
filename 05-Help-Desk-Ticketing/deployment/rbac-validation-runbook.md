# User provisioning, support groups and RBAC validation

**Checkpoint:** Completed 2026-12-25 · GLPI 12.0.3 · simulated corporate environment on GLPI01, accessed from WIN11-AD-LAB over trusted HTTPS.

## Objective

Establish a fictional service desk with employee self-service and technical support roles. Validate both permitted and denied access using separately authenticated sessions, not administrator impersonation. Keep administration with the named Super-Admin and retain the previously hardened network configuration.

## Organization and account provisioning

Created seven groups in Root Entity and 13 active fictional accounts (10 employees and three support staff). Groups are organizational/request routing objects, not independent security entities.

![Seven departmental and support groups](../screenshots/130-glpi-seven-group-inventory.png)
*Four business departments and three support teams with role descriptions.*

| Group | Active fictional members | Purpose | Evidence |
| --- | --- | --- | --- |
| Finance | employee01–02 | Requesters | [Membership](../screenshots/140b-glpi-finance-members.webp) |
| HR | employee03–04 | Requesters | [Membership](../screenshots/140a-glpi-hr-members.webp) |
| Sales | employee05–07 | Requesters | [Membership](../screenshots/140c-glpi-sales-members.webp) |
| Operations | employee08–10 | Requesters | [Membership](../screenshots/140d-glpi-operations-members.webp) |
| L1 - IT Service Desk | helpdesk01 | Intake and first-line troubleshooting | [Membership](../screenshots/140e-glpi-l1-service-desk-members.webp) |
| L2 - Infrastructure | infrastructure01 | AD, DNS, servers, network escalation | [Membership](../screenshots/140f-glpi-l2-infrastructure-members.png) |
| Security | security01 | Suspicious authentication and Wazuh investigation | [Membership](../screenshots/140g-glpi-security-members.webp) |

[HR settings](../screenshots/128-glpi-department-group-settings.webp) show requester and users enabled, assignment/observer/task/notification/project manager/items disabled, and recursive membership disabled. Other groups' full setting flags were not independently captured. Membership captures show active users rather than dynamic assignments.

[Account inventory](../screenshots/139-glpi-fictional-account-inventory-redacted.webp) shows all 13 fictional accounts active and 19 total rows including built-in and administrator records. Four default interactive accounts were disabled earlier; the system account remains active.

## Authorization model and hardening

| Account / role | Profile and scope | Observed evidence |
| --- | --- | --- |
| glpi-admin-lab | Super-Admin, Root Entity | Named administrative session |
| Employees | Self-Service intended for all 10 | [employee01 authorization](../screenshots/134-glpi-employee01-self-service-authorization.webp): a single Root Entity Self-Service assignment, no dynamic/recursive marker; other employees not individually inspected in authorization view |
| helpdesk01 | Technician, Root Entity | [Authorization](../screenshots/136-glpi-helpdesk01-technician-authorization.webp) |
| infrastructure01 | Technician, Root Entity | [Authorization](../screenshots/137-glpi-infrastructure01-technician-authorization.webp) |
| security01 | Technician, Root Entity | [Authorization](../screenshots/138-glpi-security01-technician-authorization.webp) |

- [Self-Service assistance permissions](../screenshots/132-glpi-self-service-permissions.webp): see own tickets and create enabled, see group tickets disabled. Public followups and add requester enabled; add technician unchecked.
- [Technician assistance permissions](../screenshots/133-glpi-technician-ticket-permissions.png): own, group and all-ticket visibility, create, update, be in charge, view new tickets and approve own solution enabled. Delete, purge, assign, steal and change priority unchecked in the captured Tickets row.
- [Corrected Technician administration permissions](../screenshots/133a-glpi-technician-administration-permissions.webp): Users Read only; Groups Read only; Entities Read and Read Notes; Profiles and System Logs unchecked. User create/update/delete/purge, add external, authorization and impersonation rights are not selected. Earlier broader user permissions were corrected before access tests.

![Restricted Technician administration](../screenshots/133a-glpi-technician-administration-permissions.webp)
*Read access supports requester identification without granting broad user administration.*

**Scope limit:** All three support accounts share the native Technician profile. Its enabled See all tickets permission means L1/L2/Security groups model routing responsibilities, not strict cross-team ticket isolation. The exercise does not establish exhaustive least privilege or negative tests for every permission. User-record visibility is tested, but an attempted update/save denial is not directly captured.

## Access validation

| Test | Expected | Observed result | Evidence |
| --- | --- | --- | --- |
| Employee attempts user administration | Denied | Explicit permission denied in Self-Service session | [Denial](../screenshots/142-glpi-self-service-administration-denied.webp) |
| Help Desk Technician opens employee record | Read access | Employee01 record visible with Technician identity shown | [Read access](../screenshots/144a-glpi-technician-user-record-read.webp) |
| Help Desk Technician directly opens profile ID 6 | Denied | Explicit permission denied | [Denial](../screenshots/144b-glpi-technician-profile-access-denied.webp) |
| Infrastructure account login | Technician dashboard | Authenticated IT avatar and profile | [Dashboard](../screenshots/145-glpi-infrastructure-technician-login.png) |
| Security account login | Technician dashboard | Recovered after password reset; authenticated SA avatar and profile | [Dashboard](../screenshots/146-glpi-security-technician-login-recovered.png) |
| Employee01 submits and views own test ticket | Allowed | Ticket #2 created by 01 Employee and visible in Self-Service | [Own-ticket view](../screenshots/147-glpi-requester-own-test-ticket.png) |
| Employee02 directly opens ticket #2 | Denied | Explicit permission denied; 02 Employee identity shown | [Cross-requester denial](../screenshots/148b-glpi-peer-requester-ticket-access-denied.webp) |
| Super-Admin assigns ticket #2 | L1 group and named technician | Actors show both assignments | [Assignment](../screenshots/149a-glpi-test-ticket-assignment-redacted.webp) |
| Help Desk Technician sees assigned ticket | Visible in correct queue | Named technician session, matching assignee and Processing (assigned) | [Queue validation](../screenshots/149b-glpi-technician-assigned-ticket-queue.webp) |

The direct access comparison is particularly valuable because both employee01 and employee02 belong to Finance; the observed result demonstrates same-department requester isolation for this specific ticket. No claim is made about every ticket, object, or API endpoint.

![Employee02 denied access to Employee01's ticket](../screenshots/148b-glpi-peer-requester-ticket-access-denied.webp)
*Direct URL test against the exact ticket ID used in the successful requester test.*

![Help Desk Technician sees assigned ticket in queue](../screenshots/149b-glpi-technician-assigned-ticket-queue.webp)
*Named technician session sees ticket #2, requester, matching assignee and assigned status. Opening or updating the ticket as technician is not shown.*

## Troubleshooting: security account login recovery

1. Security01 encountered a generic unexpected error at login ([symptom](../screenshots/146a-glpi-security-login-error.png)).
2. Administrator confirmed the account had a Technician authorization ([authorization](../screenshots/138-glpi-security01-technician-authorization.webp)).
3. Connected to GLPI01 via existing SSH and inspected the application error log with `sudo tail -n 40 /var/www/glpi/files/_log/php-errors.log`. The [PHP error log](../screenshots/146b-glpi-security-login-php-diagnosis.webp) showed `Auth::passwordIsOutdated()` receiving null instead of a string password hash along the local database authentication path. Earlier invalid `profiles_id` exceptions were separate entries, not proof of the login failure's cause.
4. Lab operator reported resetting the password from the administrative UI; a new security account login reached the [Technician dashboard](../screenshots/146-glpi-security-technician-login-recovered.png). No network/firewall changes were needed.

The null hash error supports a credential-state diagnosis; the stored database value was not independently queried, so the underlying reason for the null hash remains unverified. No passwords or hash values are published.

## Supplemental authentication recovery — 2026-12-31

Employee05 encountered the same null-hash argument exception pattern during Step 12.6; [authorization, log and successful Self-Service login evidence](../tickets/step12-technical-incidents-runbook.md#additional-troubleshooting--employee05-authentication-recovery) is documented separately. Exact remediation not independently confirmed; no broader RBAC guarantee or LDAP integration claimed.

## Acceptance and next gate

The provisioning and RBAC checkpoint is complete for the tested controls. RBAC-TEST-01 (GLPI ID 2) is a controlled access test, not an incident-resolution case or an SLA performance record. Its observed status is Processing (assigned), not solved/closed. The original 18 planned operational scenarios, 15 verified resolutions, SLA definitions, inventory, escalations, knowledge base and reporting remain separate deliverables.

Next: configure categories and priorities, four SLA tiers and ticket routing; execute the planned incidents with verified fixes and user communication. LDAP integration is optional and was not implemented in this checkpoint.
