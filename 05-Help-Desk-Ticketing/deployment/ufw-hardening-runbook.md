# GLPI01 — Linux firewall hardening with UFW

**Completed:** 2026-12-24 (lab checkpoint). **Scope:** Existing GLPI ITSM deployment; no new VM, network, or monitoring integration.

## Objective and baseline

Apply a default-deny inbound host firewall while preserving remote administration and trusted GLPI access. The VMware inventory name WIN11-AD-LAB identifies the test workstation; its guest hostname is masked in the published copy. GLPI01 has lab interface `ens34` (192.168.168.30/24), NAT interface `ens33` (192.168.77.135/24 at capture), and a NAT default route via 192.168.77.2. The Windows admin source was 192.168.168.131, using AD DNS 192.168.168.20; GLPI resolves to 192.168.168.30. Recheck the source IP before future changes; do not assume a DHCP address stays fixed.

- [Windows source IP, AD DNS, GLPI A record and pre-change TCP/22 reachability](../screenshots/118a-win11-ufw-admin-source-baseline.webp); [GLPI01 lab/NAT interfaces, routing and route to authorized admin](../screenshots/118b-glpi-ufw-network-baseline.webp).
- [Listener inventory, Apache/MariaDB active, syntax OK and trusted local HTTPS 200](../screenshots/119-glpi-ufw-listener-service-baseline.webp). SSH and Apache listened on non-loopback addresses; MariaDB was already bound to 127.0.0.1:3306.
- [UFW 0.36.2 installed but inactive](../screenshots/120-glpi-ufw-inactive-baseline.webp). Package refresh was successful and UFW was already current (0.36.2-9build1); 13 other packages were upgradeable, not upgraded in this checkpoint.
- [IPv6 enabled](../screenshots/121-glpi-ufw-prechange-backup.webp). Before changes, `/etc/ufw` and `/etc/default/ufw` archived under `/root/glpi-ufw-backup/ufw-prechange-20261224-150857.tar.gz`; directory requested mode 700, archive root:root mode 600, listing verified. No backup contents uploaded; restoration was not exercised.

## Intended firewall policy

| Direction / port | Source | Destination / interface | Purpose |
| --- | --- | --- | --- |
| Inbound TCP/22 | 192.168.168.131 | 192.168.168.30 on ens34 | Authorized SSH administration |
| Inbound TCP/80 | 192.168.168.0/24 | 192.168.168.30 on ens34 | HTTP-to-HTTPS redirect |
| Inbound TCP/443 | 192.168.168.0/24 | 192.168.168.30 on ens34 | Internal GLPI HTTPS |
| Inbound other | Default deny | No additional user allow rules | Limit unsolicited inbound traffic |
| Outbound | Default allow | Existing routes | DNS, updates and existing dependencies |
| Routed | Default deny configured | Reported disabled (routed) in UFW status | No forwarding requirement |

IPv6 support remains enabled; no broad IPv6 user allow entries remain. UFW's built-in rules are not enumerated by the three user-defined allow entries.

## Configuration and troubleshooting

