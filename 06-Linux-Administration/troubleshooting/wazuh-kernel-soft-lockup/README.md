# Wazuh VM — kernel watchdog soft lockup

**Date:** December 31, 2026 · VMware Linux guest · Supplemental finding during Step 12.8 (HD-010 #40). **Status: observed; root cause and permanent remediation not established.**

## Observed evidence

The console contains `watchdog: BUG: soft lockup - CPU#0 stuck for 22s! [kworker/0:1:8502]`, with kernel version `6.1.190-237.442.amzn2023.x86_64`, VMware Virtual Platform, and the workqueue `events drain_vmap_area_work`. The stack includes TLB flush, vmap cleanup and a DRM framebuffer helper frame. The timestamp near 6157.77 is a monotonic kernel timestamp, not a confirmed wall-clock time.

![Kernel watchdog console capture](../../../05-Help-Desk-Ticketing/screenshots/218o-wazuh-kernel-soft-lockup.webp)

This shows a CPU stall reported by the kernel watchdog, not proof of a persistent system hang, hardware failure, resource exhaustion or a specific VMware/display-driver defect. It does not prove a relationship to the earlier Indexer startup timeout or the current TLS incident.

## Availability verification

A later capture showed Wazuh Manager, Indexer and Dashboard active and both enrolled Windows agents active. The dashboard was authenticated over HTTPS and displayed two active agents. These are point-in-time checks, not a recurrence-free observation period or proof of kernel repair.

![Subsequent service and endpoint status](../../../05-Help-Desk-Ticketing/screenshots/218p-wazuh-final-health-cleanup-redacted.webp)

## Recommended follow-up (not yet executed)

- Preserve current and previous boot kernel logs, timestamps and guest uptime; correlate with VMware host logs and resource pressure during recurrence.
- Collect `sudo journalctl -k -b --no-pager | grep -Ei 'soft lockup|watchdog|hung task|oom'`, `uptime`, `free -h`, `vmstat 1 10` and process/resource snapshots. Check the previous boot if retained.
- Review VM CPU/RAM allocation, host CPU scheduling and memory contention, guest kernel and VMware guest tooling; examine display-related stack frames without assuming causation.
- Record recurrence frequency, impact, and evidence before making configuration changes. Do not suppress the watchdog to hide the symptom. Perform controlled corrective action and sustained post-change health checks only after evidence identifies a plausible cause.

No corrective change or confirmed root cause documented; not counted as a new ticket or technical resolution.

[HD-010 case](../../../05-Help-Desk-Ticketing/case-studies/HD-010-untrusted-tls-certificate.md) · [Separate Indexer startup timeout case](../wazuh-indexer-startup/README.md) · [Linux administration](../../README.md)
