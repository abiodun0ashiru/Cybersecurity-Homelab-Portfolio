# Project 2 validation ledger

**As of 2026-12-22:** GLPI database initialization, administrator dashboard access and default account configuration, deactivated-account rejection, non-demo dashboard and independent 447-table count verified; no live ticket processing claimed.

| Step | Deliverable | State | Acceptance evidence |
| --- | --- | --- | --- |
| 01 | Dedicated Linux server | **Complete — 1.1–1.9 network baseline verified** | [VM settings](../screenshots/01-glpi01-vm-configuration.png); [OS/hostname](../screenshots/02-glpi01-os-verification.png); [Patch baseline](../screenshots/08-glpi01-patch-verification.png); [Static address](../screenshots/10-glpi01-static-network.png); workstation SSH and [DC01/Wazuh recovery](../screenshots/16-glpi01-peer-connectivity-recovery.png) verified; [APT refresh retest](../screenshots/17-glpi01-apt-refresh-retest.png) passed visually |
| 02 | Apache / PHP / MariaDB | Complete — 2.1–2.7 | [APT refresh retest](../screenshots/17-glpi01-apt-refresh-retest.png) · [Package candidates](../screenshots/18-glpi01-package-candidates.png); GLPI 12 baseline requirements met; [Apache verified](../screenshots/19-glpi01-apache-verification.png); [PHP extensions](../screenshots/20-glpi01-php-modules.png) · [PHP execution](../screenshots/21-glpi01-php-runtime-test.png) · [Clean syntax](../screenshots/22-glpi01-apache-syntax-retest.png); [PHP dependency retest](../screenshots/23-glpi01-php-dependency-verification.png) passed; [MariaDB service and local SQL](../screenshots/24-glpi01-mariadb-service-and-sql.png) · [Loopback listener](../screenshots/25-glpi01-mariadb-loopback-listener.png); [Corrected SQL retest](../screenshots/26-glpi01-mariadb-sql-retest.png) passed; [MariaDB baseline hardening](../screenshots/27-glpi01-mariadb-hardening-verification.png) verified; [Post-reboot stack health](../screenshots/28-glpi01-application-stack-health.png) passed; [Windows HTTP and database isolation](../screenshots/29-win11-glpi01-web-connectivity.webp) and [Apache page](../screenshots/30-win11-apache-browser-access.png) verified; GLPI application checks pending |
| 03 | GLPI installed and reachable | Complete — installation and administrative UI verified | [Account inventory and schema](../screenshots/31-glpi-database-account-verification.png) · [Login and negative authorization](../screenshots/32-glpi-database-least-privilege-test.png) · [Schema/global grant scope](../screenshots/33-glpi-database-grant-scope.png); all database acceptance checks passed. [GLPI download 404](../screenshots/34-glpi-download-404.webp) diagnosed as incorrect release asset URL; [successful archive and checksum retest](../screenshots/35-glpi-download-integrity-verification.webp) passed; [application extraction and ownership](../screenshots/36-glpi-application-files-verification.webp) verified; [Cookie-free Apache virtual host verification](../screenshots/37-glpi-apache-vhost-verification.webp) confirms syntax, public-only root, configured allowlist, active service and HTTP 200; [Windows setup page](../screenshots/38-win11-glpi-setup-page.webp) reached. [Installer prerequisites](../screenshots/39-glpi-installer-prerequisites.webp) and [security checks](../screenshots/40-glpi-installer-security-and-marketplace-checks.webp) passed as visible; optional Marketplace permission warning retained. [Database initialization 100%](../screenshots/41-glpi-database-initialization.webp) confirms installer progressed through prerequisites and completed schema/default data setup. [Super-Admin dashboard](../screenshots/42-glpi-super-admin-dashboard.webp) accessible in Windows; demonstration data is not actual inventory or ticket activity. [Non-demo dashboard](../screenshots/44-glpi-dashboard-non-demo.webp) zero visible asset and ticket counters; [447 base tables](../screenshots/46-glpi-database-table-count.webp) independently confirmed. |
| 04 | GLPI security hardening | In progress — default account configuration verified | [User management](../screenshots/43-glpi-default-accounts-disabled.webp) confirms four default interactive accounts inactive, dedicated admin and system user active. [Negative authentication](../screenshots/45-glpi-disabled-account-login-denied.webp) returned deactivated/removed error. [DC01 DNS preflight](../screenshots/47-dc01-ad-dns-zone-verification.webp) confirms live corp.example.test zone and 192.168.168.20/24; [Workstation DNS preflight](../screenshots/48-win11-ad-dns-resolution.webp) confirms correct resolver, SOA answer and successful TCP/80 retest. [GLPI A record](../screenshots/49-dc01-glpi-dns-a-record.webp) verified on DC01 (192.168.168.30, TTL one hour). [Client FQDN resolution, ping and TCP/80](../screenshots/50-win11-glpi-fqdn-connectivity.webp) passed; [HTTP login page by hostname](../screenshots/51-win11-glpi-fqdn-login-page.webp) reached without credentials. [AD CS role](../screenshots/52-dc01-adcs-role-check.webp) not installed on DC01; [TLS preflight](../screenshots/53-glpi01-tls-preflight.png) OpenSSL, synchronized time, Apache syntax and TCP/80 verified. [Root CA troubleshooting](../screenshots/54a-glpi-ca-generation-troubleshooting.png) and [successful CA creation/inspection](../screenshots/54-glpi-root-ca-verification.webp) verified; [Server CSR troubleshooting](../screenshots/55a-glpi-server-csr-troubleshooting.png) and [signed server certificate](../screenshots/55-glpi-server-certificate-verification.webp) verified, including local CA chain, hostname, server purpose and key permissions. [Live TLS listener and CA-validated local HTTPS 200](../screenshots/56-glpi-apache-https-verification.webp) and [Windows TCP/443](../screenshots/57-win11-glpi-https-connectivity.webp) verified. Windows trust, browser HTTPS validation, HTTP redirection, technician/requester least privilege and firewall rules pending. |
| 05 | Fictional departments | Pending | GLPI group inventory |
| 06 | Employee/technician users | Pending | Scoped accounts and requester access test |
| 07 | Ticket categories and priorities | Pending | ITIL dropdowns and example classification |
| 08 | SLA definitions | Pending | Assigned TTO/TTR and test deadlines |
| 09 | Asset inventory | Pending | 5+ actual GLPI asset records |
| 10 | Escalation workflow | Pending | Ticket reassignment and handoff log |
| 11 | Import verified historical incidents | Pending | Clearly labeled retrospective GLPI cases |
| 12 | Execute additional technical scenarios | Pending | Ticket-by-ticket symptoms/actions/verified outcome |
| 13 | Publish knowledge articles | Pending | 10 validated searchable GLPI articles |
| 14 | Wazuh security case escalations | Pending | 2 manually linked incidents with source logs |
| 15 | Service desk reporting | Pending | Real ticket counts and valid measurement |
| 16 | Portfolio documentation | **Started** | README, policies, register and linked historical screenshots |

