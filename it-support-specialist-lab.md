# IT Support Specialist Lab

**Lab dates:** December 25–28, 2026 (follow-up case studies through December 31)  
**Environment:** MS-01 / Proxmox VE, Windows Server, Windows 11, Active Directory (`corp.test`).

## Objective

Practice realistic Tier 1 IT support tasks: troubleshoot domain connectivity, manage users and groups, reset a forgotten password, troubleshoot account lockout, prepare department-specific file shares, and troubleshoot Group Policy deployment and enforcement. The observations below are based on actual lab screenshots; remaining tests are listed separately. New screenshots are not included in this public repository update. Sections 4–5 and 7 preserve the initial investigations; later verified outcomes are linked below.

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

### Follow-up — December 26

Repeated the password reset using the secure prompt and verified the forced-change state on DC01:

~~~powershell
Get-ADUser jmith -Properties LockedOut, PasswordExpired, pwdLastSet |
    Select-Object Name, Enabled, LockedOut, PasswordExpired, pwdLastSet
Get-ADDefaultDomainPasswordPolicy
~~~

| Check | Observed result |
| --- | --- |
| Enabled | True |
| LockedOut | False |
| PasswordExpired | True |
| pwdLastSet | 0 |
| Client | Windows displayed the password-change form for `CORP\jmith` |
| Initial login attempt | Not successful; exact error not captured |

Reviewed the default password policy: complexity enabled, minimum length 7, password history 24, minimum age 1 day and maximum age 42 days. These are observed lab settings, not recommended production settings. The cause of the unsuccessful password change was not established.

### Resolution — December 26

Reset the temporary password again, required a change at sign-in, completed the Windows password-change form, and logged in successfully. On the workstation, `whoami` returned `corp\jmith`.

Verified the final account state on DC01:

~~~powershell
Get-ADUser jmith -Properties PasswordExpired, PasswordLastSet |
    Select-Object Name, PasswordExpired, PasswordLastSet
~~~

| Check | Verified result |
| --- | --- |
| Signed-in identity | corp\jmith |
| PasswordExpired | False |
| PasswordLastSet | December 26, 2026, 9:14:28 PM (server display) |

**Status: Resolved (HD-003).** The administrator reset, required password change and successful user sign-in were verified. The original failed sign-in's exact cause remains unknown. No credentials are recorded.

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

**Remaining work at this stage (later superseded):** Confirm which server hosts the folders, verify its hostname, domain membership and trust, then configure least-privilege NTFS and SMB permissions while retaining SYSTEM and administrator access. Review existing ACLs before changing inheritance. Use `Get-SmbShare` and `Get-SmbShareAccess` to verify share configuration. From a Windows client, test the real UNC path with an authorized IT member and a nonmember account, including read, write and denied-access checks. Document the results before closing the ticket.

**Follow-up — December 30:** The [file-server access and mapped drive case study](file-server-access-lab.md) documents the later verified IT share: server domain membership, NTFS and SMB permissions, authorized access, permission denial, create/read/modify/delete, group membership and drive mapping. See its evidence boundaries for tests not independently validated.

## 6. Help desk case: account lockout and recovery (HD-005)

**Scenario:** A test user, Sarah Johnson (`sjohnson`), cannot sign in following failed password attempts. Practice identifying account lockout, reviewing account status, invoking the unlock command and confirming restored access.

### Lab-only policy configuration

The original default domain lockout threshold was 0 (automatic lockout disabled). Temporarily configured a threshold of 5 for this exercise on the isolated lab domain.

~~~powershell
Set-ADDefaultDomainPasswordPolicy -Identity corp.test -LockoutThreshold 5
Get-ADDefaultDomainPasswordPolicy |
    Select-Object LockoutThreshold, LockoutDuration, LockoutObservationWindow
~~~

| Policy | Verified value | Meaning |
| --- | --- | --- |
| LockoutThreshold | 5 | Failed attempts required to lock the account |
| LockoutDuration | 10 minutes | Time an account stays locked unless manually unlocked |
| LockoutObservationWindow | 10 minutes | Interval after the last failed attempt before the counter resets |

### Detect and recover

Simulated failed sign-ins using only the designated test account. Both domain-controller checks identified Sarah as locked:

~~~powershell
Search-ADAccount -LockedOut -UsersOnly
Get-ADUser sjohnson -Properties LockedOut |
    Select-Object Name, LockedOut
~~~

