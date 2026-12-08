# Cybersecurity-Homelab-Portfolio

## Lab incident: monitoring service availability

**Classification:** operational availability incident, not a confirmed cyberattack.

**Triage:** Windows agent running but connection refused on TCP 1514/1515; ICMP reachability confirmed. Manager startup timed out and database socket was unavailable. Indexer and dashboard remained active.

**Remediation:** increased guest RAM from 4 GB to 8 GB and extended systemd startup timeout from 45 to 300 seconds using a persistent drop-in. Startup result subsequently reported success.

**Status:** remediation demonstrated; closure pending fresh telemetry and reboot validation. No evidence of malicious activity was established.

[Technical remediation](https://github.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/blob/08-Wazuh/documentation/05-agent-troubleshooting.md)