## Step 1 checkpoints

| Substep | State | Evidence |
| --- | --- | --- |
| 1.1 Existing infrastructure | Complete | Existing AD/Wazuh projects |
| 1.2 Network architecture | Complete | NAT + shared host-only VMnet design |
| 1.3 Download Ubuntu Server | Complete | Lab owner confirms Ubuntu Server 26.04.1 LTS ISO |
| 1.4 Create virtual machine | Complete | [VMware settings](../screenshots/01-glpi01-vm-configuration.png) |
| 1.5 Configure adapters | Complete | NAT and Custom VMnet1 shown; host-only VMnet match confirmed by lab owner |
| 1.6 Install Ubuntu Server | **Complete** | [OS and hostname](../screenshots/02-glpi01-os-verification.png) · [Resources](../screenshots/03-glpi01-resource-verification.png) · [Initial networking](../screenshots/04-glpi01-network-verification.png) · [SSH service and sudo](../screenshots/05-glpi01-ssh-verification.png) · [SSH socket/listener](../screenshots/06-glpi01-ssh-socket-validation.png) · [Follow-up systemd listener](../screenshots/07-glpi01-ssh-systemd-listener.png) |
| 1.7 Apply updates | **Complete** | [Patch verification](../screenshots/08-glpi01-patch-verification.png); all packages up to date, no upgrades listed, kernel and boot time recorded, no reboot required |
| 1.8 Assign static address | **Complete — configuration verified** | [Pre-change checks](../screenshots/09-glpi01-static-ip-precheck.png) · [Static IPv4 and routes](../screenshots/10-glpi01-static-network.png); subsequent boot timestamp and retained static address documented in 1.9; current DHCP pool not independently captured |
| 1.9 Test connectivity | **Complete — network checks verified** | [Internal probes failed](../screenshots/11-glpi01-internal-reachability.png) · [Outbound IP/DNS](../screenshots/12-glpi01-internet-dns.png) · [HTTPS 403](../screenshots/13-glpi01-https-response.png) · [Windows TCP/22](../screenshots/14-win11-glpi01-tcp-connectivity.png) · [SSH session](../screenshots/15-win11-glpi01-remote-ssh.png); [Peer recovery](../screenshots/16-glpi01-peer-connectivity-recovery.png); [APT refresh retest](../screenshots/17-glpi01-apt-refresh-retest.png) shows no recurrence of timeout |

[Provisioning details](../deployment/glpi-installation.md).

## Verified foundation from Project 1

The [Active Directory project](../../03-Active-Directory/README.md) records completed user management, DNS recovery, GPO restoration, share-permission access and revocation, onboarding/offboarding, RDP and authentication event evidence. These are authentic prior *technical-support* demonstrations; they are **not** proof of GLPI service operations.

## Procedure for evidence intake

1. Capture actual screenshot of a completed state, not a planned UI.
2. Redact password fields, tokens, private data or unique identifiers that are inappropriate to publish.
3. Save with descriptive name in `../screenshots/` and add alt text/caption in the appropriate case write-up.
4. Record date, system, observed test result and screenshot path here.
5. Change a step to verified only when its acceptance condition is met.
6. Update final report with counts derived from actual GLPI records.