| Stage | Observed result |
| --- | --- |
| Initial detection | Sarah Johnson, LockedOut = True |
| Subsequent check | LockedOut = False before manual unlock |
| Manual unlock command | Executed without error; account was already unlocked |
| Post-command check | Sarah Johnson, Enabled = True, LockedOut = False |
| Windows 11 sign-in | Successful; `whoami` returned `corp\sjohnson` |

~~~powershell
Unlock-ADAccount -Identity sjohnson
Get-ADUser sjohnson -Properties LockedOut |
    Select-Object Name, Enabled, LockedOut
# Run on the Windows client after sign-in:
whoami
~~~

**Outcome:** User access was restored and verified. The account likely recovered automatically after the 10-minute duration; the manual unlock command was practiced, but a locked-to-unlocked transition caused by that command was not demonstrated. A repeat test before the timer expires would validate manual recovery.

### Repeat exercise — December 27

Verified the original threshold had been restored to 0 and no locked users were listed. Re-enabled the five-attempt threshold for a repeat test.

Practiced the help desk sequence: **Search → Check → Unlock → Verify**.

~~~powershell
Search-ADAccount -LockedOut -UsersOnly
Get-ADUser sjohnson -Properties LockedOut |
    Select-Object Name, LockedOut
Unlock-ADAccount sjohnson
Get-ADUser sjohnson -Properties LockedOut |
    Select-Object Name, LockedOut
~~~

- Screenshot evidence confirmed Sarah's account was locked (`True`) after the policy change and unlocked (`False`) at the final check.
- A misspelling, `Unlack-ADAccount`, produced a CommandNotFoundException. Corrected command spelling and reported completing the full workflow.
- The exact timing of the successful manual unlock was not captured, so the screenshots alone do not establish whether manual intervention or automatic recovery caused the second transition.
- Sarah's successful domain sign-in was verified during the first exercise; a fresh sign-in after the repeat test was not separately captured.

### Final manual unlock verification — December 27

Captured all three commands and their results together on DC01:

~~~powershell
Get-ADUser sjohnson -Properties LockedOut | Select-Object Name, LockedOut
Unlock-ADAccount sjohnson
Get-ADUser sjohnson -Properties LockedOut | Select-Object Name, LockedOut
~~~

| Step | Observed result |
| --- | --- |
| Check before unlock | Sarah Johnson — True |
| Manual unlock | Command completed without errors |
| Verify after unlock | Sarah Johnson — False |

The final screenshot records the locked-to-unlocked transition with the administrator's unlock command between the two checks. Together with the earlier verified successful domain sign-in, this completes the account recovery exercise.

**Status: Resolved (HD-005).** Manual unlock verification completed. The original threshold rollback was verified before the repeat exercise; the five-attempt threshold was subsequently re-enabled for continued lab practice.

