# GLPI service desk configuration plan

**Not yet verified in GLPI.** Configure and capture evidence only after the dashboard is operational.

## Organizational roles

- Departments: HR, Finance, Sales, Operations; groups are organizational ownership, **not separate GLPI entities** by default.
- Level 1: `helpdesk01` — first response, account/password, common endpoint incidents.
- Level 2: `infrastructure01` — AD DNS/GPO/server/network escalation.
- Security: `security01` — suspicious authentication and monitoring incidents.
- Employee accounts: `employee01`–`employee10` (fictional; Self-Service access).

Assign least-privileged profiles; validate a requester cannot see other users' private tickets or system administration screens. A dedicated read-only LDAP bind account is an **optional** enhancement; use LDAPS after DC certificate trust is established.

## Categories and workflows

| Category | Examples |
| --- | --- |
| Identity and access | Password resets, account lockouts, user onboarding/offboarding |
| Networking | DNS, domain discovery, endpoint connectivity |
| Windows support | Printer, performance, applications, updates, GPO, RDP |
| Files and permissions | SMB access denied and approved grants |
| Linux services | Apache / service availability |
| Security | Wazuh monitoring gap, certificate trust, suspicious authentication |

Record requester impact, urgency, category, priority, affected asset, actions, evidence and closure for every real ticket. Link any historical AD evidence as a **retrospective scenario**, not as service-desk operational SLA data.

## Other GLPI configuration

- Map GLPI's native priority matrix to [four fictional SLA tiers](../policies/service-level-agreements.md) rather than assuming exact native P1–P4 labels.
- Apply ticket routing and escalation from [support policy](../policies/escalation-procedures.md).
- Maintain an [asset inventory](../asset-management/asset-inventory.csv) and link ticket to affected asset after confirming registered items.
- Publish 10 knowledge base entries with scope, authorization, diagnostics, solution, validation and rollback.
- Configure user and technician permissions, service levels and email notifications only as supported by the installed release.
