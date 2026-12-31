# Lab readiness

**31 December 2026 · Initial inventory complete · Phase 1 in progress**

Before creating the first domain controller, I checked the Proxmox host, its storage, the existing VM list and the local ISO library. The Windows Server ISO was missing, so I added installation media to the prerequisites. I also flagged a discrepancy in the disk figures before choosing a size for the server.

## Inventory findings

| Check | What I observed | What it means for the build |
| --- | --- | --- |
| Host memory | The Dell PowerEdge T430 had 64 GiB of RAM, with about 2 GiB in use at the time. | I’ll recheck memory with the intended lab VMs running before allocating RAM to the server. |
| Storage | Proxmox uses separate storage for installer images and VM disks. The VM disk figures in my notes disagree. | I’ll verify free space in each storage view before choosing a disk size. |
| Existing VMs | The inventory includes a Windows client and a firewall. Some VM labels differ between records. | I’ll confirm both machines in Proxmox and trace their network connections before changing any settings. |
| Installation media | The local ISO library had no Windows Server installer. | I’ll obtain and verify the installer before starting the server installation. |

## Next check

I’ll trace the Windows 11 network adapter through its virtual switch to the pfSense LAN interface. An earlier test showed that Windows could obtain a DHCP lease and reach its gateway. I still need to confirm the current network layout.

[Earlier network case and validation steps](https://github.com/MohamedElbalam/AI-assisted-SOC-Log-Analysis-Detection-Lab/blob/2eeb2c43f4b66436d99180f1a6724b1f9e00c259/lab-setup/proxmox-network.md)

## Before creating DC01

- [ ] Confirm the active firewall and workstation identities and power states.
- [ ] Check current free RAM, installer storage and VM disk capacity separately.
- [ ] Confirm the client supports domain join and the lab network is separated from management.
- [ ] Document the DHCP pool and reserve server addresses without overlap.
- [ ] Verify installation media, a recovery path and a separate backup destination.

Exact addresses, host identifiers, raw console output and configuration backups stay in private notes.
