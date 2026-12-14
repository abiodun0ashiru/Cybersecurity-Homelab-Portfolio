# 00 — Virtual Homelab Foundations

**Windows 11 Help Desk Workstation · Linux-based Wazuh Server · VMware Networking**

## Project Overview

Built a virtual IT and security lab to practice operating-system setup, end-user support, network configuration, endpoint monitoring, and technical troubleshooting. The environment uses **VMware Workstation Pro**, a **Windows workstation VM**, and a **Linux-based Wazuh virtual appliance**.

This write-up documents the foundational workstation work. The full Wazuh implementation, with architecture, screenshots, and step-by-step troubleshooting, is published separately in [08-Wazuh](../../07-Wazuh-SIEM/README.md).

## Completed Foundations

| Component | Implementation | Documentation |
|---|---|---|
| **Windows 11 VM** | Built a virtual workstation for help desk practice, local accounts, administrative utilities, and security-agent integration | [Windows help desk lab notes](../../01-Windows-IT-Support/documentation/windows-workstation-notes.md) |
| **Linux-based Wazuh VM** | Deployed a Linux-based server appliance to support centralized security monitoring and command-line administration | [Wazuh setup](../../07-Wazuh-SIEM/documentation/01-wazuh-server-setup.md) |
| **Virtual network** | Configured NAT for internet connectivity and host-only VMnet1 for private VM communication; worked with static addressing and interface troubleshooting | [Network configuration](../../07-Wazuh-SIEM/documentation/02-network-configuration.md) |
| **Secure dashboard access** | Investigated browser certificate errors and used OpenSSL to work through TLS certificate remediation | [TLS troubleshooting](../../07-Wazuh-SIEM/documentation/03-ssl-tls-remediation.md) |

## Windows Help Desk Workstation

The Windows VM serves as a controlled practice workstation for entry-level IT support scenarios.

**Tasks practiced and documented:**
- Virtual machine deployment and configuration
- Local administrator and standard user accounts, password management, and account enable/disable operations
- Troubleshooting with Task Manager, Device Manager, Computer Management, and Event Viewer
- Simulated Windows desktop issues involving updates, applications, performance, and device management
- Wazuh endpoint installation and integration (documented in the Wazuh project)

**Evidence:** [Windows VM lab notes](../../01-Windows-IT-Support/documentation/windows-workstation-notes.md)

> The linked notes include early work-in-progress command records for the Wazuh server as well as the Windows workstation. Refer to the [dedicated Wazuh documentation](../../07-Wazuh-SIEM/documentation/README.md) for the structured server implementation. These are lab exercises, not production IT deployments.

### VMware workstation provisioning

![Windows 11 VM hardware and network settings](../screenshots/windows-11-vmware-hardware-settings.png)

*VMware shows 4 GB of RAM, two processors, a 64 GB virtual disk, and separate NAT and host-only network adapters.*

[Network adapter and DHCP troubleshooting](../../02-Networking-and-Diagnostics/windows-vm-connectivity-troubleshooting/README.md)

## Linux / Security Server Foundation

The Linux environment is used for Wazuh administration, networking, and security monitoring. Documented tasks include:
- Working with Linux commands and configuration files
- Configuring network interfaces and private addressing
- Service and connectivity troubleshooting
- Securing configuration backups and working with certificates

**Evidence:** [Wazuh server setup](../../07-Wazuh-SIEM/documentation/01-wazuh-server-setup.md) · [Network diagram](../../07-Wazuh-SIEM/architecture/network-diagram.md)

If an additional standalone Linux VM has been built beyond the Wazuh appliance, its distribution, setup, screenshots, and validation can be added here as a separate project.

## Technical Skills Demonstrated

Windows administration · Local user accounts · Linux command line · VMware Workstation Pro · NAT and host-only networking · TCP/IP · PowerShell · Bash · Windows troubleshooting utilities · SSL/TLS fundamentals · Technical documentation

## Next Lab Exercises

- [ ] Add sanitized screenshots and validation evidence for Windows VM setup and local account management
- [ ] Write at least three help desk-style tickets covering symptoms, diagnosis, resolution, and user-facing explanation
- [ ] Document an independent Linux VM setup if separate from the Wazuh server
- [ ] Practice Windows file permissions, backups, and system recovery
- [ ] Deploy Windows Server and Active Directory for domain administration exercises

---

[Return to Portfolio Home](../../README.md) · [Explore Completed Wazuh Project](../../07-Wazuh-SIEM/README.md)

*All exercises are performed in an authorized educational homelab. Do not commit credentials, secrets, or private keys.*
