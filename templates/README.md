# Identity Lifecycle Management Templates

## Overview

This folder contains the planned employee records, access request forms, approval templates, and operational checklists for my User Onboarding and Offboarding Identity and Access Management (IAM) project.

These templates will simulate enterprise Human Resources, management, and IAM administrative processes throughout the Joiner, Mover, and Leaver (JML) identity lifecycle.

## Template Objectives

- Standardize employee onboarding requests.
- Support automated account provisioning.
- Document manager-approved access requests.
- Standardize employee role changes.
- Support secure employee offboarding.
- Maintain accountability for identity changes.
- Reduce administrative errors.
- Support security auditing and reporting.
- Demonstrate identity governance practices.

## Planned Template Inventory

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-Employee-Onboarding.csv | Simulated new employee records | Pending |
| 02 | 02-Employee-Role-Changes.csv | Simulated employee department transfers | Pending |
| 03 | 03-Employee-Offboarding.csv | Simulated employee termination records | Pending |
| 04 | 04-Department-Mapping.csv | Department and organizational unit mapping | Pending |
| 05 | 05-Security-Group-Mapping.csv | Approved department security group mapping | Pending |
| 06 | 06-Access-Request-Form.md | Employee access request template | Pending |
| 07 | 07-Manager-Approval-Form.md | Management approval template | Pending |
| 08 | 08-Onboarding-Checklist.md | Employee onboarding checklist | Pending |
| 09 | 09-Role-Change-Checklist.md | Employee role change checklist | Pending |
| 10 | 10-Offboarding-Checklist.md | Employee termination checklist | Pending |
| 11 | 11-Access-Review-Template.md | Employee access review template | Pending |
| 12 | 12-Exception-Request-Form.md | Security exception request template | Pending |
| 13 | 13-Identity-Audit-Template.md | Identity lifecycle audit template | Pending |
| 14 | 14-Change-Request-Form.md | Identity change management template | Pending |
| 15 | 15-Security-Validation-Template.md | Security testing and validation template | Pending |

## Simulated Corporate Departments

| Department | Security Group |
|---|---|
| Information Technology | SG-IT |
| Human Resources | SG-HR |
| Finance | SG-Finance |
| Operations | SG-Operations |
| Sales | SG-Sales |
| Management | SG-Management |
| Help Desk | SG-HelpDesk |

## Sample Employee Records

The following records are fictional examples for educational purposes.

| Employee ID | First Name | Last Name | Department | Job Title |
|---|---|---|---|---|
| EMP001 | James | Carter | Information Technology | Systems Administrator |
| EMP002 | Sarah | Mitchell | Human Resources | HR Specialist |
| EMP003 | Michael | Brooks | Finance | Financial Analyst |
| EMP004 | Jessica | Morgan | Operations | Operations Specialist |
| EMP005 | David | Wilson | Sales | Sales Representative |
| EMP006 | Ashley | Parker | Management | Department Manager |
| EMP007 | Robert | Davis | Help Desk | IT Support Specialist |

## Planned Employee CSV Structure

```csv
EmployeeID,FirstName,LastName,Username,Department,JobTitle,ManagerID,StartDate
EMP001,James,Carter,jcarter,Information Technology,Systems Administrator,EMP006,2027-01-04
EMP002,Sarah,Mitchell,smitchell,Human Resources,HR Specialist,EMP006,2027-01-04
EMP003,Michael,Brooks,mbrooks,Finance,Financial Analyst,EMP006,2027-01-04
EMP004,Jessica,Morgan,jmorgan,Operations,Operations Specialist,EMP006,2027-01-04
EMP005,David,Wilson,dwilson,Sales,Sales Representative,EMP006,2027-01-04
EMP006,Ashley,Parker,aparker,Management,Department Manager,,2027-01-04
EMP007,Robert,Davis,rdavis,Help Desk,IT Support Specialist,EMP006,2027-01-04
```

Manager accounts must exist before manager attributes are assigned. Approval records must be validated separately before provisioning.

## Employee Onboarding Checklist

