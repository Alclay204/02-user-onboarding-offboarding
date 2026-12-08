# Security Validation and Audit Evidence

## Overview

This folder contains the planned security validation results, audit reports, identity lifecycle records, and supporting evidence for my User Onboarding and Offboarding Identity and Access Management (IAM) project.

The evidence will demonstrate the effectiveness of employee identity lifecycle management using Active Directory and PowerShell within a simulated enterprise environment.

## Evidence Objectives

- Verify successful employee onboarding.
- Validate approved access provisioning.
- Verify department security group assignments.
- Confirm successful employee role changes.
- Validate removal of unnecessary permissions.
- Verify secure employee offboarding.
- Confirm disabled account authentication restrictions.
- Demonstrate PowerShell automation effectiveness.
- Maintain identity lifecycle audit records.
- Document security findings and recommendations.

## Planned Evidence Inventory

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-Onboarding-Report.csv | Employee account provisioning results | Pending |
| 02 | 02-Bulk-Provisioning-Results.csv | Automated employee account creation results | Pending |
| 03 | 03-Employee-Access-Report.csv | Approved employee access assignments | Pending |
| 04 | 04-Group-Membership-Audit.csv | Department security group membership review | Pending |
| 05 | 05-Role-Change-Report.csv | Employee role change results | Pending |
| 06 | 06-Access-Removal-Report.csv | Removal of unnecessary permissions | Pending |
| 07 | 07-Offboarding-Report.csv | Employee account termination results | Pending |
| 08 | 08-Disabled-Accounts-Report.csv | Disabled employee account inventory | Pending |
| 09 | 09-Inactive-Accounts-Report.csv | Inactive employee account findings | Pending |
| 10 | 10-Security-Event-Log.csv | Sanitized identity management security events | Pending |
| 11 | 11-Security-Validation-Results.md | Security control testing results | Pending |
| 12 | 12-Final-Identity-Lifecycle-Audit.md | Final project audit and recommendations | Pending |

## Security Validation Matrix

| Test ID | Security Test | Expected Result | Status |
|---|---|---|---|
| SV-01 | Employee account creation | Approved account created | Pending |
| SV-02 | Duplicate account prevention | Duplicate account rejected | Pending |
| SV-03 | Department assignment | Correct department configured | Pending |
| SV-04 | Organizational unit assignment | Correct OU assigned | Pending |
| SV-05 | Security group membership | Approved groups assigned | Pending |
| SV-06 | Password change requirement | Password change required at first logon | Pending |
| SV-07 | Authorized employee authentication | Login successful | Pending |
| SV-08 | Unauthorized resource access | Access denied | Pending |
| SV-09 | Employee role change | Approved role changes applied | Pending |
| SV-10 | Previous department access | Unnecessary access removed | Pending |
| SV-11 | New department access | Approved access granted | Pending |
| SV-12 | Employee account disabling | Account successfully disabled | Pending |
| SV-13 | Disabled account authentication | New authentication denied | Pending |
| SV-14 | Offboarding group membership | Unnecessary memberships removed | Pending |
| SV-15 | Disabled Users OU assignment | Disabled account relocated | Pending |
| SV-16 | Inactive account detection | Inactive accounts identified | Pending |
| SV-17 | Bulk onboarding validation | Approved records processed | Pending |
| SV-18 | Bulk offboarding validation | Approved accounts disabled | Pending |
| SV-19 | Security event logging | Configured security events recorded | Pending |
| SV-20 | Identity audit reporting | Sanitized audit report generated | Pending |

## Windows Security Event Monitoring

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |
| 4625 | Failed account logon |
| 4720 | User account created |
| 4722 | User account enabled |
| 4723 | Attempt to change an account password |
| 4724 | Attempt to reset an account password |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4728 | Member added to a security-enabled global group |
| 4729 | Member removed from a security-enabled global group |
| 4738 | User account changed |
| 4740 | User account locked out |
| 4767 | User account unlocked |

