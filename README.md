# Cybersecurity-Homelab-Portfolio

## SIEM availability and telemetry recovery

Investigated endpoint communication failures on TCP 1514 and 1515. Windows agent service was running while the manager had a startup timeout. After increasing guest RAM, agent ID 001 appeared Active and both manager ports listened, although systemd still reported failure. A persistent startup timeout override subsequently produced `Result=success`; indexer connectors initialized and SCA completed. Fresh Windows security event ingestion and post-reboot health checks remain pending.

### Agent-side evidence

![Wazuh agent running while agent and enrollment connections failed](screenshots/wazuh-agent-connection-and-enrollment-errors.png)

*Elevated PowerShell shows WazuhSvc Running while the endpoint log records connection refusal on TCP/1514, enrollment failures on TCP/1515, and a wait-for-reply warning.*

The Windows service state and the agent log answer different questions. The log confirmed that the running agent could not establish communication or complete enrollment during the affected period.

[Incident timeline and recovery checks](https://github.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/blob/04-Incident-Response/README.md)

[Manager remediation](https://github.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/blob/08-Wazuh/documentation/05-agent-troubleshooting.md)
