# IT & Cybersecurity Homelab Portfolio

I'm Abiodun Ashiru, a CompTIA Security+ certified professional targeting IT support, help desk, and service desk roles. I use this VMware homelab to practice Windows and Linux administration, network troubleshooting, and endpoint monitoring.

## Featured project — Wazuh Windows endpoint monitoring

I deployed Wazuh and enrolled a Windows 11 endpoint. When the dashboard showed a certificate warning, I diagnosed trust and certificate identity issues, configured a trusted lab certificate, and verified HTTPS access. When the Windows agent failed to enroll, I corrected its configured manager IP and verified registration.

- [Full Wazuh project](08-Wazuh/README.md)
- [TLS diagnosis and validation screenshots](08-Wazuh/documentation/03-ssl-tls-remediation.md)
- [Agent troubleshooting and recovery evidence](08-Wazuh/documentation/05-agent-troubleshooting.md)
- [Screenshot gallery](08-Wazuh/screenshots/screenshots.md) · [Network architecture](08-Wazuh/architecture/network-diagram.md)

In a later outage, I verified that the Wazuh services restarted successfully. Fresh endpoint telemetry and reboot validation are pending.

## Lab write-ups

| Lab | What the write-up demonstrates |
| --- | --- |
| [Windows 11 VM network recovery](01-Network-Infrastructure/windows-vm-connectivity-troubleshooting/README.md) | Restored VMware NAT and DHCP services and verified guest IP addressing, DNS, the default route, and outbound TCP/443. |
| [Virtual homelab foundations](00-Homelabs/README.md) | Provisioned the Windows workstation and Linux security server and documented the VMware setup. |
| [Linux service troubleshooting](06-Linux-Windows-Security/README.md) | Investigated a Wazuh startup timeout and documented the systemd configuration change and service validation. |
| [SIEM monitoring](02-SIEM-Monitoring/README.md) | Investigated agent communication and verified listening ports during recovery. |
| [Monitoring outage and recovery](04-Incident-Response/README.md) | Documented the outage and verified that the Wazuh manager, indexer, and dashboard were active after restart. |

See the [lab roadmap](ROADMAP.md) for in-progress and planned work and the [evidence index](screenshots/README.md) for screenshots.

[LinkedIn](https://www.linkedin.com/in/jefferson-ashiru-41883122a/)
