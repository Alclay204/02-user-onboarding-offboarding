# PowerShell Automation Scripts

## Overview

This folder contains the planned PowerShell automation scripts for my User Onboarding and Offboarding Identity and Access Management (IAM) project.

These scripts will demonstrate how organizations can automate employee identity lifecycle management, reduce administrative errors, enforce security policies, and maintain accountability within an Active Directory environment.

## Automation Objectives

- Automate employee account creation.
- Implement bulk user provisioning.
- Automate department assignments.
- Manage security group memberships.
- Process employee role changes.
- Remove unnecessary access permissions.
- Automate employee offboarding.
- Identify inactive user accounts.
- Generate identity lifecycle audit reports.
- Validate account security configurations.
- Reduce manual administrative errors.
- Improve operational efficiency.

## Technologies and Tools

- Windows Server 2022
- Windows 11 Pro
- Windows PowerShell 5.1
- Active Directory PowerShell Module
- Active Directory Domain Services
- Remote Server Administration Tools (RSAT)
- Visual Studio Code
- CSV files
- Windows Event Viewer
- GitHub

## PowerShell Script Inventory

| ID | Script | Purpose | Status |
|---|---|---|---|
| 01 | 01-New-Employee.ps1 | Create individual employee accounts | Pending |
| 02 | 02-Bulk-Onboarding.ps1 | Provision employees from CSV records | Pending |
| 03 | 03-Assign-Department.ps1 | Configure department attributes and OU | Pending |
| 04 | 04-Assign-Access.ps1 | Assign approved security groups | Pending |
| 05 | 05-Update-EmployeeRole.ps1 | Process employee role changes | Pending |
| 06 | 06-Remove-EmployeeAccess.ps1 | Remove unnecessary access permissions | Pending |
| 07 | 07-Disable-Employee.ps1 | Disable terminated employee accounts | Pending |
| 08 | 08-Bulk-Offboarding.ps1 | Process approved bulk terminations | Pending |
| 09 | 09-Get-InactiveUsers.ps1 | Identify inactive employee accounts | Pending |
| 10 | 10-Export-IdentityAudit.ps1 | Export identity and access audit reports | Pending |
| 11 | 11-Validate-UserAccess.ps1 | Validate employee account configuration and access | Pending |
| 12 | 12-Generate-LifecycleReport.ps1 | Generate identity lifecycle summary reports | Pending |

## Phase 1: Employee Onboarding Automation

The onboarding scripts will automate:

- Individual employee account creation
- Bulk employee account provisioning
- Employee attribute configuration
- Organizational unit assignment
- Department security group membership
- Secure temporary password configuration
- Mandatory password changes
- Account creation logging

## Phase 2: Employee Role Change Automation

The role change scripts will automate:

- Employee department updates
- Organizational unit changes
- Existing access reviews
- Removal of unnecessary group memberships
- Assignment of approved new permissions
- Access validation
- Change logging

## Phase 3: Employee Offboarding Automation

The offboarding scripts will automate:

- Approved employee account disabling
- Bulk employee offboarding
- Removal of unnecessary security group memberships
- Account relocation to the Disabled Users OU
- Offboarding verification
- Audit record generation

Active sessions and cached credentials will be evaluated separately during security validation.

## Phase 4: Security Auditing and Reporting

The auditing scripts will automate:

- Inactive account identification
- Enabled and disabled account reporting
- Security group membership reviews
- Employee account configuration validation
- Identity lifecycle reporting
- CSV report generation
- Security control verification

## Planned PowerShell Cmdlets

| Cmdlet | Purpose |
|---|---|
| Import-Module | Load the Active Directory module |
| New-ADUser | Create Active Directory user accounts |
| Get-ADUser | Retrieve employee account information |
| Set-ADUser | Modify employee account attributes |
| Move-ADObject | Move accounts between organizational units |
| Get-ADGroup | Retrieve security group information |
| Get-ADGroupMember | Review security group membership |
| Get-ADPrincipalGroupMembership | Review user group memberships |
| Add-ADGroupMember | Assign approved security group membership |
| Remove-ADGroupMember | Remove unnecessary group membership |
| Disable-ADAccount | Disable employee accounts |
| Set-ADAccountPassword | Configure or reset account passwords |
| Search-ADAccount | Identify inactive or disabled accounts |
| Import-Csv | Import simulated employee records |
| Export-Csv | Export sanitized audit reports |
| Get-WinEvent | Retrieve Windows security events |
| Start-Transcript | Record sanitized administrative activity |
| Stop-Transcript | End administrative activity recording |

