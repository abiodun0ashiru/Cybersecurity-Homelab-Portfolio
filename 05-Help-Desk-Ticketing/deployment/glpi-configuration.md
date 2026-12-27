# GLPI service desk configuration

**As of 2026-12-27:** Department/support groups and account provisioning completed; requester isolation and technician profile access tests verified. Categories, priority matrix, four SLA tiers and deadline retests are verified; category-based routing, one manual escalation and one accelerated automatic breach escalation are now verified. Six verified assets registered and controlled bidirectional association completed; see [asset inventory runbook](../asset-management/asset-inventory-runbook.md). Eight historical cases have been documented and a separate controlled technician solution/requester approval lifecycle verified; see [Step 11 runbook](../tickets/historical-incidents-runbook.md). Knowledge base and additional operational technical scenarios remain planned. See the [routing and escalation runbook](routing-escalation-runbook.md). See the [SLA implementation runbook](sla-configuration-runbook.md). See the [RBAC execution runbook](rbac-validation-runbook.md).

## Organizational roles

- Departments: HR, Finance, Sales, Operations; groups are organizational ownership, **not separate GLPI entities** by default.
- Level 1: `helpdesk01` — first response, account/password, common endpoint incidents.
- Level 2: `infrastructure01` — AD DNS/GPO/server/network escalation.
- Security: `security01` — suspicious authentication and monitoring incidents.
- Employee accounts: `employee01`–`employee10` (fictional; Self-Service access).

Configured Self-Service for requesters and a shared Technician profile for the three support accounts. The requester negative test and Technician profile denial passed. Technician user administration is configured read-only; See all tickets is enabled, so support groups are routing rather than separate access boundaries. A dedicated read-only LDAP bind account is an **optional** enhancement; use LDAPS after DC certificate trust is established.

## Categories and workflows

| Category | Examples |
| --- | --- |
| Identity and access | Password resets, account lockouts, user onboarding/offboarding |
| Networking | DNS, domain discovery, endpoint connectivity |
| Windows support | Printer, performance, applications, updates, GPO, RDP |
| Files and permissions | SMB access denied, approved grants and disk space |
| Linux services | Apache / service availability |
| Security | Wazuh monitoring gap, certificate trust, suspicious authentication |

The live hierarchy contains six parents and 18 children; see the [category inventory](../screenshots/152-glpi-itil-category-hierarchy.webp). Record requester impact, urgency, category, priority, affected asset, actions, evidence and closure for every operational lab ticket. Link any historical AD evidence as a **retrospective scenario**, not as service-desk operational SLA data.

## Other GLPI configuration

- Mapped GLPI's native priority matrix to [four fictional SLA tiers](../policies/service-level-agreements.md) rather than assuming exact native P1–P4 labels.
- Configured and tested category routing and escalation from [support policy](../policies/escalation-procedures.md). See [runbook](routing-escalation-runbook.md); standard P2 timing is configured, not independently breach-tested.
- Maintain the [verified asset inventory](../asset-management/asset-inventory.csv); ticket #22 confirms association to WIN11-AD-LAB and reverse visibility in the asset's Tickets tab.
- Publish 10 knowledge base entries with scope, authorization, diagnostics, solution, validation and rollback.
- User and technician baseline permissions configured; service levels and creation-only rules configured and deadline calculations verified; email notifications remain pending.
