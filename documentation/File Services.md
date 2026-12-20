# File Services Documentation

## 1. Overview

A dedicated Windows Server file server was configured to provide centralized SMB file sharing for the Active Directory environment.

File access is managed through domain security groups and a combination of share-level and NTFS permissions.

## 2. File Server Configuration and Access Control

FILESERVER01 runs Windows Server 2022 and is joined to the `corp.example.com` domain.

Shared directories are organized under `C:\Shares`, with four SMB shares configured:

- **Public** — Shared resources available to all employees.
- **HR** — Department-specific resources for HR users.
- **Operations** — Department-specific resources for Operations users.
- **IT** — IT department resources.

Access is managed through Active Directory security groups rather than individual user assignments.

Configured groups include:

- `GG_All_Employees`
- `GG_HR_Users`
- `GG_Operations_Users`
- `GG_IT_Admins`

Share-level permissions control network access, while NTFS permissions enforce access at the file system level. Both permission layers work together to determine effective user access.

IT administrators have administrative access across departmental shares, while department groups receive access to their respective resources.

## 3. Client Access and Validation

SMB share access was tested from CLIENT01, a domain-joined Windows 11 workstation.

Validation included:

- Confirming the file server was accessible through the domain.
- Verifying all four SMB shares were available.
- Confirming network access using domain credentials.
- Checking access to shared directories against configured permissions.

The configured shares and permissions were verified through testing from the domain-joined workstation.

## 4. Supporting Evidence

[Screenshots](https://github.com/gaudenzirobert/Windows-Server-Active-Directory-Homelab/tree/main/documentation/screenshots) and technical evidence can be found in their own sub-folder.

The documentation focuses on architecture, system roles, and configuration outcomes rather than exposing the private network environment.