## Automation Workflow

```mermaid
flowchart TD
    A[Approved Identity Request] --> B[Validate Input]
    B --> C{Request Valid}
    C -->|No| D[Log Error and Stop]
    C -->|Yes| E[Execute PowerShell Script]
    E --> F[Active Directory]
    F --> G[Validate Results]
    G --> H{Successful}
    H -->|Yes| I[Generate Audit Record]
    H -->|No| J[Log Error and Review]
    I --> K[Update Documentation]
    J --> L[Remediate and Retest]
```

## Script Development Standards

Each PowerShell script will include:

- Script name and description
- Author information
- Version information
- Required permissions
- Prerequisites
- Input parameters
- Input validation
- Clear comments
- Error handling
- Execution logging
- Security considerations
- Usage examples
- Expected results
- Testing instructions

## Security Best Practices

- Apply the principle of least privilege.
- Use authorized administrative accounts.
- Validate employee input data.
- Verify manager-approved access requests.
- Avoid hardcoded passwords.
- Use secure credential handling.
- Implement error handling.
- Use WhatIf and confirmation controls where supported.
- Test scripts before performing account changes.
- Prevent unauthorized privilege escalation.
- Preserve appropriate audit records.
- Review logs before publishing.
- Avoid unnecessary account deletion.
- Document all identity lifecycle changes.

## Testing and Validation

| Test | Expected Result | Status |
|---|---|---|
| PowerShell syntax validation | No syntax errors | Pending |
| Active Directory module validation | Module loads successfully | Pending |
| Employee account creation | Approved account created | Pending |
| Bulk onboarding | Valid employee records processed | Pending |
| Duplicate account detection | Duplicate creation prevented | Pending |
| Invalid input handling | Invalid records rejected | Pending |
| Department assignment | Correct department and OU configured | Pending |
| Security group assignment | Approved access assigned | Pending |
| Role change automation | Approved access changes completed | Pending |
| Access removal | Unnecessary permissions removed | Pending |
| Account disabling | Employee account disabled | Pending |
| Bulk offboarding | Approved accounts disabled | Pending |
| Inactive account detection | Inactive accounts identified | Pending |
| Audit report generation | Sanitized report generated | Pending |
| Error handling | Errors recorded appropriately | Pending |

## Security Framework Alignment

This educational project explores security practices associated with:

- NIST CSF 2.0
- NIST SP 800-53 AC-2: Account Management
- NIST SP 800-53 AC-3: Access Enforcement
- NIST SP 800-53 AC-6: Least Privilege
- NIST SP 800-53 AU-2: Event Logging
- NIST SP 800-53 AU-6: Audit Record Review, Analysis, and Reporting
- CIS Control 5: Account Management
- CIS Control 6: Access Control Management
- CIS Control 8: Audit Log Management
- Zero Trust security principles

This project does not represent formal compliance certification.

## Security and Privacy

All scripts will be developed and tested within an authorized, isolated virtual lab environment.

All employee records will be fictional.

The following information will not be published:

- Plaintext passwords
- Authentication credentials
- Private cryptographic keys
- Product activation keys
- Real employee information
- Sensitive personal information

## Skills Being Developed

- PowerShell scripting
- Active Directory automation
- Identity and Access Management
- Identity Governance and Administration
- Identity lifecycle management
- User account provisioning
- User account deprovisioning
- Role-based access control
- Security group management
- CSV data processing
- Error handling
- Security auditing
- IT process automation
- Technical troubleshooting

## Script Development Progress

| Category | Planned | Completed |
|---|---|---|
| Employee Onboarding | 4 | 0 |
| Employee Role Changes | 2 | 0 |
| Employee Offboarding | 2 | 0 |
| Security Auditing and Reporting | 4 | 0 |
| Total | 12 | 0 |

## Project Status

Planned - PowerShell scripts will be developed, tested, documented, and uploaded following completion of the foundational Active Directory environment.

## Navigation

- [Return to Project 2](../README.md)
- [Identity Lifecycle Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Screenshot Evidence](../screenshots/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Automating identity management through secure, repeatable, and accountable PowerShell solutions.**