Event availability depends on the configured Windows audit policies and the systems generating the events.

## Phase 1: Employee Onboarding Evidence

- Approved employee onboarding requests
- Account creation reports
- Employee attribute verification
- Organizational unit verification
- Security group membership reports
- Bulk provisioning results
- Authentication validation results

## Phase 2: Employee Role Change Evidence

- Approved employee transfer requests
- Previous access review reports
- Department change records
- Removed permission records
- Newly assigned permission records
- Updated access validation results

## Phase 3: Employee Offboarding Evidence

- Authorized termination requests
- Disabled account reports
- Removed security group memberships
- Disabled Users OU verification
- New authentication denial results
- Active session and cached credential review
- Offboarding completion records

## Phase 4: Security Auditing Evidence

- Active employee account inventory
- Disabled employee account inventory
- Inactive account reports
- Security group membership audits
- Privileged account reviews
- Security event log analysis
- Identity lifecycle audit reports
- Security findings and recommendations

## Audit Report Standards

Each audit report will include:

- Audit objective
- Audit date
- Scope
- Systems reviewed
- Security controls evaluated
- Testing methodology
- Expected results
- Actual results
- Pass or fail status
- Supporting evidence
- Security findings
- Risk assessment
- Remediation recommendations
- Final conclusions

## Security Findings Classification

| Severity | Description |
|---|---|
| Critical | Immediate and severe security risk |
| High | Significant security weakness requiring prompt remediation |
| Medium | Security weakness requiring planned remediation |
| Low | Minor security weakness |
| Informational | Observation or improvement opportunity |

## Security Framework Alignment

This educational project explores practices associated with:

- NIST Cybersecurity Framework 2.0
- NIST SP 800-53 AC-2: Account Management
- NIST SP 800-53 AC-3: Access Enforcement
- NIST SP 800-53 AC-5: Separation of Duties
- NIST SP 800-53 AC-6: Least Privilege
- NIST SP 800-53 AU-2: Event Logging
- NIST SP 800-53 AU-6: Audit Record Review, Analysis, and Reporting
- NIST SP 800-53 PS-4: Personnel Termination
- NIST SP 800-53 PS-5: Personnel Transfer
- CIS Control 5: Account Management
- CIS Control 6: Access Control Management
- CIS Control 8: Audit Log Management
- Zero Trust security principles

This project does not represent formal compliance certification.

## Evidence Integrity

All published evidence will:

- Reflect actual completed lab activities.
- Use standardized filenames.
- Include relevant testing dates.
- Correspond with technical documentation.
- Identify the associated security control.
- Document actual testing outcomes.
- Be reviewed before publication.
- Exclude confidential information.

## Security and Privacy

All employee identities and business records will be fictional.

Evidence will be sanitized before publication to prevent exposure of:

- Passwords
- Authentication credentials
- Private cryptographic keys
- Product activation keys
- Real employee information
- Sensitive personal information
- Confidential host system information

## Skills Being Developed

- Identity and Access Management
- Identity Governance and Administration
- Identity lifecycle management
- Security control validation
- Active Directory auditing
- PowerShell reporting
- Access provisioning and deprovisioning
- Security event monitoring
- Risk assessment
- Security compliance awareness
- Audit documentation
- Technical troubleshooting
- Security remediation

## Evidence Progress

| Category | Planned | Completed |
|---|---|---|
| Evidence files | 12 | 0 |
| Security validation tests | 20 | 0 |
| Security event types identified for monitoring | 13 | 0 |

## Project Status

Planned - Evidence will be collected, validated, sanitized, and uploaded as each identity lifecycle task is completed.

## Navigation

- [Return to Project 2](../README.md)
- [Identity Lifecycle Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Screenshot Evidence](../screenshots/README.md)
- [PowerShell Automation Scripts](../scripts/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Trust through verification, accountability through auditing, and security through evidence.**