The later [Event Viewer case study](windows-event-viewer-lab.md#account-lockout-and-recovery-correlation) separately corroborates an administrative unlock through correlated audit events. A successful unlock event and a successful user sign-in remain distinct checks.

Optional rollback command for the isolated lab (not a production recommendation):

~~~powershell
Set-ADDefaultDomainPasswordPolicy -Identity corp.test -LockoutThreshold 0
Get-ADDefaultDomainPasswordPolicy | Select-Object LockoutThreshold
~~~

## 7. Group Policy lab: restrict Control Panel access (HD-006)

**Exercise date:** December 27–28, 2026 (overnight lab session)  
**Scenario:** Apply an administrative restriction to users in the IT organizational unit and verify the result from the affected Windows 11 user's session.

### Create and scope the policy on DC01

Opened Group Policy Management, created a dedicated Group Policy Object (GPO), and linked it to the IT organizational unit in the `corp.test` domain.

~~~powershell
gpmc.msc
New-GPO -Name "IT-ControlPanel-Restriction"
New-GPLink -Name "IT-ControlPanel-Restriction" -Target "OU=IT,DC=corp,DC=test"
~~~

| Command | Purpose |
| --- | --- |
| `gpmc.msc` | Opens the Group Policy Management Console (GPMC). |
| `New-GPO` | Creates a named policy object; creation alone does not deploy it. |
| `New-GPLink` | Links the policy to the specified OU so eligible objects can receive it. |

In the Group Policy editor, I configured:

**User Configuration → Policies → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings → Enabled.**

Because this is a user-side policy, the test targeted an IT OU user, rather than simply the workstation computer object. Creating and linking a GPO are separate steps from configuring its settings.

### Refresh and validate on WIN11-CLIENT01

Signed in as the IT test user Sarah (`corp\sjohnson`) and tested the effective policy.

~~~cmd
gpupdate /force
gpresult /r
control
~~~

| Command | Purpose | Observed result |
| --- | --- | --- |
| `gpupdate /force` | Reapplies user and computer policy settings. | Policy refresh performed. |
| `gpresult /r` | Reports the resultant policy summary, including applied GPOs. | `IT-ControlPanel-Restriction` appeared in the test user's applied policies. |
| `control` | Attempts to open Control Panel. | Access was blocked by the administrative restriction. |

**Verified outcome:** The policy was linked, applied to the IT test user's session, and enforced on the Windows 11 client. The lab screenshots showed the policy application and the blocked Control Panel attempt. Screenshots are described here; no new screenshot files are published in this update.

### Troubleshooting and initial rollback attempt — historical

Distinguished the administrative environment (DC01 with the GroupPolicy module) from the affected client session. The rollback attempt encountered command-context/parameter issues; restoration of Control Panel access was not confirmed.

The following was the planned command-line rollback and validation procedure; the later successful rollback was performed and verified through the GUI as documented in the follow-up case study.

~~~powershell
# On DC01, with appropriate administrative permissions:
Set-GPLink -Name "IT-ControlPanel-Restriction" -Target "OU=IT,DC=corp,DC=test" -LinkEnabled No
~~~

~~~cmd
REM On WIN11-CLIENT01, in the affected user's session:
gpupdate /force
gpresult /r
control
~~~

- [x] Create the dedicated GPO and link it to the IT OU.
- [x] Enable the user-side Control Panel restriction.
- [x] Refresh policy and verify the GPO in the client policy results.
- [x] Confirm that Control Panel is blocked for the test user.
- [x] Later verified that disabling the GPO link removed the restriction and restored access.
- [x] Later tested a user outside the IT OU and confirmed normal Control Panel access.

**Status:** Policy deployment and enforcement, rollback, and the out-of-scope control test are verified. See [the follow-up scope and rollback case study](gpo-scope-validation.md) for the comparison results and restoration evidence.

### Help desk takeaways

- Check the user's OU, the GPO link, and whether a setting is under User Configuration or Computer Configuration.
- Use policy results to distinguish a configured GPO from an actually applied GPO; confirm the behavior directly in the affected session.
- Before changing a policy, understand its intended scope and plan how to reverse it. Verify restoration before closing a rollback ticket.

## Training ticket status

| Case | Work performed | Status |
| --- | --- | --- |
| HD-001 — Domain discovery / DNS | Checked membership and secure channel, corrected command context, verified internal DNS and DC discovery | Verified checks |
| HD-002 — User/group administration | Created user, assigned IT-Staff membership, verified the group | Verified |
| HD-003 — Password reset | Reset password, forced change, verified successful domain sign-in and updated PasswordLastSet | Resolved |
| HD-004 — [File-server access](file-server-access-lab.md) | Prepared FS01, configured tested IT share and permissions, validated access and file operations, mapped the drive | Verified for the tested IT share |
| HD-005 — Account lockout | Configured threshold, detected lockout, practiced manual unlock, verified unlocked state and restored domain sign-in; verified rollback before repeat test | Resolved; manual unlock verified with before-and-after checks |
| HD-006 — [Group Policy](gpo-scope-validation.md) | Deployed restriction; verified IT and non-IT results; disabled link and restored access | Verified |
| HD-007 — [Event Viewer](windows-event-viewer-lab.md) | Reviewed authentication, lockout/unlock, and policy-processing events | GUI investigation verified |
| HD-008 — [DHCP / APIPA](network-dhcp-apipa-lab.md) | Documented DHCP timeout and APIPA; performed successful connectivity and DNS retests | DHCP lease restoration pending evidence |

## Lessons learned

- Check the hostname and signed-in identity before running administrative commands.
- Validate DNS separately from IP connectivity and authentication.
- Use exact account names and parameter spelling; read error messages before retrying.
- Security-group membership is not a substitute for checking effective file and share permissions.
- Distinguish automatic account recovery from a verified manual unlock; check the account before and after making changes.
- Document objective evidence, avoid exposing credentials, and do not close a ticket before verifying the user's outcome.

[Back to the home lab overview](README.md)
