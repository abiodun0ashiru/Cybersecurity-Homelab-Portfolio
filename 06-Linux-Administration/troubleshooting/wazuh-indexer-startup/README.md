# Wazuh Indexer — systemd startup timeout recovery

**2026-12-31 · Linux / systemd / OpenSearch · Homelab · Resolved at validation checkpoint**

During HD-009 infrastructure validation, the separate Indexer unit failed to initialize within its configured startup deadline. This was distinct from the earlier Wazuh Manager startup timeout. The Indexer is responsible for storing and making alerts searchable.

## Fault isolation

- `systemctl status wazuh-indexer`, `systemctl show` and journal inspection established Result=timeout and the initial three-minute limit; Java deprecation warnings alone did not identify the cause.
- `free -h`, `df -h`, `uptime`, and kernel-journal OOM search: 7.7 GiB RAM, 6.5 GiB available after failure, no swap, root filesystem 46% used with 28 GB free. No matching kernel OOM messages in that boot. These are point-in-time checks, not proof of adequate resources during failure.
- Vendor unit contains `TimeoutStartSec=180`. A persistent systemd drop-in was applied without modifying the packaged unit.

![Failed startup](../../../05-Help-Desk-Ticketing/screenshots/217c-indexer-startup-timeout.webp)
![Resource and kernel checks](../../../05-Help-Desk-Ticketing/screenshots/217e-indexer-resource-diagnostics.webp)

## Remediation and verification

Drop-in: `/etc/systemd/system/wazuh-indexer.service.d/override.conf`

```ini
[Service]
TimeoutStartSec=300
```

Effective configuration and result were verified with:

```bash
sudo systemctl cat wazuh-indexer
sudo systemctl show wazuh-indexer -p TimeoutStartUSec -p Result -p ActiveState -p SubState
sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard
sudo ss -lntp | grep -E ':(1514|1515|9200)\b'
sudo /var/ossec/bin/agent_control -lc
```

![Packaged unit and persistent override](../../../05-Help-Desk-Ticketing/screenshots/217f-indexer-systemd-override.webp)
![Effective five-minute deadline and successful start](../../../05-Help-Desk-Ticketing/screenshots/217g-indexer-startup-success.webp)

The effective start deadline was five minutes and the unit became active/running with Result=success. Following a controlled reboot at 20:13 UTC, both Manager and Indexer retained the effective five-minute start limit; all three infrastructure services were active, both agents connected, ports 1514/1515 listened and Indexer TCP 9200 remained loopback-bound. Fresh Windows Application Event 16384 at 15:41:13 Eastern appeared as Rule 60642 in the dashboard.

![Post-reboot verification](../../../05-Help-Desk-Ticketing/screenshots/217j-wazuh-post-reboot-services-redacted.webp)
![Fresh indexed telemetry](../../../05-Help-Desk-Ticketing/screenshots/217o-hd009-wazuh-event-correlation-redacted.webp)

**Limits:** The immediate failure was a startup deadline; the reason for slow initialization is not conclusively proven. No OOM root cause, heap tuning, reinstall, data deletion, failed-authentication detection or prolonged uptime is claimed. For recurrence inspect boot/runtime journal, resource pressure and Indexer health before further tuning. This recovery was documented within HD-009 #39, not as a second independent ticket.

[Full HD-009 investigation and closed-ticket audit](../../../05-Help-Desk-Ticketing/tickets/step12-technical-incidents-runbook.md#hd-009--wazuh-agent-disconnected) · [Original Manager startup case](../wazuh-startup/README.md)
