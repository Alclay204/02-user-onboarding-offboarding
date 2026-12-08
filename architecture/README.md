# Identity Lifecycle Architecture

## Overview

This folder contains the architectural design, identity lifecycle workflows, and security control models for my User Onboarding and Offboarding IAM project.

The architecture follows the Joiner, Mover, and Leaver (JML) identity lifecycle model within a simulated enterprise Active Directory environment.

## Lab Infrastructure

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Domain | corp.example.test |
| Subnet | 192.168.75.0/24 |
| Server IP | 192.168.75.10 |
| Client IP | 192.168.75.20 |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |

## IAM Architecture

```mermaid
flowchart TD
    A[Human Resources] --> B[Access Request]
    B --> C[Manager Approval]
    C --> D[IAM Administrator]
    D --> E[PowerShell Automation]
    E --> F[Active Directory]
    F --> G[Organizational Units]
    F --> H[Security Groups]
    F --> I[User Accounts]
    G --> J[Access Validation]
    H --> J
    I --> J
    J --> K[Security Auditing]
    K --> L[Compliance Reporting]
```

## Joiner Workflow

```mermaid
flowchart TD
    A[New Employee Request] --> B[Manager Approval]
    B --> C[Create AD Account]
    C --> D[Assign Department OU]
    D --> E[Assign Approved Security Groups]
    E --> F[Configure Temporary Password]
    F --> G[Require Password Change]
    G --> H[Validate Authentication]
    H --> I[Record Audit Evidence]
```

## Mover Workflow

```mermaid
flowchart TD
    A[Employee Role Change] --> B[Manager Approval]
    B --> C[Review Existing Access]
    C --> D[Remove Unnecessary Permissions]
    D --> E[Update Department and OU]
    E --> F[Assign Approved New Access]
    F --> G[Validate Permissions]
    G --> H[Record Audit Evidence]
```

## Leaver Workflow

```mermaid
flowchart TD
    A[Authorized Termination Request] --> B[Disable AD Account]
    B --> C[Review and Revoke Active Sessions]
    C --> D[Remove Unnecessary Group Memberships]
    D --> E[Move Account to Disabled Users OU]
    E --> F[Verify New Authentication Is Denied]
    F --> G[Preserve Required Audit Records]
    G --> H[Complete Offboarding Report]
```

## Planned Organizational Unit Structure

- Corporate
  - Users
    - Information Technology
    - Human Resources
    - Finance
    - Operations
    - Sales
    - Management
    - Help Desk
  - Computers
  - Security Groups
  - Service Accounts
  - Disabled Users

## Department Security Groups

| Department | Security Group |
|---|---|
| Information Technology | SG-IT |
| Human Resources | SG-HR |
| Finance | SG-Finance |
| Operations | SG-Operations |
| Sales | SG-Sales |
| Management | SG-Management |
| Help Desk | SG-HelpDesk |

## Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Human Resources | Initiate employee lifecycle requests |
| Department Manager | Approve business access requirements |
| IAM Administrator | Implement approved identity changes |
| Security Analyst | Review access and security events |
| Auditor | Review documentation and control evidence |
| Employee | Follow organizational access policies |

All roles and employee records are simulated for educational purposes.

## Security Design Principles

- Principle of least privilege
- Separation of duties
- Role-based access control
- Identity lifecycle management
- Manager-approved access provisioning
- Secure account deprovisioning
- Password policy enforcement
- Security event logging
- Access validation
- Change management
- Zero Trust principles

## Planned Architecture Deliverables

- [ ] IAM architecture diagram
- [ ] Employee onboarding workflow
- [ ] Employee role change workflow
- [ ] Employee offboarding workflow
- [ ] Organizational unit design
- [ ] Security group structure
- [ ] Roles and responsibilities matrix
- [ ] Access approval workflow
- [ ] Security control documentation
- [ ] Architecture validation

## Security and Privacy

All architecture documentation will use fictional employee identities and simulated business information.

Passwords, credentials, private keys, and sensitive personal information will not be published.

## Project Status

Planned - Architecture design documented. Implementation and validation are pending completion of Project 01.

## Navigation

- [Return to Project 2](../README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Secure identities. Controlled access. Accountable administration.**
