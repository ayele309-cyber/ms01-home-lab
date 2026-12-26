# IT Support Specialist Lab

**Lab dates:** December 25–26, 2026  
**Environment:** MS-01 / Proxmox VE, Windows Server, Windows 11, Active Directory (`corp.test`).

## Objective

Practice realistic Tier 1 IT support tasks: troubleshoot domain connectivity, manage users and groups, reset a forgotten password, and prepare department-specific file shares. The observations below are based on actual lab screenshots; remaining tests are listed separately. New screenshots are not included in this public repository update.

## Environment

| System | Role |
| --- | --- |
| Proxmox (pve) | Virtualization host |
| DC01 | AD DS and internal DNS, 192.168.1.251 |
| WIN11-CLIENT01 | Domain-joined Windows 11 workstation |
| FS01 (VM 106) | File-server lab; configured with 4 vCPUs, 4 GiB RAM, 50 GiB virtual disk |

[Earlier Active Directory setup and evidence](active-directory-lab.md).

## 1. Domain connectivity and identity

On the Windows client, I used these checks to distinguish computer membership, the currently signed-in account, DNS resolution and the computer trust relationship.

~~~powershell
hostname
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
whoami
Get-NetIPConfiguration
Test-ComputerSecureChannel
nslookup dc01.corp.test
nltest /dsgetdc:corp.test
~~~

**Observed:** `PartOfDomain` and `Test-ComputerSecureChannel` both returned `True` on the Windows client. DNS resolved DC01 and a later domain-controller discovery returned DC01 successfully. Earlier attempts encountered a misspelled property, a command-not-found error in the x86 shell and error 1355 in another shell. The successful in-VM test established that discovery worked; those earlier errors alone did not demonstrate an AD outage.

## 2. User and group administration

Created organizational units for IT, Human Resource, Finance, Sales and Workstations. John Smith (`jmith`, the actual lab account spelling) and Sarah Johnson (`sjohnson`) were placed in the IT organizational unit and assigned to the IT-Staff security group.

~~~powershell
Get-ADUser -Filter * | Select-Object Name, SamAccountName, Enabled
Get-ADOrganizationalUnit -Filter * | Select-Object Name
Get-ADPrincipalGroupMembership jmith | Select-Object Name
Add-ADGroupMember -Identity "IT-Staff" -Members sjohnson
Get-ADPrincipalGroupMembership sjohnson | Select-Object Name
~~~

On the client:

~~~powershell
whoami /groups | findstr /i IT-Staff
~~~

**Observed:** The Windows client access token contained the enabled `CORP\IT-Staff` group. The captured group-token command did not identify the signed-in username; the separate group enumeration in section 5 verifies both AD members.

## 3. Help desk case: password reset

**Scenario:** A test user needs a password reset.

1. Inspect account status before making changes.
2. Reset the password using the secure interactive prompt.
3. Require the user to change their password at the next sign-in.
4. Verify the AD attribute. Then ask the user to sign in and confirm the change.

~~~powershell
Get-ADUser jmith -Properties LockedOut | Select-Object Name, Enabled, LockedOut
Set-ADAccountPassword jmith -Reset
Set-ADUser jmith -ChangePasswordAtLogon $true
(Get-ADUser jmith -Properties pwdLastSet).pwdLastSet
~~~

**Observed:** John was enabled and not locked out. The reset completed without an error; `pwdLastSet` returned `0`, confirming the next-logon password-change requirement in this lab. No plaintext password is recorded.

**Status:** Reset configuration verified; final user sign-in/password change still to be verified. An account unlock was not necessary in this case.

## 4. File-server preparation and DNS troubleshooting

Configured the FS01 VM with a Windows Server installation ISO and VirtIO virtual storage and networking. During setup, the installer initially did not display a disk and the initial network checks showed no adapter. Later screenshots showed an installed Windows volume and the VirtIO driver media.

**DNS issue:** A machine was using its ISP DNS resolver, which could not resolve the private AD domain. After DNS troubleshooting, clearing the local DNS cache and using the internal DNS server, the next lookup returned 192.168.1.251.

Diagnostic commands:

~~~powershell
Get-NetAdapter
ipconfig /all
Get-DnsClientServerAddress
ipconfig /flushdns
nslookup corp.test
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.test
nltest /dsgetdc:corp.test
~~~

**Lesson:** AD clients need a DNS resolver able to resolve their internal AD records. A successful host lookup does not by itself prove the domain join or all SRV records are healthy.

## 5. Departmental folders and access control

Created and listed four departmental folders: `C:\Shares\IT`, `C:\Shares\Finance`, `C:\Shares\Sales`, and `C:\Shares\HR`.

~~~powershell
New-Item -ItemType Directory -Path C:\Shares\HR
Get-ChildItem C:\Shares
icacls "C:\Shares\IT"
net group IT-Staff /domain
~~~

**Observed:** Both `jmith` and `sjohnson` were listed in IT-Staff. The IT folder ACL still showed inherited BUILTIN\Users entries. Creating folders is not equivalent to publishing network shares or restricting them to department members.

**Remaining work:** Confirm which server hosts the folders, verify its hostname, domain membership and trust, then configure least-privilege NTFS and SMB permissions while retaining SYSTEM and administrator access. Review existing ACLs before changing inheritance. Use `Get-SmbShare` and `Get-SmbShareAccess` to verify share configuration. From a Windows client, test the real UNC path with an authorized IT member and a nonmember account, including read, write and denied-access checks. Document the results before closing the ticket.

## Training ticket status

| Case | Work performed | Status |
| --- | --- | --- |
| HD-001 — Domain discovery / DNS | Checked membership and secure channel, corrected command context, verified internal DNS and DC discovery | Verified checks |
| HD-002 — User/group administration | Created user, assigned IT-Staff membership, verified the group | Verified |
| HD-003 — Password reset | Checked status, reset password, required next-logon change | Pending final user sign-in |
| HD-004 — File-server access | Prepared FS01, created departmental folders, audited initial ACL and group membership | In progress; SMB and access tests pending |

## Lessons learned

- Check the hostname and signed-in identity before running administrative commands.
- Validate DNS separately from IP connectivity and authentication.
- Use exact account names and parameter spelling; read error messages before retrying.
- Security-group membership is not a substitute for checking effective file and share permissions.
- Document objective evidence, avoid exposing credentials, and do not close a ticket before verifying the user's outcome.

[Back to the home lab overview](README.md)
