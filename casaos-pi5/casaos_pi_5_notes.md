# Docker Host — Raspberry Pi 5 (CasaOS)

**Specs:** Raspberry Pi 5 (16 GB RAM)  
**Platform:** CasaOS / Docker  
**Storage:** Container files map to a folder linked to the OpenMediaVault 16 TB share.

## Services

* **Immich** — Photo and video management *(Exposed via Cloudflare Tunnel)*
* **ConvertX** — File conversion *(Tailscale only)*
* **Grafana** — Dashboards and monitoring *(Tailscale only)*
* **Jellyfin** — Media server *(Tailscale only)*
* **tileserver-gl** — Map tile server *(Tailscale only)*
* **mapproxy** — Map tile proxy/cache *(Tailscale only)*

Add sanitized Docker Compose files or notes under `casaos-pi5/compose/` as you clean up secrets.