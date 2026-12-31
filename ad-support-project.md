# Active Directory & Windows IT Support — Practical Lab Project

This earlier case-study document preserves the initial lab investigation. Later completed work is linked in the status table; historical observations should not be mistaken for the current status.

## Project objective

Practice entry-level IT support in an isolated virtual lab using Windows Server, Active Directory, a Windows workstation, PowerShell, file services, and Group Policy. Demonstrate a help-desk workflow: investigate, make an authorized change, verify the outcome, and document the remaining work.

This public write-up uses anonymized lab identifiers and command placeholders. It distinguishes verified outcomes from recommended follow-up steps.

## Project status

| Workstream | Result | Status |
| --- | --- | --- |
| Account lockout detection | Identified a locked test account and confirmed its lockout attribute | Verified |
| Manual account unlock | Recorded a locked-to-unlocked transition with the unlock command between both checks | Verified |
| User access recovery | Confirmed domain sign-in during the initial recovery exercise | Verified |
| Shared-folder preparation | Created four departmental folders and inspected the initial NTFS permissions | Verified (preparation only) |
| File-share publication | [Later file-share publication, access and drive mapping validation](file-server-access-lab.md) | Verified for tested IT share |
| Group Policy restriction | Linked targeted user policy, verified resultant policy, and demonstrated blocked Control Panel | Verified |
| Policy scope and rollback | [Later comparison of target and non-target users, plus rollback](gpo-scope-validation.md) | Verified |

## Case 1 — Account lockout and manual unlock

**Scenario:** A designated lab user could not authenticate after repeated failed sign-in attempts.

### Investigation and resolution

1. Reviewed the domain's lockout policy and temporarily configured a lab-only threshold.
2. Detected the locked account and verified its account status.
3. During the first recovery, the account became unlocked before the administrative command was executed. The subsequent domain sign-in succeeded, but this did not establish that manual intervention caused recovery.
4. Repeated the exercise. The final captured check showed the account locked, the administrative unlock command completed, and the subsequent check showed it unlocked.

Representative commands (replace placeholders with authorized test values):

~~~powershell
Get-ADDefaultDomainPasswordPolicy
Search-ADAccount -LockedOut -UsersOnly
Get-ADUser -Identity "<test-user>" -Properties LockedOut |
    Select-Object Name, LockedOut
Unlock-ADAccount -Identity "<test-user>"
Get-ADUser -Identity "<test-user>" -Properties LockedOut |
    Select-Object Name, LockedOut
whoami
~~~

| Command | Explanation |
| --- | --- |
| Get-ADDefaultDomainPasswordPolicy | Reads the existing domain password and account lockout settings before a policy change. |
| Search-ADAccount -LockedOut -UsersOnly | Filters the directory for currently locked user accounts. |
| Get-ADUser -Properties LockedOut | Retrieves the user account and its lockout state. |
| Select-Object Name, LockedOut | Displays the fields needed for a focused verification. |
| Unlock-ADAccount | Clears the lockout without changing the password. |
| whoami | Identifies the current session to verify which user signed in. |

**Evidence summary:** The previously recorded final lab screenshot showed the pre-unlock state, the administrative command, and the post-unlock state together. The initial recovery screenshot documented domain sign-in. Unlike the earlier automatic-recovery case, the final before/after checks establish the manual-unlock exercise.

**Open:** Capture a fresh client sign-in after the final manual unlock and verify the temporary lockout policy was returned to its original configuration after the last exercise.

## Case 2 — Departmental shared-folder administration

**Scenario:** Prepare Windows Server folders for department-specific access.

### Verified preparation

- Created four departmental directories.
- Listed the directories to confirm their presence.
- Verified membership of the intended test security group.
- Inspected the initial NTFS access-control list and identified inherited permissions.

Representative commands (anonymized):

~~~powershell
Get-ChildItem "<parent-directory>"
icacls "<department-folder>"
Get-ADGroupMember -Identity "<department-security-group>"
~~~

| Command | Explanation |
| --- | --- |
| Get-ChildItem | Lists directories and files; it does not publish a network share. |
| icacls | Displays or modifies NTFS ACLs. Inspect existing entries before making changes. |
| Get-ADGroupMember | Enumerates members of an Active Directory group. Membership alone does not prove access to a share. |

**Evidence summary:** Prior recorded lab screenshots documented the folder listing, group membership and initial ACLs. They did not establish that restrictive NTFS permissions or working SMB shares were fully configured.

