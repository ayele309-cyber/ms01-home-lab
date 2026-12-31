# Windows File Server and Group Policy Drive Mapping

**Lab date:** December 30, 2026  
**Status:** Completed for the tested department share  
**Focus:** IT support, Windows administration, identity and access management

## Objective

Deploy a departmental SMB file share, grant access through Active Directory security groups, and distribute a mapped network drive through Group Policy Preferences. Validate both authorized and unauthorized user experiences from a Windows 11 workstation.

## Lab environment

- Proxmox virtualized home lab
- Windows Server 2025 Standard Evaluation
- Active Directory Domain Services and DNS
- Domain-joined Windows file server and Windows 11 client
- Administrative tools: Active Directory Users and Computers (ADUC), File Explorer, Group Policy Management Console (GPMC)

## Implementation

1. Verified that the file server was joined to the domain and confirmed departmental folders existed.
2. Opened the IT folder's advanced security settings, disabled inheritance by converting inherited entries to explicit entries, and removed unnecessary broad access entries.
3. Granted the department security group NTFS Modify permission and retained administrative and SYSTEM full control.
4. Configured Advanced Sharing, removed Everyone from the share permissions, granted the department group Change and Read, and retained administrative Full Control.
5. Verified client connectivity and name resolution with `ping <file-server>`. Four replies were received with zero packet loss.
6. Opened the share using its UNC path in File Explorer (example: `\\FILESERVER\Department`). An authorized standard domain account accessed the share and created a text file.
7. Tested a separate HR account against the IT share and observed an explicit Windows permission-denied message.
8. Mapped the share manually using File Explorer.
9. Created a dedicated GPO linked to the IT organizational unit, leaving the Default Domain Policy unchanged. Configured **User Configuration > Preferences > Windows Settings > Drive Maps**.
10. Configured a fixed drive letter, a descriptive label, the share location, the Update action, and reconnect at sign-in. Set item-level targeting to require user membership in the department security group.
11. Verified that an IT account displayed the custom-labeled network drive, and confirmed its security-group membership in ADUC. A separate HR account showed no mapped IT drive.
12. Reopened the designated test file, added text, saved the modification, and then deleted the test file. File Explorer confirmed the share was empty afterward.

## Permission design

| Principal | NTFS permission | SMB share permission |
| --- | --- | --- |
| File server administrators | Full Control | Full Control |
| SYSTEM | Full Control | Not separately assigned |
| Department security group | Modify | Change and Read |
| Other standard users | No explicit grant at tested folder | No explicit grant |

Network access is governed by both share and NTFS permissions. The GPO controls presentation of the drive, not authorization to access the underlying files.

## Validation results

| Test | Outcome |
| --- | --- |
| File server domain membership | Verified |
| Server name resolution and ICMP reachability | Passed |
| Authorized standard domain user accesses share | Passed |
| Create and write test file | Passed |
| Read and modify existing test file | Passed |
| Delete designated test file | Passed; folder displayed zero items |
| Non-authorized access attempt | Permission denied observed |
| Manual drive mapping | Passed |
| GPO link and drive preference | Configured and observed |
| User-level security group targeting | Verified in targeting editor |
| IT user group membership | Verified in ADUC |
| Custom-labeled network drive on IT account | Observed |
| HR account without IT drive | Verified; account identity and drive list visible together |

**Evidence boundaries:** The custom label and account-specific drive results support GPO deployment; a separate captured before/after disconnect and sign-in sequence and a resultant-policy report were not retained. The access-denied screen does not itself display the account identity. Other departmental shares, pre-existing child-object ACLs, and access after group removal were not independently validated.

## Troubleshooting lessons

- Resolve local administrative groups from the file server location in the object picker, rather than assuming every group is a domain object.
- A successful ping confirms ICMP reachability and name resolution in this test, but does not prove SMB access or permissions.
- A successful connection does not establish write/delete permissions; test each operation with a standard account and a disposable file.
- Verify the active account with `whoami` before interpreting a test result.
- An OU link and item-level targeting limit deployment; file access is enforced separately by the share and NTFS permissions.
- The Update action can create a missing mapping or update properties of an existing one. Disconnect an existing manual mapping before testing fresh deployment.

## Tools and skills demonstrated

Windows Server administration, ADUC, NTFS ACLs, SMB sharing, least privilege, role-based access control, GPMC, Group Policy Preferences, UNC paths, manual and policy-managed network drives, basic DNS and connectivity verification, and evidence-based troubleshooting.

## Evidence notes

The configuration and results were reviewed from lab screenshots. Public documentation uses generalized identifiers and excludes raw screenshots, account names, domain names, addresses, security identifiers, and credentials.


[Return to the home lab portfolio](README.md) · [Earlier file-server preparation and DNS troubleshooting](it-support-specialist-lab.md#4-file-server-preparation-and-dns-troubleshooting)
