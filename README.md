# Windows Server & Active Directory Homelab

A virtualized Windows enterprise infrastructure lab built with Proxmox VE, Windows Server 2022, and Windows 11 Pro. This project demonstrates the deployment and administration of an Active Directory domain environment, centralized Group Policy management, user and security group administration, and Windows file services.

The environment was designed to simulate core infrastructure found in a small enterprise network, with an emphasis on identity management, centralized administration, access control, and troubleshooting.

## Architecture

The lab runs on a Proxmox VE bare-metal hypervisor. Remote management is supported through Tailscale and a Raspberry Pi subnet router, while local devices access the environment through the home LAN.

The Windows environment consists of three primary systems:

| System       | Operating System    | Responsibility                                      |
| ------------ | ------------------- | --------------------------------------------------- |
| DC01         | Windows Server 2022 | Active Directory Domain Services, DNS, Group Policy |
| FILESERVER01 | Windows Server 2022 | SMB file services and access control                |
| CLIENT01     | Windows 11 Pro      | Domain-joined workstation and policy validation     |

**Domain:** `corp.example.com`

## Project Objectives

- Deploy and configure a Windows Server Active Directory domain.
- Implement an organized Organizational Unit (OU) structure.
- Create and manage domain users and security groups.
- Configure DNS for Active Directory domain services.
- Implement Group Policy Objects for centralized workstation management.
- Deploy Windows file services and configure SMB shares.
- Apply role-based access controls using Active Directory security groups.
- Validate domain authentication, policy application, and file access.
- Troubleshoot common Active Directory, Group Policy, and file-sharing issues.

## Infrastructure Implementation

### 1. Virtualization and Networking

- Deployed Proxmox VE as a bare-metal hypervisor.
- Created virtual machines for the domain controller, file server, and Windows client.
- Connected the lab systems through a shared virtual network bridge.
- Maintained separation between the Windows lab and existing home network services.
- Configured remote network access through Tailscale and a Raspberry Pi subnet router.

### 2. Active Directory Domain Services

Deployed Windows Server 2022 and promoted DC01 to a domain controller for a new Active Directory forest.

Implemented:

- Active Directory Domain Services (AD DS).
- Integrated DNS services.
- Domain and forest configuration.
- Organizational Units for users, groups, workstations, servers, and service accounts.
- Domain user account provisioning.
- Global Security Group administration.

### 3. Group Policy Management

Implemented three Group Policy Objects to manage workstation security, local administration, and user drive mappings.

**GPO_Workstation_Baseline**

- Disabled the Guest account and hid the last signed-in user.
- Enforced SMB client message signing.
- Set a 15-minute inactivity limit.

**GPO_Workstation_Admins**

- Added `GG_IT_Admins` to local workstation Administrators.
- Provided administrative access without Domain Admin membership.

**GPO_Drive_Mappings**

- Configured user drive mappings through Group Policy Preferences.
- Applied department-specific mappings using security group targeting.

### 4. Windows File Services

Deployed FILESERVER01 using Windows Server 2022 and installed the File Server role.

Created four SMB shares and configured access through Active Directory security groups:

| Security Group      | Resource Access                               |
| ------------------- | --------------------------------------------- |
| GG_All_Employees    | Public                                        |
| GG_HR_Users         | HR                                            |
| GG_Operations_Users | Operations                                    |
| GG_IT_Admins        | IT, HR, Operations, and administrative access |

Configured both SMB share permissions and NTFS permissions to control access to shared resources.

Active Directory security groups were used to organize access rather than assigning permissions individually to each user.

### 5. Domain Workstation Integration

Deployed a Windows 11 Pro workstation and joined it to the `corp.example.com` domain.

Validated:

- Domain membership and computer account registration.
- Domain user authentication.
- DNS-based domain service discovery.
- Group Policy application.
- Local administrator access through domain security group membership.
- User drive mappings.
- SMB connectivity and access to authorized file shares.

## Technical Documentation

Detailed implementation notes, configuration evidence, and screenshots are maintained separately.

| Document                                              | Coverage                                                 |
| ----------------------------------------------------- | -------------------------------------------------------- |
| [Infrastructure](documentation/infrastructure.md)     | Proxmox, virtual machines, and network configuration     |
| [Active Directory](documentation/active-directory.md) | Domain deployment, OUs, users, and groups                |
| [DNS](documentation/dns.md)                           | DNS zones, records, and domain resolution                |
| [Group Policy](documentation/group-policy.md)         | GPO configuration, security settings, and drive mappings |
| [File Services](documentation/file-services.md)       | SMB shares, NTFS permissions, and access control         |
| [Troubleshooting](documentation/troubleshooting.md)   | Issues encountered, diagnostic steps, and resolutions    |

## Troubleshooting and Validation

Throughout implementation, several configuration issues required investigation and resolution.

Examples include:

- **DNS and domain discovery:** Validated DNS service records and domain controller discovery.
- **SYSVOL connectivity:** Investigated domain authentication and policy retrieval issues.
- **Group Policy processing:** Used Group Policy updates and verification to confirm workstation policy application.
- **Drive mapping security targeting:** Resolved an issue with manually entered security group targeting by selecting groups through the directory Browse interface.
- **File access:** Validated connectivity and access using domain credentials and configured file permissions.

These exercises provided practical experience troubleshooting the interaction between Active Directory, DNS, Group Policy, and Windows file services.

## Technologies Used

- Proxmox VE 9.3
- Windows Server 2022
- Windows 11 Pro
- Active Directory Domain Services
- DNS
- Group Policy Management and Preferences
- SMB / Windows File Services
- NTFS Permissions
- Tailscale

**Hardware:** Lenovo Micro PC, Raspberry Pi, Personal Desktop (intranet) and Laptop (remote mesh vpn access)

## Future Enhancements

- Implement delegated administration and OU-level permissions.
- Automate user and group administration with PowerShell.
- Configure advanced password policies, auditing, and monitoring.
- Implement and test Active Directory backup and recovery procedures.

---

**Project Status:** Core Active Directory, Group Policy, and file services implementation completed. Advanced administration and automation remain in progress.
