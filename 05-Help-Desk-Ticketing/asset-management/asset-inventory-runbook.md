# Step 9 — IT asset inventory and ticket-to-asset association

**Date:** December 26–27, 2026 (workstation capture dates). **Outcome:** Complete — six registered computers exceed the five-asset target; a controlled ticket-to-asset relationship is verified in both views.

## Objective

Build an accurate manually maintained GLPI asset register for the VMware corporate lab, identify the responsible support team, and associate an affected endpoint with a service desk ticket. This is a simulated enterprise lab, not production inventory.

## 1. Collect and verify guest facts

On each Windows guest, collect hostname, OS caption/version/architecture, manufacturer/model, logical CPU count and RAM from PowerShell; collect IPv4 addresses. On Linux, use hostnamectl, ip -br -4 addr, nproc, free -h and lsblk -o NAME,SIZE,TYPE separately. The first GLPI01 attempt combined commands without separators and failed; the corrected capture shows separate successful outputs.

| Computer | OS shown in GLPI | Guest logical CPUs | RAM observed (GiB) | Virtual disk observed (GiB) | Guest evidence |
| --- | --- | --- | --- | --- | --- |
| WINDC01 | Windows Server 2025 Standard Evaluation | 2 | 4 | Not captured | [187a-windc01-asset-verification](../screenshots/187a-windc01-asset-verification.webp) |
| GLPI01 | Ubuntu 26.04.1 LTS | 2 | 3.3 | 40 | [188a-glpi01-asset-verification-redacted](../screenshots/188a-glpi01-asset-verification-redacted.webp) |
| WAZUH | Amazon Linux 2023 | 4 | 7.7 | 50 | [188b-wazuh-asset-verification-redacted](../screenshots/188b-wazuh-asset-verification-redacted.webp) |
| WIN11-AD-LAB | Windows 11 Enterprise Evaluation | 2 | 4 | Not captured | [187b-win11-ad-lab-asset-verification](../screenshots/187b-win11-ad-lab-asset-verification.webp) |
| WIN11-HELPDESK | Windows 11 Home | 1 | 4 | Not captured | [187c-win11-helpdesk-asset-verification-redacted](../screenshots/187c-win11-helpdesk-asset-verification-redacted.webp) |
| Kali-Linux-HomeLab | Kali GNU/Linux Rolling | 4 | 3.7 | 100 | [188c-kali-asset-verification-redacted](../screenshots/188c-kali-asset-verification-redacted.webp) |

Linux memory is guest-reported usable RAM, not the VMware configured allocation. Windows values are guest-reported physical memory. Captured IPv4 values are observations, not proof of static assignment; see the [CSV register](asset-inventory.csv) for observed addresses and OS versions. GLPI asset names use the VMware lab labels; they need not equal the guest hostnames. Personal hostnames and Linux machine/boot identifiers were masked for publication.

## 2. Register and normalize assets

In Assets → Computers, the [initial list](../screenshots/189-glpi-computer-inventory-baseline.webp) was empty. Create records with unique inventory numbers, location Corporate Lab, state In Service, manufacturer VMware, Inc., appropriate model and Server/Workstation type. Set the responsible technician/group. Record OS names in the Operating Systems section and verify the final list. During reconciliation, the Windows model was corrected to VMware20,1 (Linux retains VMware Virtual Platform); GLPI01 support ownership was corrected to L2 Infrastructure. The newly created In Service state successfully appears on every record.

| GLPI ID | Computer | Type | Inventory number | Support group | Technician | Final record |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | WINDC01 | Server | LAB-SRV-001 | L2 - Infrastructure | Infrastructure Technician | [190-glpi-windc01-registered-asset](../screenshots/190-glpi-windc01-registered-asset.webp) |
| 4 | GLPI01 | Server | LAB-SRV-002 | L2 - Infrastructure | Infrastructure Technician | [191-glpi-glpi01-registered-asset](../screenshots/191-glpi-glpi01-registered-asset.webp) |
| 2 | WAZUH | Server | LAB-SRV-003 | Security | Security Analyst | [192-glpi-wazuh-registered-asset](../screenshots/192-glpi-wazuh-registered-asset.webp) |
| 3 | WIN11-AD-LAB | Workstation | LAB-WS-001 | L1 - IT Service Desk | Help Desk Technician | [193-glpi-win11-ad-lab-registered-asset](../screenshots/193-glpi-win11-ad-lab-registered-asset.webp) |
| 5 | WIN11-HELPDESK | Workstation | LAB-WS-002 | L1 - IT Service Desk | Help Desk Technician | [194-glpi-win11-helpdesk-registered-asset](../screenshots/194-glpi-win11-helpdesk-registered-asset.webp) |
| 6 | Kali-Linux-HomeLab | Workstation | LAB-WS-003 | Security | Security Analyst | [195-glpi-kali-registered-asset](../screenshots/195-glpi-kali-registered-asset.webp) |

![Completed six-item computer inventory](../screenshots/196-glpi-completed-asset-inventory.webp)

*Final inventory shows all six computers, all In Service, with their recorded type, manufacturer, corrected model, operating system and location.*

## 3. Validate ticket-to-asset relationship

Create a controlled test ticket titled ASSET-TEST-01 — Ticket-to-asset association. Ticket #22 is assigned to L1 IT Service Desk, requester Employee 01, Windows Support category, Medium priority with P3 TTO/TTR. In the ticket's Items section, associate Computer → WIN11-AD-LAB and save. Confirm Items = 1. Then open Assets → Computers → WIN11-AD-LAB → Tickets and confirm the same ticket ID, title and associated element.

![Ticket Items shows the registered workstation](../screenshots/197-glpi-ticket-asset-association-redacted.webp)

*Ticket #22 has exactly one linked item, Computer: WIN11-AD-LAB, with P3 SLA pair displayed.*

![Asset Tickets tab shows the same ticket](../screenshots/198-glpi-asset-linked-ticket-history-redacted.webp)

*The workstation record (GLPI computer ID 3) displays one linked ticket, #22, confirming the reverse relationship.*

## Acceptance and evidence limits

| Acceptance condition | Result |
| --- | --- |
| Five or more real lab inventory records | Pass — six |
| Servers and workstations correctly classified | Pass — three of each |
| Unique inventory numbers, status and location | Pass — six nonduplicate IDs, In Service, Corporate Lab |
| Verified manufacturer, model and OS | Pass — consistent with guest verification and final list |
| Named responsible support owners | Pass — L1, L2 and Security groups plus technicians |
| Ticket links to registered endpoint | Pass — GLPI ticket #22 Items = 1 |
| Endpoint record displays corresponding ticket | Pass — asset ID 3 shows ticket #22 |

This is manual registration, not automated GLPI Agent discovery. CPU, RAM, disk and IPv4 were collected from live guests; GLPI component/port records were not demonstrated. Serial numbers and UUIDs remain blank rather than invented. The association was viewed as Super-Admin; independent technician-account visibility was not tested in this checkpoint. Ticket #22 is a controlled association test, not a completed technical incident or measured SLA performance. Keep unredacted originals private.

**Next:** Step 11 — retrospectively document previously verified AD incidents in GLPI. Step 10 escalation is already complete as a separate controlled workflow. See [project validation](../validation/project-validation.md) and [ticket register](../tickets/README.md).
