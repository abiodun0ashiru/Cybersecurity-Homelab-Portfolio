# HD-012 — Suspicious authentication activity

**Step 12.9 · GLPI #42 · 2027-01-01 · Controlled homelab incident · Closed**

Employee08 reported suspected unauthorized authentication involving WIN11-HELPDESK. Security > Suspicious Authentication; High urgency, impact and priority; Security group / Security Analyst. P2 TTO 30 minutes and TTR 8 hours; linked workstation. The objective was to distinguish a controlled local failure from unauthorized access and verify end-to-end monitoring.

## Investigation and validation

Preflight revealed an actual agent communication fault before the test. I isolated and restored the missing manager listener; see [stale PID investigation](../../06-Linux-Administration/troubleshooting/wazuh-remoted-stale-pid/README.md). This is supplemental troubleshooting, not an additional ticket or evidence that the earlier kernel soft lockup caused the fault.

- Verified Logon auditing Success and Failure using `auditpol /get /subcategory:"Logon"`; `net accounts` showed a lockout threshold of 10, duration and observation window 10 minutes. Test start 13:34:35 EST.
- Generated an authorized incorrect-password attempt locally and examined Windows Security logs. Event 4625, record 100511, logon type 2, source 127.0.0.1, status 0xC000006D and substatus 0xC000006A (incorrect password).
- Wazuh Threat Hunting query `agent.id: "001" AND data.win.system.eventID: "4625"` returned one hit in the selected window, rule 60122, level 5; manager `alerts.json` confirmed matching record ID and UTC timestamp. The initial failed grep was a filename typo, corrected without configuration changes.
- Successful local interactive logon followed 43 seconds later. The 4624 query returned two records (100514 and 100515); record 100515 matches the local Windows record. Two alerts do not establish two separate user sign-in attempts.

| Outcome | Windows event / record | Windows time (EST) | Wazuh rule / level | Wazuh dashboard time (EST) |
| --- | --- | --- | --- | --- |
| Failed | 4625 / 100511 | 13:36:41 | 60122 / 5 | 13:36:41.706 |
| Successful | 4624 / 100515 | 13:37:24 | 60118 / 3 | 13:37:24.868 |

![Windows failed logon](../screenshots/219e-hd012-windows-4625-redacted.webp)

![Matching Wazuh successful logon record](../screenshots/219i-hd012-wazuh-4624-redacted.webp)

At 13:53:59 EST the Windows agent service was Running and TCP 1514 succeeded. At 18:55:06 UTC the manager, indexer and dashboard were active, agents 001 and 002 Active, remoted PID 8392 listening. No evidence of unauthorized access in the reviewed controlled activity; no account reset or containment required. Continued monitoring recommended; not a blanket assertion of absence of compromise.

## Ticket lifecycle

| Milestone | GLPI displayed time (timezone not independently verified) |
| --- | --- |
| Opened | 2027-01-01 18:31:18 |
| Technician assigned, asset linked | 18:32 (audit minute precision) |
| Follow-up and solution; Solved | 19:03:23 (resolution) |
| Employee08 acceptance; Closed | 19:07:20 |
| P2 TTO deadline | 19:01 (displayed) |
| P2 TTR deadline | 2027-01-02 02:31 (displayed) |

Elapsed opening to resolution 32m 05s; opening to closure 36m 02s; resolution to closure 3m 57s. Resolution precedes displayed TTR; assignment precedes displayed TTO, but assignment alone is not proof of human response or operating SLA compliance. Controlled exercise only.

![Requester-approved closed ticket](../screenshots/219n-hd012-closed.webp)

## Evidence register

| Evidence | What it verifies |
| --- | --- |
| [219a](../screenshots/219a-hd012-requester-intake.webp) | Employee08 self-service intake |
| [219b](../screenshots/219b-hd012-classification-redacted.webp) | Ticket classification, assignment, asset and P2 targets |
| [219c](../screenshots/219c-hd012-audit-policy.webp) | Success/failure auditing; local lockout threshold 10 |
| [219d](../screenshots/219d-hd012-failed-sign-in-redacted.webp) | Controlled incorrect password prompt |
| [219e](../screenshots/219e-hd012-windows-4625-redacted.webp) | Local 4625 record 100511 |
| [219f](../screenshots/219f-hd012-wazuh-4625-redacted.webp) | Wazuh rule 60122 level 5 at 13:36:41.706 |
| [219g](../screenshots/219g-hd012-manager-raw-alert-redacted.webp) | Manager JSON excerpt, event record 100511 |
| [219h](../screenshots/219h-hd012-windows-4624-redacted.webp) | Local 4624 record 100515 |
| [219i](../screenshots/219i-hd012-wazuh-4624-redacted.webp) | Wazuh rule 60118 level 3, records 100515/100514 |
| [219j](../screenshots/219j-hd012-endpoint-health.webp) | Endpoint WazuhSvc Running and TCP 1514 succeeds |
| [219k](../screenshots/219k-hd012-server-health-redacted.webp) | Three services and two agents active; PID 8392 listening |
| [219l](../screenshots/219l-hd012-technician-solved.webp) | Technician follow-up and Solved solution |
| [219m](../screenshots/219m-hd012-requester-accepted.webp) | Separate requester approval |
| [219n](../screenshots/219n-hd012-closed.webp) | Closed ticket, timestamps and P2 deadlines |
| [219o](../screenshots/219o-hd012-history-redacted.webp) | 20 audit entries, lifecycle and actor roles |

Combined technician capture replaces separate follow-up and solution captures. Duplicate sign-in and alert views omitted. Public copies mask identifying workstation, account, SID and administrator values; raw alert is cropped to relevant fields. All captures dated January 1, 2027.

[Project README](../README.md) · [Technical incident runbook](../tickets/step12-technical-incidents-runbook.md)
