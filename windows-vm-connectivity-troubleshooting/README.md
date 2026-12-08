# Case Study 07 — Windows 11 VM Network Connectivity Failure

**Date:** December 7, 2026  
**Environment:** VMware Workstation / WIN11-HELPDESK / Wazuh SIEM/XDR  
**Status:** Open — root-cause investigation and remediation in progress  
**Related documentation:** [Network Configuration](https://github.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/blob/08-Wazuh/documentation/02-network-configuration.md) · [Agent Troubleshooting](https://github.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/blob/08-Wazuh/documentation/05-agent-troubleshooting.md)

## Incident summary

After configuring the Wazuh homelab and static network addressing, the Windows 11 virtual machine no longer had internet connectivity. Initial PowerShell diagnostics also showed that the Windows endpoint could not reach the Wazuh Manager at `192.168.168.10` over TCP port `1514`.

The existing Wazuh Windows service was **Running**, but the service state alone does not establish connectivity to the manager. No repair has been verified yet.

## Evidence observed — December 7, 2026

| Diagnostic | Observed result | Interpretation |
|---|---|---|
| `Get-NetAdapter` | `Ethernet0` Disconnected; `Ethernet1` Up | One adapter lacks an active virtual network link |
| `ipconfig /all`, `Ethernet0` | Media disconnected, DHCP enabled | Interface cannot currently obtain an address |
| `ipconfig /all`, `Ethernet1` | Autoconfiguration IPv4 `169.254.159.247`; subnet mask `255.255.0.0`; DHCP enabled | APIPA address; no usable IPv4 DHCP lease or static host-only address shown |
| `ipconfig /all`, `Ethernet1` | Default gateway blank | No gateway shown for this interface |
| `Get-NetRoute -DestinationPrefix "0.0.0.0/0"` | No matching route | No IPv4 default route found |
| `Test-NetConnection 1.1.1.1 -Port 443` | `TcpTestSucceeded: False` | External TCP connectivity unavailable |
| `Resolve-DnsName google.com` | Timeout | DNS resolution unavailable |
| `Test-NetConnection google.com -Port 443` | Name resolution failed | DNS-dependent internet connection unavailable |
| `Test-NetConnection 192.168.168.10 -Port 1514` | `TcpTestSucceeded: False` | Cannot currently establish a TCP connection to the Wazuh Manager |
| `Get-Service -Name WazuhSvc` | Running | Agent service process is running, but manager communication is unverified |

**Note:** The screenshot evidence demonstrates symptoms, not a confirmed VMware-side root cause. DHCP failure, disconnected virtual NIC settings, VMnet misconfiguration, or guest static addressing remain possible contributors.

## Expected lab network design

| Device/interface | Expected mode | Intended purpose |
|---|---|---|
| WIN11-HELPDESK — Network Adapter 1 | VMware NAT / VMnet8, DHCP | Default route, DNS, internet access |
| WIN11-HELPDESK — Network Adapter 2 | VMware Host-only / VMnet1, static IPv4 if available | Isolated Wazuh agent communication |
| Wazuh Manager host-only interface | `192.168.168.10/24` | Agent enrollment and telemetry |
| Windows proposed host-only address | `192.168.168.20/24` **only after conflict check** | Stable endpoint-to-manager traffic |

The host-only interface should have **no default gateway** and normally needs no DNS server; the NAT interface should receive its gateway and DNS settings from DHCP. The proposed Windows host-only IP is not yet verified as configured or unused.

## Troubleshooting plan and commands

### Phase A — Verify VMware adapter configuration

1. Inspect VM settings for `WIN11-HELPDESK`.
2. Confirm **Network Adapter 1: NAT** (Connected and Connect at power on).
3. Confirm **Network Adapter 2: Host-only / VMnet1** (Connected and Connect at power on).
4. If needed, verify that VMnet8/VMnet1 are correctly configured in VMware Virtual Network Editor. Do not reset all networks without examining their current settings.

### Phase B — Collect guest-side evidence

Run in Windows PowerShell:

```powershell
Get-NetAdapter | Format-Table Name, Status, LinkSpeed
ipconfig /all
Get-NetIPConfiguration
Get-NetRoute -DestinationPrefix "0.0.0.0/0" -ErrorAction SilentlyContinue
```

After restoring the NAT link, confirm that it has a DHCP IPv4 address, default gateway, and DNS.

### Phase C — Validate connectivity

```powershell
Test-NetConnection 1.1.1.1 -Port 443
Resolve-DnsName google.com
Test-NetConnection 192.168.168.10 -Port 1514
Get-Service -Name WazuhSvc
```

The Wazuh service status alone is insufficient: confirm the agent reports Active in Wazuh and that new endpoint telemetry reaches the manager after network connectivity is restored.

## Screenshots captured during investigation

Four PowerShell screenshots from December 7, 2026 were supplied in the troubleshooting session. They show:

1. `Get-NetAdapter` and the beginning of `ipconfig /all`;
2. `ipconfig /all` showing Ethernet0 disconnected and Ethernet1 APIPA address;
3. Missing IPv4 default route and failed external IP/DNS tests;
4. Failed Wazuh TCP connection and WazuhSvc running.

The three screenshots below show the initial guest-side findings.

![Windows guest adapter status and APIPA address](screenshots/windows-disconnected-adapter-and-apipa.png)

*The NAT adapter showed Media disconnected. The second adapter had a self-assigned 169.254 address and no default gateway.*

![Missing IPv4 default route and failed internet checks](screenshots/windows-missing-default-route-and-dns-failure.png)

*PowerShell found no IPv4 default route, TCP/443 to a public IP failed, and the DNS lookup timed out.*

![Running Wazuh agent with a failed manager connection](screenshots/wazuh-agent-running-with-tcp-failure.png)

*The Windows agent service was running while TCP/1514 to the manager failed, which helped isolate the connectivity problem.*

## Root cause and remediation

**Root cause:** Not yet confirmed. The immediate findings are an inactive Ethernet0 virtual link and a connected Ethernet1 interface with APIPA addressing and no default route.

**Corrective action:** Pending inspection/correction of VMware adapter settings and Windows TCP/IP configuration.

**Validation:** Pending successful external TCP test, DNS lookup, Wazuh TCP connection, and active agent telemetry.

## IT support skills demonstrated

Windows 11 troubleshooting; network interface analysis; DHCP/APIPA diagnosis; TCP/IP routing; DNS troubleshooting; VMware virtual network administration; PowerShell diagnostics; service status verification; structured evidence collection and case documentation.

## Change log

- **2026-12-07 — Initial investigation documented.** Recorded symptoms, actual command results, expected network architecture, and a controlled troubleshooting plan. No successful repair claimed.


## Follow-up investigation — VMware adapter settings

**2026-12-07:** Two VMware Workstation settings screenshots confirm Network Adapter 1 is configured as NAT and Network Adapter 2 as Host-only. Both show Connected and Connect at power on checked. No adapter setting change is currently indicated. This does not establish that the guest link is now operational or that VMnet services are functioning.

### Next diagnostic steps (pending)

- Inspect Virtual Network Editor: VMnet8 NAT, DHCP, subnet and NAT gateway; VMnet1 host-only subnet and host adapter. Do not restore defaults.
- On the physical Windows host, inspect VMware NAT/DHCP service status and VMware virtual adapter IPv4 configuration.
- Inside WIN11-HELPDESK, rerun `Get-NetAdapter` and `Get-NetIPConfiguration` to compare current guest state with the earlier disconnected/APIPA findings.
- Confirm adapter identity before assigning static addressing or changing DHCP settings.

```powershell
# Physical Windows host
Get-Service | Where-Object { $_.DisplayName -match "VMware.*(NAT|DHCP)" } | Format-Table Name, DisplayName, Status
Get-NetAdapter | Where-Object { $_.InterfaceDescription -match "VMware" } | Format-Table Name, Status, MacAddress
Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -match "VMnet" } | Format-Table InterfaceAlias, IPAddress, PrefixLength
# Windows guest
Get-NetAdapter | Format-Table Name, Status, MacAddress, ifIndex
Get-NetIPConfiguration
```

**Status at this stage:** The VMware settings confirmed the intended adapter configuration. Guest connectivity still needed validation.


![VMware NAT and VMnet1 adapter configuration](screenshots/vmware-nat-and-host-only-adapters.png)

*VMware settings show a NAT adapter for outbound traffic and a second adapter on the VMnet1 host-only network.*

## Host-side service and addressing diagnosis — 2026-12-07

Host PowerShell evidence confirms VMware DHCP (`VMnetDHCP`) and VMware NAT (`VMware NAT Service`) are stopped. VMnet8 and VMnet1 are Up but have APIPA addresses `169.254.171.44/16` and `169.254.121.219/16` respectively. Guest Ethernet0 is disconnected; Ethernet1 is Up with `169.254.159.247` and no default gateway. These findings establish host service failure and invalid addressing for the intended lab networks; the cause of the disconnected guest link remains unverified.

Proposed remediation: start both host services and set automatic startup, verify host addresses against Virtual Network Editor, renew guest DHCP and retest adapter status, IP configuration, external TCP/443, DNS and Wazuh TCP/1514. Do not reset virtual networks or alter the Wazuh static address. If host APIPA persists, inspect virtual network configuration before assigning addresses. At this checkpoint, repair and validation were pending. The guest-side findings are shown in the initial investigation screenshots above.


![Stopped VMware DHCP and NAT services with host APIPA addresses](screenshots/07-vmware-services-stopped-and-host-apipa.png)

*PowerShell shows both VMware services stopped while the host virtual adapters were up with self-assigned 169.254 addresses.*

## Partial remediation — VMware services restored (2026-12-07)

Administrator PowerShell evidence confirms `Set-Service` configured `VMnetDHCP` and `VMware NAT Service` for Automatic startup and `Start-Service` restored both to Running. Host VMnet8 remains `169.254.171.44/16` and VMnet1 remains `169.254.121.219/16`. Service restoration is verified; full network recovery is not. Next: inspect Virtual Network Editor subnets and host adapter DHCP/address origins, then renew guest DHCP and retest connectivity. Avoid resetting virtual networks or changing the Wazuh manager address. 


![VMware NAT and DHCP services running with automatic startup](screenshots/09-vmware-services-restored.png)

*The services returned to Running and Automatic. Both host adapters still had APIPA addresses at this intermediate checkpoint.*

## Network recovery verified — 2026-12-07

Virtual Network Editor confirms VMnet8 NAT `192.168.77.0/24` and VMnet1 host-only `192.168.168.0/24`, both with host adapters and DHCP enabled. Host IPv4 addresses recovered via DHCP to `192.168.77.1` and `192.168.168.1` (Preferred). Guest Ethernet0 and Ethernet1 are both Up. Following `ipconfig /renew`, Ethernet0 received `192.168.77.130/24`, gateway and DNS `192.168.77.2`; Ethernet1 received `192.168.168.129/24`, no default gateway, DNS `192.168.168.1`. `Test-NetConnection 1.1.1.1 -Port 443` returned True via Ethernet0. No manual static addressing or network reset was needed. Stopped VMware services are strongly supported as the primary contributing cause; why they stopped remains unknown. The subsequent checks below verified DNS and the default route. A separate [Wazuh agent investigation](https://github.com/abiodun0ashiru/Cybersecurity-Homelab-Portfolio/blob/08-Wazuh/documentation/05-agent-troubleshooting.md#incident-03--agent-communication-after-vmware-network-recovery-2026-12-07) recorded a successful TCP/1514 probe followed by later failures. Fresh endpoint telemetry remains unverified. Retain DHCP on the endpoint unless a specific need for static addressing arises.

![Restored DNS, external TCP/443 and IPv4 default route](screenshots/dns-and-default-route-validation.png)

*After recovery, PowerShell returned DNS records, reached external TCP/443, and showed an IPv4 default route on Ethernet0.*

### DHCP and IP connectivity evidence

![VMnet8 NAT configuration in Virtual Network Editor](screenshots/10-vmnet8-nat-configuration.png)

*VMnet8 is configured for NAT with a connected host adapter and DHCP enabled on the lab subnet.*

![VMnet1 host-only configuration in Virtual Network Editor](screenshots/11-vmnet1-host-only-configuration.png)

*VMnet1 is configured as host-only with a connected host adapter and DHCP enabled on the private lab subnet.*

![Recovered DHCP addresses on both host virtual adapters](screenshots/12-host-ip-address-recovery.png)

*Both VMware host adapters show DHCP-assigned IPv4 addresses in the Preferred state.*

![Windows VM adapters up after DHCP renewal](screenshots/13-guest-dhcp-renewal.png)

*Both guest links were Up and received addresses on the intended subnets. Only the NAT adapter had an IPv4 default gateway.*

![Successful public TCP port 443 test over guest NAT](screenshots/14-external-tcp-validation.png)

*PowerShell confirmed TCP/443 to a public IP over Ethernet0 and displayed separate DNS settings for each interface.*
