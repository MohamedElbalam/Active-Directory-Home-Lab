# Active Directory home lab

**BrightFalcon** is a fictional company with five departments and 30 employees. I'm building a Windows domain to answer a help desk question. When someone transfers from HR to Finance, how do I prove they can edit Finance files and can no longer open HR records?

**Status · Initial inventory complete.** I checked the Proxmox host, reviewed the existing VMs and found that the Windows Server ISO was missing from local storage. [Lab readiness checks](docs/lab-readiness.md) are still underway. My next step is to trace the Windows 11 network path to pfSense. Domain deployment and access tests are planned.

## The case to follow

[Ticket BF-001 · HR to Finance](docs/employee-transfer.md) follows one employee before and after a role change. The account stays the same. The plan is to change group membership, leave folder permissions alone and check all seven shares using direct paths.

A missing drive letter only tells me the drive isn't mapped. I still need to try opening a known file.

## Build plan

| Phase | What I'll demonstrate | Evidence to publish |
| --- | --- | --- |
| 1 · Lab readiness | Confirm capacity, client edition and network layout | [Dated readiness notes](docs/lab-readiness.md) |
| 2 · Domain services | Join Windows 11 to the domain and verify an online sign-in | DNS discovery and sign-in checks |
| 3 · Onboarding | Create 30 fictional accounts with PowerShell and avoid duplicates | Sanitized script and reconciliation counts |
| 4 · Access control | Assign permissions through groups and apply workstation policy | Group map, NTFS checks and policy results |
| 5 · Help desk tickets | Transfer an employee and disable a separate test account | [14 planned access checks](tests/transfer-matrix.csv) and ticket outcomes |
| 6 · Recovery | Test a second controller and restore a sample file | Fresh sign-in evidence and a file integrity comparison |

## Proposed lab layout

```mermaid
flowchart TD
    FW["pfSense · DHCP and gateway"] --- LAN["Proxmox lab switch"]
    LAN --- PC["WS01 · Windows 11"]
    LAN -.-> A["DC01 · AD DS and DNS"]
    LAN -.-> F["FS01 · File shares"]
    LAN -.-> B["DC02 · Second controller and DNS"]
    A <-->|Replication| B
```

The dashed connections show planned servers. WS01 is the proposed workstation name. Both controllers will share one physical host, so the outage exercise will test a controller failure only.

## Publishing notes

I keep detailed working notes privately. Each verified milestone gets a [short report](templates/milestone.md) describing what changed, how I tested it, what failed and what I still need to check. The [publication checklist](.github/PULL_REQUEST_TEMPLATE.md) covers evidence and privacy.