- [ ] Receive authorized HR onboarding request.
- [ ] Verify employee information.
- [ ] Obtain manager approval.
- [ ] Confirm department and job responsibilities.
- [ ] Determine required access permissions.
- [ ] Create Active Directory account.
- [ ] Configure employee attributes.
- [ ] Assign appropriate organizational unit.
- [ ] Assign approved security groups.
- [ ] Configure secure temporary password.
- [ ] Require password change at first logon.
- [ ] Validate employee authentication.
- [ ] Verify authorized resource access.
- [ ] Record provisioning results.
- [ ] Complete onboarding documentation.

## Employee Role Change Checklist

- [ ] Receive authorized employee transfer request.
- [ ] Obtain manager approval.
- [ ] Review existing access permissions.
- [ ] Identify unnecessary access.
- [ ] Remove previous department permissions.
- [ ] Update employee department attributes.
- [ ] Update employee job title.
- [ ] Move account to appropriate organizational unit.
- [ ] Assign approved new security groups.
- [ ] Validate updated access permissions.
- [ ] Verify previous unauthorized access is denied.
- [ ] Document role change results.

## Employee Offboarding Checklist

- [ ] Receive authorized termination request.
- [ ] Confirm employee identity and termination date.
- [ ] Disable Active Directory account at the authorized time.
- [ ] Review and revoke active sessions where applicable.
- [ ] Remove unnecessary security group memberships.
- [ ] Move account to Disabled Users OU.
- [ ] Preserve required audit records.
- [ ] Verify new authentication attempts are denied.
- [ ] Evaluate cached credentials and existing sessions.
- [ ] Generate offboarding report.
- [ ] Obtain completion confirmation.
- [ ] Complete offboarding documentation.

## Access Request Form Requirements

Each access request will include:

- Request identification number
- Employee identification number
- Employee name
- Department
- Job title
- Requested resource
- Requested security group
- Business justification
- Request date
- Manager approval
- IAM administrator
- Implementation date
- Validation results
- Request status

## Change Management Requirements

Each identity change will document:

- Change request identification number
- Employee identification number
- Change description
- Business justification
- Security impact
- Required approvals
- Implementation procedure
- Rollback procedure
- Validation results
- Completion date
- Administrative accountability

## Security Controls

- Principle of least privilege
- Separation of duties
- Role-based access control
- Manager-approved access provisioning
- Identity lifecycle management
- Secure account deprovisioning
- Change management
- Security auditing
- Access validation
- Data privacy

## Security Framework Alignment

This educational project explores security practices associated with:

- NIST Cybersecurity Framework 2.0
- NIST SP 800-53 AC-2: Account Management
- NIST SP 800-53 AC-5: Separation of Duties
- NIST SP 800-53 AC-6: Least Privilege
- NIST SP 800-53 PS-4: Personnel Termination
- NIST SP 800-53 PS-5: Personnel Transfer
- NIST SP 800-53 CM-3: Configuration Change Control
- CIS Control 5: Account Management
- CIS Control 6: Access Control Management
- Zero Trust security principles

This project does not represent formal compliance certification.

## Security and Privacy

All employee identities, employee identification numbers, business records, and approval requests are fictional.

No real employee information will be used.

The following information will not be published:

- Passwords
- Authentication credentials
- Social Security numbers
- Real employee records
- Personal contact information
- Private cryptographic keys
- Confidential organizational information

## Skills Being Developed

- Identity and Access Management
- Identity Governance and Administration
- Identity lifecycle management
- Joiner, Mover, and Leaver processes
- Access request management
- Employee account provisioning
- Employee account deprovisioning
- Role-based access control
- PowerShell CSV processing
- Change management
- Security auditing
- Business process documentation
- Security compliance awareness

## Template Development Progress

| Category | Planned | Completed |
|---|---|---|
| CSV data templates | 5 | 0 |
| Request and approval forms | 4 | 0 |
| Operational checklists | 3 | 0 |
| Audit and validation templates | 3 | 0 |
| Total | 15 | 0 |

## Project Status

Planned - Individual template files will be created, tested, and uploaded during the implementation of the identity lifecycle management project.

## Navigation

- [Return to Project 2](../README.md)
- [Identity Lifecycle Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Screenshot Evidence](../screenshots/README.md)
- [PowerShell Automation Scripts](../scripts/README.md)
- [Security Validation and Audit Evidence](../evidence/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Standardized processes. Secure identities. Accountable access management.**
