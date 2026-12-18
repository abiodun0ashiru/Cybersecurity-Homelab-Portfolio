# GLPI deployment — execution checklist

**Status: Planned / unverified.** No GLPI install, login, running services, or screenshots have been confirmed in this repository.

## Proposed environment

Dedicated Ubuntu Server 24.04 LTS VM `GLPI01` (2 vCPU, 4 GB RAM, 40 GB disk); NAT for controlled package updates and host-only VMnet shared with DC01 and WIN11-AD-LAB. Proposed address `192.168.168.30/24` **only if verified free**. The Project 1 topology documents DC01 at `192.168.168.20`, but reconcile all actual adapter and DNS settings before configuring GLPI.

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
