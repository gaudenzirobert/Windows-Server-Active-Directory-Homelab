# Group Policy Documentation

## 1. Overview

Group Policy was implemented to centrally manage workstation security, administrative access, and network drive mappings.

Three Group Policy Objects (GPOs) were created and linked to the appropriate organizational units within the `corp.example.com` domain.

## 2. Configured Group Policy Objects

| GPO | Purpose | Scope |
|---|---|---|
| `GPO_Workstation_Baseline` | Workstation security settings | Workstations |
| `GPO_Workstation_Admins` | Local administrator management | Workstations |
| `GPO_Drive_Mappings` | Department network drive mappings | Users and Workstations |

## 3. Workstation Baseline

`GPO_Workstation_Baseline` applies consistent security settings to domain-joined workstations.

Configured policies include:

- Disabled the built-in Guest account.
- Hid the last signed-in user from the Windows sign-in screen.
- Required SMB client message signing.
- Configured automatic session locking after 15 minutes of inactivity.

## 4. Local Administrator Management

`GPO_Workstation_Admins` manages local workstation administrator membership through Group Policy Preferences.

The domain security group `GG_IT_Admins` is added to the built-in local Administrators group on domain-joined workstations.

This provides centralized administrative access without requiring membership in the Domain Admins group.

## 5. Network Drive Mapping and Validation

`GPO_Drive_Mappings` uses Group Policy Preferences to map network shares to domain-joined users.

The following drive mappings were configured:

- **P:** Public — available to all employees.
- **H:** HR — targeted to HR users.
- **O:** Operations — targeted to Operations users.
- **I:** IT — targeted to IT administrators.

Security group targeting ensures users receive the appropriate department-specific mappings.

Group Policy functionality was validated from CLIENT01 by confirming policy application, local administrator membership, and successful network drive mappings.


## 6. Supporting Evidence

[Screenshots](https://github.com/gaudenzirobert/Windows-Server-Active-Directory-Homelab/tree/main/documentation/screenshots) and technical evidence can be found in their own sub-folder.

The documentation focuses on architecture, system roles, and configuration outcomes rather than exposing the private network environment.
