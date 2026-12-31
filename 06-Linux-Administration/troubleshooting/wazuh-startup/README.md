# Cybersecurity-Homelab-Portfolio

## Linux service administration: Wazuh startup recovery

Diagnosed a systemd startup timeout using `systemctl status`, `journalctl`, `free -h`, `nproc` and `df -h`. Increased VMware guest RAM from 4 GB to 8 GB; the service still timed out at 45 seconds. Applied a persistent drop-in using `[Service]` and `TimeoutStartSec=300` rather than editing the vendor unit. Verified effective startup timeout of five minutes, unchanged stop timeout of 45 seconds, and `Result=success`. Memory pressure was a possible contributor, not a proven root cause. December 31 post-reboot verification confirmed both Manager and Indexer effective five-minute startup deadlines and success.

### Resource assessment

![Windows host physical memory check in PowerShell](screenshots/windows-host-physical-memory-assessment.png)

*The host reported 15.81 GiB of physical RAM before the Wazuh guest allocation was increased.*

![Linux guest memory, CPU and disk diagnostics](screenshots/wazuh-linux-memory-cpu-and-disk-assessment.png)

*The initial guest check reported 3.8 GiB RAM, 701 MiB available, no swap, four logical CPUs, and 33 GB available on the root filesystem.*

### Inspect the startup timeout

![Systemd status showing Wazuh Manager startup timeout](screenshots/wazuh-manager-systemd-startup-timeout.png)

*The unit reported failed with Result=timeout, and the startup process was terminated by SIGTERM.*

### Apply and verify the systemd drop-in

![Systemd drop-in and effective startup and stop timeouts](https://raw.githubusercontent.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/52b229845c7cfa6f56195f962984a5efa0691c61/screenshots/wazuh-systemd-startup-timeout-validation.png)

*The drop-in set `TimeoutStartSec=300`. Systemd reported five minutes for startup, 45 seconds for shutdown, and a successful startup result.*

[Operational incident and recovery evidence](../../../08-Threat-Detection-and-Incident-Response/incident-reports/monitoring-service-outage/README.md)

[Wazuh troubleshooting case study](../../../07-Wazuh-SIEM/documentation/05-agent-troubleshooting.md)


[Additional Indexer startup timeout troubleshooting](../wazuh-indexer-startup/README.md) · [Final HD-009 ticket and telemetry validation](../../../05-Help-Desk-Ticketing/tickets/step12-technical-incidents-runbook.md#hd-009--wazuh-agent-disconnected).
