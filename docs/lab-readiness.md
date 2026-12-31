# Lab readiness

**31 December 2026 · Inventory in progress**

The host is a Dell PowerEdge T430 running Proxmox VE with 64 GiB of RAM. A Windows 11 VM is available. I have not yet confirmed its edition or suitability for a domain join.

## What I know

| Observation | What it supports | What remains open |
| --- | --- | --- |
| A previous Windows 11 test showed a DHCP lease and a successful gateway ping after a firewall restart. | The client reached the local gateway during that test. | Recheck the current virtual switch and firewall assignments. DNS, upstream connectivity and isolation require separate checks. |
| The inventory lists separate storage for installation media and VM disks. | I can plan VM disk space separately from installer storage. | Reconcile units and available space directly in Proxmox before sizing the new VMs. |
| The local ISO list did not contain Windows Server media during the inventory. | Installation media is still needed. | Verify the selected installer and the update path before starting the first server. |

[Earlier network case and validation steps](https://github.com/MohamedElbalam/AI-assisted-SOC-Log-Analysis-Detection-Lab/blob/2eeb2c43f4b66436d99180f1a6724b1f9e00c259/lab-setup/proxmox-network.md)

## Before creating DC01

- [ ] Confirm the active firewall and workstation identities and power states.
- [ ] Check current free RAM, installer storage and VM disk capacity separately.
- [ ] Confirm the client supports domain join and the lab network is separated from management.
- [ ] Document the DHCP pool and reserve server addresses without overlap.
- [ ] Verify installation media, a recovery path and a separate backup destination.

Exact addresses, host identifiers, raw console output and configuration backups stay in private notes.
