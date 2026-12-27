# Homelab

Documentation, configuration templates, and architecture notes for my two-node homelab running **Proxmox VE** on a Dell OptiPlex 7010 and **CasaOS (Docker)** on a Raspberry Pi 5.

**Status:** In Progress (Active)  
**Remote Access:** Tailscale VPN (private) & Cloudflare Tunnels (selective public exposure)  

---

## Overview

This repository documents the hardware, storage layout, virtual machines, Docker services, and networking setup powering my homelab. The environment splits workloads between an x86 virtualization host (core infrastructure, storage, monitoring, and VMs) and a low-power ARM node (media, photos, maps, and utility containers).

---

## Hardware

| Node | Hardware Specs | OS / Platform | Role |
| :--- | :--- | :--- | :--- |
| **Main Host** | Dell OptiPlex 7010<br>3rd-gen Intel i7 • 24 GB DDR3<br>1 TB 2.5" internal HDD<br>4-bay USB enclosure (`1.5 TB WD Caviar` + `WDC WD160EDGZ-11B2DA0` 16 TB HDD) | Proxmox VE | Hypervisor, NAS (OMV), local APT mirror, Wazuh manager |
| **Docker Host** | Raspberry Pi 5 (16 GB RAM) | CasaOS / Docker | Media, photo backup, file conversion, dashboards, and map tile services |

---

## Storage & Data Flow

* **Internal Boot & OS:** Proxmox VE and VM/LXC boot drives live on the OptiPlex 7010's internal **1 TB 2.5" HDD**.
* **External USB Enclosure:** A **4-bay USB enclosure** attached to the OptiPlex holds a **1.5 TB WD Caviar** and a **Western Digital 16 TB HDD (`WDC WD160EDGZ-11B2DA0`)** for bulk/secondary storage.
* **Shared NAS Storage:** The **OpenMediaVault** VM manages a **16 TB storage disk** and shares storage over the network.
* **CasaOS Container Data:** All container files on the Raspberry Pi 5 map to a folder linked to the OpenMediaVault **16 TB share** instead of filling local Pi storage.

---

## Services & Exposure

### Proxmox Host (`Dell OptiPlex 7010`)
* **Proxmox VE Manager** — Hypervisor management and VM/LXC orchestration. *(Tailscale only)*
* **OpenMediaVault (VM)** — Network storage management (16 TB disk) backing the CasaOS containers. *(Tailscale only)*
* **Local APT Repository** — Local package mirror serving Ubuntu, Kali Linux, and Raspberry Pi OS. *(Tailscale only)*
* **Wazuh Agent Manager** — Security monitoring and agent management. *(Tailscale only)*
* **Christmas List Website** — *Offline / Archived* (temporary seasonal project; previously exposed via Cloudflare Tunnel).

### CasaOS Host (`Raspberry Pi 5`)
* **Immich** — Self-hosted photo and video management. *(Exposed via Cloudflare Tunnel)*
* **ConvertX** — File conversion utility. *(Tailscale only)*
* **Grafana** — Metrics visualization and dashboards. *(Tailscale only)*
* **Jellyfin** — Media streaming server. *(Tailscale only)*
* **tileserver-gl** — Vector/raster map tile server. *(Tailscale only)*
* **mapproxy** — Map tile caching and proxy service. *(Tailscale only)*

---

## Networking & Security

* **Tailscale VPN:** Primary private access method for all internal management interfaces, storage, monitoring, and media services.
* **Cloudflare Tunnels:** Used only for **Immich** (and previously the now-offline Christmas list website) to allow external access without opening router ports directly.
* **Monitoring:** **Wazuh** tracks host security and agent activity across the lab.

> **Security Note:** Do not commit `.env` files, Cloudflare Tunnel tokens, Tailscale auth keys, Wazuh API/enrollment keys, or private domain/IP details. Use `.env.example` templates with placeholder values instead.

---

## Repository Structure

```text
homelab/
├── README.md                    # Architecture overview, hardware, services, and notes
├── docs/
│   ├── storage-and-backups.md   # Drive layout, OMV shares, CasaOS mounts, known constraints
│   └── network-and-security.md  # Tailscale, Cloudflare Tunnel exposure rules, Wazuh setup
├── proxmox-optiplex-7010/       # PVE/OMV notes, APT mirror configs, Wazuh manager notes
├── casaos-pi5/                  # Sanitized Docker Compose files and Pi 5 notes
└── temporary-projects/
    └── christmas-list-web/      # Archived / offline seasonal web project