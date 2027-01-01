# Wazuh remoted stale PID / missing agent listener

**2027-01-01 · Wazuh 4.14.11 · Actual lab infrastructure finding during Step 12.9 preflight · Recovered and verified**

## Symptom and isolation

Although manager, Indexer and dashboard reported active, Windows agent 001 was disconnected. WazuhSvc was Running, ping to 192.168.168.10 succeeded, but TCP 1514 failed. Agent logs showed connection refused (1216), then retries to enroll using an already registered name. Manager listened on 443, 1515 and loopback 9200, not 1514. Both agent and server configuration specified secure TCP port 1514. Agent 002 reported Active (status alone may lag).

`wazuh-control status` reported remoted running; actual process and TCP socket checks returned no match. Startup journal reported remoted already running. Current-boot resource check showed 7.7 GiB RAM, 2.2 GiB available, no swap, low load; filtered kernel journal returned no OOM/watchdog matches. This snapshot does not rule out earlier stalls or resource pressure.

## Root-cause evidence

```bash
sudo pgrep -a -x wazuh-remoted
sudo find /var/ossec/var/run -maxdepth 1 -name 'wazuh-remoted*.pid' -ls
sudo ps -p 6119 -o pid,ppid,stat,comm
```

No remoted process was found. Old `wazuh-remoted-6119.pid` dated Dec 31 20:14 referenced a PID now belonging to `wazuh-execd`. PID reuse with the stale record is the evidence-supported explanation for misleading status and skipped daemon startup, not proof of the exact internal check or why the stale record persisted.

![PID record and actual process mismatch](../../../05-Help-Desk-Ticketing/screenshots/219x09-stale-pid-mismatch.webp)

## Recovery and verification

The operator restarted only the manager with `sudo systemctl restart wazuh-manager`. No manual PID file removal, agent deletion/re-enrollment, firewall change or endpoint configuration change is evidenced. Do not kill a process solely because an old PID filename references it; verify identity before any action. A service restart can interrupt monitoring and should be planned appropriately.

- Manager Active; actual new remoted PID 8392; TCP 1514 listened on 0.0.0.0. New PID record matched the new process; stale record no longer listed.
- Windows TCP 1514 succeeded; agent log connected at 13:18:14 EST and reported online; FIM and SCA scans completed. Duplicate-name retry errors preceded successful reconnection using the existing agent.
- At 18:55:06 UTC (~37 minutes after recovery), all three services active, agent 001 and DC01 agent 002 Active, same remoted PID listening. Fresh Security events 4625 and 4624 matched Windows records in Wazuh, verifying resumed telemetry.

![Restored listener](../../../05-Help-Desk-Ticketing/screenshots/219x10-manager-restart-listener.webp)

![Corrected PID record](../../../05-Help-Desk-Ticketing/screenshots/219x12-pid-record-corrected.webp)

## Limitations and preventive follow-up

Recovery at the measured checkpoints is verified; reboot persistence and long-term recurrence are not tested for this specific fault. The origin of the stale file and any causal relationship to the earlier [kernel soft lockup](../wazuh-kernel-soft-lockup/README.md) or [Indexer timeout](../wazuh-indexer-startup/README.md) remain unestablished. Monitor actual daemon identity, port listeners, agent keepalives and fresh events in addition to aggregate service status; preserve logs across boots and investigate recurrence before changing startup behavior. No separate GLPI ticket or additional planned-case count is claimed.

## Evidence register

| Evidence | What it verifies |
| --- | --- |
| [219x01](../../../05-Help-Desk-Ticketing/screenshots/219x01-endpoint-port-failure-redacted.webp) | Windows agent Running; ping succeeds but TCP 1514 fails |
| [219x02](../../../05-Help-Desk-Ticketing/screenshots/219x02-manager-listener-agent-disconnected-redacted.webp) | Manager has no TCP 1514 listener; agent 001 disconnected |
| [219x03](../../../05-Help-Desk-Ticketing/screenshots/219x03-agent-connection-refused-redacted.webp) | Agent log: refused connections and duplicate-name enrollment retries |
| [219x04](../../../05-Help-Desk-Ticketing/screenshots/219x04-agent-config.webp) | Windows agent address and TCP 1514 configuration |
| [219x05](../../../05-Help-Desk-Ticketing/screenshots/219x05-misleading-daemon-status.webp) | Status says running; process/listener queries empty |
| [219x06](../../../05-Help-Desk-Ticketing/screenshots/219x06-manager-startup-journal.webp) | Startup journal reports remoted already running |
| [219x07](../../../05-Help-Desk-Ticketing/screenshots/219x07-manager-remote-config.webp) | Manager secure TCP 1514 configuration |
| [219x08](../../../05-Help-Desk-Ticketing/screenshots/219x08-resource-kernel-check.webp) | 7.7 GiB RAM, 2.2 GiB available, no swap; current boot kernel filter empty |
| [219x09](../../../05-Help-Desk-Ticketing/screenshots/219x09-stale-pid-mismatch.webp) | Stale PID 6119 belongs to wazuh-execd, remoted process absent |
| [219x10](../../../05-Help-Desk-Ticketing/screenshots/219x10-manager-restart-listener.webp) | Manager restart restores process 8392 and TCP 1514 listener |
| [219x11](../../../05-Help-Desk-Ticketing/screenshots/219x11-agent-reconnected-redacted.webp) | Endpoint TCP success and agent online; scans complete |
| [219x12](../../../05-Help-Desk-Ticketing/screenshots/219x12-pid-record-corrected.webp) | New PID file matches actual process 8392 |
| [Post-test server health](../../../05-Help-Desk-Ticketing/screenshots/219k-hd012-server-health-redacted.webp) | Same PID and listener, services and agents active. |
| [HD-012 case](../../../05-Help-Desk-Ticketing/case-studies/HD-012-suspicious-authentication-activity.md) | Fresh authentication telemetry and requester-approved incident closure. |

[Linux Administration](../../README.md) · [Wazuh troubleshooting](../../../07-Wazuh-SIEM/documentation/05-agent-troubleshooting.md)
