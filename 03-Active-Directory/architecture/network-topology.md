# Active Directory lab topology

```mermaid
flowchart LR
  subgraph Lab["VMware host-only network"]
    Client["WIN11-AD-LAB"]
    DC["DC01"]
    SIEM["Wazuh appliance"]
    Client -->|"AD DNS, domain sign-in, GPO and SMB"| DC
    DC -->|"Windows Security events"| SIEM
  end
```

DC01 hosts AD DS, DNS, and the Finance share for `corp.example.test`. WIN11-AD-LAB is the domain-joined Windows 11 Enterprise Evaluation workstation. The original Windows 11 Home VM was used for early DNS testing. The Wazuh appliance receives Windows Security events through the DC01 agent.

[As-built configuration](../configurations/as-built.md) · [Validation tracker](../validation/deployment-validation.md)
