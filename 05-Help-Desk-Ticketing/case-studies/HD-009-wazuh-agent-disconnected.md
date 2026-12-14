# HD-009 · Wazuh agent disconnected

**Homelab simulation** · Monitoring degraded on one Windows endpoint · Medium priority in this lab.

The Windows service was running while TCP connections to the manager failed. ICMP reachability and TCP probes helped distinguish host reachability from service availability. Manager diagnostics showed a systemd startup timeout. The documented remediation increased guest memory and applied a persistent startup timeout override. The service subsequently reported success and the lab recorded listening ports and agent activity.

**Closure** Keep open until a fresh Windows event reaches Wazuh and service health survives a reboot. The evidence does not establish memory pressure as the sole cause.

[Agent diagnostics and service recovery](../../07-Wazuh-SIEM/documentation/05-agent-troubleshooting.md) · [Availability incident](../../08-Threat-Detection-and-Incident-Response/incident-reports/monitoring-service-outage/README.md)
