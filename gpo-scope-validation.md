# Group Policy Scope Validation

**Date:** December 28, 2026  
**Status:** Scope and enforcement verified; policy rollback pending.

## Objective

Validate that a user-side Control Panel restriction affects the intended department without restricting an unrelated department on the same domain-joined Windows workstation.

## Method

1. Inspected existing organizational units and user objects.
2. Verified an existing test user in the target department.
3. Created a standard employee test account in a different existing organizational unit using Active Directory Users and Computers.
4. Confirmed the new account was enabled and in the intended organizational unit.
5. Signed in separately with each test identity, inspected effective user-side policy, and attempted to open Control Panel.

An initial command-line user provisioning attempt did not produce the expected account. After confirming its absence in the directory, I created the account through the GUI and verified it with PowerShell. The original failure's cause was not established.

## Commands practiced

```powershell
Get-ADOrganizationalUnit -Filter *
Get-ADUser -Filter *
dsa.msc
whoami
gpresult /r /scope user
control.exe
```

| Command | Purpose |
| --- | --- |
| Get-ADOrganizationalUnit | Lists directory organizational units. |
| Get-ADUser | Lists or retrieves AD user objects. |
| dsa.msc | Opens Active Directory Users and Computers. |
| whoami | Confirms the active signed-in identity. |
| gpresult /r /scope user | Reports effective user-side Group Policy. |
| control.exe | Launches Control Panel to test actual policy behavior. |

## Verified results

| Check | Target department test user | Other department test user |
| --- | --- | --- |
| Domain sign-in | Successful | Successful |
| Restriction GPO applied | Yes | No |
| Control Panel functional test | Blocked by Windows | Opened normally |
| Expected behavior | Pass | Pass |

The positive and negative functional tests demonstrate correct behavior for the two tested accounts.

## Evidence reviewed

- Applied policy report for the targeted test account.
- Windows administrative restriction dialog.
- Directory account creation and enabled-state verification for the comparison account.
- Comparison account login verification.
- User-side policy report showing no applied user GPOs for the comparison account.
- Successful Control Panel launch for the comparison account.

Source screenshots were reviewed privately. This public write-up excludes raw images, account names, identifiers, network details, and credentials.

## Help desk takeaways

Verify identity and organizational-unit placement before interpreting policy results. Check both effective policy and actual user-facing behavior. Test an intended and an out-of-scope account before closing a policy scope validation task.

## Remaining work

- Verify authorized rollback and restoration of access for the targeted user.
- Practice generating a detailed policy report and reviewing policy-related event logs.

