# Screenshot evidence — Project 2

**Evidence policy:** Publish only authentic captures of completed exercises. No mock GLPI screenshots, fabricated ticket statuses, or screenshots containing passwords, API keys, private keys, real customer data, or identifying account data. Automatically redact sensitive information before every commit, using permanent opaque masks on a separate copy; strip unnecessary metadata and visually verify the result. Preserve technical proof, and use a sanitized replacement instead of duplicating a checkpoint. See the [portfolio-wide privacy policy](../../README.md#screenshot-privacy-and-publishing-policy).

## Project 2 — captured evidence

| Screenshot | Date | Verified outcome |
| --- | --- | --- |
| [01-glpi01-vm-configuration.png](01-glpi01-vm-configuration.png) | 2026-12-18 | 4 GB memory, 2 vCPUs, 40 GB disk, ISO-backed CD/DVD, NAT and Custom VMnet1. Personal Windows file path redacted. |
| [02-glpi01-os-verification.png](02-glpi01-os-verification.png) | 2026-12-18 | Ubuntu 26.04.1 LTS, hostname and local login; machine identifiers masked. |
| [03-glpi01-resource-verification.png](03-glpi01-resource-verification.png) | 2026-12-18 | Memory, swap, 40 GB virtual disk and root filesystem capacity. |
| [04-glpi01-network-verification.png](04-glpi01-network-verification.png) | 2026-12-18 | Both interfaces up with initial DHCP addresses and NAT default route; unique IPv6 identifiers masked. |
| [05-glpi01-ssh-verification.png](05-glpi01-ssh-verification.png) | 2026-12-18 | SSH service active, service unit disabled and sudo works. |
| [06-glpi01-ssh-socket-validation.png](06-glpi01-ssh-socket-validation.png) | 2026-12-18 | SSH socket active and enabled; port 22 listening on IPv4 and IPv6. |
| [07-glpi01-ssh-systemd-listener.png](07-glpi01-ssh-systemd-listener.png) | 2026-12-18 | Follow-up: active/enabled socket and IPv4/IPv6 port 22 listeners owned by systemd only. |
| [08-glpi01-patch-verification.png](08-glpi01-patch-verification.png) | 2026-12-18 | Repository refresh, no upgradable packages, running kernel, guest boot time and no reboot-required flag. |
| [09-glpi01-static-ip-precheck.png](09-glpi01-static-ip-precheck.png) | 2026-12-18 | Pre-change ping/neighbor check for proposed .30, current DHCP interfaces, route and Netplan state; MAC and IPv6 identifiers masked. |
| [10-glpi01-static-network.png](10-glpi01-static-network.png) | 2026-12-18 | Hostname, ens34 static 192.168.168.30/24, ens33 DHCP and preserved NAT default route; IPv6 identifiers masked. |
| [11-glpi01-internal-reachability.png](11-glpi01-internal-reachability.png) | 2026-12-19 | Internal peer probes failed with Destination Host Unreachable; boot timestamp recorded. |
| [12-glpi01-internet-dns.png](12-glpi01-internet-dns.png) | 2026-12-19 | Outbound external ICMP and DNS resolution passed. |
| [13-glpi01-https-response.png](13-glpi01-https-response.png) | 2026-12-19 | HTTPS request returned 403; transport response observed, resource denied. |
| [14-win11-glpi01-tcp-connectivity.png](14-win11-glpi01-tcp-connectivity.png) | 2026-12-19 | Windows ICMP and TCP/22 passed; IPv6 identifier masked. |
| [15-win11-glpi01-remote-ssh.png](15-win11-glpi01-remote-ssh.png) | 2026-12-19 | Successful remote SSH authentication, hostname, username and static address; fingerprint and IPv6 identifiers masked. |
| [16-glpi01-peer-connectivity-recovery.png](16-glpi01-peer-connectivity-recovery.png) | 2026-12-19 | DC01/Wazuh reachability restored after power-on; SSH public fingerprint comparison; APT timeout remains; fingerprint masked. |
| [17-glpi01-apt-refresh-retest.png](17-glpi01-apt-refresh-retest.png) | 2026-12-19 | Retest: all four repositories returned Hit; all packages up to date; no visible timeout or error. |
| [18-glpi01-package-candidates.png](18-glpi01-package-candidates.png) | 2026-12-19 | Apache 2.4.66, PHP 8.5 metapackage and MariaDB 11.8.6 candidates; all three not yet installed. |
| [19-glpi01-apache-verification.png](19-glpi01-apache-verification.png) | 2026-12-19 | Apache active/enabled, syntax OK with ServerName warning, TCP/80 listener and local HTTP 200. |
| [20-glpi01-php-modules.png](20-glpi01-php-modules.png) | 2026-12-19 | Partial PHP extension listing; relevant installed modules visible, XML extensions not shown and version not captured. |
| [21-glpi01-php-runtime-test.png](21-glpi01-php-runtime-test.png) | 2026-12-19 | PHP runtime OK via Apache; temporary test file removal command returned without visible errors. |
| [22-glpi01-apache-syntax-retest.png](22-glpi01-apache-syntax-retest.png) | 2026-12-19 | Apache configtest Syntax OK with no previous ServerName warning. |
| [23-glpi01-php-dependency-verification.png](23-glpi01-php-dependency-verification.png) | 2026-12-19 | PHP 8.5.4, bcmath, DOM, XML extensions and Apache PHP/rewrite modules verified. |
| [24-glpi01-mariadb-service-and-sql.png](24-glpi01-mariadb-service-and-sql.png) | 2026-12-19 | MariaDB 11.8.6 installed, active/enabled; local SQL session and system schemas; mistyped query documented. |
| [25-glpi01-mariadb-loopback-listener.png](25-glpi01-mariadb-loopback-listener.png) | 2026-12-19 | MariaDB listening on 127.0.0.1:3306 only. |
| [26-glpi01-mariadb-sql-retest.png](26-glpi01-mariadb-sql-retest.png) | 2026-12-19 | Corrected SELECT VERSION() and SHOW DATABASES both succeeded; no test database listed. |
| [27-glpi01-mariadb-hardening-verification.png](27-glpi01-mariadb-hardening-verification.png) | 2026-12-19 | MariaDB account inventory, absence of anonymous/remote root accounts and test schema, and loopback binding verified. |
| [28-glpi01-application-stack-health.png](28-glpi01-application-stack-health.png) | 2026-12-19 | Post-reboot stack validation: enabled and active services, PHP 8.5.4, clean Apache syntax, HTTP 200, responsive MariaDB and loopback binding. |
| [29-win11-glpi01-web-connectivity.webp](29-win11-glpi01-web-connectivity.webp) | 2026-12-19 | Windows ping and TCP 80 succeed; TCP 3306 fails as intended. |
| [30-win11-apache-browser-access.png](30-win11-apache-browser-access.png) | 2026-12-19 | Apache default page loads from GLPI01 in Microsoft Edge over the lab network. |
| [31-glpi-database-account-verification.png](31-glpi-database-account-verification.png) | 2026-12-19 | Four local accounts; glpi schema utf8mb4 / utf8mb4_unicode_ci. |
| [32-glpi-database-least-privilege-test.png](32-glpi-database-least-privilege-test.png) | 2026-12-19 | Application account authenticated; empty schema; system table SELECT denied as intended. |
| [33-glpi-database-grant-scope.png](33-glpi-database-grant-scope.png) | 2026-12-19 | 20 schema privileges restricted to glpi, none grantable; global USAGE only. |
| [34-glpi-download-404.webp](34-glpi-download-404.webp) | 2026-12-20 | Initial release URL returned HTTP 404; DNS and connection succeeded, archive absent; issue subsequently resolved by verified archive and checksum. |
| [35-glpi-download-integrity-verification.webp](35-glpi-download-integrity-verification.webp) | 2026-12-20 | GLPI 12.0.3 archive present (111M); SHA-256 matches published digest; checksum OK via SSH. |
| [36-glpi-application-files-verification.webp](36-glpi-application-files-verification.webp) | 2026-12-20 | Extracted GLPI application directory; root-owned public entrypoint, www-data-owned config and files. |
| [37-glpi-apache-vhost-verification.webp](37-glpi-apache-vhost-verification.webp) | 2026-12-20 | Cookie-free Apache syntax, vhost root and allowlist, active service and HTTP 200. |
| [38-win11-glpi-setup-page.webp](38-win11-glpi-setup-page.webp) | 2026-12-20 | GLPI setup landing page rendered in Windows Edge at the lab server IP; database setup pending. |
| [39-glpi-installer-prerequisites.webp](39-glpi-installer-prerequisites.webp) | 2026-12-22 | Installer Step 0: visible PHP and core extension requirements pass. |
| [40-glpi-installer-security-and-marketplace-checks.webp](40-glpi-installer-security-and-marketplace-checks.webp) | 2026-12-22 | Encryption, required directories, session security pass; optional Marketplace write warning retained. |
| [41-glpi-database-initialization.webp](41-glpi-database-initialization.webp) | 2026-12-22 | GLPI database setup reached 100%; schema, initial data/forms/rules, security keys and configuration initialized. |
| [42-glpi-super-admin-dashboard.webp](42-glpi-super-admin-dashboard.webp) | 2026-12-22 | Super-Admin dashboard accessible on Windows through loopback forward; dashboard explicitly shows demonstration data, not actual lab activity. |
| [43-glpi-default-accounts-disabled.webp](43-glpi-default-accounts-disabled.webp) | 2026-12-22 | Four default interactive accounts inactive; named admin and system user active; surname redacted. |
| [44-glpi-dashboard-non-demo.webp](44-glpi-dashboard-non-demo.webp) | 2026-12-22 | Demo banner absent, visible asset and ticket counters zero, Super-Admin interface. |
| [45-glpi-disabled-account-login-denied.webp](45-glpi-disabled-account-login-denied.webp) | 2026-12-22 | Isolated login test returned explicit deactivated/removed account rejection; submitted account name not shown. |
| [46-glpi-database-table-count.webp](46-glpi-database-table-count.webp) | 2026-12-22 | Read-only information_schema query confirmed 447 base tables in glpi. |
| [47-dc01-ad-dns-zone-verification.webp](47-dc01-ad-dns-zone-verification.webp) | 2026-12-22 | Live AD root corp.example.test, NetBIOS CORP, forward zones and DC01 Ethernet0 192.168.168.20/24 verified; client preflight and record creation pending. |
| [48-win11-ad-dns-resolution.webp](48-win11-ad-dns-resolution.webp) | 2026-12-22 | Ethernet0 DNS resolver 192.168.168.20, successful corp.example.test SOA and DC01 A answer; TCP/80 retest from 192.168.168.131 succeeded (True); complete capture supersedes clipped image. |
| [49-dc01-glpi-dns-a-record.webp](49-dc01-glpi-dns-a-record.webp) | 2026-12-22 | DNS server query confirms glpi A record in corp.example.test points to 192.168.168.30, one-hour TTL; client resolution pending. |
| [50-win11-glpi-fqdn-connectivity.webp](50-win11-glpi-fqdn-connectivity.webp) | 2026-12-22 | DNS cache flushed, FQDN resolves to 192.168.168.30, four ICMP replies zero loss and TCP/80 succeeds. |
| [51-win11-glpi-fqdn-login-page.webp](51-win11-glpi-fqdn-login-page.webp) | 2026-12-22 | GLPI login page renders by FQDN over HTTP with Not secure indicator and blank credentials; TLS pending. |
| [52-dc01-adcs-role-check.webp](52-dc01-adcs-role-check.webp) | 2026-12-22 | Certification Authority role Available (not installed) on WINDC01. |
| [53-glpi01-tls-preflight.png](53-glpi01-tls-preflight.png) | 2026-12-22 | OpenSSL 3.5.5, clock synchronized, active NTP, Apache syntax OK and TCP/80 only; no TLS listener. |
| [54a-glpi-ca-generation-troubleshooting.png](54a-glpi-ca-generation-troubleshooting.png) | 2026-12-22 | Encrypted RSA key creation, interrupted passphrase prompt and invalid certificate request option; documented recovery. |
| [54-glpi-root-ca-verification.webp](54-glpi-root-ca-verification.webp) | 2026-12-22 | Corrected root CA issuance, subject/issuer, validity, critical constraints, signing usage, fingerprint and key file mode 600 verified. |
| [55a-glpi-server-csr-troubleshooting.png](55a-glpi-server-csr-troubleshooting.png) | 2026-12-22 | Root self-signature OK; server key generation corrected; incorrect CSR option caused missing file. |
| [55-glpi-server-certificate-verification.webp](55-glpi-server-certificate-verification.webp) | 2026-12-22 | Signed server certificate metadata, DNS SAN, server purpose, chain/hostname verification and root-only key permissions. |
| [56-glpi-apache-https-verification.webp](56-glpi-apache-https-verification.webp) | 2026-12-22 | Apache active after restart, HTTPS virtual host, TCP/80 and /443 listeners, certificate-validated local HTTPS 200. |
| [57-win11-glpi-https-connectivity.webp](57-win11-glpi-https-connectivity.webp) | 2026-12-22 | Windows FQDN resolves to GLPI01 and TCP/443 succeeds; client certificate trust not yet tested. |
| [58-glpi-ca-public-export.webp](58-glpi-ca-public-export.webp) | 2026-12-22 | Public root CA exported as DER and SHA-256 fingerprint displayed. |
| [59-win11-glpi-ca-trust.webp](59-win11-glpi-ca-trust.webp) | 2026-12-22 | Matching SHA-256 hash, LocalMachine Root import and HasPrivateKey=False. |
| [60-win11-glpi-trusted-login.webp](60-win11-glpi-trusted-login.webp) | 2026-12-22 | Edge confirms secure connection to GLPI HTTPS login page. |
| [61-win11-glpi-trusted-dashboard.webp](61-win11-glpi-trusted-dashboard.webp) | 2026-12-22 | Secure authenticated Super-Admin dashboard; remaining PHP secure-cookie warning visible. |
| [62-glpi-http-redirect-verification.webp](62-glpi-http-redirect-verification.webp) | 2026-12-22 | Syntax OK, Apache active, HTTP 301 to canonical HTTPS and CA-validated HTTPS 200. |
| [63-win11-glpi-http-redirect.webp](63-win11-glpi-http-redirect.webp) | 2026-12-22 | Windows curl.exe HTTP 301 to canonical HTTPS. |
| [64-win11-glpi-redirect-browser.webp](64-win11-glpi-redirect-browser.webp) | 2026-12-22 | Secure GLPI HTTPS login page at redirect checkpoint. |
| [65-glpi-php-session-security.webp](65-glpi-php-session-security.webp) | 2026-12-22 | Apache PHP module, INI settings, syntax OK, active service and live redacted Secure/HttpOnly/SameSite=Lax cookie attributes. |
| [66-win11-glpi-session-warning-resolved.webp](66-win11-glpi-session-warning-resolved.webp) | 2026-12-22 | InPrivate authenticated HTTPS Super-Admin dashboard; prior PHP secure-cookie warning absent. |
| [67-glpi-tls-policy-and-negotiation.webp](67-glpi-tls-policy-and-negotiation.webp) | 2026-12-22 | TLS policy, public document root, lab allowlist and successful TLS 1.2/1.3 certificate-verified negotiations. |
| [68-glpi-legacy-tls-and-listeners.webp](68-glpi-legacy-tls-and-listeners.webp) | 2026-12-22 | Legacy TLS client attempts fail locally; services active and MariaDB listener restricted to loopback. |
| [69-win11-glpi-final-port-validation.webp](69-win11-glpi-final-port-validation.webp) | 2026-12-22 | Windows TCP/443 succeeds; TCP/3306 fails as intended from the lab workstation. |
| [70-glpi-rootca-disk-configuration-redacted.webp](70-glpi-rootca-disk-configuration-redacted.webp) | 2026-12-22 | Dedicated 2 GB SCSI persistent single-file VMDK; host profile paths redacted. |
| [71-glpi-rootca-disk-identification.webp](71-glpi-rootca-disk-identification.webp) | 2026-12-22 | Linux identifies separate unmounted 2 GB disk, distinct from system disk; encryption pending. |
| [72-glpi-rootca-luks-vault-verification.webp](72-glpi-rootca-luks-vault-verification.webp) | 2026-12-22 | Active LUKS2 mapping on /dev/sdb; ext4 mounted, root-only mode 700 and free capacity verified; CA backup pending. |
| [73-glpi-rootca-backup-integrity.webp](73-glpi-rootca-backup-integrity.webp) | 2026-12-22 | Root-owned backup, mode 700 directory and mode 600 private key; matching contents and CA certificate fingerprints. |
| [74-glpi-rootca-vault-locked.webp](74-glpi-rootca-vault-locked.webp) | 2026-12-22 | LUKS mapping inactive; disk unmounted; repeat unmount/close already inactive. |
| [75a-glpi-rootca-recovery-key-check-troubleshooting.webp](75a-glpi-rootca-recovery-key-check-troubleshooting.webp) | 2026-12-22 | Read-only recovery and valid private key; public-key extraction passphrase-input error and empty hash; retry required. |
| [75-glpi-rootca-recovery-verification.webp](75-glpi-rootca-recovery-verification.webp) | 2026-12-22 | Recovered root CA self-signature and issued server certificate chain, server purpose and hostname verification OK. |
| [76-glpi-rootca-vault-relocked.webp](76-glpi-rootca-vault-relocked.webp) | 2026-12-22 | Vault unmounted and mapping inactive following recovery. |
| [77-glpi-rootca-key-certificate-match.webp](77-glpi-rootca-key-certificate-match.webp) | 2026-12-22 | Corrected public-key extraction, matching SHA-256 digests and byte-for-byte comparison PASS; final relock after retry pending. |
| [77a-glpi-rootca-final-relock-verification.webp](77a-glpi-rootca-final-relock-verification.webp) | 2026-12-22 | Final relock verified after key-match retry; mapping inactive, CA disk attached but unmounted, OS disk intact. |
| [80a-glpi-rootca-vmware-detachment-redacted.webp](80a-glpi-rootca-vmware-detachment-redacted.webp) | 2026-12-22 | VMware configuration shows only the 40 GB OS disk; Windows host path redacted. Guest verification remains pending due to conflicting evidence. |
| [81a-glpi-service-verification-ca-disk-present.webp](81a-glpi-service-verification-ca-disk-present.webp) | 2026-12-22 | Guest still lists unmounted 2 GB crypto_LUKS disk; Apache and MariaDB active, syntax OK, CA-validated local HTTPS 200. |
| [82a-win11-glpi-dns-failure.webp](82a-win11-glpi-dns-failure.webp) | 2026-12-22 | Windows browser DNS/connectivity failure while testing GLPI; cause not independently confirmed. |
| [82b-win11-glpi-secure-dashboard-recovered.webp](82b-win11-glpi-secure-dashboard-recovered.webp) | 2026-12-22 | Secure authenticated dashboard recovered; DC01 appears powered on, but DNS root cause not independently verified. |
| [83-glpi-ca-disk-detached-and-dns-https-retest.webp](83-glpi-ca-disk-detached-and-dns-https-retest.webp) | 2026-12-22 | Final guest disk listing confirms 2 GB CA disk no longer attached; Windows DNS A record resolves to 192.168.168.30 and TCP/443 succeeds. |
| [84-glpi-rootca-independent-backup-integrity-redacted.png](84-glpi-rootca-independent-backup-integrity-redacted.png) | 2026-12-22 | VMDK copy confirmed present; matching SHA-256 digests, 86,179,840-byte file lengths and PASS result. Host profile identifier redacted; destination drive identity, physical removal and recovery from backup not shown. |
| [85-glpi-ca-recovery-copy-integrity-redacted.webp](85-glpi-ca-recovery-copy-integrity-redacted.webp) | 2026-12-22 | Recovery copy created from backup variable; matching SHA-256 and PASS; E: NTFS, DriveType 3, which does not establish physical USB attachment. |
| [86-glpi-ca-recovery-disk-attachment-redacted.webp](86-glpi-ca-recovery-disk-attachment-redacted.webp) | 2026-12-22 | VMware shows secondary 2 GB SCSI disk and 40 GB OS disk; memory is selected so backing VMDK filename is not visible. Host path redacted. |
| [87-glpi-ca-recovery-readonly-mount.png](87-glpi-ca-recovery-readonly-mount.png) | 2026-12-22 | LUKS2 mapping active read-only; ext4 mounted ro,noload (reported norecovery). |
| [88-glpi-ca-recovery-file-permissions.webp](88-glpi-ca-recovery-file-permissions.webp) | 2026-12-22 | Recovered CA certificate, encrypted private key, extension and CSR files present; CA directory 700 and private key 600. |
| [89-glpi-ca-recovery-cryptographic-validation.png](89-glpi-ca-recovery-cryptographic-validation.png) | 2026-12-22 | Recovered private key valid, root self-signature OK, CA fingerprints and public key hashes match, byte comparison PASS, server chain/purpose/hostname OK after correcting mistyped open command. |
| [90-glpi-ca-recovery-cleanup-and-relock.png](90-glpi-ca-recovery-cleanup-and-relock.png) | 2026-12-22 | Temporary public components for this test removed; LUKS mapping inactive and disk unmounted. |
| [91-glpi-ca-recovery-detachment-service-validation.webp](91-glpi-ca-recovery-detachment-service-validation.webp) | 2026-12-22 | Recovery disk absent from guest; Apache and MariaDB active, Apache syntax OK, local CA-validated HTTPS 200. |
| [92-win11-glpi-post-recovery-secure-dashboard.webp](92-win11-glpi-post-recovery-secure-dashboard.webp) | 2026-12-22 | Authenticated Super-Admin dashboard shows secure HTTPS after recovery; standalone Windows DNS and port retest not pictured. |
| [93-win11-glpi-post-recovery-dns-https-connectivity.webp](93-win11-glpi-post-recovery-dns-https-connectivity.webp) | 2026-12-22 | Post-recovery DNS A record resolves to 192.168.168.30 and Windows TCP/443 test succeeds. |
| [94-glpi-ca-retirement-preflight.webp](94-glpi-ca-retirement-preflight.webp) | 2026-12-23 | Both CA mappings inactive, 2 GB CA disk absent; CA and server private keys root:root mode 600; Apache points at the separate server certificate and key, specifies TLS 1.2/1.3 and has no literal reference to the old CA key path. |
| [95-glpi-ca-retirement-https-baseline.webp](95-glpi-ca-retirement-https-baseline.webp) | 2026-12-23 | Certificate chain, hostname and server purpose OK; Apache and MariaDB active, syntax OK, CA-validated local HTTPS 200. |
| [96-glpi-online-ca-signing-key-removal.webp](96-glpi-online-ca-signing-key-removal.webp) | 2026-12-23 | Targeted filename search, interactive removal of /root/glpi-lab-ca/ca.key, absence and non-symlink checks PASS; public root certificate, server certificate and server key retained; repeat filename search in specified filesystem directories returned no matches. |
| [97-glpi-post-retirement-https-validation.webp](97-glpi-post-retirement-https-validation.webp) | 2026-12-23 | Apache restarted with syntax OK, Apache/MariaDB active, certificate verification OK, HTTPS 200, HTTP 301 to canonical HTTPS hostname. |
| [98-glpi-post-retirement-tls-negotiation.webp](98-glpi-post-retirement-tls-negotiation.webp) | 2026-12-23 | TLS 1.2 and TLS 1.3 handshakes succeeded with certificate and hostname verification OK. |
| [99-glpi-post-retirement-secure-cookie.webp](99-glpi-post-retirement-secure-cookie.webp) | 2026-12-23 | Live response cookie attributes Secure, HttpOnly and SameSite=Lax; cookie value redacted at capture. |
| [100-win11-glpi-post-retirement-port-validation.webp](100-win11-glpi-post-retirement-port-validation.webp) | 2026-12-23 | GLPI FQDN resolves to 192.168.168.30; TCP/443 succeeds, TCP/3306 fails from WIN11-AD-LAB. |
| [101-win11-glpi-post-retirement-secure-dashboard.webp](101-win11-glpi-post-retirement-secure-dashboard.webp) | 2026-12-23 | Edge InPrivate authenticated Super-Admin dashboard reports secure connection without the earlier session warning. |
| [102-glpi-ca-temporary-recovery-vmdk-cleanup-redacted.webp](102-glpi-ca-temporary-recovery-vmdk-cleanup-redacted.webp) | 2026-12-23 | Temporary staged recovery VMDK explicitly removed and absence check PASS; host profile identifiers redacted. This does not demonstrate secure erasure. |
| [103-glpi-existing-certificate-inventory.webp](103-glpi-existing-certificate-inventory.webp) | 2026-12-24 | GLPI01 UTC clock synchronized, NTP active; original server certificate issued by GLPI Homelab Root CA, expires 2027-12-22; serial, SHA-256 fingerprint, SAN, serverAuth and CA:FALSE shown. |
| [104-glpi-certificate-expiration-monitoring.webp](104-glpi-certificate-expiration-monitoring.webp) | 2026-12-24 | 30-day and 90-day server certificate checks pass; root CA expires 2031-12-21 and passes the 366-day validity check. |
| [105-glpi-certificate-rollback-backup.webp](105-glpi-certificate-rollback-backup.webp) | 2026-12-24 | Original certificate and server private key backed up and byte comparisons PASS; Apache SSL configuration copied; root-owned working/rollback directories mode 700 and backed-up key mode 600. |
| [106-glpi-new-server-key-and-csr.webp](106-glpi-new-server-key-and-csr.webp) | 2026-12-24 | New RSA 3072-bit server key generated, mode 600 set, private-key validity and CSR self-signature verification succeed; subject glpi.corp.example.test. |
| [106a-glpi-csr-san-verification.webp](106a-glpi-csr-san-verification.webp) | 2026-12-24 | CSR requested SAN DNS:glpi.corp.example.test and SHA256-with-RSA signature algorithm shown; visible values are public CSR material, not the private key. |
| [107-glpi-key-rotation-and-renewal-extensions.webp](107-glpi-key-rotation-and-renewal-extensions.webp) | 2026-12-24 | Different SHA-256 public-key hashes establish key rotation; extension policy includes CA:FALSE, digitalSignature/keyEncipherment, serverAuth, DNS SAN, SKI and AKI. |
| [108a-glpi-signing-copy-path-precheck-redacted.webp](108a-glpi-signing-copy-path-precheck-redacted.webp) | 2026-12-24 | Original detached CA VMDK path verified; staging directory exists and signing destination does not yet exist. Windows profile identifier redacted. |
| [108-glpi-signing-copy-integrity-redacted.webp](108-glpi-signing-copy-integrity-redacted.webp) | 2026-12-24 | Temporary signing-copy VMDK exists; original and copy SHA-256 hashes match and explicit PASS appears. Windows profile identifier redacted. |
| [109a-glpi-signing-nat-disconnected-redacted.webp](109a-glpi-signing-nat-disconnected-redacted.webp) | 2026-12-24 | VMware NAT adapter disconnected and connect-at-power-on unchecked; host path redacted. |
| [109b-glpi-signing-hostonly-disconnected-redacted.webp](109b-glpi-signing-hostonly-disconnected-redacted.webp) | 2026-12-24 | VMware VMnet1 host-only adapter disconnected and connect-at-power-on unchecked; host path redacted. |
| [109c-glpi-signing-disk-attached-redacted.webp](109c-glpi-signing-disk-attached-redacted.webp) | 2026-12-24 | Separate 2 GB thin single-file signing-test disk attached; host profile and CD/DVD path redacted. |
| [109d-glpi-signing-guest-network-isolation-redacted.webp](109d-glpi-signing-guest-network-isolation-redacted.webp) | 2026-12-24 | Both guest NICs down/no carrier, only loopback addresses and empty IPv4/IPv6 route output; MAC addresses redacted. |
| [110-glpi-signing-vault-readonly.png](110-glpi-signing-vault-readonly.png) | 2026-12-24 | LUKS2 mapping read-only; ext4 mounted ro,norecovery; CA directory mode 700 and key mode 600. |
| [111a-glpi-signing-ca-identity-and-csr.png](111a-glpi-signing-ca-identity-and-csr.png) | 2026-12-24 | Root fingerprints match, CA self-signature validates, CSR self-signature OK and fresh random serial recorded. |
| [111b-glpi-issued-certificate-validation.png](111b-glpi-issued-certificate-validation.png) | 2026-12-24 | Replacement chain, TLS server purpose, hostname, SAN, CA:FALSE and matching new server public-key hashes verified. |
| [112a-glpi-signing-vault-relocked.png](112a-glpi-signing-vault-relocked.png) | 2026-12-24 | Unmount and LUKS close verified; known online root CA key absent and not a symlink. |
| [112b-glpi-signing-disk-detached.webp](112b-glpi-signing-disk-detached.webp) | 2026-12-24 | After detachment, separate disk absent, mapping inactive and known online CA signing key path remains absent. |
| [113-glpi-renewed-certificate-initial-deployment.webp](113-glpi-renewed-certificate-initial-deployment.webp) | 2026-12-24 | Replacement pair installed with 644/600 permissions; Apache configtest OK, restart, Apache and MariaDB active. |
| [114a-glpi-live-original-vs-replacement.webp](114a-glpi-live-original-vs-replacement.webp) | 2026-12-24 | Original and replacement fingerprint comparison; live Apache initially serves replacement. |
| [114b-glpi-renewed-https-tls-protocols.webp](114b-glpi-renewed-https-tls-protocols.webp) | 2026-12-24 | CA-validated HTTP 200 via HTTPS and successful TLS 1.2/1.3 handshakes with hostname verification. |
| [115a-glpi-certificate-rollback-verified.webp](115a-glpi-certificate-rollback-verified.webp) | 2026-12-24 | Original pair restored and Apache restarted; original live fingerprint and HTTPS 200 verified. |
| [115b-glpi-redeployment-stale-certificate-troubleshooting.webp](115b-glpi-redeployment-stale-certificate-troubleshooting.webp) | 2026-12-24 | Failed final redeployment: replacement files installed but restart omitted; live certificate remains original despite HTTPS 200. |
| [115b-01-corrected-certificate-redeployment.webp](115b-01-corrected-certificate-redeployment.webp) | 2026-12-24 | Replacement pair byte comparisons PASS, configtest and Apache restart performed, both services active, expected replacement fingerprint shown. |
| [115b-02-live-renewed-certificate-verification.webp](115b-02-live-renewed-certificate-verification.webp) | 2026-12-24 | After corrective restart, live replacement serial and SHA-256 fingerprint match; CA-validated HTTPS returns 200. |
| [116a-post-renewal-network-validation.webp](116a-post-renewal-network-validation.webp) | 2026-12-24 | Windows DNS resolves GLPI01; TCP/443 succeeds, TCP/3306 fails, HTTP 301 redirects to HTTPS. |
| [116b-post-renewal-secure-dashboard.webp](116b-post-renewal-secure-dashboard.webp) | 2026-12-24 | Authenticated Edge InPrivate GLPI dashboard shows secure connection after corrected renewal. |
| [116c-renewed-certificate-browser-validation.webp](116c-renewed-certificate-browser-validation.webp) | 2026-12-24 | Windows certificate viewer shows same root issuer, Dec 24 2026–2027 validity and matching replacement certificate and public-key fingerprints. |
| [117-glpi-signing-vmdk-cleanup-redacted.webp](117-glpi-signing-vmdk-cleanup-redacted.webp) | 2026-12-24 | Temporary signing VMDK explicitly deleted; original VMDK present and SHA-256 unchanged from precheck; host profile identifiers redacted. |
| [118a-win11-ufw-admin-source-baseline.webp](118a-win11-ufw-admin-source-baseline.webp) | 2026-12-24 | Windows source IP, AD DNS, GLPI A record and pre-change TCP/22 reachability; guest hostname masked. |
| [118b-glpi-ufw-network-baseline.webp](118b-glpi-ufw-network-baseline.webp) | 2026-12-24 | GLPI01 lab/NAT interfaces, routing and route to authorized admin; IPv6 interface identifiers masked. |
| [119-glpi-ufw-listener-service-baseline.webp](119-glpi-ufw-listener-service-baseline.webp) | 2026-12-24 | Listener inventory, Apache/MariaDB active, syntax OK and trusted local HTTPS 200. |
| [120-glpi-ufw-inactive-baseline.webp](120-glpi-ufw-inactive-baseline.webp) | 2026-12-24 | UFW 0.36.2 installed but inactive; no user rules; IPv4 and IPv6 filter defaults ACCEPT. |
| [121-glpi-ufw-prechange-backup.webp](121-glpi-ufw-prechange-backup.webp) | 2026-12-24 | IPv6 enabled; root-only UFW configuration archive created and contents listed. |
| [122-glpi-ufw-default-policy.webp](122-glpi-ufw-default-policy.webp) | 2026-12-24 | Default deny incoming/routed, allow outgoing, low logging configured. |
| [122b-glpi-ufw-rule-staging-troubleshooting.webp](122b-glpi-ufw-rule-staging-troubleshooting.webp) | 2026-12-24 | Three correct scoped rules staged, followed by accidental broad IPv4/IPv6 rules. |
| [122c-glpi-ufw-initial-overbroad-policy.webp](122c-glpi-ufw-initial-overbroad-policy.webp) | 2026-12-24 | Initial active firewall had nine rules including six unrestricted entries; not final policy. |
| [124-glpi-ufw-block-logs-redacted.webp](124-glpi-ufw-block-logs-redacted.webp) | 2026-12-24 | Kernel UFW BLOCK records target TCP/3306 and 8080 from the workstation; MAC values masked. |
| [124a-glpi-ufw-service-health.webp](124a-glpi-ufw-service-health.webp) | 2026-12-24 | After initial activation: Apache/MariaDB active, Apache syntax OK, MariaDB loopback and trusted local HTTPS 200. |
| [122d-glpi-ufw-temporary-disable-redacted.webp](122d-glpi-ufw-temporary-disable-redacted.webp) | 2026-12-24 | Temporary disable during remediation; prior nine rules and routes shown; IPv6 interface identifiers masked. |
| [122a-glpi-ufw-overly-permissive-rule-remediation.webp](122a-glpi-ufw-overly-permissive-rule-remediation.webp) | 2026-12-24 | Explicit deletion of broad 22, 443 and Apache Full rules in IPv4/IPv6; three scoped rules remain. |
| [125a-glpi-ufw-corrected-policy-persistence.webp](125a-glpi-ufw-corrected-policy-persistence.webp) | 2026-12-24 | UFW active/reloaded with exactly three scoped rules, default deny incoming, logging low, startup enabled and IPv6 yes. |
| [123c-win11-ufw-corrected-policy-retest.webp](123c-win11-ufw-corrected-policy-retest.webp) | 2026-12-24 | Post-remediation DNS, TCP 22/80/443 true, 3306/8080 false, HTTP 301 to canonical HTTPS. |
| [123d-win11-restricted-ssh-validation.webp](123d-win11-restricted-ssh-validation.webp) | 2026-12-24 | Authenticated labadmin SSH session with source .131 and destination .30:22; active restricted rules. |
| [126-win11-glpi-post-firewall-secure-dashboard.webp](126-win11-glpi-post-firewall-secure-dashboard.webp) | 2026-12-24 | Edge InPrivate authenticated Super-Admin dashboard shows secure HTTPS after correction. |
| [128-glpi-department-group-settings.webp](128-glpi-department-group-settings.webp) | 2026-12-25 | HR group: requesters and users enabled; assignment, observer, task and other shown flags disabled. |
| [130-glpi-seven-group-inventory.png](130-glpi-seven-group-inventory.png) | 2026-12-25 | Four departmental and three technical groups with descriptions. |
| [132-glpi-self-service-permissions.webp](132-glpi-self-service-permissions.webp) | 2026-12-25 | Self-Service own ticket visibility and creation enabled; group-ticket visibility disabled. |
| [133-glpi-technician-ticket-permissions.png](133-glpi-technician-ticket-permissions.png) | 2026-12-25 | Technician ticket creation/update and own/group/all-ticket visibility enabled; assignment, delete, purge and priority change not selected. |
| [133a-glpi-technician-administration-permissions.webp](133a-glpi-technician-administration-permissions.webp) | 2026-12-25 | Users read-only, groups read-only, entities read and read notes; profiles and system logs unchecked. |
| [134-glpi-employee01-self-service-authorization.webp](134-glpi-employee01-self-service-authorization.webp) | 2026-12-25 | Employee01 has one Root Entity Self-Service authorization. |
| [136-glpi-helpdesk01-technician-authorization.webp](136-glpi-helpdesk01-technician-authorization.webp) | 2026-12-25 | Helpdesk01 has one Root Entity Technician authorization. |
| [137-glpi-infrastructure01-technician-authorization.webp](137-glpi-infrastructure01-technician-authorization.webp) | 2026-12-25 | Infrastructure01 has one Root Entity Technician authorization. |
| [138-glpi-security01-technician-authorization.webp](138-glpi-security01-technician-authorization.webp) | 2026-12-25 | Security01 has one Root Entity Technician authorization. |
| [139-glpi-fictional-account-inventory-redacted.webp](139-glpi-fictional-account-inventory-redacted.webp) | 2026-12-25 | Ten employee and three technical accounts active; administrator surname masked. |
| [140a-glpi-hr-members.webp](140a-glpi-hr-members.webp) | 2026-12-25 | HR: employee03 and employee04 active. |
| [140b-glpi-finance-members.webp](140b-glpi-finance-members.webp) | 2026-12-25 | Finance: employee01 and employee02 active. |
| [140c-glpi-sales-members.webp](140c-glpi-sales-members.webp) | 2026-12-25 | Sales: employee05, employee06 and employee07 active. |
| [140d-glpi-operations-members.webp](140d-glpi-operations-members.webp) | 2026-12-25 | Operations: employee08, employee09 and employee10 active. |
| [140e-glpi-l1-service-desk-members.webp](140e-glpi-l1-service-desk-members.webp) | 2026-12-25 | L1 group: Help Desk Technician active. |
| [140f-glpi-l2-infrastructure-members.png](140f-glpi-l2-infrastructure-members.png) | 2026-12-25 | L2 group: Infrastructure Technician active. |
| [140g-glpi-security-members.webp](140g-glpi-security-members.webp) | 2026-12-25 | Security group: Security Analyst active. |
| [142-glpi-self-service-administration-denied.webp](142-glpi-self-service-administration-denied.webp) | 2026-12-25 | Self-Service direct access to user administration denied. |
| [144a-glpi-technician-user-record-read.webp](144a-glpi-technician-user-record-read.webp) | 2026-12-25 | Help Desk Technician can open employee01 record; configuration, not a save attempt, establishes read-only permission. |
| [144b-glpi-technician-profile-access-denied.webp](144b-glpi-technician-profile-access-denied.webp) | 2026-12-25 | Technician direct access to profile ID 6 denied. |
| [145-glpi-infrastructure-technician-login.png](145-glpi-infrastructure-technician-login.png) | 2026-12-25 | Infrastructure technician authenticated dashboard, IT avatar. |
| [146a-glpi-security-login-error.png](146a-glpi-security-login-error.png) | 2026-12-25 | Generic unexpected error during security account login. |
| [146b-glpi-security-login-php-diagnosis.webp](146b-glpi-security-login-php-diagnosis.webp) | 2026-12-25 | PHP log shows null password hash TypeError in database authentication; earlier invalid profile-ID exceptions are distinct. |
| [146-glpi-security-technician-login-recovered.png](146-glpi-security-technician-login-recovered.png) | 2026-12-25 | Security technician authenticated dashboard after operator-reported password reset (SA avatar). |
| [147-glpi-requester-own-test-ticket.png](147-glpi-requester-own-test-ticket.png) | 2026-12-25 | Employee01 created and can view RBAC-TEST-01, GLPI ticket ID 2. |
| [148b-glpi-peer-requester-ticket-access-denied.webp](148b-glpi-peer-requester-ticket-access-denied.webp) | 2026-12-25 | Employee02 identity visible; direct access to the same ticket ID denied. |
| [149a-glpi-test-ticket-assignment-redacted.webp](149a-glpi-test-ticket-assignment-redacted.webp) | 2026-12-25 | Super-Admin ticket actors show requester and assigned L1 group and Help Desk Technician; administrator name masked. |
| [149b-glpi-technician-assigned-ticket-queue.webp](149b-glpi-technician-assigned-ticket-queue.webp) | 2026-12-25 | Named Help Desk Technician sees ticket #2 in queue with matching assignee and Processing (assigned) status. |

| [150-glpi-parent-category-settings.webp](150-glpi-parent-category-settings.webp) | 2026-12-25 | Identity and Access parent settings; visibility flags enabled. |
| [151-glpi-child-category-settings.webp](151-glpi-child-category-settings.webp) | 2026-12-25 | Password Reset belongs to Identity and Access. |
| [152-glpi-itil-category-hierarchy.webp](152-glpi-itil-category-hierarchy.webp) | 2026-12-25 | 24 categories: six parents and 18 children. |
| [153-glpi-priority-matrix.webp](153-glpi-priority-matrix.webp) | 2026-12-25 | Native impact/urgency priority matrix. |
| [154-glpi-business-hours-calendar.webp](154-glpi-business-hours-calendar.webp) | 2026-12-25 | Five saved weekday ranges, 08:00–17:00; Sunday selection is unsaved add form. |
| [155-glpi-four-service-level-tiers.webp](155-glpi-four-service-level-tiers.webp) | 2026-12-25 | Four fictional SLM tiers P1–P4. |
| [156-glpi-p1-sla-targets.webp](156-glpi-p1-sla-targets.webp) | 2026-12-25 | P1: 15-minute TTO, 4-hour TTR, 24/7. |
| [157-glpi-p2-sla-targets.webp](157-glpi-p2-sla-targets.webp) | 2026-12-25 | P2: 30-minute TTO, 8-hour TTR, 24/7. |
| [158-glpi-p3-sla-targets.webp](158-glpi-p3-sla-targets.webp) | 2026-12-25 | P3: 2-hour TTO, 24-hour TTR, business hours. |
| [159a-glpi-p4-initial-sla-name.webp](159a-glpi-p4-initial-sla-name.webp) | 2026-12-25 | Initial P4 ownership SLA displayed N/A; duration and calendar present. |
| [159-glpi-p4-sla-targets.webp](159-glpi-p4-sla-targets.webp) | 2026-12-25 | Corrected P4: 4-hour TTO, 48-hour TTR, business hours. |
| [160a-glpi-inactive-sla-rules.webp](160a-glpi-inactive-sla-rules.webp) | 2026-12-25 | Initial SLA rules inactive; criteria/actions configured. |
| [160b-glpi-initial-test-classification-redacted.webp](160b-glpi-initial-test-classification-redacted.webp) | 2026-12-25 | Initial test #8 has blank category and Medium/Medium with Very High priority; not a matrix/SLA pass. |
| [161-glpi-p1-rule-active-or.webp](161-glpi-p1-rule-active-or.webp) | 2026-12-25 | P1 OR rule active, Add only. |
| [162-glpi-p4-rule-active-or.webp](162-glpi-p4-rule-active-or.webp) | 2026-12-25 | P4 OR rule active, Add only. |
| [163-glpi-active-sla-rules.webp](163-glpi-active-sla-rules.webp) | 2026-12-25 | All four SLA rules active with corresponding priority criteria and TTO/TTR assignments, Add only. |
| [164-glpi-sla-test-queue-redacted.webp](164-glpi-sla-test-queue-redacted.webp) | 2026-12-25 | Four retests #12–15 categorized, prioritized and assigned; resolution deadlines visible. |
| [165a-glpi-p1-test-classification-redacted.webp](165a-glpi-p1-test-classification-redacted.webp) | 2026-12-25 | #12 Incident, DNS and Domain Discovery, Very High/Very High → Very High. |
| [165b-glpi-p1-test-sla-redacted.webp](165b-glpi-p1-test-sla-redacted.webp) | 2026-12-25 | #12 P1 TTO Dec 25 19:55, TTR Dec 25 23:40; both SLA names visible. |
| [166a-glpi-p2-test-classification-redacted.webp](166a-glpi-p2-test-classification-redacted.webp) | 2026-12-25 | #13 Incident, Shared Folder Access, High/High → High. |
| [166b-glpi-p2-test-sla-redacted.webp](166b-glpi-p2-test-sla-redacted.webp) | 2026-12-25 | #13 P2 TTO Dec 25 20:12, TTR Dec 26 03:42; both SLA names visible. |
| [167a-glpi-p3-test-classification-redacted.webp](167a-glpi-p3-test-classification-redacted.webp) | 2026-12-25 | #14 Incident, Application Failure, Medium/Medium → Medium. |
| [167b-glpi-p3-test-sla-redacted.webp](167b-glpi-p3-test-sla-redacted.webp) | 2026-12-25 | #14 P3 TTO Dec 28 10:00, TTR Dec 30 14:00; both SLA names visible. |
| [168a-glpi-p4-test-classification-redacted.webp](168a-glpi-p4-test-classification-redacted.webp) | 2026-12-25 | #15 Request, Employee Onboarding, Low/Low → Low. |
| [168b-glpi-p4-test-sla-redacted.webp](168b-glpi-p4-test-sla-redacted.webp) | 2026-12-25 | #15 P4 TTO Dec 28 12:00, TTR Jan 4 2027 11:00; both SLA names visible. |

### Routing, escalation and Linux cron — 2026-12-26

| Screenshot | Date | Evidence |
| --- | --- | --- |
| [169-glpi-l1-group-assignment-settings.webp](169-glpi-l1-group-assignment-settings.webp) | 2026-12-26 | L1 group eligible for ticket assignment and tasks. |
| [170-glpi-l2-group-assignment-settings.webp](170-glpi-l2-group-assignment-settings.webp) | 2026-12-26 | L2 group eligible for ticket assignment and tasks. |
| [171-glpi-security-group-assignment-settings.webp](171-glpi-security-group-assignment-settings.webp) | 2026-12-26 | Security group eligible for ticket assignment and tasks. |
| [172a-glpi-l1-routing-criteria.webp](172a-glpi-l1-routing-criteria.webp) | 2026-12-26 | 12 L1 exact category criteria. |
| [172b-glpi-l1-routing-action.webp](172b-glpi-l1-routing-action.webp) | 2026-12-26 | Technician Group Assign L1. |
| [173a-glpi-l2-routing-criteria.webp](173a-glpi-l2-routing-criteria.webp) | 2026-12-26 | Eight L2 exact category criteria. |
| [173b-glpi-l2-routing-action.webp](173b-glpi-l2-routing-action.webp) | 2026-12-26 | Technician Group Assign L2. |
| [174a-glpi-security-routing-criteria.webp](174a-glpi-security-routing-criteria.webp) | 2026-12-26 | Four Security category criteria. |
| [174b-glpi-security-routing-action.webp](174b-glpi-security-routing-action.webp) | 2026-12-26 | Technician Group Assign Security. |
| [175-glpi-routing-rules-active.webp](175-glpi-routing-rules-active.webp) | 2026-12-26 | Three active creation-only routing rules alongside standard SLA rules. |
| [176-glpi-routing-test-queue-redacted.webp](176-glpi-routing-test-queue-redacted.webp) | 2026-12-26 | All three controlled routing test tickets with correct assigned groups, priorities and SLA pairs. |
| [177a-glpi-l1-queue-redacted.webp](177a-glpi-l1-queue-redacted.webp) | 2026-12-26 | L1 Technician filtered queue shows password-reset routing test and RBAC test. |
| [177b-glpi-l2-queue-redacted.webp](177b-glpi-l2-queue-redacted.webp) | 2026-12-26 | L2 Technician filtered queue shows DNS routing test. |
| [177c-glpi-security-queue-redacted.webp](177c-glpi-security-queue-redacted.webp) | 2026-12-26 | Security Technician filtered queue shows suspicious-authentication ticket and own requested SLA test. |
| [178a-glpi-manual-escalation-initial-redacted.webp](178a-glpi-manual-escalation-initial-redacted.webp) | 2026-12-26 | Ticket #19 initially assigned to L1 with P2 TTO/TTR. |
| [178b-glpi-manual-escalation-handoff-redacted.webp](178b-glpi-manual-escalation-handoff-redacted.webp) | 2026-12-26 | L1 handoff note; ticket assigned to L2 after administrator transfer. |
| [178c-glpi-l2-acknowledgment-redacted.webp](178c-glpi-l2-acknowledgment-redacted.webp) | 2026-12-26 | L2 technician accepts investigation; resolution remains pending. |
| [178d-glpi-manual-escalation-history-redacted.webp](178d-glpi-manual-escalation-history-redacted.webp) | 2026-12-26 | Ticket history shows L1 removed, L2 added and L2 follow-up. |
| [179a-glpi-p2-escalation-settings.webp](179a-glpi-p2-escalation-settings.webp) | 2026-12-26 | Standard P2 escalation active, execution at TTR, AND. |
| [179b-glpi-p2-escalation-criteria.webp](179b-glpi-p2-escalation-criteria.webp) | 2026-12-26 | Processing (assigned) AND L1 assigned. |
| [179c-glpi-p2-escalation-action.webp](179c-glpi-p2-escalation-action.webp) | 2026-12-26 | Add L2 technician group, not replace L1. |
| [180-glpi-slaticket-cli-settings.webp](180-glpi-slaticket-cli-settings.webp) | 2026-12-26 | Scheduled CLI action, one-minute frequency, 0–24 run window, zero consecutive errors. |
| [181a-glpi-cron-missing-entry.webp](181a-glpi-cron-missing-entry.webp) | 2026-12-26 | www-data crontab contains only comments before correction. |
| [181b-glpi-cron-diagnosis.webp](181b-glpi-cron-diagnosis.webp) | 2026-12-26 | Cron service running; GLPI cron path found, no matching system cron entry in searched locations. |
| [182a-glpi-cron-corrected-entry.webp](182a-glpi-cron-corrected-entry.webp) | 2026-12-26 | Every-minute PHP cron entry confirmed under www-data. |
| [182b-glpi-cron-journal-verification.webp](182b-glpi-cron-journal-verification.webp) | 2026-12-26 | Linux journal shows recurring www-data invocation from 13:20 through 13:24. |
| [183a-glpi-lab-ten-minute-sla.webp](183a-glpi-lab-ten-minute-sla.webp) | 2026-12-26 | Dedicated 10-minute TTR, 24/7 calendar. |
| [183b-glpi-lab-escalation-settings.webp](183b-glpi-lab-escalation-settings.webp) | 2026-12-26 | Active LAB escalation linked to test SLA, execution at TTR, AND. |
| [183c-glpi-lab-escalation-criteria.webp](183c-glpi-lab-escalation-criteria.webp) | 2026-12-26 | Processing (assigned) AND L1 technician group. |
| [183d-glpi-lab-escalation-action.webp](183d-glpi-lab-escalation-action.webp) | 2026-12-26 | Add L2 technician group. |
| [184-glpi-temporary-sla-rule-active.webp](184-glpi-temporary-sla-rule-active.webp) | 2026-12-26 | Exact title rule active; assigns LAB TTR for #21 test only. |
| [185a-glpi-automatic-escalation-before-redacted.webp](185a-glpi-automatic-escalation-before-redacted.webp) | 2026-12-26 | Ticket #21 before breach: L1, LAB TTR 13:49, normal P2 TTO 14:09. |
| [185b-glpi-automatic-escalation-after-redacted.webp](185b-glpi-automatic-escalation-after-redacted.webp) | 2026-12-26 | Ticket #21 after breach: both L1 and L2 remain assigned. |
| [185c-glpi-automatic-escalation-audit-redacted.webp](185c-glpi-automatic-escalation-audit-redacted.webp) | 2026-12-26 | History entry 1489 by cron_slaticket adds L2 at 13:50. |
| [185d-glpi-slaticket-processed-log.webp](185d-glpi-slaticket-processed-log.webp) | 2026-12-26 | 13:50 execution processed one item; nearby runs show zero. |
| [186-glpi-temporary-sla-rule-disabled.webp](186-glpi-temporary-sla-rule-disabled.webp) | 2026-12-26 | Temporary title rule disabled after test. |
| [187a-windc01-asset-verification.webp](187a-windc01-asset-verification.webp) | 2026-12-26 | Windows Server 2025, DC01, VMware20,1, 2 logical CPUs, 4 GiB and IPv4. |
| [187b-win11-ad-lab-asset-verification.webp](187b-win11-ad-lab-asset-verification.webp) | 2026-12-26 | Windows 11 Enterprise Evaluation, VMware20,1, 2 logical CPUs, 4 GiB and IPv4. |
| [187c-win11-helpdesk-asset-verification-redacted.webp](187c-win11-helpdesk-asset-verification-redacted.webp) | 2026-12-26 | Windows 11 Home, VMware20,1, 1 logical CPU, 4 GiB and IPv4; personal profile/hostname masked. |
| [188a-glpi01-asset-verification-redacted.webp](188a-glpi01-asset-verification-redacted.webp) | 2026-12-26 | Ubuntu 26.04.1 LTS, 2 CPUs, 3.3 GiB usable RAM, 40 GiB virtual disk; identifiers masked. |
| [188b-wazuh-asset-verification-redacted.webp](188b-wazuh-asset-verification-redacted.webp) | 2026-12-26 | Amazon Linux 2023, 4 CPUs, 7.7 GiB usable RAM, 50 GiB virtual disk; identifiers masked. |
| [188c-kali-asset-verification-redacted.webp](188c-kali-asset-verification-redacted.webp) | 2026-12-26 | Kali Rolling, 4 CPUs, 3.7 GiB usable RAM, 100 GiB virtual disk; personal hostname and identifiers masked. |
| [189-glpi-computer-inventory-baseline.webp](189-glpi-computer-inventory-baseline.webp) | 2026-12-26 | Empty Computers list before manual registration. |
| [190-glpi-windc01-registered-asset.webp](190-glpi-windc01-registered-asset.webp) | 2026-12-27 | Corrected Windows model and L2 group; asset LAB-SRV-001. |
| [191-glpi-glpi01-registered-asset.webp](191-glpi-glpi01-registered-asset.webp) | 2026-12-27 | Corrected L2 technician and group; asset LAB-SRV-002. |
| [192-glpi-wazuh-registered-asset.webp](192-glpi-wazuh-registered-asset.webp) | 2026-12-27 | Security technician and group; asset LAB-SRV-003. |
| [193-glpi-win11-ad-lab-registered-asset.webp](193-glpi-win11-ad-lab-registered-asset.webp) | 2026-12-27 | Corrected Windows model, L1 group; asset LAB-WS-001. |
| [194-glpi-win11-helpdesk-registered-asset.webp](194-glpi-win11-helpdesk-registered-asset.webp) | 2026-12-27 | Corrected Windows model, L1 group; asset LAB-WS-002. |
| [195-glpi-kali-registered-asset.webp](195-glpi-kali-registered-asset.webp) | 2026-12-27 | Security technician and group; asset LAB-WS-003. |
| [196-glpi-completed-asset-inventory.webp](196-glpi-completed-asset-inventory.webp) | 2026-12-27 | Final six-record computer inventory, three servers and three workstations; all OS names populated. |
| [197-glpi-ticket-asset-association-redacted.webp](197-glpi-ticket-asset-association-redacted.webp) | 2026-12-27 | Ticket #22 shows WIN11-AD-LAB linked under Items, L1 group and P3 SLA pair. |
| [198-glpi-asset-linked-ticket-history-redacted.webp](198-glpi-asset-linked-ticket-history-redacted.webp) | 2026-12-27 | Asset ID 3 Tickets tab shows one linked ticket #22; administrator name masked. |
| [199-step11-baseline-queue-redacted.webp](199-step11-baseline-queue-redacted.webp) | 2026-12-27 | Baseline queue before retrospective import; personal assignee names masked. |
| [200-hd001-password-reset-closed-redacted.webp](200-hd001-password-reset-closed-redacted.webp) | 2026-12-27 | HD-001 closed password reset and source evidence. |
| [201-hd002-account-lockout-closed-redacted.webp](201-hd002-account-lockout-closed-redacted.webp) | 2026-12-27 | HD-002 closed account lockout and source evidence. |
| [202-hd004-finance-access-closed-redacted.webp](202-hd004-finance-access-closed-redacted.webp) | 2026-12-27 | HD-004 closed Finance access and revocation evidence. |
| [203-hd011-onboarding-closed-redacted.webp](203-hd011-onboarding-closed-redacted.webp) | 2026-12-27 | HD-011 closed onboarding; Type recorded as Incident. |
| [204-hd015-domain-discovery-closed-redacted.webp](204-hd015-domain-discovery-closed-redacted.webp) | 2026-12-27 | HD-015 closed domain controller discovery. |
| [205-hd016-group-policy-closed-redacted.webp](205-hd016-group-policy-closed-redacted.webp) | 2026-12-27 | HD-016 closed Group Policy scope correction. |
| [206-hd017-remote-desktop-closed-redacted.webp](206-hd017-remote-desktop-closed-redacted.webp) | 2026-12-27 | HD-017 closed Remote Desktop authorization. |
| [207-hd018-offboarding-closed-redacted.webp](207-hd018-offboarding-closed-redacted.webp) | 2026-12-27 | HD-018 closed offboarding and access revocation. |
| [208a-hd001-admin-audit-redacted.webp](208a-hd001-admin-audit-redacted.webp) | 2026-12-27 | HD-001 audit of administrator-mediated transitions. |
| [208b-hd001-requester-visibility-redacted.webp](208b-hd001-requester-visibility-redacted.webp) | 2026-12-27 | HD-001 requester can see closed record; does not establish approval. |
| [209-eight-retrospective-cases-closed.webp](209-eight-retrospective-cases-closed.webp) | 2026-12-27 | Eight retrospective records in Closed filter (before #33). |
| [210a-closure-requester-submission.webp](210a-closure-requester-submission.webp) | 2026-12-27 | Employee 02 submits controlled #33. |
| [210b-closure-classification-assignment-redacted.webp](210b-closure-classification-assignment-redacted.webp) | 2026-12-27 | Administrator classification, assignment and asset association. |
| [210c-closure-technician-investigation.webp](210c-closure-technician-investigation.webp) | 2026-12-27 | Help Desk Technician investigation follow-up. |
| [210d-closure-technician-solved.webp](210d-closure-technician-solved.webp) | 2026-12-27 | Technician submits solution; status Solved. |
| [210e-closure-requester-review.webp](210e-closure-requester-review.webp) | 2026-12-27 | Employee 02 approval/refusal UI. |
| [210f-closure-requester-accepted.webp](210f-closure-requester-accepted.webp) | 2026-12-27 | Requester accepted solution; acceptance attribution and comment. |
| [210g-closure-role-separated-audit-redacted.webp](210g-closure-role-separated-audit-redacted.webp) | 2026-12-27 | Audit: technician Processing→Solved; Employee 02 Solved→Closed. |

These authentic captures support VM provisioning, OS installation, verified package baseline and initial GLPI administration; they also establish application RBAC, ticket classification and four SLA deadline retests, routing/escalation tests and six registered assets with bidirectional ticket association, not operational technical resolution. Static configuration, workstation remote access and outbound IP/DNS are verified; DC01 and Wazuh connectivity recovered after power-on; subsequent APT refresh completed without visible errors.

## Existing screenshots — verified Project 1 evidence reused by reference

| Image | What it supports | Limits |
| --- | --- | --- |
| [Finance access initially denied](../../03-Active-Directory/screenshots/finance-denied.jpg) | Symptom / access control | Does **not** prove GLPI intake |
| [Finance access granted](../../03-Active-Directory/screenshots/finance-allowed.jpg) | Authorized remediation | Test case, not production |
| [Finance access revoked](../../03-Active-Directory/screenshots/finance-revoked.jpg) | Least-privilege verification | Test case, not production |
| [DNS recovery](../../03-Active-Directory/screenshots/dns-recovered.jpg) | Before/after domain discovery | Does not show GLPI ticket |
| [GPO out of scope](../../03-Active-Directory/screenshots/gpo-out-of-scope.jpg) | Root-cause investigation | Project 1 |
| [GPO restored](../../03-Active-Directory/screenshots/gpo-restored.jpg) | Fix confirmation | Project 1 |
| [RDP denied](../../03-Active-Directory/screenshots/rdp-denied.jpg) | Initial authorization state | Project 1 |
| [RDP restored](../../03-Active-Directory/screenshots/rdp-restored.jpg) | Retest | Project 1 |
| [Windows authentication event](../../03-Active-Directory/screenshots/dc01-kerberos-4771.png) | Security event evidence | Correlation details in Project 1 |
| [Wazuh correlated event](../../03-Active-Directory/screenshots/wazuh-4771-1.png) | Monitoring / triage | Not proof of automatic ticket integration |

## Remaining screenshots for GLPI workflow

| Planned filename | Minimum evidence | State |
| --- | --- | --- |
| GLPI first login and account hardening | Named Super-Admin interface; default account configuration | Captured (42–43, 45); deactivated-account rejection observed |
| GLPI dashboard without demonstration data | Actual lab baseline, portal reachable from Windows 11 | Captured (44) |
| Department groups | Fictional HR/Finance/Sales/Operations groups | Captured (128, 130, 140a–g) |
| Technician roles | Profile and permissions, no secret values | Captured (132–139, 144a–b); shared Technician profile |
| Ticket submission | End-user creates fictional issue | Controlled RBAC test captured (147); technical cases #34–39 documented (212–217) |
| Ticket assignment and SLA | Priority, technician, deadlines | RBAC assignment captured (149a–b); SLA pairs and deadlines verified (165a–168b) |
| Category routing and escalation | Assigned group and handoff/escalation evidence | Captured (169–186); controlled tests only |
| [Technician investigation](210c-closure-technician-investigation.webp) | Diagnostic update and associated asset | Captured — controlled information request; technical investigations also captured (212–215) |
| [Requester approval and closure](210f-closure-requester-accepted.webp) | User acceptance and closure audit | Captured — controlled lifecycle; technical case acceptance and audits captured (212–215) |
| `10-knowledge-base.png` | Published troubleshooting guidance | Not captured |
| [Completed computer inventory](196-glpi-completed-asset-inventory.webp) | Six registered assets, [ticket association](197-glpi-ticket-asset-association-redacted.webp) and [reverse link](198-glpi-asset-linked-ticket-history-redacted.webp) | Captured |
| `12-wazuh-glpi-escalation.png` | Wazuh evidence manually linked to GLPI ticket | Not captured |
| `13-performance-report.png` | Actual counted results | Not captured |

## Publishing conventions

- One evidence image should answer **what failed, what changed, or what proved recovery**.
- Prefer linked screenshots inside a case narrative; avoid repetitive desktop captures.
- Use descriptive alt text and a one-sentence caption beneath each image.
- Link screenshots to their specific ticket and the [validation register](../validation/project-validation.md).
- Retain the authentic date and state of each exercise; mark later documentation as retrospective.


## Step 12 — technical incident evidence (through 12.10)

[Case walkthrough](../tickets/step12-technical-incidents-runbook.md). Capture dates reflect original filenames, not necessarily GLPI UI dates. Sensitive identifiers masked; redundant screenshots omitted. Original closures and supplemental retests remain distinct.

| Evidence | Capture date | What it verifies |
| --- | --- | --- |
| [211](211-step12-baseline-queue.webp) | 2026-12-27 | Pre-Step 12 queue: 20 total, 11 assigned, 9 closed; includes tests and retrospective records. |
| [212a](212a-hd003-alternate-path-redacted.webp) | 2026-12-27 | Baseline TCP/443 through Ethernet1; disabling Ethernet1 left TCP reachable through Ethernet0. |
| [212b](212b-hd003-single-adapter-recovery-redacted.webp) | 2026-12-27 | Ethernet1 re-enabled, both adapters Up, TCP/443 success via Ethernet1. |
| [212c](212c-hd003-classification-redacted.webp) | 2026-12-27 | Ticket #34 classification, L2 assignment, linked WIN11-HELPDESK and P3 deadlines. |
| [212d](212d-hd003-technician-investigation.webp) | 2026-12-27 | Infrastructure Technician follow-up records alternate interface and recovery. |
| [212e](212e-hd003-requester-accepted.webp) | 2026-12-27 | Employee01 accepted technician solution; ticket Closed. |
| [212f](212f-hd003-full-outage-redacted.webp) | 2026-12-28 | Both adapters Disabled; ping and TCP/443 fail in supplemental retest. |
| [212g](212g-hd003-initial-recovery-redacted.webp) | 2026-12-28 | Both re-enabled; Ethernet1 Dormant, ping succeeds, TCP/443 still fails. |
| [212h](212h-hd003-full-recovery-redacted.webp) | 2026-12-28 | Both adapters Up, original IPv4 addresses and TCP/443 success via Ethernet1. |
| [212i](212i-hd003-audit-redacted.webp) | 2026-12-28 | 20 history entries; technician Solved, Employee01 Closed. |
| [213a](213a-hd005-technician-solved.webp) | 2026-12-28 | Original ticket #35 corrected solution; initial investigation was submitted as a solution and refused by technician. |
| [213b](213b-hd005-requester-accepted.webp) | 2026-12-28 | Employee02 accepted corrected solution; ticket Closed. |
| [213c](213c-hd005-cpu-baseline.webp) | 2026-12-30 | Normal baseline CPU 18%, 1 virtual CPU, 4 GB RAM. |
| [213d](213d-hd005-high-cpu-process.webp) | 2026-12-30 | CPU 100%; PowerShell process group consumes 90.8%. |
| [213e](213e-hd005-background-job.webp) | 2026-12-30 | Bounded two-minute PowerShell job HD005-CPU-Test Running. |
| [213f](213f-hd005-process-recovery.webp) | 2026-12-30 | Post-workload process view: total CPU 16%. |
| [213g](213g-hd005-cpu-recovery.webp) | 2026-12-30 | Post-workload performance view: CPU 10%. |
| [213h](213h-hd005-audit-redacted.webp) | 2026-12-30 | 24 history entries from Dec 28; initial correction, technician Solved and Employee02 Closed. |
| [214a](214a-hd006-classification-redacted.webp) | 2026-12-28 | Ticket #36 classification, L1/Help Desk Technician, WIN11-HELPDESK and P3 SLA. |
| [214b](214b-hd006-technician-investigation.webp) | 2026-12-28 | Technician follow-up identifies stopped Print Spooler. |
| [214c](214c-hd006-technician-solved.webp) | 2026-12-28 | Technician solution and Solved state after spooler restart and PDF validation. |
| [214d](214d-hd006-requester-accepted.webp) | 2026-12-28 | Employee03 accepted solution and ticket Closed. |
| [214e](214e-hd006-spooler-restored.webp) | 2026-12-28 | Original recovery: Spooler Running; Microsoft Print to PDF Normal. |
| [214f](214f-hd006-pdf-validation-redacted.webp) | 2026-12-28 | Original generated test PDF opened with sample text. |
| [214g](214g-hd006-spooler-stopped.webp) | 2026-12-30 | Supplemental test: service Running, then Stopped. |
| [214h](214h-hd006-printing-error.webp) | 2026-12-30 | Notepad print dialog shows configuration error 0x800706ba; Print disabled. |
| [214i](214i-hd006-audit-redacted.webp) | 2026-12-30 | 18 history entries from Dec 28; technician Solved, Employee03 Closed. |
| [215a](215a-hd007-application-launch-failure.webp) | 2026-12-31 | Missing Shortcut dialog searches for the deliberately nonexistent HD007-Notepad-Missing.exe. |
| [215b](215b-hd007-ticket-classification-redacted.webp) | 2026-12-31 | GLPI #37: Employee04, Incident, Windows Support > Application Failure, Medium/Medium/Medium, L1 / Help Desk Technician, WIN11-HELPDESK, P3 TTO/TTR. |
| [215c](215c-hd007-shortcut-diagnostics.webp) | 2026-12-31 | PowerShell reads the shortcut target; Test-Path False for the invalid target, Get-Command resolves notepad.exe and Test-Path True for the legitimate executable. |
| [215d](215d-hd007-direct-application-launch.webp) | 2026-12-31 | Start-Process launches Notepad directly; previous HD-006 test text is still displayed, confirming application launch rather than new text entry. |
| [215e](215e-hd007-shortcut-restored.webp) | 2026-12-31 | WScript.Shell shortcut target corrected and saved; re-read TargetPath is C:\Windows\System32\notepad.exe and Test-Path True. |
| [215f](215f-hd007-application-recovery.webp) | 2026-12-31 | Notepad displays HD-007 validation text with repaired test shortcut selected and PowerShell verification in background. |
| [215g](215g-hd007-technician-solved.webp) | 2026-12-31 | Technician follow-up and distinct solution, status Solved and recorded resolution date. |
| [215h](215h-hd007-requester-accepted.webp) | 2026-12-31 | Employee04 acceptance of technician solution, requester response and Closed status. |
| [215i](215i-hd007-historical-audit-redacted.webp) | 2026-12-31 | 18 audit events showing creation, L1 assignment, technician/asset association, follow-up, solution, Solved and requester Closed. |
| [216a](216a-hd008-baseline-scan.webp) | 2026-12-31 | Successful baseline scan: ResultCode 2, zero available updates. |
| [216b](216b-hd008-service-configuration.webp) | 2026-12-31 | Windows Update service Running/Manual; sc.exe confirms DEMAND_START. |
| [216c](216c-hd008-interruption-and-recovery.webp) | 2026-12-31 | Controlled interruption: Stopped/Disabled before scan, successful result 2/0, Running/Manual after scan and after explicit restoration. |
| [216d](216d-hd008-classification-redacted.webp) | 2026-12-31 | Ticket #38, Employee05, Windows Update category, medium priority/urgency/impact, L1 and technician, asset and P3 TTO/TTR. |
| [216e](216e-hd008-requester-accepted.webp) | 2026-12-31 | Employee05 accepts technician solution and confirms scanning functionality. |
| [216f](216f-hd008-update-scan-recovery.webp) | 2026-12-31 | Final independent scan: Windows Update Running/Manual, BITS Stopped/Manual, CryptSvc and UsoSvc Running/Automatic; ResultCode 2, one available update. |
| [216g](216g-hd008-ticket-closed.webp) | 2026-12-31 | Technician view: solution accepted, Closed, opening/resolution/closing dates. |
| [216h](216h-hd008-historical-audit-redacted.webp) | 2026-12-31 | 17 audit entries: creation, L1 and technician assignment, workstation association, Solved and requester Closed. |
| [216x1](216x1-employee05-login-error.webp) | 2026-12-31 | Generic unexpected GLPI login error. |
| [216x2](216x2-employee05-self-service-authorization.webp) | 2026-12-31 | Employee05 ID 12 has one Self-Service authorization in Root Entity. |
| [216x3](216x3-employee05-php-authentication-error-redacted.webp) | 2026-12-31 | GLPI PHP log shows null argument to Auth::passwordIsOutdated() in database authentication path. |
| [216x4](216x4-employee05-successful-login-validation.webp) | 2026-12-31 | Fresh InPrivate session, expanded profile identifies 05 Employee, Self-Service / Root Entity. |


## Step 12.7 — HD-009 and supplemental Indexer recovery

| Capture | Evidence |
| --- | --- |
| [217a-hd009-agent-connectivity.webp](217a-hd009-agent-connectivity.webp) | Windows agent service and TCP connectivity baseline |
| [217b-hd009-agent-log-reconnection.webp](217b-hd009-agent-log-reconnection.webp) | Historical connection errors followed by successful reconnection |
| [217c-indexer-startup-timeout.webp](217c-indexer-startup-timeout.webp) | Indexer failed with systemd timeout |
| [217d-indexer-journal.webp](217d-indexer-journal.webp) | Indexer journal diagnostics and Java warnings |
| [217e-indexer-resource-diagnostics.webp](217e-indexer-resource-diagnostics.webp) | Memory, filesystem capacity and current-boot kernel OOM search |
| [217f-indexer-systemd-override.webp](217f-indexer-systemd-override.webp) | Vendor 180-second timeout and persistent 300-second drop-in |
| [217g-indexer-startup-success.webp](217g-indexer-startup-success.webp) | Effective five-minute startup timeout, success and running state |
| [217h-wazuh-services-agents-redacted.webp](217h-wazuh-services-agents-redacted.webp) | All three services, listeners and active agents after recovery |
| [217i-hd009-intake-redacted.webp](217i-hd009-intake-redacted.webp) | Ticket #39 classification, asset, assignment and P3 deadlines |
| [217j-wazuh-post-reboot-services-redacted.webp](217j-wazuh-post-reboot-services-redacted.webp) | Post-reboot manager/indexer effective timeout, listeners, active agents and RAM |
| [217k-hd009-windows-agent-audit-redacted.webp](217k-hd009-windows-agent-audit-redacted.webp) | Windows agent Running/Automatic; logon audit; failed runas password prompt |
| [217l-wazuh-reboot-verification.webp](217l-wazuh-reboot-verification.webp) | Boot timestamp, uptime and three active services |
| [217m-hd009-failed-logon-test.webp](217m-hd009-failed-logon-test.webp) | No local Security 4625 events following attempted test |
| [217n-wazuh-endpoints-redacted.webp](217n-wazuh-endpoints-redacted.webp) | Dashboard shows two active Windows endpoints and zero disconnected |
| [217o-hd009-wazuh-event-correlation-redacted.webp](217o-hd009-wazuh-event-correlation-redacted.webp) | Three Rule 60642 matches for agent 001 |
| [217p-hd009-windows-event-correlation.webp](217p-hd009-windows-event-correlation.webp) | Local Application Event 16384 records with matching timestamps |
| [217q-hd009-technician-followup.webp](217q-hd009-technician-followup.webp) | Security Analyst follow-up and investigation notes |
| [217r-hd009-ticket-solved.webp](217r-hd009-ticket-solved.webp) | Technician solution and Solved status |
| [217s-hd009-requester-accepted.webp](217s-hd009-requester-accepted.webp) | Employee06 acceptance from Self-Service |
| [217t-hd009-ticket-closed.webp](217t-hd009-ticket-closed.webp) | Closed status, solution and acceptance |
| [217u-hd009-history-redacted.webp](217u-hd009-history-redacted.webp) | 18 historical audit entries and role-separated transitions |

Personal workstation name and administrative identifiers masked where visible; Windows event capture cropped to relevant records. All screenshots are lab evidence, not operational service metrics.


## Step 12.8 — HD-010 certificate trust and supplemental kernel finding

| Capture | Evidence |
| --- | --- |
| [218a-wazuh-service-port-baseline-redacted.webp](218a-wazuh-service-port-baseline-redacted.webp) | Wazuh baseline: all three services active, listeners and both agents |
| [218b-hd010-tcp-baseline-redacted.webp](218b-hd010-tcp-baseline-redacted.webp) | WIN11-HELPDESK TCP/443 reachable; ICMP ping false |
| [218c-hd010-root-trust-precheck.webp](218c-hd010-root-trust-precheck.webp) | No matching Wazuh Lab Root CA in CurrentUser or LocalMachine Root stores |
| [218d-hd010-browser-trust-warning.webp](218d-hd010-browser-trust-warning.webp) | Browser privacy warning and Not secure status |
| [218e-hd010-browser-certificate.webp](218e-hd010-browser-certificate.webp) | Dashboard leaf subject, issuer, validity and SHA-256 fingerprint |
| [218f-hd010-requester-intake.webp](218f-hd010-requester-intake.webp) | Employee07 reported incident and business impact |
| [218g-hd010-classification-redacted.webp](218g-hd010-classification-redacted.webp) | Classification, Security assignment, associated workstation and P3 deadline targets |
| [218h-wazuh-certificate-config.webp](218h-wazuh-certificate-config.webp) | TLS enabled, configured certificate, issuer, dates, SHA-256 and IP SAN |
| [218i-wazuh-certificate-verification.webp](218i-wazuh-certificate-verification.webp) | OpenSSL server-purpose/IP verification OK; explicit-CA curl returns 302 |
| [218j-wazuh-public-ca-export-hash.webp](218j-wazuh-public-ca-export-hash.webp) | Public CA exported as DER certificate and hashed on Linux |
| [218k-hd010-ca-transfer-hash-redacted.webp](218k-hd010-ca-transfer-hash-redacted.webp) | SCP public CA transfer and matching SHA-256 on Windows |
| [218l-hd010-current-user-root-import.webp](218l-hd010-current-user-root-import.webp) | Certificate imported into CurrentUser Root and verified |
| [218m-hd010-curl-revocation-diagnostic.webp](218m-hd010-curl-revocation-diagnostic.webp) | TCP/443 success; strict Schannel revocation failure; best-effort retest 302 |
| [218n-hd010-trusted-dashboard-redacted.webp](218n-hd010-trusted-dashboard-redacted.webp) | Authenticated dashboard over HTTPS with browser padlock and two active agents |
| [218o-wazuh-kernel-soft-lockup.webp](218o-wazuh-kernel-soft-lockup.webp) | Kernel watchdog reports CPU#0 stuck for 22 seconds; cause unresolved |
| [218p-wazuh-final-health-cleanup-redacted.webp](218p-wazuh-final-health-cleanup-redacted.webp) | Later service/agent status active; temporary exported CA copy removed |
| [218q-hd010-technician-followup.webp](218q-hd010-technician-followup.webp) | Security Analyst investigation and documented remediation |
| [218r-hd010-ticket-solved.webp](218r-hd010-ticket-solved.webp) | Technician solution and Solved state |
| [218s-hd010-requester-accepted.webp](218s-hd010-requester-accepted.webp) | Employee07 Self-Service acceptance |
| [218t-hd010-ticket-closed.webp](218t-hd010-ticket-closed.webp) | Closed status, accepted solution and close date |
| [218u-hd010-history-redacted.webp](218u-hd010-history-redacted.webp) | 18 audit entries showing separated actor transitions |

21 selected captures. Redacted identifiable workstation names, local profile path and personal administrator identifiers; login page omitted as redundant with the authenticated HTTPS dashboard. Private lab IPs and public certificate metadata retained. The kernel stall is unresolved, not a counted incident. [Case study](../case-studies/HD-010-untrusted-tls-certificate.md).


## Step 12.9 — HD-012 authentication investigation and supplemental remoted recovery

27 selected captures (January 1, 2027). Duplicate views omitted; identifying values permanently masked; raw manager alert cropped. [HD-012 case](../case-studies/HD-012-suspicious-authentication-activity.md) · [Stale PID case](../../06-Linux-Administration/troubleshooting/wazuh-remoted-stale-pid/README.md).

| Evidence | What it verifies |
| --- | --- |
| [219a](219a-hd012-requester-intake.webp) | Employee08 self-service intake |
| [219b](219b-hd012-classification-redacted.webp) | Ticket classification, assignment, asset and P2 targets |
| [219c](219c-hd012-audit-policy.webp) | Success/failure auditing; local lockout threshold 10 |
| [219d](219d-hd012-failed-sign-in-redacted.webp) | Controlled incorrect password prompt |
| [219e](219e-hd012-windows-4625-redacted.webp) | Local 4625 record 100511 |
| [219f](219f-hd012-wazuh-4625-redacted.webp) | Wazuh rule 60122 level 5 at 13:36:41.706 |
| [219g](219g-hd012-manager-raw-alert-redacted.webp) | Manager JSON excerpt, event record 100511 |
| [219h](219h-hd012-windows-4624-redacted.webp) | Local 4624 record 100515 |
| [219i](219i-hd012-wazuh-4624-redacted.webp) | Wazuh rule 60118 level 3, records 100515/100514 |
| [219j](219j-hd012-endpoint-health.webp) | Endpoint WazuhSvc Running and TCP 1514 succeeds |
| [219k](219k-hd012-server-health-redacted.webp) | Three services and two agents active; PID 8392 listening |
| [219l](219l-hd012-technician-solved.webp) | Technician follow-up and Solved solution |
| [219m](219m-hd012-requester-accepted.webp) | Separate requester approval |
| [219n](219n-hd012-closed.webp) | Closed ticket, timestamps and P2 deadlines |
| [219o](219o-hd012-history-redacted.webp) | 20 audit entries, lifecycle and actor roles |
| [219x01](219x01-endpoint-port-failure-redacted.webp) | Windows agent Running; ping succeeds but TCP 1514 fails |
| [219x02](219x02-manager-listener-agent-disconnected-redacted.webp) | Manager has no TCP 1514 listener; agent 001 disconnected |
| [219x03](219x03-agent-connection-refused-redacted.webp) | Agent log: refused connections and duplicate-name enrollment retries |
| [219x04](219x04-agent-config.webp) | Windows agent address and TCP 1514 configuration |
| [219x05](219x05-misleading-daemon-status.webp) | Status says running; process/listener queries empty |
| [219x06](219x06-manager-startup-journal.webp) | Startup journal reports remoted already running |
| [219x07](219x07-manager-remote-config.webp) | Manager secure TCP 1514 configuration |
| [219x08](219x08-resource-kernel-check.webp) | 7.7 GiB RAM, 2.2 GiB available, no swap; current boot kernel filter empty |
| [219x09](219x09-stale-pid-mismatch.webp) | Stale PID 6119 belongs to wazuh-execd, remoted process absent |
| [219x10](219x10-manager-restart-listener.webp) | Manager restart restores process 8392 and TCP 1514 listener |
| [219x11](219x11-agent-reconnected-redacted.webp) | Endpoint TCP success and agent online; scans complete |
| [219x12](219x12-pid-record-corrected.webp) | New PID file matches actual process 8392 |

## Step 12.10 — HD-013 disk capacity and VHDX troubleshooting

26 selected captures (January 2, 2027), including four annotated GLPI captures (original ticket body unchanged, corrected storage values shown in a labeled post-capture banner). Identifying values masked/cropped and duplicate views omitted. [Case study](../case-studies/HD-013-insufficient-disk-space.md).

| Capture | Verification |
| --- | --- |
| [220a](220a-hd013-baseline.webp) | Pre-test C: healthy, 33.54 GiB free; Print Spooler and WazuhSvc Running (also closes prior spooler retest verification gap). |
| [220b](220b-hd013-vhdx-creation.webp) | Fixed-size 512 MiB VHDX configuration in Disk Management. |
| [220c](220c-hd013-drive-letter-assigned.webp) | R: assigned to HD013-TEST, healthy NTFS test volume. |
| [220d](220d-hd013-test-volume-baseline.webp) | Healthy 494 MiB R: volume, 480.07 MiB free (97.18%). |
| [220e](220e-hd013-controlled-low-space.webp) | Guarded test fill file creation: 32 MiB free, 93.52% used. |
| [220f](220f-hd013-explorer-low-space-redacted.webp) | Explorer red capacity bar, 32 MB free; personal sidebar label masked. |
| [220g](220g-hd013-transfer-failure.webp) | 64 MiB copy fails; an additional 32 MB is needed. |
| [220h](220h-hd013-requester-intake.webp) | Employee09 self-service incident intake. |
| [220i](220i-hd013-classification-redacted.webp) | Classification, medium priority, L2 group routing, linked asset and P3 deadlines; named technician mistakenly listed as requester. |
| [220j](220j-hd013-root-cause.webp) | PowerShell confirms 448.06 MiB fill file, 32 MiB free versus 64 MiB requested, SufficientSpace False. |
| [220k](220k-hd013-safe-cleanup.webp) | Previewed exact file deletion with WhatIf, removed only disposable test file; 448.06 MiB recovered. |
| [220l](220l-hd013-copy-success-redacted.webp) | Successful 64 MiB transfer on R:; personal sidebar label masked. |
| [220m](220m-hd013-sha256-match.webp) | Matching source and destination SHA-256 hashes (HashesMatch True). |
| [220n](220n-hd013-post-remediation-health.webp) | C: and R: healthy; R: 416.06 MiB free; both services Running and TCP 1514 succeeds. |
| [220o](220o-hd013-technician-followup-annotated.webp) | Technician investigation follow-up; post-capture numeric correction above original ticket. |
| [220p](220p-hd013-solution-annotated.webp) | Technician solution, Solved; annotated verified values above original placeholders. |
| [220q](220q-hd013-requester-approval-annotated.webp) | Employee09 acceptance, with post-capture storage correction. |
| [220r](220r-hd013-closed-ticket-annotated.webp) | Closed #43, resolution and closure timestamps, P3 deadlines; annotated numeric correction. |
| [220s](220s-hd013-history-redacted.webp) | 18 audit entries document group assignment, asset link, requester-role discrepancy, solution and Employee09 closure. |
| [220t](220t-hd013-cleanup-volume-absent.webp) | Cleanup R: absent, C: Healthy with 33.03 GiB free. |
| [220u](220u-hd013-cleanup-detached.webp) | Explicit final Get-DiskImage Attached False; source VHDX still exists. |
| [220x01](220x01-hd013-volume-without-letter.webp) | Initial NTFS volume shown without drive letter. |
| [220x02](220x02-hd013-missing-drive-error.webp) | Get-Volume R fails before R: assignment. |
| [220x03](220x03-hd013-drive-disappeared.webp) | Later R: disappears; folder creation fails but source transfer file on C: is successfully created. |
| [220x04](220x04-hd013-vhdx-detached-redacted.webp) | Get-DiskImage Attached False, only system disk present; cropped and serial masked. |
| [220x05](220x05-hd013-vhdx-remounted.webp) | Mount-DiskImage restores Attached True, online virtual disk and healthy R:; test folder created and Test-Path True. |
