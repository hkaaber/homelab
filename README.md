# Homelab Architecture

En samlet oversigt over infrastruktur, netværk, identitetsstyring (SSO/MFA) og tjenester i mit homelab.

---

## 1. Compute & Storage (Proxmox Cluster)

Et 2-node Proxmox VE cluster understøttet af en Raspberry Pi 4 som QDevice (quorum), delt storage og Zigbee-proxy.

### Hardware & Noder
* **pve900 (Lenovo ThinkCentre M900)** – `192.168.0.5`
  * **CPU/RAM:** 16 GB RAM
  * **Storage:** 1 TB NVMe (ZFS RAID0)
  * **Software:** `pve-manager/9.3.1` (No-Subscription / Test repository aktiveret)
* **pve720 (Lenovo ThinkCentre M720)** – `192.168.0.6`
  * **CPU/RAM:** 16 GB RAM
  * **Storage:** 256 GB NVMe (ZFS RAID0) + 256 GB SSD (ZFS RAID0)
  * **Software:** `pve-manager/9.3.1` (No-Subscription / Test repository aktiveret)
* **Raspberry Pi 4 (Hjælpenode)** – `192.168.0.7`
  * **CPU/RAM:** 8 GB RAM
  * **Storage:** 512 GB NVMe
  * **Software:** Raspberry Pi OS (64-bit)
  * **Roller:**
    * Proxmox Corosync QDevice (sikrer quorum ved 2-node cluster)
    * NFS-server til delt filstorage og kommende backups
    * `ser2net` TCP-proxy til ConBee II Zigbee-dongle

---

## 2. Netværk & IP-oversigt

* **Router & DNS:** TP-Link Archer C9 (`192.168.0.1`)
* **Subnet:** `192.168.0.0/24` (DHCP-range: `192.168.0.100–199`)
* **Ekstern eksponering:** Ingen åbne porte i routeren (ingen port-forwarding). Al ekstern adgang sker udelukkende via **Cloudflare Tunnel**.

| IP-adresse | Type | Hostname / Enhed | Beskrivelse |
| :--- | :--- | :--- | :--- |
| `192.168.0.1` | Statisk | TP-Link C9 | Gateway & lokal DNS |
| `192.168.0.5` | Statisk | `pve900` | Proxmox Node 1 |
| `192.168.0.6` | Statisk | `pve720` | Proxmox Node 2 |
| `192.168.0.7` | Statisk | `raspberrypi` | QDevice, NFS & `ser2net` Zigbee |
| `192.168.0.112` | DHCP Lease | `solarplanet` | Solplanet inverter / energiovervågning |
| `192.168.0.125` | DHCP Lease | `keycloak` | Keycloak LXC (Identity Provider) |
| `192.168.0.151` | DHCP Lease | `homeassistant` | Home Assistant OS VM |
| `192.168.0.159` | DHCP Lease | `ssitest2` | Test-instans |
| `192.168.0.183` | DHCP Lease | `ubuntumain` | Ubuntu Docker VM |

---

## 3. Ekstern Adgang & Sikkerhed (Cloudflare + Keycloak)

Al ekstern autentificering bygger på **Identity Brokering**, hvor **Google Workspace** (med tvungen 2FA/MFA) fungerer som øverste Identity Provider bag **Keycloak**.

### Cloudflare Tunnel (`cloudflared`)
Kører pt. som add-on på Home Assistant (`192.168.0.151`) og eksponerer følgende endpoints:
* **`ha.kaaber.org`** -> `http://192.168.0.151:8123` (Home Assistant)
* **`pve.kaaber.org`** -> `https://192.168.0.5:8006` (Proxmox VE – beskyttet af **Cloudflare Access** med krav om Google Workspace-login)
* **`auth.kaaber.org`** -> `http://192.168.0.125:8080` (Keycloak)

### Keycloak (`192.168.0.125` – LXC)
* **Tilgængelighed:** Proxmox High Availability (HA) aktiveret med **ZFS Replication** mellem `pve900` og `pve720`.
* **Realm:** `kaaber`
* **Upstream IdP:** Google Workspace (*Internal* OAuth-klient låst til eget domæne)
* **Konfigurerede Clients:**
  1. **`proxmox`:** Native Proxmox OIDC-integration kombineret med Cloudflare Access.
  2. **`homeassistant`:** Integreret via HACS-komponenten `hass-oidc-auth` (*christiaangoossens*). Web-login virker.

---

## 4. Virtuelle Maskiner & Tjenester

### Home Assistant (`192.168.0.151` – VM)
* **Tilgængelighed:** Proxmox High Availability (HA) aktiveret med **ZFS Replication** mellem `pve900` og `pve720`.
* **Add-ons:**
  * **Cloudflared:** Styrer tunnelen til Cloudflare.
  * **evcc:** Energistyring og opladning (integreret med Solplanet, Easee ladeboks og Teslamate).
* **Enheder & Integrationer:**
  * Solplanet solcelleanlæg (via evcc)
  * Easee Home ladeboks (via evcc)
  * Zigbee-enheder (forbundet til ConBee II via `ser2net` TCP-proxy på Raspberry Pi `192.168.0.7`)
  * ESP32-knapper & WiZ-lyskilder
  * 2x Tesla (data via Teslamate)

### Ubuntumain (`192.168.0.183` – VM)
* **Tilgængelighed:** Proxmox High Availability (HA) aktiveret med **ZFS Replication** mellem `pve900` og `pve720`.
* **Docker-tjenester:**
  * **Teslamate:** Logning og telemetri for 2 Teslaer (leverer data til Home Assistant og evcc).

---

## 5. High Availability & Backup

* **ZFS Replication & Proxmox HA:** Kritiske tjenester (`homeassistant`, `ubuntumain` og `keycloak`) replikeres løbende mellem `pve900` og `pve720` via ZFS, så de automatisk kan genstarte på den anden node ved hardwarefejl (da begge noder kører ZFS RAID0 uden lokal disk-redundans).

---

## 6. Roadmap / TODO

* [ ] **Dedikeret Cloudflared LXC:** Flyt `cloudflared` væk fra Home Assistant over i sin egen LXC med Proxmox HA og ZFS-replikering, så ekstern adgang til `pve.kaaber.org` og `auth.kaaber.org` ikke afhænger af, at HA kører.
* [ ] **Home Assistant fjernadgang:** Lås lokale HA-admin-konti til *Kun lokalt login* (kræver korrekt `trusted_proxies` for Cloudflared), så eksternt login kun kan ske via OIDC.
* [ ] **Home Assistant Companion App:** Færdiggør OIDC-login på telefon-appen via Device Code Flow (`/auth/oidc/device`).
* [ ] **SSH med Keycloak & MFA:** Opsæt centraliseret SSH-autentificering (f.eks. via Step-CA eller PAM-OIDC) mod Proxmox-noder, Raspberry Pi og `ubuntumain`.
* [ ] **Proxmox Backup Server (PBS):** Opsæt PBS med backup-lager på NFS-sharet på Raspberry Pi (`192.168.0.7` – 512 GB NVMe) til fulde snapshots ud over ZFS-replikering.
