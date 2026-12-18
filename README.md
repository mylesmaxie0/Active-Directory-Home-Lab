# Active Directory Home Lab

## Objective

The Active Directory Home Lab project aims to build a virtualized Windows enterprise environment using Proxmox, Windows Server 2025, and Windows 11 Pro. The primary focus is to configure and manage Active Directory Domain Services (AD DS), DNS, DHCP, and Group Policy while connecting Windows client machines to a domain.

This project is designed to provide hands-on experience with Windows domain administration, user and computer management, network services, and basic enterprise security.

### Skills Learned

- Understanding of Active Directory Domain Services and domain management.
- Creating and managing users, groups, and Organizational Units (OUs).
- Configuring DNS and DHCP for a Windows domain environment.
- Joining Windows client machines to an Active Directory domain.
- Creating and applying Group Policy Objects (GPOs).
- Using PowerShell to automate administrative and validation tasks.
- Troubleshooting domain, DNS, and network connectivity issues.

### Tools Used

- **Proxmox VE** – Virtualization platform for hosting lab machines.
- **Windows Server 2025** – Domain controller and network services.
- **Windows 11 Pro** – Domain-joined client machines.
- **Active Directory Users and Computers** – User, group, and computer management.
- **DNS Manager** – DNS configuration and record management.
- **DHCP Manager** – IP address scope configuration.
- **Group Policy Management** – Centralized security and workstation policies.
- **PowerShell** – Administration, automation, and validation.

## Steps

### 1. Virtual Lab Setup

Create an isolated virtual network in Proxmox and deploy the Windows Server 2025 and Windows 11 Pro virtual machines.

*Ref 1: Proxmox dashboard showing the virtual machines used in the lab.*

### 2. Active Directory Configuration

Install Active Directory Domain Services and promote the Windows Server machine to a domain controller. Create the planned domain, `corp.local`, and organize users and computers into Organizational Units.

*Ref 2: Active Directory Users and Computers showing the domain structure, users, and Organizational Units.*

### 3. DNS and DHCP Configuration

Configure DNS for domain name resolution and DHCP to automatically assign IP addresses to client machines on the isolated lab network.

*Ref 3: DNS and DHCP Manager showing the configured records and address scope.*

### 4. Domain-Join Client Machines

Connect the Windows 11 Pro client machines to the Active Directory domain and verify that they appear in Active Directory.

*Ref 4: Windows 11 workstation showing successful domain membership.*

### 5. Group Policy Configuration

Create and test Group Policy Objects to apply centralized settings, such as password policies, account lockout settings, screen lock requirements, and workstation restrictions.

*Ref 5: Group Policy Management showing the configured policies and their scope.*

### 6. Testing and Validation

Use PowerShell and Windows administrative tools to verify domain connectivity, DNS resolution, client configuration, and Group Policy application.

*Ref 6: PowerShell or command prompt showing domain and Group Policy validation results.*

---

**Note:** Screenshots will be added as each project phase is completed. The descriptions above are planned evidence, not claims that the configurations have already been completed.
