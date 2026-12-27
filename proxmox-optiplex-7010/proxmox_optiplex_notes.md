# Proxmox Host — Dell OptiPlex 7010

**Specs:** 3rd-gen Intel i7, 24 GB DDR3, 1 TB 2.5" internal HDD, 4-bay USB enclosure (`1.5 TB WD Caviar` + `WDC WD160EDGZ-11B2DA0` 16 TB HDD)  
**OS:** Proxmox VE  

## Running Workloads

* **Proxmox VE Manager:** Hypervisor and VM/LXC management *(Tailscale only)*
* **OpenMediaVault (VM):** Manages 16 TB storage disk and network shares for CasaOS containers *(Tailscale only)*
* **Local APT Repository:** Serves packages for Ubuntu, Kali Linux, and Raspberry Pi OS *(Tailscale only)*
* **Wazuh Agent Manager:** Security monitoring and agent management *(Tailscale only)*