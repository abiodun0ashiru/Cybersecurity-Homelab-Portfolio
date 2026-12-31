# HD-009 · Wazuh agent disconnected

**Homelab simulation · GLPI #39 · Closed · December 31, 2026**

The prior Windows agent communication fault was traced to a manager startup timeout. During follow-up infrastructure validation, a separate Indexer startup timeout was identified and remediated using a persistent systemd override (180 → 300 seconds). A controlled reboot confirmed all three infrastructure services active, both enrolled endpoints Active, and fresh post-reboot Windows Application Event 16384 visible as Wazuh Rule 60642. The failed-logon test did not yield Event 4625; failed-authentication alerting was therefore not verified by this exercise. The root cause of delayed initialization remains unconfirmed.

![Post-reboot endpoint and service checks](../screenshots/217j-wazuh-post-reboot-services-redacted.webp)

![Requester-approved closed ticket](../screenshots/217t-hd009-ticket-closed.webp)

[Full incident sequence and audit evidence](../tickets/step12-technical-incidents-runbook.md#hd-009--wazuh-agent-disconnected) · [Original manager troubleshooting](../../07-Wazuh-SIEM/documentation/05-agent-troubleshooting.md) · [Indexer startup case](../../06-Linux-Administration/troubleshooting/wazuh-indexer-startup/README.md)
