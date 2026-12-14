# Homelab Infrastructure

**Status** Operational

VMware provisioning and lab topology in a VMware homelab.

## Evidence

[Provisioning and verified inventory](documentation/vmware-provisioning.md) · [Wazuh network diagram](../07-Wazuh-SIEM/architecture/network-diagram.md)

```mermaid
flowchart TD
  V["VMware Workstation"] --> W["Windows 11 endpoint"]
  V --> S["Wazuh Linux appliance"]
  V --> K["Kali Linux guest"]
  W --- H["VMnet1 host-only"]
  S --- H
  W --- N["VMware NAT"]
  S --- N
```

The Windows endpoint and Wazuh appliance use NAT for outbound access and VMnet1 for private communication. The documented Wazuh host-only IP is `192.168.168.10`. Kali is reported in the lab inventory. Its adapter and resource settings still need a capture.

## Next exercises

Record actual guest resources and adapter settings, capture a baseline, and verify snapshot recovery on a practice VM.
