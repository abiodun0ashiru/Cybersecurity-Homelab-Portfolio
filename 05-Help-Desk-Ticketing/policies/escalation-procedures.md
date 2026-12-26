# IT support escalation procedures

**State (2026-12-26):** Category routing and controlled manual/automatic escalation verified in GLPI; operational resolution and standard P2 breach timing are not independently verified.

| Tier | Responsibilities | Triggers |
| --- | --- | --- |
| L1 — IT Service Desk | Intake, identity checks, user communication, password resets, initial diagnostics | Normal incidents and approved standard requests |
| L2 — Infrastructure | DNS/AD, GPO, complex access control, Windows/Linux server issues | Repeated failures, systems changes, impact beyond one endpoint, L1 authorization/skill limits |
| Security | Wazuh alerts, suspected compromises, failed logon investigations | Credible security indicators, loss of critical monitoring coverage, suspected unauthorized access |

1. Record impact and urgency at intake; assign business priority according to the SLA policy.
2. Preserve evidence and event timestamps before changing system state.
3. Escalate with a handoff containing summary, affected asset, diagnostic findings, current risk, attempted remediation and next action.
4. Keep the original ticket open/assigned until the receiving team acknowledges the handoff.
5. Notify the fictional requester on transfer, workaround and closure.
6. Escalate impending SLA breaches and repeat incidents to the responsible lead.

**Security-specific:** Failed sign-ins are indicators requiring context, not proof of compromise. Preserve Wazuh/Windows logs, coordinate with the authorized security owner and distinguish detection from containment.


## Implemented escalation controls

Standard P2: at Time to Resolve, Processing (assigned) AND L1 technician group; add L2 Infrastructure without removing L1. Ticket #19 demonstrated manual reassignment after L1 handoff and L2 acknowledgment. Ticket #21 demonstrated an accelerated 10-minute test: the cron audit added L2 at 13:50 after the 13:49 deadline, retaining L1. The temporary assignment rule was disabled. See [execution and evidence](../deployment/routing-escalation-runbook.md).
