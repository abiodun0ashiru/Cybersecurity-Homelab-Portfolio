# GLPI / Linux security baseline

**State:** Partial implementation — MariaDB baseline verified; application-level controls remain pending unless stated.

| Control | Implementation / verification |
| --- | --- |
| Least privilege | Named GLPI administrator active; Super-Admin / Root Entity UI observed; technician and requester permission tests pending |
| Default accounts | [Account inventory](../screenshots/43-glpi-default-accounts-disabled.webp) confirms four default interactive accounts inactive; dedicated administrator and built-in system account active. [Negative authentication test](../screenshots/45-glpi-disabled-account-login-denied.webp) explicitly rejected a deactivated/removed account (submitted login not visible). Password rotation and separate denial tests for each remaining default account not independently captured. |
| Database | [Baseline verified](../screenshots/27-glpi01-mariadb-hardening-verification.png): only localhost accounts; no anonymous account or test schema; bind address 127.0.0.1. [Loopback binding persisted after reboot](../screenshots/28-glpi01-application-stack-health.png). [Windows TCP 3306 negative test](../screenshots/29-win11-glpi01-web-connectivity.webp) passed (inaccessible). [447 GLPI base tables verified](../screenshots/46-glpi-database-table-count.webp) after setup. Local GLPI account login to `glpi` and denied SELECT on mysql.user verified on 2026-12-19; [Final account inventory and schema](../screenshots/31-glpi-database-account-verification.png), [login and system table denial](../screenshots/32-glpi-database-least-privilege-test.png) and [schema/global grants](../screenshots/33-glpi-database-grant-scope.png) verified: 20 schema grants on glpi only, no grant option, global USAGE only. |
| Web application | GLPI 12.0.3 release checksum verified; [selected file ownership](../screenshots/36-glpi-application-files-verification.webp) verified (root-owned public and code listing; www-data-owned config/files). Apache syntax and [Windows setup page](../screenshots/38-win11-glpi-setup-page.webp) verified; [Public-only virtual host document root and configured client allowlist](../screenshots/37-glpi-apache-vhost-verification.webp) verified; negative test from unauthorized network pending. Initial HTTP test only; TLS pending. [Installer security and required permission checks](../screenshots/40-glpi-installer-security-and-marketplace-checks.webp) passed as visible; suggested Marketplace write warning intentionally retained to limit application code write access. |
| TLS | Use lab-issued or otherwise trusted certificate with correct SAN; validate from Windows. Never bypass warnings as the finished state |
| Network | Planned: UFW inbound deny; allow only necessary web/admin ports from authorized lab clients. Workstation HTTP and database isolation verified; firewall rules not yet validated. |
| Updates | Record GLPI, PHP, Apache, MariaDB and OS versions; apply compatible patches |
| Logs and backup | Monitor service errors and auth events; maintain database/files backup and test recovery |
| LDAP | Prefer LDAPS with certificate validation and dedicated limited bind account |
| Evidence privacy | Redact credentials, tokens, user identifying data, external addresses and private keys |

**Known distinction:** A self-signed HTTPS certificate provides encryption but does not automatically establish client trust. Test certificate chain trust explicitly rather than merely clicking through browser warnings.
