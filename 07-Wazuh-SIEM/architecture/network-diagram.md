# Home Lab Network Architecture

## Overview

The cybersecurity home lab was designed using VMware Workstation with separate NAT and host-only network interfaces.

This architecture provides internet connectivity for system updates while allowing security monitoring traffic to travel over an isolated virtual network.

## Network Topology

```mermaid
flowchart TD
    HOST["Physical Windows Host<br/>192.168.168.1"]
    VMNET["VMnet1 Host-Only Network<br/>192.168.168.0/24"]
    WAZUH["Wazuh OVA<br/>192.168.168.10"]
    WIN["WIN11-HELPDESK<br/>Wazuh Agent"]
    KALI["Kali Linux<br/>Planned Integration"]
    NAT["VMware NAT Network"]
    INTERNET["Internet / Updates"]

    HOST -->|HTTPS 443| VMNET
    WIN -->|TCP 1514 and 1515| VMNET
    VMNET --> WAZUH
    KALI -.->|Planned| VMNET
    WAZUH --> NAT
    WIN --> NAT
    NAT --> INTERNET
```

## Network Interfaces

| System | Interface | Network Type | Address |
|---|---|---|---|
| Wazuh OVA | eth0 | NAT | 192.168.77.131 |
| Wazuh OVA | eth1 | Host-only | 192.168.168.10 |
| Windows Host | VMnet1 | Host-only | 192.168.168.1 |
| Windows VM | Primary adapter | NAT | DHCP |
| Windows VM | Secondary adapter | Host-only | VMnet1 subnet |

The Wazuh NAT address shown above was observed during the original configuration and may change if assigned through DHCP.

## Communication Ports

| Port | Protocol | Purpose |
|---|---|---|
| 443 | TCP | Wazuh Dashboard |
| 1514 | TCP | Agent communication |
| 1515 | TCP | Agent enrollment |
| 22 | TCP | SSH and SCP administration |

## Security Design Decisions

- NAT provides internet connectivity without requiring bridged networking.
- Host-only networking provides a private communication path between lab systems.
- A static manager address prevents endpoint communication failures caused by address changes.
- HTTPS protects dashboard communication.
- Endpoint monitoring traffic is directed toward the manager's host-only address.

## Security Limitations

- Host-only networking does not isolate the VMs from the physical host.
- The Wazuh Manager was observed listening on all interfaces for ports 1514 and 1515.
- Interface-specific firewall restrictions remain a future hardening task.
- NAT connectivity remains available for authorized software downloads and updates.

[Return to Project Overview](../README.md)
