# Cybersecurity-Homelab-Portfolio

## Linux service administration: Wazuh startup recovery

Diagnosed a systemd startup timeout using `systemctl status`, `journalctl`, `free -h`, `nproc` and `df -h`. Increased VMware guest RAM from 4 GB to 8 GB; the service still timed out at 45 seconds. Applied a persistent drop-in using `[Service]` and `TimeoutStartSec=300` rather than editing the vendor unit. Verified effective startup timeout of five minutes, unchanged stop timeout of 45 seconds, and `Result=success`. Memory pressure was a possible contributor, not a proven root cause. Reboot persistence remains pending.

[Wazuh troubleshooting case study](https://github.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/blob/08-Wazuh/documentation/05-agent-troubleshooting.md)
