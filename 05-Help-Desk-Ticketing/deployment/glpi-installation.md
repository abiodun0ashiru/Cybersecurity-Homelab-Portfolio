# GLPI deployment — execution checklist

**Status: In progress.** VMware provisioning verified on 2026-12-18. Ubuntu OS installation, network connectivity, GLPI installation and service health are not yet verified.

## Selected environment

Dedicated Ubuntu Server 26.04.1 LTS VM `GLPI01` (2 vCPU, 4 GB RAM, 40 GB disk); NAT for controlled package updates and host-only VMnet shared with DC01 and WIN11-AD-LAB. Proposed address `192.168.168.30/24` **only if verified free**. The Project 1 topology documents DC01 at `192.168.168.20`, but reconcile all actual adapter and DNS settings before configuring GLPI.

## Step 1.1–1.5 — VM provisioning

**Completed 2026-12-18.** Existing AD and Wazuh infrastructure will be reused. A separate GLPI01 VM avoids co-hosting the ticketing platform on the monitoring server or Kali workstation.

| Setting | Verified configuration |
| --- | --- |
| Hypervisor / VM | VMware Workstation / GLPI01 |
| Selected OS media | Ubuntu Server 26.04.1 LTS, ISO attached (version and boot connection confirmed by lab owner) |
| Memory | 4096 MB (4 GB) |
| Processors | 2 vCPUs |
| Storage | 40 GB SCSI virtual disk |
| Adapter 1 | NAT for controlled internet access and package updates |
| Adapter 2 | Custom VMnet1, confirmed by lab owner to match the existing host-only lab network |
| Other hardware | USB controller present; no sound card or printer listed; 3D acceleration disabled per lab owner confirmation |

Created a new Ubuntu-compatible VM, allocated CPU, memory and disk, attached the ISO, and configured two virtual NICs. Kept the host-only network separate from the NAT update path; no guest IP, routing or live reachability is claimed yet.

![Verified VMware hardware configuration](../screenshots/01-glpi01-vm-configuration.png)

*Original VMware settings captured by the lab owner; personal host file path masked. The evidence directly shows the hardware allocations, ISO-backed CD/DVD and adapter choices. ISO version, VMnet equivalence and display settings were separately confirmed by the lab owner.*

**Next — Step 1.6:** Boot from ISO and install Ubuntu Server. Then verify the installed version, hostname, service updates, unused static address and workstation connectivity before marking Step 1 fully complete.

## Ordered deployment and proof gates

| Stage | Procedure | Required validation | Screenshot |
| --- | --- | --- | --- |
| 1 | Provision Ubuntu Server, patch, record `hostnamectl`, `ip -br addr`, `ip route` | GLPI01 reachable from WIN11-AD-LAB across host-only VMnet | `01-glpi01-network.png` |
| 2 | Install Apache, PHP extensions required by the chosen GLPI release, MariaDB | `systemctl is-active apache2 mariadb`; PHP compatibility checks | `02-apache-mariadb-health.png` |
| 3 | Create least-privileged application database account | Database account connects locally; no credentials recorded | Redacted terminal only if useful |
| 4 | Download *official packaged release* of GLPI; verify compatible versions and published checksum when available | Installer compatibility checks pass | Installation results |
| 5 | Configure Apache DocumentRoot as `/var/www/glpi/public`; grant web-write access only where required | Apache `configtest` passes and Windows browser reaches GLPI | `03-glpi-login-and-dashboard.png` |
| 6 | Complete initial setup and change/disable any default credentials | Named admin works, sample/default users secured | No passwords shown |
| 7 | Add an AD DNS record matching actual lab domain; configure trusted lab HTTPS | Workstation hostname resolution and certificate validation succeed | Browser address / certificate details |
| 8 | Snapshot / backup application and database with restore plan | Validated service restart and backup procedure | Evidence where meaningful |

**Important:** The original roadmap references `CORP.local`, while existing [Project 1 as-built evidence](../../03-Active-Directory/README.md) records `corp.example.test`. **Verify the live AD DNS zone before creating DNS/LDAP configuration; do not assume either value is correct solely from a plan.**

Reference: [GLPI official documentation](https://glpi-project.org/documentation/).
