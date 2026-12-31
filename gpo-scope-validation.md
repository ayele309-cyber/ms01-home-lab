# Group Policy Scope Validation and Rollback

**Date:** December 28, 2026  
**Status:** Scope, enforcement, and rollback verified.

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

## Rollback validation

After confirming the intended restriction, I performed an authorized lab rollback without deleting the policy object or modifying the test user's directory location or security-group membership.

1. Opened Group Policy Management (`gpmc.msc`).
2. Disabled the restriction GPO's link on the target organizational unit.
3. Confirmed the link was disabled while the original policy object remained.
4. Signed in as the original affected test user; confirmed identity with `whoami`.
5. Refreshed policies and checked the effective user-side policy result.
6. Retested Control Panel under the same user identity.

```powershell
whoami
gpupdate /force
gpresult /r /scope user
control.exe
```

| Check | Before rollback | After rollback |
| --- | --- | --- |
| Policy link | Enabled | Disabled |
| Computer and user policy refresh | Previously applied | Both completed successfully |
| Restriction policy | Applied | Not applied |
| Policy result reason | Applied | Disabled (Link) |
| Control Panel | Restricted | Opened successfully |
| Original policy object | Present | Preserved |

**Result:** Rollback passed. The screenshots confirm both the policy-level change and restoration of the user-facing functionality. A disabled link preserves policy configuration for future authorized use; it does not delete the policy object.

## Evidence reviewed

- Applied policy report for the targeted test account.
- Windows administrative restriction dialog.
- Directory account creation and enabled-state verification for the comparison account.
- Comparison account login verification.
- User-side policy report showing no applied user GPOs for the comparison account.
- Successful Control Panel launch for the comparison account.
- Management console showing the disabled policy link.
- Successful computer and user policy refresh in the original affected user's session.
- User policy report showing Disabled (Link) as the reason the restriction was not applied.
- Successful Control Panel launch for the original affected user following rollback.

Source screenshots were reviewed privately. This public write-up excludes raw images, account names, identifiers, network details, and credentials.

## Help desk takeaways

Verify identity and organizational-unit placement before interpreting policy results. Check both effective policy and actual user-facing behavior. Test an intended and an out-of-scope account before closing a policy scope validation task. During rollback, confirm the filtering reason and repeat the original functional test before closing the ticket.

## Remaining work

- Practice generating a detailed policy report and reviewing policy-related event logs.


[Return to the home lab portfolio](README.md) · [Initial Group Policy deployment](it-support-specialist-lab.md#7-group-policy-lab-restrict-control-panel-access-hd-006)
