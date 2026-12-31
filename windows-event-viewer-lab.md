# Windows Event Viewer — Authentication and Group Policy Troubleshooting

**Lab dates:** December 29–30, 2026  
**Status:** GUI investigation and event correlation verified. PowerShell event querying remains a separate optional exercise.

## Objective

Use Event Viewer on a Windows domain controller to investigate successful and failed logons, account lockout and administrative recovery, and Group Policy processing. Practice distinguishing confirmed evidence from assumptions while documenting a help desk case.

## GUI workflow

1. Open Event Viewer using `eventvwr.msc`.
2. Navigate to Windows Logs > Security.
3. Select Filter Current Log and enter the required event ID.
4. Open Event Properties and inspect the General tab, including the account, logon type, failure status, source information, and timestamp as applicable.
5. Correlate events by account and time. Do not combine fields from unrelated records.
6. Navigate to Applications and Services Logs > Microsoft > Windows > GroupPolicy > Operational and inspect policy-processing records.

## Verified Security log findings

| Event ID | Investigation | Observed evidence |
| --- | --- | --- |
| 4624 | Successful logon | Local SYSTEM identity, service logon type 5, elevated token. Consistent with service activity; not proof of benign activity by itself. |
| 4625 | Failed logon | Historical event reported a general authentication failure (0xC000006D). Another record showed substatus 0xC0000064, indicating a username was not found. A separate event reported a loopback source (127.0.0.1), source port 0, and Windows Service Host as the caller. These were separate records. |
| 4740 | Account lockout | The designated domain test account was locked out; the event named the client workstation that triggered the lockout. |
| 4767 | Account unlock | An administrator identity unlocked the same designated test account. |

### Account lockout and recovery correlation

The lockout and unlock records identify the same test account on the same date. The administrative unlock was recorded 4 minutes and 51 seconds after the lockout, consistent with manual intervention before the ten-minute recovery interval used in the earlier lab. This provides additional audit evidence for the manual unlock exercise. A successful unlock event and successful user sign-in are distinct checks.

## Verified Group Policy Operational log findings

| Event ID | Meaning | Observed result |
| --- | --- | --- |
| 5315 | Next policy processing schedule | Next computer policy refresh was scheduled in five minutes. |
| 8006 | Completion of periodic computer policy processing | Domain controller completed the computer policy processing cycle; duration reported as zero seconds. |
| 5312 | Applicable GPOs | Default Domain Policy and Default Domain Controllers Policy were listed. |
| 5313 | Filtered-out GPOs | Local Group Policy was listed as Not Applied (Empty). |

The operational records concern the domain controller's computer policy cycle. They do not independently establish the results of a user-side policy on a different workstation. For endpoint-specific issues, inspect the affected endpoint and verify effective policy with the appropriate user or computer scope.

## Lessons learned

- A successful logon may involve a service, not an employee signing in.
- Failure status and substatus help distinguish unknown usernames from incorrect passwords.
- A single failed logon is not sufficient evidence of an attack.
- An account lockout and administrative unlock can be correlated through the target account and timestamp.
- Audit Success on a lockout event means the audited lockout operation succeeded, not that authentication succeeded.
- A policy filtered out because it is empty is not necessarily a policy-processing failure.
- Preserve event records and verify actual restored functionality before closing a help desk ticket.

## Evidence and outstanding work

All findings above were reviewed against original lab screenshots. Raw screenshots and environment-specific identities and infrastructure details are intentionally omitted from this public write-up. No event records were cleared or modified during this exercise. The GUI tasks are complete. PowerShell-based event querying and an HTML Group Policy report were not verified as part of this exercise.

[Related Group Policy scope and rollback case study](gpo-scope-validation.md)

[Return to the home lab portfolio](README.md)
