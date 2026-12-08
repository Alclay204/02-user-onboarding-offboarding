# 🛡️ Project 02: User Onboarding and Offboarding

![Status](https://img.shields.io/badge/Status-Planned-lightgrey)
![Platform](https://img.shields.io/badge/Platform-Windows%20Server-blue)
![Category](https://img.shields.io/badge/Category-IAM-green)
![Automation](https://img.shields.io/badge/Automation-PowerShell-purple)

## 📌 Project Overview

This project focuses on implementing and automating employee identity lifecycle management using Active Directory Domain Services (AD DS) and PowerShell.

The project simulates an enterprise environment where employee identities are created, modified, monitored, and securely deactivated throughout their employment lifecycle.

The primary focus is the Joiner, Mover, and Leaver (JML) identity management model.

## 🎯 Project Objectives

- Implement employee onboarding procedures.
- Automate Active Directory account creation.
- Assign department-based security groups.
- Implement role-based access control.
- Manage employee role changes.
- Remove unnecessary access permissions.
- Implement secure employee offboarding.
- Disable terminated employee accounts.
- Generate identity lifecycle audit reports.
- Validate security controls.
- Document implementation and testing results.

## 🛠️ Technologies and Tools

- Windows Server 2022
- Windows 11 Pro
- VMware Workstation Pro
- Active Directory Domain Services
- Active Directory Users and Computers
- Windows PowerShell
- Active Directory PowerShell Module
- Group Policy
- CSV files
- Windows Event Viewer
- GitHub
- Microsoft Excel

## 🖥️ Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Domain | corp.example.test |
| Network | 192.168.75.0/24 |
| Server IP | 192.168.75.10 |
| Client IP | 192.168.75.20 |
| Network Type | Host-only |

This project will reuse the Active Directory environment developed in Project 01.

## 🔄 Identity Lifecycle Workflow

```mermaid
flowchart TD
    A[Simulated HR Request] --> B[Manager Approval]
    B --> C{Identity Lifecycle Event}
    C -->|Joiner| D[Create Employee Account]
    C -->|Mover| E[Modify Employee Access]
    C -->|Leaver| F[Disable Employee Account]
    D --> G[Assign Approved Security Groups]
    E --> H[Remove Old Access and Grant Approved Access]
    F --> I[Revoke Access and Review Active Sessions]
    G --> J[Security Validation]
    H --> J
    I --> J
    J --> K[Audit Logging and Documentation]
```

## 👥 Simulated Corporate Departments

| Department | Security Group |
|---|---|
| Information Technology | SG-IT |
| Human Resources | SG-HR |
| Finance | SG-Finance |
| Operations | SG-Operations |
| Sales | SG-Sales |
| Management | SG-Management |
| Help Desk | SG-HelpDesk |

All employee identities and business records used in this project will be fictional.

## 🟢 Phase 1: Employee Onboarding

- Receive simulated HR onboarding request.
- Verify manager approval.
- Create Active Directory user account.
- Configure employee attributes.
- Assign organizational unit.
- Configure approved security group membership.
- Set a secure temporary password.
- Require password change at first logon.
- Validate employee authentication.
- Document provisioning results.

## 🔵 Phase 2: Employee Role Changes

- Receive approved role change request.
- Review existing access permissions.
- Identify unnecessary permissions.
- Remove previous department access.
- Update employee account attributes.
- Move employee to the appropriate OU.
- Assign approved security groups.
- Validate updated access.
- Document changes.

## 🔴 Phase 3: Employee Offboarding

- Receive authorized termination request.
- Disable employee account.
- Review and revoke active sessions where applicable.
- Remove unnecessary security group memberships.
- Move account to Disabled Users OU.
- Record termination information.
- Preserve required audit records.
- Verify that new authentication attempts are denied.
- Document offboarding results.

## 🟡 Phase 4: Security Auditing

- Review enabled and disabled accounts.
- Identify inactive accounts.
- Review security group memberships.
- Identify excessive permissions.
- Review privileged accounts.
- Analyze security event logs.
- Generate sanitized audit reports.
- Document findings and recommendations.

## 📂 Repository Structure

| Folder | Purpose |
|---|---|
| architecture | Identity lifecycle diagrams and workflow |
| documentation | Technical implementation procedures |
| evidence | Security testing and audit reports |
| screenshots | Visual evidence of implementation |
| scripts | PowerShell automation scripts |
| templates | Simulated employee records and request forms |

## 💻 Planned PowerShell Scripts

| Script | Purpose | Status |
|---|---|---|
| 01-New-Employee.ps1 | Create employee accounts | Pending |
| 02-Bulk-Onboarding.ps1 | Import employees from CSV | Pending |
| 03-Assign-Department.ps1 | Assign department attributes and OU | Pending |
| 04-Assign-Access.ps1 | Assign approved group memberships | Pending |
| 05-Update-EmployeeRole.ps1 | Process employee role changes | Pending |
| 06-Remove-EmployeeAccess.ps1 | Remove unnecessary permissions | Pending |
| 07-Disable-Employee.ps1 | Disable terminated accounts | Pending |
| 08-Bulk-Offboarding.ps1 | Process multiple approved terminations | Pending |
| 09-Get-InactiveUsers.ps1 | Identify inactive accounts | Pending |
| 10-Export-IdentityAudit.ps1 | Generate identity audit reports | Pending |
| 11-Validate-UserAccess.ps1 | Validate account access | Pending |
| 12-Generate-LifecycleReport.ps1 | Generate lifecycle summary | Pending |

## 🔐 Security Controls

- Principle of least privilege
- Role-based access control
- Separation of duties
- Account lifecycle management
- Access provisioning
- Access deprovisioning
- Password management
- Account monitoring
- Security auditing
- Access validation
- Change management
- Manager approval workflows

## 📋 Security Testing Plan

| Test | Expected Result | Status |
|---|---|---|
| Employee account creation | Account created successfully | Pending |
| Bulk user provisioning | Approved accounts created | Pending |
| Department assignment | Correct department configured | Pending |
| Group membership | Approved access assigned | Pending |
| Initial password change | Password change required | Pending |
| Employee authentication | Authorized login successful | Pending |
| Role change | New role configured correctly | Pending |
| Previous access removal | Unauthorized access denied | Pending |
| Employee offboarding | Account disabled | Pending |
| Disabled account login | New authentication denied | Pending |
| Security event logging | Configured events recorded | Pending |
| Audit report generation | Report successfully generated | Pending |

## 📸 Planned Deliverables

- [ ] Identity lifecycle architecture diagram
- [ ] Employee onboarding workflow
- [ ] Employee role change workflow
- [ ] Employee offboarding workflow
- [ ] Simulated employee CSV files
- [ ] Employee access request template
- [ ] Onboarding checklist
- [ ] Offboarding checklist
- [ ] PowerShell automation scripts
- [ ] Implementation documentation
- [ ] Screenshot evidence
- [ ] Security testing results
- [ ] Identity lifecycle audit report
- [ ] Final project assessment
- [ ] Lessons learned

## 📚 Security Framework Alignment

This educational project explores security practices associated with:

- NIST Cybersecurity Framework 2.0
- NIST SP 800-53
- CIS Controls
- Zero Trust principles
- Identity governance and administration
- Identity lifecycle management

This project does not represent formal compliance certification.

## 🧠 Skills Being Developed

- Identity and Access Management
- Identity Governance and Administration
- Joiner, Mover, and Leaver processes
- Active Directory administration
- PowerShell scripting
- User provisioning
- User deprovisioning
- Access management
- Role-based access control
- Security auditing
- IT automation
- Technical troubleshooting
- Technical documentation
- Change management

## 🔒 Security and Privacy

This project will be conducted within an authorized and isolated virtual lab environment.

No real employee information, passwords, authentication credentials, private keys, or sensitive personal information will be published.

## 📊 Project Status

**Planned — Pending completion of the foundational Active Directory environment.**

| Milestone | Status |
|---|---|
| Repository setup | In Progress |
| Lab environment | Pending |
| Identity lifecycle design | Pending |
| Employee onboarding | Pending |
| Role change implementation | Pending |
| Employee offboarding | Pending |
| PowerShell automation | Pending |
| Security validation | Pending |
| Final documentation | Pending |

## 👨‍💻 Project Author

**Almetric Clay**

- Retired U.S. Army Sergeant First Class (SFC)
- ECPI University
- BS in Information and Cybersecurity Operations
- GPA: 4.00
- Expected Graduation: August 2027
- Career Focus: IAM, Cybersecurity, and Systems Administration

## 🔗 Related Projects

- [Main IAM Cybersecurity Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)

---

**Managing identities securely from the first day of employment to the last.**
