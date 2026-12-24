# GLPI deployment — execution checklist

**Status: In progress.** VMware provisioning and Ubuntu Server installation verified on 2026-12-18. Initial network and SSH diagnostics captured; package currency and reboot flag verified on 2026-12-18. Static host-only address and NAT default route verified on 2026-12-18; workstation SSH and outbound IP/DNS/HTTPS response verified on 2026-12-19; DC01 and Wazuh reachability recovered on 2026-12-19; package refresh subsequently completed without visible errors; GLPI 12 baseline package compatibility assessed; Apache installed and local HTTP verified; PHP local execution verified; PHP 8.5.4 and required extension checks verified; MariaDB installed and local SQL access verified; database baseline hardening verified on 2026-12-19; post-reboot application stack health verified on 2026-12-19; workstation HTTP and database isolation verified on 2026-12-19; application database and local account login verified on 2026-12-19; final account inventory, character set/collation and schema/global privilege scope verified; GLPI installation and post-installation validation verified on 2026-12-22; trusted HTTPS and CA signing-key retirement verified; renewal Steps 1–15 functionally verified 2026-12-24; UFW scoped firewall and post-remediation client access verified 2026-12-24.

## Selected environment

Dedicated Ubuntu Server 26.04.1 LTS VM `GLPI01` (2 vCPU, 4 GB RAM, 40 GB disk); NAT for controlled package updates and host-only VMnet shared with DC01 and WIN11-AD-LAB. Verified configured host-only address `192.168.168.30/24`. The Project 1 topology documents DC01 at `192.168.168.20`, but reconcile all actual adapter and DNS settings before configuring GLPI.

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

## Step 1.6 — Install and verify Ubuntu Server

**Completed 2026-12-18.** Booted the VM from the selected Ubuntu Server installation media, completed the guided installation and rebooted into the installed system. The lab owner verified local login and supplied the following command outputs. This establishes a dedicated Linux host for the future GLPI help desk platform.

### Post-installation checks

| Check | Command | Observed result |
| --- | --- | --- |
| OS and hardware platform | `cat /etc/os-release`; `hostnamectl` | Ubuntu 26.04.1 LTS (Resolute Raccoon), hostname `glpi01`, VMware x86-64 |
| Local account / privilege | `whoami`; `sudo whoami` | `labadmin`; authorized elevation returned `root` |
| Memory and swap | `free -h` | 3.3 GiB guest-visible RAM; 2.7 GiB available; 3.8 GiB swap |
| Disk and filesystems | `lsblk`; `df -h /` | 40 GB virtual disk; approximately 19 GiB root LV; 11 GiB available (41% used) |
| Initial interface status | `ip -br addr`; `ip route` | `ens33` UP, NAT DHCP 192.168.77.135/24; `ens34` UP, host-only DHCP 192.168.168.133/24; default route via 192.168.77.2 on ens33 |
| SSH diagnostics | `systemctl is-active ssh`; `systemctl is-enabled ssh` | Service active; service unit disabled |
| SSH socket | `systemctl is-active ssh.socket`; `systemctl is-enabled ssh.socket`; `sudo ss -lntp \| grep ':22'` | Socket active and enabled; TCP 22 listening on IPv4 and IPv6 |

### Evidence and technical interpretation

![Ubuntu release, hostname and local user verification](../screenshots/02-glpi01-os-verification.png)

*Confirms post-installation login, Ubuntu release and server identity. Unique machine and boot identifiers masked.*

![GLPI01 memory, block devices and root filesystem verification](../screenshots/03-glpi01-resource-verification.png)

*Checks usable RAM, swap, virtual disk and root filesystem. The root LV is smaller than the virtual disk; monitor free space and review LVM capacity before substantial database growth.*

![GLPI01 interfaces and routing verification](../screenshots/04-glpi01-network-verification.png)

*Both adapters are up and have different private subnets. Only the NAT adapter has a default route. IPv6 interface identifiers masked. These are initial DHCP addresses, not final static addressing or proof of end-to-end reachability.*

![SSH service state and sudo verification](../screenshots/05-glpi01-ssh-verification.png)

*The SSH service is running but its unit reports disabled; sudo access is confirmed. This prompted verification of the separate socket unit rather than blindly changing service configuration.*

![SSH socket activation and listening port verification](../screenshots/06-glpi01-ssh-socket-validation.png)

*The SSH socket is active and enabled and port 22 is listening on IPv4/IPv6. The service-unit enabled state alone therefore does not establish a fault. Remote authentication, firewall scope and post-reboot behavior still require testing.*

![Follow-up SSH socket listener owned by systemd](../screenshots/07-glpi01-ssh-systemd-listener.png)

*Follow-up capture at 08:28 on 2026-12-18: the socket is still active and enabled, and both TCP 22 listeners are owned by systemd without a separate sshd process listed. This is additional evidence of socket activation. The capture alone does not establish that a reboot occurred or that remote authentication or package updates succeeded.*

### Operational readiness

- Installation and baseline console checks: **verified**.
- Updates: the initial login message reported 60 available updates; the subsequent package baseline is verified in Step 1.7 below.
- Networking: both NICs have DHCP addresses; planned host-only static address must be checked for availability.
- SSH: the local listener is confirmed; do not expose SSH to untrusted networks. Verify authorized remote access from the lab network after static configuration.
- GLPI: not installed or tested yet.

## Step 1.7 — Verify system patch baseline

**Completed 2026-12-18.** The initial installation reported 60 available updates. A later verification session established the package baseline before installing the ITSM application.

| Command | Observed result |
| --- | --- |
| `sudo apt update` | Ubuntu base, updates, backports and security repositories refreshed without visible errors; all packages reported up to date |
| `apt list --upgradable` | No packages listed |
| `uname -r` | Running kernel `7.0.0-48-generic` |
| `uptime -s` | `2026-12-18 13:23:21` (guest-reported boot time; timezone not established) |
| Check `/var/run/reboot-required` | `No reboot required` |

![GLPI01 repository, package, kernel and reboot verification](../screenshots/08-glpi01-patch-verification.png)

*Post-installation patch baseline confirmed by the command output. The screenshot demonstrates current package currency against configured repositories, not the exact upgrade transaction or a complete vulnerability assessment.*

**Why it matters:** Establishing a current Linux package baseline, checking the running kernel and confirming the reboot requirement are practical patch-management and operational readiness checks for an IT support technician. The NAT path enabled repository access before the production-like host-only service configuration.

## Step 1.8 — Configure static host-only IPv4

**Static configuration verified 2026-12-18.** Pre-change checks: The proposed address is `192.168.168.30/24` on `ens34`; preserve DHCP and the IPv4 default route on NAT interface `ens33`.

| Precheck | Observation |
| --- | --- |
| Portfolio address review | No other documented assignment of 192.168.168.30 in the 61 text/config files reviewed; Wazuh uses .10 and DC01 uses .20 |
| Historical DHCP range | .128–.154 in [previous network notes](../../01-Windows-IT-Support/archive/windows-lab-original-notes.md); current pool still needs confirmation |
| `ping -c 4 192.168.168.30` | Destination Host Unreachable from existing host-only address .133; 100% loss |
| `ip neigh show 192.168.168.30` | `dev ens34 FAILED`; no neighbor resolved during test |
| `ip -br addr`; `ip route` | ens33 .77.135/24, ens34 .168.133/24; IPv4 default route via 192.168.77.2 on ens33 |
| `sudo netplan get` | Existing `00-installer-config.yaml`; DHCPv4 enabled on both interfaces; IPv6 settings present and unchanged |

