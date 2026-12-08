# Cybersecurity-Homelab-Portfolio

## SIEM availability and telemetry recovery

Investigated endpoint communication failures on TCP 1514 and 1515. Windows agent service was running while the manager had a startup timeout. After increasing guest RAM, agent ID 001 appeared Active and both manager ports listened, although systemd still reported failure. A persistent startup timeout override subsequently produced `Result=success`; indexer connectors initialized and SCA completed. Fresh Windows security event ingestion and post-reboot health checks remain pending.

[Manager remediation](https://github.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/blob/08-Wazuh/documentation/05-agent-troubleshooting.md)
