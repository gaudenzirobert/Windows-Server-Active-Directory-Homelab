# Active Directory Documentation

## 1. Overview

This document outlines the Active Directory Domain Services (AD DS) implementation within the Windows Server homelab.

Windows Server 2022 is configured as the domain controller, providing centralized identity management, authentication, directory services, and Group Policy support.

**Active Directory Domain:** `corp.example.com`  
**NetBIOS Name:** `CORP`  
**Domain Controller:** `DC01`  
**Operating System:** Windows Server 2022

## 2. Domain Controller Configuration

DC01 hosts the Active Directory environment and provides the core services required for domain operations.

### Installed Roles and Services

| Role / Service | Purpose |
|---|---|
| Active Directory Domain Services | Centralized identity and directory management |
| DNS Server | Domain name resolution and service discovery |
| Global Catalog | Directory information lookup across the forest |

The domain controller is also responsible for authentication requests and Group Policy processing for domain-joined systems.

### Domain Services Validation

The following checks were performed to verify the domain controller:

- Active Directory domain successfully provisioned.
- DNS services operational.
- SYSVOL and NETLOGON shares available.
- Domain controller advertising successfully.
- LDAP service records registered in DNS.
- Domain workstation successfully authenticated against the domain.

## 3. Organizational Unit Structure

The domain uses a structured OU hierarchy to organize directory objects and provide a foundation for Group Policy management.

```text
corp.example.com
└── Corp
    ├── Users
    ├── Groups
    ├── Workstations
    ├── Servers
    └── Service Accounts
```

### OU Purpose

| Organizational Unit | Purpose |
|---|---|
| Users | Stores domain user accounts |
| Groups | Organizes security groups |
| Workstations | Contains domain-joined client computers |
| Servers | Reserved for member server accounts |
| Service Accounts | Dedicated location for service identities |

The CLIENT01 workstation was moved from the default Computers container into the Workstations OU to support centralized workstation policy management.

## 4. User and Security Group Management

Domain user accounts are centrally managed through Active Directory Users and Computers. Global Security groups organize users by departmental responsibilities and provide centralized access management.

### Configured Security Groups

| Security Group | Purpose |
|---|---|
| GG_IT_Admins | IT administrative access |
| GG_HR_Users | HR department resource access |
| GG_Operations_Users | Operations department resource access |
| GG_All_Employees | General employee resource access |

This structure allows permissions to be assigned through group membership rather than managing access individually for each user.

## 5. Administrative Access

Administrative permissions are assigned through security group membership rather than relying on Domain Admin privileges for routine workstation administration.

The `GG_IT_Admins` group is configured through Group Policy Preferences to become a member of the local Administrators group on domain workstations.

This allows designated IT users to perform workstation-level administrative tasks without requiring membership in the Domain Admins group.

## 6. Domain Workstation Integration

CLIENT01 is a Windows 11 Pro workstation joined to the `corp.example.com` domain.

Domain integration was validated through:

- Successful domain join.
- Domain user authentication.
- DNS-based domain controller discovery.
- Group Policy processing.
- Local administrator group membership.
- Access to domain-managed SMB resources.

The workstation is located within the `Corp\Workstations` OU, allowing workstation-specific policies to be applied centrally.

## 7. Supporting Evidence

[Screenshots](https://github.com/gaudenzirobert/Windows-Server-Active-Directory-Homelab/tree/main/documentation/screenshots) and technical evidence can be found in their own sub-folder.

The documentation focuses on architecture, system roles, and configuration outcomes rather than exposing the private network environment.
