# Cybersecurity-Homelab-Portfolio

## Lab incident: monitoring service availability

**Classification:** operational availability incident, not a confirmed cyberattack.

**Triage:** Windows agent running but connection refused on TCP 1514/1515; ICMP reachability confirmed. Manager startup timed out and database socket was unavailable. Indexer and dashboard remained active.

**Remediation:** increased guest RAM from 4 GB to 8 GB and extended systemd startup timeout from 45 to 300 seconds using a persistent drop-in. Startup result subsequently reported success.

**Status:** manager, indexer, and dashboard verified active after a controlled restart. Final December 31 reboot and fresh Windows Application telemetry verification completed; GLPI HD-009 #39 closed after requester acceptance.

### Investigation evidence

![Failed Wazuh TCP probes with successful ICMP](screenshots/wazuh-manager-ports-1514-1515-failed.png)

*Timestamped checks show that the manager responded to ICMP while both TCP/1514 and TCP/1515 failed.*

![Wazuh agent status queries failed when the database socket was unavailable](screenshots/wazuh-database-socket-unavailable.png)

*The agent control utility retried the local Wazuh database socket and reported query failures. This supports a manager-side service problem.*

### Recovery evidence

![Wazuh Manager, indexer, and dashboard active after remediation](screenshots/wazuh-manager-recovery-service-status.png)

*After a controlled restart, systemd reported all three services active and the manager start process exited with status 0/SUCCESS.*

[Operating system diagnostics and systemd configuration](../../../06-Linux-Administration/troubleshooting/wazuh-startup/README.md)

[Technical remediation](../../../07-Wazuh-SIEM/documentation/05-agent-troubleshooting.md)


[Final service desk validation and audit](../../../05-Help-Desk-Ticketing/tickets/step12-technical-incidents-runbook.md#hd-009--wazuh-agent-disconnected) · [Additional Indexer timeout case](../../../06-Linux-Administration/troubleshooting/wazuh-indexer-startup/README.md). The additional fault was remediated by a separate 180 → 300-second systemd drop-in. A failed-login test did not produce Event 4625; routine Application telemetry instead demonstrated recovery. No cyberattack or confirmed root cause of slow startup is claimed.
