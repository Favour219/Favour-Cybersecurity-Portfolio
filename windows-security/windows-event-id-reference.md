# Windows Security Event ID Reference

## Objective

Investigate Windows authentication and privileged logon events by correlating Event IDs 4624, 4634, 4647, and 4672 using account information, timestamps, and Logon IDs.

## Lab Environment

- Operating System: Windows 10
- Virtual Machine: Windows SOC-Lab
- Computer Name: DESKTOP-GE2MMDT
- Tool: Windows Event Viewer

## Important Windows Security Event IDs

| Event ID | Description | Security Relevance |
|----------|-------------|--------------------|
| 4624 | Successful logon | Identifies successful authentication sessions |
| 4625 | Failed logon | Helps identify authentication failures |
| 4634 | Account logged off | Records termination of a logon session |
| 4647 | User-initiated logoff | Records when a user initiates a logoff |
| 4672 | Special privileges assigned to a new logon | Helps identify privileged logon sessions |


## Investigation: User Authentication Timeline

### Investigation Objective

Correlate a successful interactive logon with a user-initiated logoff using the account name, computer name, timestamps, and Logon ID.

### Evidence Collected

- Account Name: Favour
- Account Domain: DESKTOP-GE2MMDT
- Computer Name: DESKTOP-GE2MMDT
- Logon ID: 0x11C500
- Logon Type: 2 (Interactive)

### Authentication Timeline

| Date | Time | Event ID | Account | Activity |
|------|------|----------|---------|----------|
| 31/12/2026 | 07:57:22 | 4624 | Favour | Successful interactive logon |
| 31/12/2026 | 23:37:33 | 4647 | Favour | User-initiated logoff |

### Event Correlation

The Windows Security log recorded a successful interactive logon involving the local account Favour.

The successful logon event (4624) and user-initiated logoff event (4647) shared the same Logon ID: 0x11C500.

The matching Logon ID, account name, and computer name provide strong evidence that both events relate to the same logon session.

The elapsed time between the recorded events was approximately 15 hours and 40 minutes.

This does not indicate continuous user activity because the session may have remained logged in while the computer was idle.

### Missing Session Termination Evidence

The Security log was filtered for Event ID 4634.

A total of 28 matching events were identified, but none were dated 31/12/2026.

Therefore, no corresponding Event ID 4634 was identified for the investigated session.

### Analyst Conclusion

The available evidence confirms a successful interactive logon followed by a user-initiated logoff involving the same local account and Logon ID.

However, the exact session termination time could not be independently verified because no matching Event ID 4634 was identified.

No specific indicators of malicious activity were identified in the examined events.

## Lessons Learned

- Event ID 4624 records successful logons.
- Event ID 4647 records user-initiated logoffs.
- Event ID 4634 records the termination of logon sessions.
- Logon IDs help correlate authentication events belonging to the same session.
- Matching timestamps alone are insufficient for reliable event correlation.
- Missing events should be documented rather than assumed.
- Authentication timelines help SOC analysts reconstruct user activity.

## Investigation: Privileged Service Logon

### Investigation Objective

Correlate a successful Windows service logon with the assignment of sensitive privileges using Event IDs 4624 and 4672.

### Evidence Collected

- Computer Name: DESKTOP-GE2MMDT
- Account Name: SYSTEM
- Account Domain: NT AUTHORITY
- Logon ID: 0x3E7
- Date and Time: 01/01/2027 02:08:45
- Logon Type: 5 (Service)
- Elevated Token: Yes

### Event Correlation

| Event ID | Description | Date and Time |
|----------|-------------|---------------|
| 4624 | Successful service logon | 01/01/2027 02:08:45 |
| 4672 | Special privileges assigned to new logon | 01/01/2027 02:08:45 |

Both events involved the built-in SYSTEM account and shared the same Logon ID (0x3E7).

The matching timestamp, account information, computer name, and Logon ID indicate that Event IDs 4624 and 4672 are associated with the same SYSTEM service logon context. However, because SYSTEM commonly uses Logon ID 0x3E7, this identifier alone cannot uniquely establish session identity.

### Privileges Identified

The Event ID 4672 record listed the following privileges:

1. SeAssignPrimaryTokenPrivilege
2. SeTcbPrivilege
3. SeSecurityPrivilege
4. SeTakeOwnershipPrivilege
5. SeLoadDriverPrivilege
6. SeBackupPrivilege
7. SeRestorePrivilege
8. SeDebugPrivilege
9. SeAuditPrivilege
10. SeSystemEnvironmentPrivilege
11. SeImpersonatePrivilege
12. SeDelegateSessionUserImpersonatePrivilege

### Analysis

Event ID 4624 recorded a successful service logon involving the built-in SYSTEM account.

Event ID 4672 recorded the assignment of sensitive privileges associated with the same logon context.

The presence of these privileges indicates that the SYSTEM session possesses powerful operating system capabilities.

However, Event ID 4672 records privilege assignment, not the actual use of those privileges.

The activity is consistent with normal Windows service operations.

The matching timestamp, account information, computer name, and Logon ID indicate that Event IDs 4624 and 4672 are associated with the same SYSTEM service logon context. However, because SYSTEM commonly uses Logon ID 0x3E7, this identifier alone cannot uniquely establish session identity.

### Analyst Conclusion

The two events are consistent with a legitimate SYSTEM service logon and associated privilege assignment.

No specific indicators of malicious activity were identified in the examined records.

Further investigation would require examining related service activity, process execution, and privilege usage events.
