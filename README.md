# homelab

THis is a simple description of my homelab architecture

# Components

1. Proxmox, a 2 server cluster
   1. Based on
      1. Lenovo thinkcenter 720
         1. 16GB ram
         1. 256 gb nvme disk formatted zfs raid0
         1. 256 gb ssd disk formatted zfs raid0
         1. Software
            1. pve-manager/9.3.1/4cbab754a7da645d
            1. Proxmox VE updates Non production-ready repository enabled!
      1. Lenovo Thinkcenter 900
         1. 16GB ram
         1. 1024 gb nvme disk formatted zfs raid0
         1. Software
            1. pve-manager/9.3.1/4cbab754a7da645d
            1. Proxmox VE updates Non production-ready repository enabled!
      1. Raspberry PI 4
         1. 8 GB ram
         1. 512 GB NVME disk
         1. Software
            1. Raspos 64 bit
            1. Quorum til proxmox
            1. NFS til fileshare
            1. Ser2net til at dele Conbee II zigbee device via TCP
1. Network
   1. TPLink router C9
   2. Manages all network components for LXC's and VMs
      1. No Internet is published, except through cloudflare 
   4. DHCP
      1. RAnge 192.168.0.100-199
         1. Fixed leases
             1. 192.168.0.125 keycloak
             2. 192.168.0.159 ssitest2
             3. 192.168.0.112 solarplanet
             4. 192.168.0.183 ubuntumain
             5. 192.168.0.151 homeassistant
   1. Fixed IPs
      1.  192.168.0.1 TPLink rounter and DNS
      2.  192.168.0.5 pve900 Proxmox node
      3.  192.168.0.6 pve720 proxmox node
      4.  192.168.0.7 Raspberry PI  
1. Cloudflare
   1. Tunnel defined for
      1. ha.kaaber.org, used for homeassistant
      1. pve.kaaber.org, used for pve access - requires google login
      1. auth.kaaber.org - used for keycloak
   1. Cloudflared - currently running on homeassistant
1. Keycloak
    1. Runnung as a LXC
    2. Running HA with ZFS replication  
    1. Used to ensure login for alle external services
       1. Realm: kaaber
       2. Clients
          1. proxmox - combined with cloudflare restricted access and standard pve OIDC login
          1. homeassistant - with HA OIDC marketplace by christiaangoossens
             1. Not complete yet
             1. Login is working!
             1. TODO. 
                1. A way to ensure that admins can only used OIDC login when remote
                1. Phone app must work when remote using OIDC login
                2. Konfiguration til HA med ZFS replikering
    1. TODO
       2. Setting up SSH access to various systems     
1. Homeassistant
    1. Running as a VM
      2. Running HA with ZFS replication  
      1. Controling 
         1. Solplanet Solar Energy system through evcc
         1. zigbee devices through TCP proxy on raspberry
         1. ESP32 buttons
         1. Wiz Devices
         1. 2 teslas using teslamate
     1. Using
        1. EVCC as an add-on
           1. Teslamate
           1. Solplanet
           1. Easee home charger
1. Ubuntumain
    1. Running as a VM
      2. Running HA with ZFS replication  
    1. Running docker
       1. Teslamate
1. Backup
   1. ZFS replication on major PVE services
   2. TODO. PBS for backup to the NFS share on raspberry
       
