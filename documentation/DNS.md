# DNS Documentation

## 1. Overview

DNS is a critical component of the Active Directory environment, providing name resolution and service discovery for domain-joined systems.

The homelab uses two DNS services:

- **Windows Server DNS:** Provides domain-specific name resolution and Active Directory service discovery.
- **Pi-hole:** Provides network-level DNS filtering and external name resolution.

DC01 hosts the DNS Server role and maintains the DNS records required for the `corp.example.com` domain.

## 2. DNS Architecture

Windows Server DNS and Pi-hole serve separate but complementary purposes.

| Component | Responsibility |
|---|---|
| DC01 DNS | Active Directory DNS and domain service discovery |
| Pi-hole | Network-level DNS filtering and external name resolution |
| Home Router | DHCP and gateway services |
| CLIENT01 | Uses domain DNS for Active Directory integration |

DC01 is configured to use itself for domain DNS resolution. External DNS queries are forwarded to Pi-hole.

Domain-joined systems rely on DC01 to locate domain services and authenticate against Active Directory.

## 3. Active Directory DNS Zones

Two primary DNS zones were configured on DC01.

| DNS Zone | Zone Type | Purpose |
|---|---|---|
| `corp.example.com` | Primary, AD-integrated | Domain host records and service-related DNS records |
| `_msdcs.corp.example.com` | Primary, AD-integrated | Domain controller and forest service discovery |

Both zones use Active Directory-integrated storage and secure dynamic updates.

The `corp.example.com` zone is stored in the `DomainDnsZones` application directory partition.

The `_msdcs.corp.example.com` zone is stored in the `ForestDnsZones` application directory partition.

These configurations allow DNS records to be stored and replicated through Active Directory.

## 4. Domain Controller Discovery and DNS Validation

Active Directory uses DNS service records (SRV) to allow domain-joined systems to locate domain controllers and directory services.

DC01 registers the necessary service records during domain controller configuration.

An LDAP service record was validated:

| Record | Configuration |
|---|---|
| Record Type | SRV |
| Service | LDAP |
| Domain | `_msdcs.corp.example.com` |
| Target | `dc01.corp.example.com` |
| Port | 389 |

CLIENT01 successfully resolved the LDAP service record through DC01, confirming DNS-based domain controller discovery.

### Validation Commands

The following Windows commands were used to inspect DNS configuration and service discovery.

**Display DNS configuration:**

```powershell
ipconfig /all
```

**Resolve the domain controller hostname:**

```powershell
Resolve-DnsName dc01.corp.example.com
```

**Query the LDAP service record:**

```powershell
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.example.com
```

DNS functionality was validated through the following checks:

- Active Directory DNS zones successfully created.
- AD-integrated zone configuration verified.
- Secure dynamic updates enabled.
- Domain controller host records registered.
- LDAP SRV records successfully resolved.
- CLIENT01 successfully located DC01 through DNS.
- Domain authentication and service discovery operational.

## 5. Supporting Evidence

[Screenshots](https://github.com/gaudenzirobert/Windows-Server-Active-Directory-Homelab/tree/main/documentation/screenshots) and technical evidence can be found in their own sub-folder.

The documentation focuses on architecture, system roles, and configuration outcomes rather than exposing the private network environment.