![Pre-change IP conflict probe and Netplan baseline](../screenshots/09-glpi01-static-ip-precheck.png)

*Failed neighbor resolution supports the absence of a responding device during the test, not guaranteed availability. MAC and link-local IPv6 identifiers masked. Confirm the current VMware DHCP range and other lab assignments before applying the static address.*

Planned change: back up current Netplan files, add a later configuration for ens34 with `dhcp4: false` and address `192.168.168.30/24`, validate and test with `netplan generate` and `netplan try`, then verify IPv4 addressing and default route after reboot. IPv6 configuration is outside this IPv4 change.

### Post-change validation

| Check | Observed result |
| --- | --- |
| `hostname` | glpi01 |
| `ip -br addr` — ens33 | UP; 192.168.77.135/24 (NAT DHCP) |
| `ip -br addr` — ens34 | UP; 192.168.168.30/24 (static target); previous .133 no longer shown |
| `ip route` — default | via 192.168.77.2 dev ens33, proto dhcp |
| `ip route` — host-only | 192.168.168.0/24 dev ens34, src 192.168.168.30; no second IPv4 default route |

![GLPI01 static IPv4 and preserved NAT default route](../screenshots/10-glpi01-static-network.png)

*The lab owner supplied the requested follow-up screenshot after the reboot instructions. The screenshot confirms addressing and routing; it does not independently record boot time or the current VMware DHCP pool. The prior pool documentation and failed neighbor lookup support the selected address. IPv6 interface identifiers masked.*

**Outcome:** Static addressing verified; mark Step 1.8 complete for the observed configuration. Subsequent boot time and continued static addressing are evidenced in Step 1.9; current DHCP pool still not independently captured.

## Step 1.9 — End-to-end connectivity tests

**Network checks complete — December 19, 2026.** Package refresh subsequently completed without visible errors (see Step 2.1). Tested both internal lab and outbound paths before application installation.

| Check | Actual result | State |
| --- | --- | --- |
| `uptime -s` | 2026-12-19 20:30:40 (guest time); subsequent SSH session still shows .30 | Static address persistence supported |
| GLPI01 → DC01 (.20) | Initially Destination Host Unreachable from .30, 100% loss; after power-on 4/4 replies, 0% loss | Recovered |
| GLPI01 → Wazuh (.10) | Initially Destination Host Unreachable from .30, 100% loss; after power-on 4/4 replies, 0% loss | Recovered |
| GLPI01 → 1.1.1.1 | 4/4 replies, 0% loss, 28.802 ms average | Pass |
| `getent ahostsv4 archive.ubuntu.com` | Multiple IPv4 addresses returned | Pass |
| `curl -I --connect-timeout 10 https://archive.ubuntu.com/ubuntu/` | HTTP/1.1 403 Forbidden | HTTPS response observed; requested resource denied |
| WIN11-AD-LAB → GLPI01 | 4/4 replies, 0% loss, ~1 ms average | Pass |
| `Test-NetConnection 192.168.168.30 -Port 22` | True; source 192.168.168.131 (Ethernet0) | Pass |
| `ssh labadmin@192.168.168.30` | Password-authenticated session; hostname glpi01, whoami labadmin, static IPv4 .30 visible | Pass; console public-key fingerprint subsequently retrieved and matches original client prompt |

![Internal reachability diagnostics and boot timestamp](../screenshots/11-glpi01-internal-reachability.png)

*Both infrastructure peers were unreachable at the time of the test. The results suggest local neighbor or link availability should be checked first; they do not establish the root cause.*

![Outbound IP and DNS verification](../screenshots/12-glpi01-internet-dns.png)

*All four external ICMP probes returned and DNS resolution produced addresses. NAT outbound connectivity is functional.*

![HTTPS response from Ubuntu archive](../screenshots/13-glpi01-https-response.png)

*An HTTP 403 response over HTTPS distinguishes resource access denial from a timeout or DNS failure. It does not prove successful package retrieval; verify `sudo apt update` or a valid repository endpoint before package installation.*

![Windows workstation ICMP and SSH port probe](../screenshots/14-win11-glpi01-tcp-connectivity.png)

*The workstation successfully reached GLPI01 at the intended host-only IP and established TCP/22. Link-local IPv6 identifier masked.*

![Authenticated Windows-to-Ubuntu SSH session](../screenshots/15-win11-glpi01-remote-ssh.png)

*The remote session confirms server identity by hostname and lab account, and shows the static IP after a subsequent boot. SSH fingerprint and IPv6 interface identifiers masked; no password visible. The subsequent console public-key fingerprint matches the original client prompt; the evidence confirms a retrospective comparison, not that it occurred before first acceptance.*

### Recovery and follow-up (2026-12-19)

The lab owner confirmed DC01 and Wazuh were powered off during the initial test. After starting both VMs, GLPI01 successfully reached both without changing network configuration or disabling firewalls.

| Retest | Observed result |
| --- | --- |
| DC01 (.20) | 4/4 replies; 0% loss; average 92.147 ms |
| Wazuh (.10) | 4/4 replies; 0% loss; average 201.807 ms |
| SSH public host-key check | ED25519 console fingerprint matches prior client prompt |
| `sudo apt update` | Four configured Ubuntu repositories returned Hit; `Error: Timeout was reached` also printed; all packages reported up to date |

![Peer reachability restored after starting DC01 and Wazuh, with package refresh timeout](../screenshots/16-glpi01-peer-connectivity-recovery.png)

*Power-state verification and retesting resolved the internal reachability issue. Public host-key fingerprint masked. ICMP is not a verification of AD DNS, LDAP or Wazuh application health. The APT timeout is not conclusively diagnosed; rerun and record exit status before installing packages.*

**Outcome:** Step 1.9 network connectivity accepted. Stage 1 server baseline and cross-platform connectivity verified; package update timeout did not recur during the follow-up in Step 2.1.

## Step 2.1 — Application stack preflight

**Preflight complete — 2026-12-19.** Repeated `sudo apt update` after the earlier timeout. Ubuntu base, security, updates and backports repositories returned Hit; APT reported all packages up to date and returned to the shell without visible warnings or errors.

![Successful package refresh retest](../screenshots/17-glpi01-apt-refresh-retest.png)

*The prior timeout did not recur. Exit status was not separately captured and no package installation is claimed.*

### Package candidates and target release

`apt-cache policy apache2 php mariadb-server` confirmed the three packages are not yet installed and are available from the configured Ubuntu repositories.

| Package | Candidate | GLPI 12 published baseline | Assessment |
| --- | --- | --- | --- |
| apache2 | 2.4.66-2ubuntu2.10 | Apache 2 | Meets baseline |
| php | 2:8.5+99ubuntu1 (PHP 8.5 metapackage) | PHP 8.3+ | Meets minimum; actual runtime/extensions to verify |
| mariadb-server | 1:11.8.6-5ubuntu0.1 | MariaDB 10.11+ | Meets minimum |

![APT candidate versions for Apache PHP and MariaDB](../screenshots/18-glpi01-package-candidates.png)

*Candidate availability and version comparison recorded before installing packages.*

