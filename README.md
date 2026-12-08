# Cybersecurity-Homelab-Portfolio

## Lab incident: monitoring service availability

**Classification:** operational availability incident, not a confirmed cyberattack.

**Triage:** Windows agent running but connection refused on TCP 1514/1515; ICMP reachability confirmed. Manager startup timed out and database socket was unavailable. Indexer and dashboard remained active.

**Remediation:** increased guest RAM from 4 GB to 8 GB and extended systemd startup timeout from 45 to 300 seconds using a persistent drop-in. Startup result subsequently reported success.

**Status:** manager, indexer, and dashboard verified active after a controlled restart. Incident closure remains pending fresh endpoint telemetry and reboot validation.

### Investigation evidence

![Failed Wazuh TCP probes with successful ICMP](screenshots/wazuh-manager-ports-1514-1515-failed.png)

*Timestamped checks show that the manager responded to ICMP while both TCP/1514 and TCP/1515 failed.*

![Wazuh agent status queries failed when the database socket was unavailable](screenshots/wazuh-database-socket-unavailable.png)

*The agent control utility retried the local Wazuh database socket and reported query failures. This supports a manager-side service problem.*

### Recovery evidence

![Wazuh Manager, indexer, and dashboard active after remediation](screenshots/wazuh-manager-recovery-service-status.png)

*After a controlled restart, systemd reported all three services active and the manager start process exited with status 0/SUCCESS.*

[Operating system diagnostics and systemd configuration](https://github.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/blob/06-Linux-Windows-Security/README.md)

[Technical remediation](https://github.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/blob/08-Wazuh/documentation/05-agent-troubleshooting.md)