### Initial pending validation (historical)

- [ ] Confirm file-server identity, domain membership and secure channel.
- [ ] Apply and verify least-privilege NTFS permissions, retaining administrative and system access.
- [ ] Publish an SMB share and review its share-level ACL.
- [ ] Test reading and writing as an authorized lab user.
- [ ] Test denied access with a nonmember lab account.
- [ ] Document actual results before closing the ticket.

Verification examples (not recorded as completed):

~~~powershell
Get-SmbShare
Get-SmbShareAccess -Name "<share-name>"
icacls "<department-folder>"
~~~

**Follow-up:** The tested share's configuration and access tests were subsequently verified. See [the completed file-server access case study](file-server-access-lab.md) for results and remaining evidence limitations; the list above records the initial validation plan.

**Lesson:** Effective network access depends on both SMB share permissions and NTFS permissions. Folder existence, group membership, share publication, and actual client access are four distinct checks.

## Case 3 — Group Policy administration and troubleshooting

**Scenario:** Restrict access to Control Panel for users in a designated lab organizational unit (OU), not across the entire domain.

### Verified deployment

- Located the user-side Control Panel restriction in Group Policy Management Editor.
- Created an enabled GPO link targeting the intended user OU.
- Verified the link with a Group Policy inheritance report.
- Verified that the targeted user received the GPO in their client-side resultant policy.
- Ran the Control Panel executable command and observed a policy restriction dialog.

Representative commands (anonymized):

~~~powershell
New-GPLink -Name "<gpo-name>" -Target "<ou-distinguished-name>"
Get-GPInheritance -Target "<ou-distinguished-name>"
gpresult /r
control
~~~

| Command | Explanation |
| --- | --- |
| New-GPLink | Links an existing GPO to a target such as an OU. It is separate from creating the GPO or configuring settings. |
| Get-GPInheritance | Examines direct and inherited GPO links and inheritance settings. |
| gpresult /r | Summarizes policies applied to a computer or user session. |
| control | Opens Control Panel; in this exercise the intended policy blocked it. |

### Screenshot evidence — reviewed for this update

| Evidence | Observation | Interpretation |
| --- | --- | --- |
| GPO editor | The relevant user-side restriction setting is selected | Identifies the policy configuration location |
| Link verification | The targeted link is enabled and appears in the inheritance report | Confirms the GPO link exists |
| Client policy report | The targeted user has the GPO listed under Applied Group Policy Objects | Confirms client-side policy processing |
| Functional test | Windows displays a restriction dialog when Control Panel is launched | Confirms the expected user-facing result |
| Rollback attempt | PowerShell displays CommandNotFoundException | The attempted reversal did not succeed |

### Troubleshooting: initial rollback attempt (historical)

The attempted link change was run on the wrong administration surface and returned a command-not-found error. The entered parameter was also incorrect. To repeat the rollback with proper authorization:

~~~powershell
# On an authorized administration host with the GroupPolicy module:
Get-Command Set-GPLink
Set-GPLink -Name "<gpo-name>" -Target "<ou-distinguished-name>" -LinkEnabled No
Get-GPInheritance -Target "<ou-distinguished-name>"

# On the workstation in the affected test user's session:
gpupdate /target:user /force
gpresult /r
control
~~~

Disabling the link preserves the GPO for future reuse. Refresh policy and verify both the resultant policy and restored access (sign out and back in if necessary). The initial attempt did not establish successful rollback. A later GUI exercise verified the disabled link, policy refresh, and restored Control Panel access; see [the completed scope and rollback case study](gpo-scope-validation.md).

The separate workstation inactivity-lock policy is also not yet verified.

## Skills demonstrated

- Active Directory account administration and lockout troubleshooting
- PowerShell queries, targeted account changes, and verification
- NTFS ACL inspection and security-group administration
- Group Policy linking, scope analysis, and client-side functional testing
- Troubleshooting command availability and incorrect parameters
- Help-desk documentation, evidence collection, and distinguishing completed work from outstanding validation

## Evidence handling

This is a public portfolio document. It includes concise summaries of verified lab evidence and representative commands, rather than raw screenshots, credentials, internal network details, exact lab identities, or management URLs. Original lab screenshots are kept privately. Prior documented evidence was consulted for account and file-server tasks; the five Group Policy screenshots were inspected directly for this update.

[Return to the home lab overview](README.md)
