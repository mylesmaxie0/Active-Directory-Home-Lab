# Active Directory Home Lab

**Windows Server | Active Directory | DNS | DHCP | Group Policy | Proxmox**

## Overview
Designed and deployed a virtualized Windows Server environment using Proxmox to simulate an enterprise Active Directory network.

Configured centralized user management, network services, domain-joined workstations, and Group Policy security controls.

## Technologies
- Proxmox VE
- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- DNS & DHCP
- Group Policy (GPO)
- PowerShell

## Lab Architecture

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Domain | corp.local |
| DNS | 192.168.10.10 |
| DHCP | 192.168.10.100–200 |
| Workstations | CLIENT01, CLIENT02 |
| Network | 192.168.10.0/24 |

## Key Implementations
- Deployed and promoted a Windows Server domain controller.
- Configured Active Directory, DNS, and DHCP services.
- Created organizational units, domain users, and security groups.
- Joined Windows workstations to the domain.
- Implemented GPOs for password policies, workstation hardening, and user restrictions.
- Validated domain authentication, DNS resolution, DHCP assignment, and GPO application.

## Validation
Used PowerShell and Windows administration tools to verify:
- Domain controller health (`dcdiag`)
- DNS resolution (`nslookup`)
- DHCP configuration and leases
- Domain authentication
- Applied Group Policies (`gpresult /r`)

## Skills Demonstrated
Windows Server Administration · Active Directory · Identity Management · DNS/DHCP · Group Policy · PowerShell · Virtualization · Troubleshooting

## Project Status
**In Progress** — Implementation documentation, configuration screenshots, and validation results will be added as the lab is completed.