Recommended target is **GLPI 12.0.3**, the current security release listed on the project release page as of 2026-12-19. This new lab has no existing GLPI data or plugins to migrate. The publisher uses PHP 8.5 in its container build workflow. Final runtime compatibility must be verified using the selected packaged release's requirements check, installed PHP extensions and database connection. No deployment claimed yet.

References: [GLPI 12 official system requirements](https://www.glpi-project.org/en/glpi-12-release/) · [GLPI official releases](https://github.com/glpi-project/glpi/releases) · [Official container build workflow](https://github.com/glpi-project/docker-images/blob/main/.github/workflows/glpi.yml).

## Step 2.2 — Apache installation and validation

**Complete — December 19, 2026.** Apache installed from Ubuntu packages and verified at the console.

| Check | Observed result |
| --- | --- |
| `systemctl is-active apache2` | active |
| `systemctl is-enabled apache2` | enabled |
| `sudo apache2ctl configtest` | Syntax OK, nonfatal AH00558 ServerName warning |
| `sudo ss -lntp \| grep ':80'` | Apache listening on wildcard TCP/80 |
| `curl -I http://127.0.0.1` | HTTP/1.1 200 OK; Apache/2.4.66 (Ubuntu) response header |

![Apache service state, syntax, listener and local HTTP response](../screenshots/19-glpi01-apache-verification.png)

*Apache service health and local HTTP response verified. The global ServerName was not explicitly set; Apache used 127.0.1.1 and emitted a warning but the syntax check passed. No remote HTTP access or GLPI application is claimed.*

Planned cleanup: specify global ServerName using the confirmed host-only address (192.168.168.30:80) in a dedicated Apache configuration fragment, validate syntax and reload. Restrict the final GLPI web service to the intended lab network before use; no external NAT port forwarding is needed.

## Step 2.3 — PHP installation and execution

**Complete — 2026-12-19.** PHP executes successfully via Apache. The lab owner supplied the module list, local execution proof, cleanup command and a clean Apache syntax retest.

| Check | Observed result |
| --- | --- |
| PHP extensions | curl, gd, intl, ldap, mbstring, mysqli, openssl, session, tokenizer, zip, zlib and OPcache visible, among others |
| Required XML-related extensions | DOM, SimpleXML, XMLReader and XMLWriter not visible in the alphabetically ordered capture; verify and remediate if missing |
| PHP version and bcmath | Not visible (top of extension output cropped in source) |
| `curl http://127.0.0.1/glpi-php-check.php` | PHP runtime OK |
| Temporary test file cleanup | `sudo rm /var/www/html/glpi-php-check.php` returned to shell without visible error |
| `sudo apache2ctl configtest` | Syntax OK; previous AH00558 warning no longer appears |
| Apache PHP/rewrite modules | Runtime executed PHP, but module listing and rewrite status not separately captured |

![PHP module listing](../screenshots/20-glpi01-php-modules.png)

*Existing extensions verified where visible; the source does not show the PHP version or complete module list. XML-related extensions are absent from the relevant section, so this is an open dependency check rather than proof of full compatibility.*

![Local Apache PHP execution and cleanup](../screenshots/21-glpi01-php-runtime-test.png)

*Minimal PHP script returned the expected text; removal command completed without visible errors. No sensitive PHP configuration dump was published.*

![Clean Apache configuration syntax retest](../screenshots/22-glpi01-apache-syntax-retest.png)

*Syntax OK with no recurrence of the earlier ServerName warning. The actual config fragment was not separately captured.*

### Final PHP dependency retest

| Check | Observed result |
| --- | --- |
| `php -v` | PHP 8.5.4 CLI (Ubuntu), Zend OPcache 8.5.4 |
| Filtered PHP module list | bcmath, dom, SimpleXML, xml, xmlreader, xmlwriter present |
| `sudo apache2ctl -M` (filtered) | php_module (shared), rewrite_module (shared) |

![PHP runtime version, XML and bcmath extensions, and Apache modules](../screenshots/23-glpi01-php-dependency-verification.png)

*The follow-up confirms the previously unverified dependencies and Apache integration. Combined with the earlier PHP runtime test and extension capture, this establishes the PHP baseline for GLPI 12. The exact package installation/remediation transaction was not captured. GLPI's own runtime requirements check and database connectivity remain future acceptance gates.*

## Step 2.4 — MariaDB installation and validation

**Complete — 2026-12-19.** MariaDB installed and local administration verified.

| Check | Observed result |
| --- | --- |
| `mariadb --version` | MariaDB 11.8.6 |
| `systemctl is-active mariadb` | active |
| `systemctl is-enabled mariadb` | enabled |
| `sudo mariadb` | Connected; server banner 11.8.6-MariaDB-5ubuntu0.1 |
| `SELECT VERSON();` | Error 1305 due to misspelled function; correct syntax is `SELECT VERSION();` (corrected retest below) |
| `SHOW DATABASES;` | Four system schemas: information_schema, mysql, performance_schema, sys |
| `sudo ss -lntp \| grep ':3306'` | mariadbd listening on 127.0.0.1:3306 only |

![MariaDB version, service state and local SQL session](../screenshots/24-glpi01-mariadb-service-and-sql.png)

*Server version independently visible in the connection banner; a mistyped function returned an SQL error, while the database listing succeeded. No GLPI schema or application database account exists in the captured state.*

![MariaDB loopback-only listener](../screenshots/25-glpi01-mariadb-loopback-listener.png)

*Database bound to IPv4 loopback, consistent with co-hosting PHP and MariaDB on GLPI01. No DB port forwarding or external firewall allow rule is needed.*

### SQL query retest

![Corrected SQL version query and system schemas](../screenshots/26-glpi01-mariadb-sql-retest.png)

*Retest on 2026-12-19: the corrected `SELECT VERSION();` returned MariaDB 11.8.6-MariaDB-5ubuntu0.1 from Ubuntu. `SHOW DATABASES;` returned the same four system schemas without errors; no test database present. This confirms SQL operation, not completion of account hardening.*

## Step 2.5 — MariaDB baseline hardening verification

**Complete — 2026-12-19 (observed baseline).** Confirmed local administrative access and reviewed database accounts, schemas and network binding.

| Verification | Observed result |
| --- | --- |
| `SELECT VERSION();` | 11.8.6-MariaDB-5ubuntu0.1 from Ubuntu |
| `SELECT User, Host FROM mysql.user ORDER BY User, Host;` | Only mariadb.sys, mysql and root; each restricted to localhost |
| Anonymous or remote root accounts | None present |
| `SHOW DATABASES;` | Four system schemas; no test or GLPI database |
| `SHOW VARIABLES LIKE 'bind_address';` | 127.0.0.1 |
| Local administrative access | `sudo mariadb` connected successfully |

![MariaDB local account inventory, system schemas and loopback binding](../screenshots/27-glpi01-mariadb-hardening-verification.png)

*The verified state reduces unnecessary database network exposure and eliminates anonymous accounts. The hardening utility interaction and exact root authentication plugin were not captured; this evidence verifies the resulting baseline, not every hardening action. GLPI's dedicated database and scoped application account remain pending.*

Reference: [MariaDB secure installation](https://mariadb.com/docs/server/clients-and-utilities/deployment-tools/mariadb-secure-installation).

## Step 2.6 — Post-reboot application stack health

**Complete — 2026-12-19.** GLPI01 boot time reported as 21:57:04 UTC. Verified service recovery, local response and database network binding after restart.

| Check | Observed result |
| --- | --- |
| `systemctl is-active apache2 mariadb` | Both active |
| `systemctl is-enabled apache2 mariadb` | Both enabled |
| `php -v` | PHP 8.5.4 CLI |
| `sudo apache2ctl configtest` | Syntax OK |
| `curl -I http://127.0.0.1` | HTTP/1.1 200 OK; Apache/2.4.66 (Ubuntu) |
| `sudo mariadb-admin ping` | mysqld is alive |
| TCP listeners | Apache *:80; MariaDB 127.0.0.1:3306 |

![Post-reboot Apache, PHP and MariaDB health checks](../screenshots/28-glpi01-application-stack-health.png)

*Both services restarted successfully and MariaDB retained its loopback-only binding. PHP CLI version was reconfirmed; prior PHP execution evidence is documented in Step 2.3. This is a stack health check, not proof of GLPI application operation.*

## Step 2.7 — Workstation web connectivity and database isolation

**Complete — 2026-12-19.** Tested from WIN11-AD-LAB, source IPv4 192.168.168.131, to GLPI01 at 192.168.168.30.

| Test | Observed outcome |
| --- | --- |
| `ping 192.168.168.30` | 4/4 replies; 0% loss |
| `Test-NetConnection 192.168.168.30 -Port 80` | TcpTestSucceeded: True |
| `Test-NetConnection 192.168.168.30 -Port 3306` | TcpTestSucceeded: False (expected); PingSucceeded: True |
| Edge browser: `http://192.168.168.30/` | Apache2 Ubuntu default page rendered |

![Windows TCP and ICMP reachability tests](../screenshots/29-win11-glpi01-web-connectivity.webp)

*Positive web-service test and negative database-port test demonstrate the intended separation from the workstation. The negative test is consistent with the independently verified database loopback binding; it does not independently prove firewall policy.*

![Apache default page rendered in Edge on the lab workstation](../screenshots/30-win11-apache-browser-access.png)

*HTTP page rendered remotely; the browser's Not secure indication is expected for this preliminary lab-only HTTP test. GLPI is not yet installed and trusted HTTPS is still pending.*

## Step 3 — Application database provisioning and authorization

**Complete — 2026-12-19.** Application database authentication, authorization and administrative privilege inventory verified. All three console captures are included below.

| Test | Observed result |
| --- | --- |
| `mariadb -u glpi_app -p -h localhost glpi` | Successful authentication to MariaDB 11.8.6 |
| `SELECT CURRENT_USER(), DATABASE();` | glpi_app@localhost; glpi |
| `SHOW TABLES;` | Empty set, consistent with pre-installation state |
| `SELECT User, Host FROM mysql.user;` | ERROR 1142 (42000): SELECT denied for glpi_app@localhost (expected negative authorization test) |

![Application account positive authentication and negative authorization test](../screenshots/32-glpi-database-least-privilege-test.png)

*Local login worked; access to the system user table was denied as expected. No credentials or authentication hashes appear in the capture.*

### Step 3.9 — Final account and privilege validation

| Check | Observed result |
| --- | --- |
| Account inventory | glpi_app, mariadb.sys, mysql, root; all localhost |
| Schema | glpi |
| Character set / collation | utf8mb4 / utf8mb4_unicode_ci |
| Schema privileges | 20 entries, all on glpi; all IS_GRANTABLE = NO |
| Global privileges | USAGE only; IS_GRANTABLE = NO |

![Final local account inventory and schema configuration](../screenshots/31-glpi-database-account-verification.png)

![Schema and global privilege scope](../screenshots/33-glpi-database-grant-scope.png)

*This confirms schema-scoped permissions without global administrative or delegation privileges, consistent with least-privilege application deployment. GLPI itself has not yet been installed.*

**Next — Step 4:** Download the official packaged GLPI 12.0.3 release and verify its SHA-256 digest before extracting. Use the release asset `glpi-12.0.3.tgz` rather than a source snapshot. Install application files outside the default Apache document root; configure the public-only virtual host in Step 5. Official release: [GLPI 12.0.3](https://github.com/glpi-project/glpi/releases/tag/12.0.3). Published SHA-256: `7be43a9b472db86506975ccef278e8f1f8164c556b399e057184dae9fdedce02`.

Reference: [Apache ServerName directive](https://httpd.apache.org/docs/current/mod/core.html#servername).

### Step 4.3 — Release download troubleshooting (2026-12-20)

**Initial attempt — resolved.** Attempted download from GLPI01 using `wget https://github.com/glpi-project/glpi/releases/download/12.0.3.tgz`. GitHub DNS resolution and TCP/HTTPS connection succeeded, but the HTTP request returned 404 Not Found. The subsequent `ls -lh glpi-12.0.3.tgz` confirmed the archive was absent.

![GLPI release request returns HTTP 404; archive absent](../screenshots/34-glpi-download-404.webp)

*The attempted path omitted the release tag directory and asset name. Connectivity was established; the failure is consistent with an incorrect URL, not an inability to reach GitHub.*

Corrected retry:

```bash
cd /tmp
wget https://github.com/glpi-project/glpi/releases/download/12.0.3/glpi-12.0.3.tgz
ls -lh glpi-12.0.3.tgz
echo "7be43a9b472db86506975ccef278e8f1f8164c556b399e057184dae9fdedce02  glpi-12.0.3.tgz" | sha256sum -c -
```

### Step 4.4 — Download recovery and SHA-256 verification

**Complete — 2026-12-20.** Retested from WIN11-AD-LAB through the established SSH session to GLPI01. The archive `/tmp/glpi-12.0.3.tgz` now exists (111M reported by `ls -lh`). The calculated SHA-256 matched the published release digest, and `sha256sum -c -` returned `glpi-12.0.3.tgz: OK`.

![GLPI archive present and checksum verified via remote SSH](../screenshots/35-glpi-download-integrity-verification.webp)

*The successful file and integrity check resolve the initial download problem. The actual corrected wget transaction was not captured, but the expected archive and digest were independently visible. No application extraction or installation has yet been evidenced.*

### Steps 4.5–4.7 — Application extraction and ownership

**Complete — 2026-12-20.** From WIN11-AD-LAB over SSH, verified the extracted GLPI directory and selected filesystem ownership.

| Check | Observed result |
| --- | --- |
| `ls -l /var/www/glpi` | Application files and directories including bin, config, files, install, public, src, vendor present |
| public directory | root:root, drwxr-xr-x |
| config and files directories | www-data:www-data, drwxr-xr-x |
| public/index.php | root:root, -rwxr-xr-x |

![GLPI application files and selected ownership checks](../screenshots/36-glpi-application-files-verification.webp)

*Application code is administratively owned in the visible listing, with config and files assigned to the Apache service account for installation and runtime. The listing verifies selected ownership and modes, not a recursive permissions audit or completed GLPI database installation.*

## Step 5 — Apache virtual host and web access

**Complete — 2026-12-20.** GLPI setup page rendered from WIN11-AD-LAB at 192.168.168.30.

| Check | Observed result |
| --- | --- |
| Apache configuration syntax | Syntax OK |
| Virtual host listing | *:80, ServerName 192.168.168.30, glpi.conf enabled |
| Service state | active |
| Local HTTP response | HTTP 200 OK |
| Windows browser | GLPI setup landing page, database initialization pending |

![GLPI initial setup page reached from the Windows workstation](../screenshots/38-win11-glpi-setup-page.webp)

### Step 5.8 — Cookie-free configuration retest

![Apache virtual host configuration and status-only HTTP test](../screenshots/37-glpi-apache-vhost-verification.webp)

The replacement console capture confirms `ServerName 192.168.168.30`, `DocumentRoot /var/www/glpi/public`, `Require all denied`, and `Require ip 192.168.168.0/24 127.0.0.1 ::1`. Syntax is OK, Apache is active, and the status-only HTTP test returns 200. The global Main DocumentRoot is distinct from the GLPI virtual host's actual document root. These are configured restrictions; a negative test from a disallowed network is not yet evidenced. The original header capture was intentionally withheld because it contained a session cookie.

## Step 6 — GLPI initial configuration

### Steps 6.1–6.3 — Installer compatibility check (2026-12-22)

**In progress.** From WIN11-AD-LAB, the installer was reached at `http://127.0.0.1:8080/install/install.php`, consistent with the planned SSH local port-forwarding workflow. All mandatory and security checks visible in the two captures passed; the intermediate portion of the list and final Continue button were not captured.

![GLPI installer PHP and core extension checks](../screenshots/39-glpi-installer-prerequisites.webp)

![GLPI installer encryption, permissions, security and optional Marketplace checks](../screenshots/40-glpi-installer-security-and-marketplace-checks.webp)

| Observed check group | Result |
| --- | --- |
| PHP parser, integer size, sessions, memory, core extensions, mysqli, curl, gd, intl, mbstring, zlib | Pass |
| bcmath, sodium encryption support, OpenSSL, log/data/security key permissions | Pass |
| Maintained PHP version and session security configuration | Pass |
| Optional EXIF, LDAP, Marketplace PHP extensions, OPcache and emulated extensions | Pass |
| Suggested Marketplace directory permissions | Warning: web service cannot create a directory in /var/www/glpi/marketplace |

*Decision: retain restricted Marketplace write access; plugin installation through the UI is not required for the current ticketing exercise. Do not grant blanket web-server write access to application code. Revisit a narrowly scoped plugin directory only if a reviewed plugin is needed.*

### Steps 6.4–6.5 — Database initialization

**Complete — 2026-12-22.** GLPI wizard advanced to Step 3 at the loopback forwarded URL; initialization reached 100%.

![GLPI database initialization reached 100 percent](../screenshots/41-glpi-database-initialization.webp)

The installer reports schema creation, default data import, initial forms and rules, security key generation, configuration defaults and completed installation. This establishes successful database initialization and progression beyond prerequisites. The database credential-entry screen was not captured; credentials are deliberately excluded.

### Step 6.6 — First administrative access and default account configuration (2026-12-22)

**Configuration verified.** The Windows workstation displayed the Super-Admin interface scoped to Root Entity (tree structure), using the loopback forwarded URL. User management shows `glpi-admin-lab` active while `glpi`, `tech`, `normal` and `post-only` are inactive. `glpi-system` remains active and unchanged.

![GLPI Super-Admin dashboard](../screenshots/42-glpi-super-admin-dashboard.webp)

The dashboard explicitly identifies its figures as demonstration data; none are counted as actual lab outcomes.

![Default GLPI interactive accounts disabled](../screenshots/43-glpi-default-accounts-disabled.webp)

The user list is the evidence of account configuration. The active session displays Super-Admin and the dedicated account initials; password rotation evidence is not captured; subsequent negative login test and independent schema table count are documented in Step 6.7.

### Step 6.7 — Post-installation validation (2026-12-22)

**Verified observed checkpoints.** Dashboard demonstration mode disabled; visible asset and ticket counters zero. The isolated negative authentication test shows an explicit account deactivated/removed error (submitted account name is not visible; exercise context is the disabled default administrator). A read-only query against information_schema confirms 447 base tables in the glpi database.

![Non-demo GLPI dashboard](../screenshots/44-glpi-dashboard-non-demo.webp)

![Deactivated-account login denied](../screenshots/45-glpi-disabled-account-login-denied.webp)

![Independent GLPI schema table count](../screenshots/46-glpi-database-table-count.webp)

```bash
sudo mariadb -e "SELECT COUNT(*) AS glpi_tables FROM information_schema.TABLES WHERE TABLE_SCHEMA='glpi' AND TABLE_TYPE='BASE TABLE';"
```

The table count verifies schema presence, not database integrity or backup recoverability. The dashboard capture precedes the negative login test; if not already performed, confirm a fresh named administrator login afterward. No credentials are shown.

## Step 7 — DNS and trusted HTTPS

### Step 7.1.1 — Domain controller DNS preflight (2026-12-22)

**Verified.** Read-only PowerShell commands on WINDC01 confirm DNSRoot `corp.example.test`, NetBIOSName `CORP`, primary forward zones `corp.example.test` and `_msdcs.corp.example.test`, plus Ethernet0 `192.168.168.20/24`. Existing reverse zones listed are loopback/special-use; no 192.168.168 reverse zone is shown.

![DC01 live AD and DNS zone verification](../screenshots/47-dc01-ad-dns-zone-verification.webp)

Proposed record at this checkpoint: `glpi.corp.example.test` → `192.168.168.30`; subsequently verified in Step 7.2.

### Step 7.1.2 — Workstation DNS preflight (2026-12-22)

**Complete. DNS and TCP retest verified.** On WIN11-AD-LAB, Ethernet0 has IPv4 resolver 192.168.168.20. The SOA query for corp.example.test returns primary server dc01.corp.example.test and additional A record 192.168.168.20. The TCP/80 test shows target 192.168.168.30, source 192.168.168.131 and Ethernet0, and TcpTestSucceeded: True. The complete recapture supersedes the earlier clipped screenshot.

![Windows workstation DNS resolution and successful TCP/80 test](../screenshots/48-win11-ad-dns-resolution.webp)

### Step 7.2 — GLPI DNS A record verification (2026-12-22)

**Complete — configured state verified.** On WINDC01, `Get-DnsServerResourceRecord -ZoneName "corp.example.test" -Name "glpi"` returns a single A record resolving to 192.168.168.30, TTL 01:00:00 and timestamp 0. The query establishes the record exists; the creation command itself was not captured. Do not create a duplicate.

![GLPI DNS A record verified on WINDC01](../screenshots/49-dc01-glpi-dns-a-record.webp)

### Step 7.3 — Workstation FQDN resolution and HTTP access (2026-12-22)

**Complete.** After flushing the Windows DNS cache, `Resolve-DnsName glpi.corp.example.test -Type A` returned 192.168.168.30 with TTL 3600. Ping by hostname returned all four packets with zero loss and TCP/80 by hostname succeeded from 192.168.168.131.

![GLPI hostname DNS resolution and TCP access verified](../screenshots/50-win11-glpi-fqdn-connectivity.webp)

![GLPI login page on the internal FQDN over HTTP](../screenshots/51-win11-glpi-fqdn-login-page.webp)

The page loads with the browser's Not secure indicator and blank credentials. This confirms HTTP reachability, not TLS security. Authentication must continue through SSH forwarding until certificate trust is established.

### Step 7.4.1–7.4.3 — TLS preparation baseline (2026-12-22)

**Preflight verified.** WINDC01 reports ADCS-Cert-Authority as Available, not installed; this does not prove no other CA exists elsewhere. GLPI01 reports OpenSSL 3.5.5, synchronized UTC clock, active NTP, Apache virtual host at *:80 with existing ServerName 192.168.168.30, Syntax OK and listener on TCP/80 only.

![WINDC01 Certification Authority role check](../screenshots/52-dc01-adcs-role-check.webp)

![GLPI01 OpenSSL time Apache and port baseline](../screenshots/53-glpi01-tls-preflight.png)

### Step 7.4.4 — Dedicated lab root CA (2026-12-22)

The encrypted RSA 3072-bit root signing key was created using AES-256-CBC in `/root/glpi-lab-ca`, with mode 600. The first certificate request ended prematurely and the private-key passphrase prompt was cancelled. A subsequent attempt used the incorrect `-addtext` option. Correction: use `-addext` and provide the existing key passphrase, rather than regenerate the signing key.

![Interrupted request and option error](../screenshots/54a-glpi-ca-generation-troubleshooting.png)

The corrected self-signed root CA request completed using SHA-256 and 1825 days of validity. Inspection shows:
- Subject and issuer: CN=GLPI Homelab Root CA.
- Validity: December 22, 2026 to December 21, 2031 (GMT).
- Critical basic constraints: CA:TRUE, pathlen:0.
- Critical key usage: Certificate Sign, CRL Sign.
- SHA-256 fingerprint displayed for public certificate identification.
- `ca.crt`: root:root, mode 644; `ca.key`: root:root, mode 600. No key material or passphrase published.

![Successful root CA metadata and file permissions](../screenshots/54-glpi-root-ca-verification.webp)

### Step 7.4.5 — GLPI server certificate issuance (2026-12-22)

The root CA self-signature check returned OK. Preflight reported that the server key, certificate and CSR did not yet exist. The initial server key generation had an incorrect option (`-pkey`); correcting it to `-pkeyopt` generated a 3072-bit RSA server key. The CSR command initially used `-addtext` rather than `-addext`, so no CSR was created and the subsequent read failed. The corrected request was used successfully during certificate signing.

![Server key and CSR troubleshooting](../screenshots/55a-glpi-server-csr-troubleshooting.png)

The resulting CA-signed certificate was inspected and verified:
- Subject and DNS SAN: glpi.corp.example.test.
- Issuer: GLPI Homelab Root CA; validity December 22, 2026–December 22, 2027 (GMT).
- Critical basic constraints CA:FALSE; critical digital signature and key encipherment usage; TLS web server authentication EKU.
- OpenSSL local verification against the root CA with server purpose and hostname checks returned OK.
- Server cert `/etc/ssl/certs/glpi.crt` root:root mode 644; server key `/etc/ssl/private/glpi.key` root:root mode 600.

![Signed server certificate and local chain/hostname verification](../screenshots/55-glpi-server-certificate-verification.webp)

### Step 7.4.6 — Apache HTTPS activation (2026-12-22)

After Apache restart, service status is active. Virtual host listing shows glpi.corp.example.test on *:443 using glpi-ssl.conf and the original 192.168.168.30 virtual host on *:80. Socket inspection confirms Apache listeners on ports 80 and 443. A local HTTPS curl request using the root CA and hostname mapped to loopback returned HTTP 200 without bypassing certificate validation.

![Apache HTTPS virtual host, listeners and trusted local request](../screenshots/56-glpi-apache-https-verification.webp)

WIN11-AD-LAB resolved glpi.corp.example.test to 192.168.168.30 and Test-NetConnection on port 443 succeeded from 192.168.168.131.

![Windows HTTPS TCP connectivity](../screenshots/57-win11-glpi-https-connectivity.webp)

The captured evidence does not independently display the full new virtual host directives or a separate configtest result; the service restart and active virtual host are verified. TCP success alone does not establish Windows certificate trust.

### Step 7.4.7 — Windows certificate trust (2026-12-22)

The public root certificate was exported in DER format on GLPI01; its SHA-256 fingerprint matches the Windows file hash (ignoring colon separators). Windows PowerShell confirms the import into Cert:\LocalMachine\Root, matching subject and issuer GLPI Homelab Root CA, expiration December 21, 2031, and HasPrivateKey=False. The CA private key was not included.

![Public CA export and fingerprint](../screenshots/58-glpi-ca-public-export.webp)

![Windows CA integrity verification and trust-store import](../screenshots/59-win11-glpi-ca-trust.webp)

Microsoft Edge shows Connection is secure on the GLPI login page, and the authenticated Super-Admin dashboard is accessible over the canonical HTTPS hostname. The dashboard warns that session.cookie_secure should be enabled; this is a remaining hardening task, not a certificate-trust failure. The replacement dashboard capture omits the password-saving dialog.

![Trusted GLPI login page](../screenshots/60-win11-glpi-trusted-login.webp)

![Trusted authenticated Super-Admin dashboard and remaining cookie warning](../screenshots/61-win11-glpi-trusted-dashboard.webp)

### Step 7.4.8 — HTTP-to-HTTPS redirection (2026-12-22)

Apache configtest returned Syntax OK and reload completed; service remained active. A local HTTP request returned status 301 and the canonical redirect destination https://glpi.corp.example.test/. A separate CA-validated local HTTPS request returned 200.

![Apache syntax, reload, HTTP redirect and trusted HTTPS](../screenshots/62-glpi-http-redirect-verification.webp)

Windows curl.exe requesting the HTTP FQDN returned 301 and the same HTTPS destination. The following browser capture confirms the secure HTTPS GLPI login page. The screenshot alone does not show prior navigation; the terminal result independently establishes the server redirect.

![Windows HTTP 301 redirect](../screenshots/63-win11-glpi-http-redirect.webp)

![Secure browser login at redirect checkpoint](../screenshots/64-win11-glpi-redirect-browser.webp)

### Step 7.4.9 — PHP session cookie hardening (2026-12-22)

Apache module inspection confirms php_module (shared) and the PHP 8.5 Apache configuration scan directory. The dedicated /etc/php/8.5/apache2/conf.d/99-glpi-security.ini file contains session.cookie_secure=On, session.cookie_httponly=On and session.cookie_samesite=Lax. Apache syntax check passed and service remained active after restart. A CA-validated HTTPS request returned a Set-Cookie header with Secure, HttpOnly and SameSite=Lax; cookie name and value were redacted in the displayed output.

![PHP Apache runtime, settings and redacted cookie response](../screenshots/65-glpi-php-session-security.webp)

The authenticated Super-Admin dashboard loads in an InPrivate window using the HTTPS FQDN without the previous orange session.cookie_secure warning.

![GLPI authenticated dashboard after cookie hardening](../screenshots/66-win11-glpi-session-warning-resolved.webp)

### Step 7.4.10 — Final TLS and service exposure validation

[TLS policy and live negotiation](../screenshots/67-glpi-tls-policy-and-negotiation.webp) confirms configured TLS 1.2/1.3 only, public document root and lab subnet allowlist; both modern protocols negotiate with certificate and hostname verification OK. [Legacy protocol attempts and listeners](../screenshots/68-glpi-legacy-tls-and-listeners.webp) show TLS 1.0/1.1 attempts fail locally with “no protocols available” (not independent proof of server rejection), both services active, Apache listening on 80/443 and MariaDB bound to loopback:3306. [Windows port validation](../screenshots/69-win11-glpi-final-port-validation.webp) confirms TCP/443 succeeds and TCP/3306 fails from the lab workstation.

![TLS configuration and verified negotiation](../screenshots/67-glpi-tls-policy-and-negotiation.webp)

![Legacy protocol attempts and service listeners](../screenshots/68-glpi-legacy-tls-and-listeners.webp)

![Windows HTTPS access and database isolation](../screenshots/69-win11-glpi-final-port-validation.webp)

### Step 7.4.11 — Offline CA storage provisioning

[VMware storage configuration](../screenshots/70-glpi-rootca-disk-configuration-redacted.webp) (host-profile paths redacted) shows a separate 2 GB SCSI persistent, thin-provisioned single-file VMDK alongside the 40 GB OS disk. [Linux disk identification](../screenshots/71-glpi-rootca-disk-identification.webp) shows /dev/sda as the OS disk and /dev/sdb as an unmounted 2 GB disk with no reported filesystem. [Encrypted vault verification](../screenshots/72-glpi-rootca-luks-vault-verification.webp) confirms active LUKS2 mapping on /dev/sdb (AES-XTS, 512-bit combined key size), mounted ext4 filesystem at /mnt/glpi-ca-vault, root ownership and mode 700, and 1.9 GB free. [CA backup integrity](../screenshots/73-glpi-rootca-backup-integrity.webp) confirms root-owned directory mode 700, key mode 600, identical file content and matching public CA certificate fingerprints. [Locked vault](../screenshots/74-glpi-rootca-vault-locked.webp) confirms inactive mapping and unmounted LUKS disk (repeat close/unmount attempts reported already inactive). [Read-only recovery and key check](../screenshots/75a-glpi-rootca-recovery-key-check-troubleshooting.webp) confirms the vault reopened, CA files remained accessible and encrypted private key validity check succeeded; public-key extraction failed at passphrase input and yielded an empty-input hash, so that attempt did not establish key-to-certificate matching. [Recovered certificate verification](../screenshots/75-glpi-rootca-recovery-verification.webp) confirms root self-signature and issued server certificate chain, purpose and hostname checks OK. [Vault relocked](../screenshots/76-glpi-rootca-vault-relocked.webp) confirms inactive mapping after recovery. [Corrected public-key comparison](../screenshots/77-glpi-rootca-key-certificate-match.webp) confirms successful extraction of public components from the recovered private key and root CA certificate, matching SHA-256 digests and byte-for-byte equality. The key-to-certificate recovery check is complete; [Final relock verification](../screenshots/77a-glpi-rootca-final-relock-verification.webp) confirms inactive LUKS mapping, an unmounted 2 GB crypto_LUKS disk and intact OS disk. [VMware hardware view](../screenshots/80a-glpi-rootca-vmware-detachment-redacted.webp) shows only the 40 GB OS disk (host-profile path redacted), but [subsequent guest verification](../screenshots/81a-glpi-service-verification-ca-disk-present.webp) still lists an unmounted 2 GB crypto_LUKS disk. Apache and MariaDB remain active, syntax is OK and CA-validated local HTTPS returns 200. Detachment was initially unconfirmed. [Windows browser DNS/connectivity failure](../screenshots/82a-win11-glpi-dns-failure.webp) was followed by [secure authenticated dashboard recovery](../screenshots/82b-win11-glpi-secure-dashboard-recovered.webp); DC01 appears powered on in the recovery view, but the specific DNS root cause remains unverified. [Final detachment and connectivity retest](../screenshots/83-glpi-ca-disk-detached-and-dns-https-retest.webp) resolves the earlier discrepancy: GLPI01 now lists only its 40 GB OS disk (plus partitions, loop devices and virtual CD-ROM), the 2 GB CA disk is absent, Windows resolves the GLPI A record to 192.168.168.30 and TCP/443 succeeds. Detachment and DNS/TCP connectivity verified; [Independent backup copy integrity](../screenshots/84-glpi-rootca-independent-backup-integrity-redacted.png) confirms the VMDK copy exists, identical SHA-256 hashes and matching 86,179,840-byte lengths. Host profile identifier redacted. [Recovery copy integrity](../screenshots/85-glpi-ca-recovery-copy-integrity-redacted.webp) — Recovery copy created from backup variable; matching SHA-256 and PASS; E: NTFS, DriveType 3, which does not establish physical USB attachment. [Secondary disk attachment](../screenshots/86-glpi-ca-recovery-disk-attachment-redacted.webp) — VMware shows secondary 2 GB SCSI disk and 40 GB OS disk; memory is selected so backing VMDK filename is not visible. Host path redacted. [Read-only vault recovery](../screenshots/87-glpi-ca-recovery-readonly-mount.png) — LUKS2 mapping active read-only; ext4 mounted ro,noload (reported norecovery). [Recovered CA file permissions](../screenshots/88-glpi-ca-recovery-file-permissions.webp) — Recovered CA certificate, encrypted private key, extension and CSR files present; CA directory 700 and private key 600. [Cryptographic recovery validation](../screenshots/89-glpi-ca-recovery-cryptographic-validation.png) — Recovered private key valid, root self-signature OK, CA fingerprints and public key hashes match, byte comparison PASS, server chain/purpose/hostname OK after correcting mistyped open command. [Cleanup and relock](../screenshots/90-glpi-ca-recovery-cleanup-and-relock.png) — Temporary public components for this test removed; LUKS mapping inactive and disk unmounted. [Post-recovery service checks](../screenshots/91-glpi-ca-recovery-detachment-service-validation.webp) — Recovery disk absent from guest; Apache and MariaDB active, Apache syntax OK, local CA-validated HTTPS 200. [Secure authenticated dashboard](../screenshots/92-win11-glpi-post-recovery-secure-dashboard.webp) — Authenticated Super-Admin dashboard shows secure HTTPS after recovery; standalone Windows DNS and port retest not pictured. Recovery checks passed using the staged workflow. On 2026-12-22 the lab operator confirmed that GLPI-RootCA-Recovery-Test.vmdk (not the original CA disk) was attached for recovery, the external backup drive was physically disconnected, and both GLPI01 network adapters were disconnected during recovery. These are operator-confirmed controls, not independently screenshot-verified; the VMware image does not display the backing filename. [Post-recovery Windows DNS and TCP/443 testing](../screenshots/93-win11-glpi-post-recovery-dns-https-connectivity.webp) verifies A record 192.168.168.30 and successful port 443 connectivity; secure browser access is also verified. Independent recovery was completed with the stated operator-confirmed controls. **Online CA signing-key retirement completed on 2026-12-23:** [Retirement preflight](../screenshots/94-glpi-ca-retirement-preflight.webp) — Both CA mappings inactive, 2 GB CA disk absent; CA and server private keys root:root mode 600; Apache points at the separate server certificate and key, specifies TLS 1.2/1.3 and has no literal reference to the old CA key path. [Pre-retirement HTTPS baseline](../screenshots/95-glpi-ca-retirement-https-baseline.webp) — Certificate chain, hostname and server purpose OK; Apache and MariaDB active, syntax OK, CA-validated local HTTPS 200. [Online signing-key retirement](../screenshots/96-glpi-online-ca-signing-key-removal.webp) — Targeted filename search, interactive removal of /root/glpi-lab-ca/ca.key, absence and non-symlink checks PASS; public root certificate, server certificate and server key retained; repeat filename search in specified filesystem directories returned no matches. [Post-restart HTTPS and redirect](../screenshots/97-glpi-post-retirement-https-validation.webp) — Apache restarted with syntax OK, Apache/MariaDB active, certificate verification OK, HTTPS 200, HTTP 301 to canonical HTTPS hostname. [TLS 1.2/1.3 negotiation](../screenshots/98-glpi-post-retirement-tls-negotiation.webp) — TLS 1.2 and TLS 1.3 handshakes succeeded with certificate and hostname verification OK. [Secure session cookie](../screenshots/99-glpi-post-retirement-secure-cookie.webp) — Live response cookie attributes Secure, HttpOnly and SameSite=Lax; cookie value redacted at capture. [Windows DNS and port isolation](../screenshots/100-win11-glpi-post-retirement-port-validation.webp) — GLPI FQDN resolves to 192.168.168.30; TCP/443 succeeds, TCP/3306 fails from WIN11-AD-LAB. [Trusted authenticated dashboard](../screenshots/101-win11-glpi-post-retirement-secure-dashboard.webp) — Edge InPrivate authenticated Super-Admin dashboard reports secure connection without the earlier session warning. [Temporary recovery VMDK removal](../screenshots/102-glpi-ca-temporary-recovery-vmdk-cleanup-redacted.webp) — Temporary staged recovery VMDK explicitly removed and absence check PASS; host profile identifiers redacted. This does not demonstrate secure erasure. This is verified logical removal of the known online key and temporary recovery file, not forensic eradication of historical snapshots, renamed copies or deleted disk blocks. Offline encrypted CA retention and public certificate trust are preserved by design; certificate lifecycle drill completed 2026-12-24, including issued certificate verification, detached vault, successful rollback, corrected Apache restart, live replacement fingerprint and trusted Windows dashboard. UFW subsequently completed; application least-privilege access remains pending. See the [renewal runbook](certificate-renewal-runbook.md).

**Subsequent checkpoint:** UFW hardening completed; preserve the offline CA vault and independent backup. Broader application role hardening remains pending.

Reference: [GLPI installation wizard](https://glpi-install.readthedocs.io/en/latest/install/wizard.html).

Reference: [GLPI Apache configuration](https://glpi-install.readthedocs.io/en/latest/prerequisites.html#apache-configuration).

## Ordered deployment and proof gates

| Stage | Procedure | Required validation | Screenshot |
| --- | --- | --- | --- |
| 1 | Provision Ubuntu Server, patch, record `hostnamectl`, `ip -br addr`, `ip route` | GLPI01 reachable from WIN11-AD-LAB across host-only VMnet | `04-glpi01-network-verification.png` (initial); [static IPv4](../screenshots/10-glpi01-static-network.png); [Windows SSH](../screenshots/15-win11-glpi01-remote-ssh.png) verified; [peer recovery](../screenshots/16-glpi01-peer-connectivity-recovery.png) verified; [package refresh retest](../screenshots/17-glpi01-apt-refresh-retest.png) passed visually |
| 2 | Install Apache, PHP extensions required by the chosen GLPI release, MariaDB | `systemctl is-active apache2 mariadb`; PHP compatibility checks | [Post-reboot health](../screenshots/28-glpi01-application-stack-health.png) verified; [Windows TCP tests](../screenshots/29-win11-glpi01-web-connectivity.webp) and [Apache browser access](../screenshots/30-win11-apache-browser-access.png) verified |
| 3 | Create least-privileged application database account | Local login, schema scope and negative authorization verified | [Inventory](../screenshots/31-glpi-database-account-verification.png) · [Login and denial](../screenshots/32-glpi-database-least-privilege-test.png) · [Grant scope](../screenshots/33-glpi-database-grant-scope.png) |
| 4 | Download *official packaged release* of GLPI; verify compatible versions and published checksum when available | Installer compatibility checks pass | Installation results |
| 5 | Configure Apache DocumentRoot as `/var/www/glpi/public`; grant web-write access only where required | Apache `configtest` passes and Windows browser reaches GLPI | [Super-Admin dashboard](../screenshots/42-glpi-super-admin-dashboard.webp) |
| 6 | Complete initial setup and change/disable any default credentials | Super-Admin UI, disabled accounts, deactivated-account rejection and 447 base tables verified | [Dashboard](../screenshots/42-glpi-super-admin-dashboard.webp) · [Account state](../screenshots/43-glpi-default-accounts-disabled.webp) |
| 7 | Add an AD DNS record matching actual lab domain; configure trusted lab HTTPS | Workstation hostname resolution and certificate validation succeed | Browser address / certificate details |
| 8 | Snapshot / backup application and database with restore plan | Validated service restart and backup procedure | Evidence where meaningful |

**Domain verified:** The earlier roadmap referenced `CORP.local`, but [Project 1 as-built evidence](../../03-Active-Directory/README.md) and [live WINDC01 verification](../screenshots/47-dc01-ad-dns-zone-verification.webp) confirm `corp.example.test`. Use this verified zone for DNS and later LDAP configuration.

Reference: [GLPI official documentation](https://glpi-project.org/documentation/).

## Certificate lifecycle validation — 2026-12-24

**Complete (functional renewal drill):** [Renewal runbook](certificate-renewal-runbook.md) records Steps 1–15 and evidence limits. [Read-only encrypted vault](../screenshots/110-glpi-signing-vault-readonly.png); [issued replacement verified](../screenshots/111b-glpi-issued-certificate-validation.png); [detached signing disk](../screenshots/112b-glpi-signing-disk-detached.webp); [rollback](../screenshots/115a-glpi-certificate-rollback-verified.webp); [stale certificate after missed restart](../screenshots/115b-glpi-redeployment-stale-certificate-troubleshooting.webp); [corrected restart](../screenshots/115b-01-corrected-certificate-redeployment.webp); [live replacement with HTTPS 200](../screenshots/115b-02-live-renewed-certificate-verification.webp); [Windows port tests and redirect](../screenshots/116a-post-renewal-network-validation.webp); [trusted replacement certificate](../screenshots/116c-renewed-certificate-browser-validation.webp); [temporary signing copy removed, original hash unchanged](../screenshots/117-glpi-signing-vmdk-cleanup-redacted.webp). Renewal expiry 2027-12-24. Manual expiration policy remains proposed; no automated alert claimed. UFW subsequently verified (see checkpoint below); application access controls are next.


## Linux firewall hardening — 2026-12-24

**Complete (lab checkpoint):** [UFW execution runbook](ufw-hardening-runbook.md) documents pre-change backup, listener baseline, initial overbroad rules, corrective removal, three active scoped rules and verification limits. [Final policy](../screenshots/125a-glpi-ufw-corrected-policy-persistence.webp) confirms active UFW, low logging, default deny incoming/allow outgoing, startup enabled and IPv6 enabled; SSH is scoped to the authorized workstation and HTTP/HTTPS to the host-only lab subnet. [Windows retest](../screenshots/123c-win11-ufw-corrected-policy-retest.webp) confirms DNS, TCP/22, /80, /443 success, /3306 and /8080 failure and HTTP 301; [SSH](../screenshots/123d-win11-restricted-ssh-validation.webp) and [secure dashboard](../screenshots/126-win11-glpi-post-firewall-secure-dashboard.webp) remain functional. [Earlier firewall block logs](../screenshots/124-glpi-ufw-block-logs-redacted.webp) document denied packets. No reboot, backup restore or separate unauthorized-source SSH test was performed. Next: department groups, user accounts, role-based access and actual ticket workflows.
