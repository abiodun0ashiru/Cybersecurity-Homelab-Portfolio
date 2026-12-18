# GLPI / Linux security baseline

**State:** Proposed controls — implementation and effectiveness not yet verified.

| Control | Implementation / verification |
| --- | --- |
| Least privilege | Named GLPI admin; technician and requester permissions separately tested |
| Default accounts | Change/disable demo/default accounts before use; verify no default credential works |
| Database | Local-only application DB user scoped to `glpi` database; no network-exposed DB |
| Web application | Official supported GLPI release; Apache DocumentRoot `.../glpi/public`; restricted writable paths |
| TLS | Use lab-issued or otherwise trusted certificate with correct SAN; validate from Windows. Never bypass warnings as the finished state |
| Network | UFW inbound deny; allow only host-only lab clients to necessary web/admin ports |
| Updates | Record GLPI, PHP, Apache, MariaDB and OS versions; apply compatible patches |
| Logs and backup | Monitor service errors and auth events; maintain database/files backup and test recovery |
| LDAP | Prefer LDAPS with certificate validation and dedicated limited bind account |
| Evidence privacy | Redact credentials, tokens, user identifying data, external addresses and private keys |

**Known distinction:** A self-signed HTTPS certificate provides encryption but does not automatically establish client trust. Test certificate chain trust explicitly rather than merely clicking through browser warnings.
