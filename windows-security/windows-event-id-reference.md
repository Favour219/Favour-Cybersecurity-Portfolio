# Windows Security Event ID Reference

## Objective

Investigate Windows authentication events and correlate successful logons with user-initiated logoffs using Windows Security logs.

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
