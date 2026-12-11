# Original lab notes — historical reference

These are the original working notes, including Linux/Wazuh commands and intermediate troubleshooting attempts. They are not a validated runbook. See the dedicated Wazuh project for the structured implementation.

## Built and configured a Windows VM via VMWare Workstation Pro ##
  ## Chose Windows VM because it is the most common OS supported in entry-level helpdesk jobs ##

## Practiced local user account creation, password management, and user permissions ##
  ## Created admin and standard user accounts, disabled and enabled them via Windows Settings and/or Command Prompt

## Troubleshot simulated desktop support issues involving system performance, application errors, Windows updates, and device management.
  ## Installed Wazuh OVA file on host machine then proceeded to open in VMWare Workstation Pro
    ## Opted to upgrade VM to latest hardware compatibility version
    ## Altered VM instead of cloning
    ## Edited VM settings
      ## Selected NAT for Network Adapter because allows Wazuh server to access Internet through host machine, required for downloading updates and communicating with external resources
      ## Added Network Adapter 2 and selected "VMnet1 (Host-only)" to allow secure communication b/t VMs w/o exposing traffic to physical network
    ## Powered on VM, typed in login credentials the provided a command for "sudo vi /etc/sysconfig/network-scripts/ifcfg-eth1" static IP address
      ## entered info as follows:
        ## DEVICE=eth1 (specifies i'm configuring Network Adapter 2 attached)
        ## ONBOOT=yes (automates network interface startup)
        ## BOOTPROTO=no (disables automatic IP assignment through DHCP, allowing me to use static IP address instead)
        ## TYPE=Ethernet (identifies interface as standard ethernet network connection)
        ## NM_CONTROLLED=no (prevents network manager from automatically this interface, ensuring that settings in this configuration file remain unchanged)
        ## IPADDR=192.168.168.10 (assigns static IP address to Network Adapter 2, used to access Wazuh web interface from VM browser.. w/in subnet)
        ## NETMASK=255.255.255.0 (defines subnet mask, which determines network range and allows devices on same network to communicate with each other)
        ## DNS=8.8.8.8 (sets Google's public DNS server)
      ## Typed ":wq" to save and exit editor
    ## Entered command "sudo service systemd-sysctl restart network" to restart network service so new config takes effect
  ## Ran static IP 192.168.168.10 in web browser and received security warning (NET::ERR_CERT_AUTHORITY_INVALID)
    ## Found existing certificate was generated for the localhost IP address (127.0.0.1), rather than the private IP address 192.168.168.10 used to access the Dashboard
    ## Prepped to regenerate Dashboard certificate via:
      ## locating root CA private key "sudo find / -type f -name "root-ca.key" 2>/dev/null"
      ## locating Wazuh certificate generation tool "sudo find / -type f -name "wazuh-certs-tool.sh" 2>/dev/null"
      ## verifying existing certificate's trust chain independently of the IP address "sudo openssl verify -CAfile /etc/wazuh-dashboard/certs/root-ca.pem /etc/wazuh-dashboard/certs/wazuh-dashboard.pem"
    ## Created secure backup directory "sudo mkdir -p /root/wazuh-dashboard-backup"
    ## Restricted access to the backup directory "sudo chmod 700 /root/wazuh-dashboard-backup"
    ## Backed up the existing certificates "sudo cp -a /etc/wazuh-dashboard/certs /root/wazuh-dashboard-backup/"
    ## Backed up the Dashboard configuration file "sudo cp -a /etc/wazuh-dashboard/opensearch_dashboards.yml /root/wazuh-dashboard-backup/"
    ## Verified backup "sudo ls -lR /root/wazuh-dashboard-backup/"
    ## Generated new local CA
      ## Create a secure certificate workspace "sudo mkdir -m 700 /root/wazuh-dashboard-tls"
      ## Generate the new CA private key "sudo openssl genrsa -out /root/wazuh-dashboard-tls/lab-ca.key 4096"
      ## Generate the new root CA certificate "sudo openssl req -x509 -new -sha256 \
                                                -key /root/wazuh-dashboard-tls/lab-ca.key \
                                                -days 3650 \
                                                -out /root/wazuh-dashboard-tls/lab-ca.pem \
                                                -subj "/O=HomeLab/CN=Wazuh Lab Root CA" \
                                                -addext "basicConstraints=critical,CA:TRUE,pathlen:0" \
                                                -addext "keyUsage=critical,keyCertSign,cRLSign""
      ## Generate a new Dashboard private key "sudo openssl genrsa -out /root/wazuh-dashboard-tls/dashboard.key 2048"
      ## Generate a Certificate Signing Request (CSR) "sudo openssl req -new \
                                                        -key /root/wazuh-dashboard-tls/dashboard.key \
                                                        -out /root/wazuh-dashboard-tls/dashboard.csr \
                                                        -subj "/O=HomeLab/CN=wazuh-dashboard""
      ## Create the certificate extension configuration "sudo tee /root/wazuh-dashboard-tls/dashboard.ext >/dev/null <<'EOF'
                                                          basicConstraints=critical,CA:FALSE
                                                          keyUsage=critical,digitalSignature,keyEncipherment
                                                          extendedKeyUsage=serverAuth
                                                          subjectAltName=IP:192.168.168.10,IP:127.0.0.1,DNS:wazuh-dashboard
                                                          subjectKeyIdentifier=hash
                                                          authorityKeyIdentifier=keyid,issuer
                                                          EOF"
      ## Sign the new Dashboard certificate "sudo openssl x509 -req \
                                              -in /root/wazuh-dashboard-tls/dashboard.csr \
                                              -CA /root/wazuh-dashboard-tls/lab-ca.pem \
                                              -CAkey /root/wazuh-dashboard-tls/lab-ca.key \
                                              -CAcreateserial \
                                              -out /root/wazuh-dashboard-tls/dashboard.pem \
                                              -days 365 -sha256 \
                                              -extfile /root/wazuh-dashboard-tls/dashboard.ext"
    ## Install the new Dashboard certificate "sudo install -o wazuh-dashboard -g wazuh-dashboard -m 400 /root/wazuh-dashboard-tls/dashboard.pem /etc/wazuh-dashboard/certs/lab-dashboard.pem"
    ## Install the new Dashboard private key "sudo install -o wazuh-dashboard -g wazuh-dashboard -m 400 /root/wazuh-dashboard-tls/dashboard.key /etc/wazuh-dashboard/certs/lab-dashboard-key.pem"
    ## Verified hash match
  ## Discovered that issue is that "Type=ethernet" matches both Network Adapters
    ## Separated them so eth0 (Network Adapter) continues using DHCP for NAT and Internet access and eth1 (Network Adapter 2) receives permanent static IP for private VM communication
      ## ran "sudo tee /etc/systemd/network/20-eth0.network > /dev/null <<'EOF'
         [Match]
         Name=eth0

         [Network]
         DHCP=ipv4
         EOF"
so eth0 retains DHCP so Wazuh server continues accessing Internet through VMWare NAT
      ## ran "sudo tee /etc/systemd/network/30-eth1.network > /dev/null <<'EOF'
         [Match]
         Name=eth1

         [Network]
         Address=192.168.168.10/24
         DHCP=no
         EOF"
to assign permanent private IP address
    ## Ran commands "sudo networkctl reload" and "sudo networkctl reconfigure eth1" to RELOAD and RECONFIGURE only eth1

    ## subnet IP: 192.168.168.0
    ## subnet mask: 255.255.255.0
    ## NAT gateway: none
    ## DHCP pool: 192.168.168.128-154
    ## new static IP: 192.168.168.10
## Used Task Manager, Device Manager, Computer Management, and Event Viewer to diagnose common Windows issues

## Documented troubleshooting procedures and resolutions
