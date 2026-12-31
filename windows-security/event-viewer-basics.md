# Windows Event Viewer Fundamentals

## Objective

Learn how Windows records security, system, and application events using Event Viewer.

## Environment

- Operating System: Windows 10
- Virtual Machine: Windows SOC-Lab
- Tool: Event Viewer

## Logs Explored

### Security Log

Purpose:
Records authentication events, account activity, privilege usage, and other security-related actions.

Reason for Analysis:
Security logs provide evidence during security investigations and threat hunting activities.

## Event Investigation

### Event ID 4624 - Successful Logon

Purpose:
Records successful authentication events.

Initial Findings:
- Log Name: Security
- Event ID: 4624
- Task Category: Logon
- Computer Name: DESKTOP-GE2MMDT

Why It Matters:
Successful authentication events help analysts determine who accessed a system and when access occurred.

## Event Investigation 1

### Event ID 4624 - Successful Logon

#### Details

- Event ID: 4624
- Log Name: Security
- Task Category: Logon
- Computer Name: DESKTOP-GE2MMDT
- Account Name: SYSTEM
- Account Domain: NT AUTHORITY
- Logon Type: 5
- Process Name: C:\Windows\System32\services.exe
- Date and Time: 02/09/2026 12:36:17

#### Analysis

This event represents a successful service logon performed by the built-in SYSTEM account.

The process responsible for the logon was services.exe, which is used by Windows to manage system services.

The activity appears legitimate because SYSTEM is a trusted Windows account and service logons are common during normal operating system operations.

#### Conclusion

The event is consistent with normal Windows service activity. No specific indicators of malicious behavior were identified in the available event details.

## Additional Security Observation: Event Log Access Control

When logged in as the standard user account (labuser), Event Viewer was unable to access the Windows Security log.

### Error Encountered

"Access is denied (5)"

### Analysis

Access to Windows Security logs is restricted by permissions. The standard user account (labuser) was unable to access the Security log.

### Security Relevance

Restricting access to security logs helps protect sensitive audit information from unauthorized access.

## Event Investigation 2

### Event ID 4624 - Windows Service Logon

#### Event Details

- Event ID: 4624
- Log Name: Security
- Date and Time: 31/12/2026 08:04:44
- Computer Name: DESKTOP-GE2MMDT
- Account Name: SYSTEM
- Account Domain: NT AUTHORITY
- Logon Type: 5
- Elevated Token: Yes

#### Analysis

The Windows Security log recorded a successful authentication event involving the built-in SYSTEM account.

The event was classified as Logon Type 5, indicating that a Windows service successfully logged on.

The elevated token indicates that the session was granted elevated privileges.

This activity is consistent with normal Windows service operations.

#### Conclusion

The event appears consistent with legitimate Windows service activity.

No specific indicators of malicious activity were identified in the fields examined.

Further investigation would require correlating the event with related process and service activity.
