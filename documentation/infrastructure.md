# Infrastructure Documentation

## 1. Overview

This document describes the infrastructure supporting the Windows Server and Active Directory homelab.



The environment uses Proxmox VE as a bare-metal hypervisor to host the Windows Server and Windows client virtual machines. A Raspberry Pi provides network-level DNS services through Pi-hole and remote network connectivity through Tailscale subnet routing.



The lab is isolated logically from the home network's identity and authentication services. The home network continues to provide its own DHCP and general network connectivity.

## 2. Proxmox Host

| Component          | Configuration    |
| ------------------ | ---------------- |
| Hypervisor         | Proxmox VE 9.3   |
| Hardware Platform  | Lenovo m715q Tiny PC   |
| Processor          | AMD PRO A6-8570E |
| Memory             | 18 GiB RAM       |
| Virtual Networking | Linux bridge     |

Proxmox VE provides the virtualization layer for the Windows Server and Windows client systems. Virtual machines connect through the host's virtual network bridge, allowing communication with one another and the surrounding LAN.

## 3. Network Architecture

The infrastructure uses a private LAN for communication between the Proxmox host, virtual machines, and supporting network services.

### Network Configuration

| Component          | Configuration                 |
| ------------------ | ----------------------------- |
| Network            | Private LAN                   |
| Gateway            | Managed by the network router |
| Proxmox Host       | Private static address        |
| DC01               | Private static address        |
| FILESERVER01       | Private static address        |
| CLIENT01           | DHCP-assigned address         |
| Virtual Networking | Proxmox Linux bridge          |

Private addressing details and home network configuration have been omitted from this public documentation.

### Network Design

- The home router provides DHCP and gateway services.
- Proxmox connects the virtual machines to the LAN through its virtual network bridge.
- DC01 provides Active Directory DNS services for the lab domain.
- The Raspberry Pi provides Pi-hole DNS and Tailscale subnet routing.
- The home network does not depend on the Active Directory lab for general DNS or DHCP services.

## 4. Virtual Machine Inventory

| Hostname     | Operating System    | Network Assignment     | Primary Role                             |
| ------------ | ------------------- | ---------------------- | ---------------------------------------- |
| DC01         | Windows Server 2022 | Static private address | Active Directory Domain Services and DNS |
| FILESERVER01 | Windows Server 2022 | Static private address | SMB file services and access control     |
| CLIENT01     | Windows 11 Pro      | DHCP                   | Domain-joined workstation                |

**Active Directory Domain:** `corp.example.com`

### DC01

DC01 hosts the Active Directory domain and provides centralized identity and authentication services.



Installed roles and services:

- Active Directory Domain Services (AD DS)
- DNS Server
- Global Catalog

The domain controller provides authentication, directory services, domain DNS records, and Group Policy processing for domain-joined systems.

### FILESERVER01

FILESERVER01 provides centralized SMB file services for domain users.



The server hosts department-specific shared folders:

- Public
- HR
- Operations
- IT

Access is controlled through Active Directory security group membership, SMB share permissions, and NTFS permissions.

### CLIENT01

CLIENT01 is a Windows 11 Pro workstation joined to the Active Directory domain.



The workstation is used to validate:

- Domain authentication
- Group Policy application
- Local administrator group management
- Group Policy Preferences drive mappings
- Department-based file access
- SMB connectivity to FILESERVER01

## 5. Remote Access

Remote connectivity is provided through Tailscale, with the Raspberry Pi operating as a subnet router.

### Remote Access Architecture

**Remote Device → Tailscale → Raspberry Pi Subnet Router → Home LAN → Proxmox VE → Lab Virtual Machines**



Local devices can access the infrastructure through the LAN without requiring the remote-access path.



Tailscale provides network connectivity to the environment; it does not provide Active Directory authentication. Domain authentication and authorization remain managed by DC01.

## 6. Infrastructure Validation

The following checks were performed and validated during deployment and configuration:
                          
- Proxmox host accessible                    
- Windows virtual machines operational       
- Virtual machine network connectivity      
- Static addressing configured for servers   
- CLIENT01 joined to Active Directory domain 
- Domain DNS records and service discovery   
- Remote access through Tailscale            
- CLIENT01 authentication against the domain 
- SMB connectivity to FILESERVER01           

## 7. Supporting Evidence

[Screenshots](https://github.com/gaudenzirobert/Windows-Server-Active-Directory-Homelab/tree/main/documentation/screenshots) and technical evidence can be found in their own sub-folder.

The documentation focuses on architecture, system roles, and configuration outcomes rather than exposing the private network environment.
