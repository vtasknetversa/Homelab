# Storage & Backups

## Current Drive Layout

* **Dell OptiPlex 7010 Internal Drive:** `1 TB 2.5" HDD` — Hosts Proxmox VE and VM/LXC boot/OS disks.
* **4-Bay USB Enclosure (attached to OptiPlex 7010):**
  * `1.5 TB WD Caviar` HDD
  * `WDC WD160EDGZ-11B2DA0` (16 TB HDD)
* **OpenMediaVault VM (on Proxmox):** Manages a `16 TB` storage disk and shares directories over the network.

## CasaOS Container Storage Flow

* Container files and persistent app data on the **Raspberry Pi 5** map to a folder linked to the **OpenMediaVault 16 TB** network share rather than residing solely on local Pi storage.

## Constraints & Future Plans

* **No Redundancy or Backups:** Currently operating without RAID redundancy or secondary/off-site backups due to budget constraints. Prioritize careful handling of irreplaceable data (such as Immich photos) and monitor drive SMART stats regularly.
* **Performance & Stability Notes:**
  * Concurrent VM disk activity on the internal `1 TB 2.5" HDD` can bottleneck compared to an SSD.
  * Keep an eye on temperatures, power delivery, and USB connection stability in the 4-bay enclosure.