Run from GLPI01, keeping VMware console recovery available. These are the scoped commands used in the exercise (do not reapply to an already-correct firewall without reviewing existing rules).

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw default deny routed
sudo ufw logging low
sudo ufw allow in on ens34 proto tcp from 192.168.168.131 to 192.168.168.30 port 22 comment 'Authorized lab administration'
sudo ufw allow in on ens34 proto tcp from 192.168.168.0/24 to 192.168.168.30 port 80 comment 'Internal HTTP redirect'
sudo ufw allow in on ens34 proto tcp from 192.168.168.0/24 to 192.168.168.30 port 443 comment 'Internal GLPI HTTPS'
sudo ufw show added
```

[Default deny incoming/routed, allow outgoing, low logging configured](../screenshots/122-glpi-ufw-default-policy.webp); [Three correct scoped rules staged, followed by accidental broad IPv4/IPv6 rules](../screenshots/122b-glpi-ufw-rule-staging-troubleshooting.webp).

**Issue:** Three broad allow commands (22, 443 and Apache Full) were inadvertently added after the scoped rules. With IPv6 enabled, this created six additional unrestricted entries. Initial activation showed nine rules. A successful permitted-client test alone could not prove least privilege. [Initial active firewall had nine rules including six unrestricted entries](../screenshots/122c-glpi-ufw-initial-overbroad-policy.webp).

**Remediation:** UFW was temporarily disabled (not a recommended steady state); the three broad rule definitions were explicitly deleted, including corresponding IPv6 entries. The corrected staged list contained exactly the intended three rules. [Temporary disable during remediation](../screenshots/122d-glpi-ufw-temporary-disable-redacted.webp); [Explicit deletion of broad 22, 443 and Apache Full rules in IPv4/IPv6](../screenshots/122a-glpi-ufw-overly-permissive-rule-remediation.webp).

```bash
sudo ufw delete allow 22
sudo ufw delete allow 443
sudo ufw delete allow "Apache Full"
sudo ufw show added
sudo ufw enable
sudo ufw reload
sudo ufw status verbose
sudo ufw status numbered
sudo systemctl is-enabled ufw
sudo grep '^ENABLED=' /etc/ufw/ufw.conf
sudo grep '^IPV6=' /etc/default/ufw
```

Only delete matching broad rules if present; verify the permitted source and console access first. The final output shows active, low logging, default deny incoming/allow outgoing/disabled routed, three scoped rules, service enabled, ENABLED=yes and IPV6=yes.

![Final active firewall policy](../screenshots/125a-glpi-ufw-corrected-policy-persistence.webp)
*Corrected policy after reload; no Anywhere or Anywhere (v6) user allow rules.*

## Acceptance results

| Test | Observed result | Evidence |
| --- | --- | --- |
| Firewall policy and reload | Active, exactly three scoped allow rules, startup enabled | [Final status](../screenshots/125a-glpi-ufw-corrected-policy-persistence.webp) |
| DNS and authorized client TCP | A record .30; 22, 80 and 443 True | [Windows retest](../screenshots/123c-win11-ufw-corrected-policy-retest.webp) |
| Negative connectivity | TCP/3306 and 8080 False after correction | [Windows retest](../screenshots/123c-win11-ufw-corrected-policy-retest.webp) |
| HTTP redirection | HTTP 301; Location https://glpi.corp.example.test/ | [Windows retest](../screenshots/123c-win11-ufw-corrected-policy-retest.webp) |
| SSH session | labadmin on glpi01; SSH_CONNECTION source .131, destination .30:22; active scoped policy | [SSH evidence](../screenshots/123d-win11-restricted-ssh-validation.webp) |
| Firewall logging | Earlier active-policy kernel UFW BLOCK entries on ens34, source .131 → destination .30, DPT=3306 and 8080; /var/log/ufw.log exists | [Block logs](../screenshots/124-glpi-ufw-block-logs-redacted.webp) |
| Application stack health | Earlier post-activation Apache and MariaDB active, Apache syntax OK, MariaDB loopback only, CA-validated local HTTPS 200 | [Service health](../screenshots/124a-glpi-ufw-service-health.webp) |
| Final browser test | Authenticated GLPI Super-Admin dashboard; Edge reports secure connection | [Dashboard](../screenshots/126-win11-glpi-post-firewall-secure-dashboard.webp) |

![Windows post-remediation port tests](../screenshots/123c-win11-ufw-corrected-policy-retest.webp)
*Positive and negative TCP checks and redirect on the authorized workstation.*

## Recovery and verification boundaries

The pre-change backup provides a recovery starting point. If access fails, use the VMware console, inspect rule order, current source address and routes, restore the intended restricted rule set and verify service health before declaring recovery. Disabling the firewall alone is not a successful recovery; re-enable and retest promptly. No backup restore or reboot was performed. The screenshots establish startup configuration and successful reload, not observed post-reboot behavior. The configured SSH restriction and authorized access were verified, but an unauthorized-source SSH trial or NAT/IPv6 ingress trial was not performed; do not claim these independent tests passed. The initial block logs precede remediation, with final negative TCP checks captured afterward. Neither live GLPI tickets nor technician/requester permissions have been verified.

**Next checkpoint:** [Department groups, users and role-based access](glpi-configuration.md). Continue the existing ITSM scope; do not count this firewall exercise as a completed GLPI ticket until the actual ticket workflow is performed.
