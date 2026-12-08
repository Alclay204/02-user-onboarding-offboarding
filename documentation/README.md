# Technical Documentation

## Overview

This folder contains the technical implementation documentation for my User Onboarding and Offboarding Identity and Access Management (IAM) project.

The documentation will demonstrate how employee identities are securely managed throughout the Joiner, Mover, and Leaver (JML) lifecycle using Active Directory and PowerShell automation.

## Project Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation Pro |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Domain | corp.example.test |
| Network | 192.168.75.0/24 |
| Automation | PowerShell |
| Directory Service | Active Directory Domain Services |

## Implementation Documentation

| Document | Description | Status |
|---|---|---|
| 01-lab-environment.md | Active Directory environment preparation | Pending |
| 02-identity-lifecycle-design.md | Joiner, Mover, and Leaver model | Pending |
| 03-organizational-units.md | Departmental OU configuration | Pending |
| 04-security-groups.md | Department security group configuration | Pending |
| 05-employee-onboarding.md | Manual employee account provisioning | Pending |
| 06-bulk-user-provisioning.md | Automated CSV-based account creation | Pending |
| 07-access-provisioning.md | Approved employee access assignment | Pending |
| 08-employee-role-changes.md | Employee department and role changes | Pending |
| 09-access-deprovisioning.md | Removal of unnecessary permissions | Pending |
| 10-employee-offboarding.md | Secure employee account termination | Pending |
| 11-powershell-automation.md | Identity lifecycle automation | Pending |
| 12-security-auditing.md | Account and access auditing | Pending |
| 13-security-validation.md | Identity security testing | Pending |
| 14-troubleshooting.md | Technical issues and resolutions | Pending |
| 15-lessons-learned.md | Project reflection and recommendations | Pending |

## Phase 1: Employee Onboarding

The onboarding documentation will cover:

- Simulated HR employment requests
- Manager approval procedures
- Active Directory account creation
- Employee attribute configuration
- Organizational unit assignment
- Security group membership
- Temporary password configuration
- Mandatory password change
- Bulk employee provisioning
- Authentication validation

## Phase 2: Employee Role Changes

The role change documentation will cover:

- Approved employee transfer requests
- Existing access reviews
- Department attribute updates
- Organizational unit changes
- Removal of unnecessary permissions
- Assignment of approved permissions
- Access validation
- Change documentation

## Phase 3: Employee Offboarding

The offboarding documentation will cover:

- Authorized termination requests
- Employee account disabling
- Active session review and revocation
- Security group membership removal
- Disabled Users OU configuration
- Audit record preservation
- Authentication denial testing
- Offboarding verification

## Phase 4: Automation and Auditing

The automation documentation will cover:

- PowerShell script development
- CSV employee record processing
- Automated account provisioning
- Automated account deprovisioning
- Inactive account identification
- Security group membership auditing
- Security event log analysis
- Identity lifecycle reporting
- Error handling and troubleshooting

## Documentation Standards

Each technical document will include:

- Objective
- Business scenario
- Prerequisites
- Technologies used
- Required permissions
- Step-by-step implementation
- PowerShell commands
- Configuration settings
- Screenshot evidence
- Expected results
- Actual results
- Security validation
- Troubleshooting
- Lessons learned

## Security Controls

The implementation will demonstrate:

- Principle of least privilege
- Separation of duties
- Role-based access control
- Identity lifecycle management
- Access provisioning
- Access deprovisioning
- Password management
- Account monitoring
- Security auditing
- Change management
- Manager-approved access requests

## Security Framework Alignment

This educational project explores practices associated with:

- NIST CSF 2.0
- NIST SP 800-53 AC-2: Account Management
- NIST SP 800-53 AC-3: Access Enforcement
- NIST SP 800-53 AC-5: Separation of Duties
- NIST SP 800-53 AC-6: Least Privilege
- CIS Control 5: Account Management
- CIS Control 6: Access Control Management
- Zero Trust security principles

This project does not represent formal compliance certification.

## Security and Privacy

All employee identities and business records will be fictional.

The following information will not be published:

- Passwords
- Authentication credentials
- Product activation keys
- Private cryptographic keys
- Real employee information
- Sensitive personal information

## Skills Being Developed

- Identity and Access Management
- Identity Governance and Administration
- Joiner, Mover, and Leaver processes
- Active Directory administration
- PowerShell scripting
- Identity lifecycle automation
- User provisioning
- User deprovisioning
- Access control management
- Security auditing
- Technical documentation
- Technical troubleshooting

## Documentation Progress

- Total planned documents: 15
- Completed documents: 0
- Pending documents: 15

## Project Status

Planned - Technical documentation will be completed as each identity lifecycle task is implemented and validated.

## Navigation

- [Return to Project 2](../README.md)
- [Identity Lifecycle Architecture](../architecture/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Secure identity management through documented, repeatable, and accountable processes.**
