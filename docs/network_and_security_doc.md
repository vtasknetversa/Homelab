# Networking & Security

## Access Model

* **Tailscale VPN (Default / Private):** All internal management panels, storage shares, local APT mirror, Wazuh manager, and most CasaOS services are accessed privately over Tailscale rather than exposed to the public internet.
* **Cloudflare Tunnels (Selective Exposure):**
  * **Immich:** Exposed through a Cloudflare Tunnel so photos/videos can be accessed externally without port forwarding.
  * **Christmas List Website:** Previously exposed via Cloudflare Tunnel; now **offline / archived**.

## Monitoring

* **Wazuh:** Agent manager runs on the Proxmox host side to monitor hosts and agents.

## Hygiene Checklist

* Keep tunnel tokens, auth keys, passwords, and private IP/domain details out of tracked files.
* Review exposed endpoints periodically and keep containers/VMs updated.