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

The event is consistent with normal Windows service activity because it involves the built-in SYSTEM account, Logon Type 5, and services.exe. However, these characteristics alone do not establish that the activity is authorized.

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

## Event Investigation 3

### Event ID 4624 - Successful Interactive User Logon

#### Event Details

- Event ID: 4624
- Event Name: Successful Logon
- Log Name: Security
- Date and Time: 31/12/2026 07:57:22
- Computer Name: DESKTOP-GE2MMDT
- Account Name: Favour
- Account Domain: DESKTOP-GE2MMDT
- Logon Type: 2 (Interactive)
- Elevated Token: No
- Logon ID: 0x11C500

#### Analysis

The Windows Security log recorded a successful interactive logon involving the local user account Favour.

Event ID 4624 indicates that Windows successfully created a logon session.

Logon Type 2 confirms that the authentication occurred through an interactive logon session.

The Elevated Token field was set to No, indicating that the session did not receive an elevated security token.

This event demonstrates how Windows records successful user authentication.

#### Conclusion

The event is consistent with a successful interactive logon by the local account Favour.

No specific indicators of malicious activity were identified in the available event details.

Further investigation would require correlating the event with expected user activity and related authentication events.

## Event Investigation 4

### Event ID 4625 - Failed Interactive Logon

#### Event Details

- Event ID: 4625
- Event Name: Failed Logon
- Log Name: Security
- Date and Time: 01/09/2026 11:46:21
- Computer Name: DESKTOP-GE2MMDT
- Account Name: Favour
- Account Domain: DESKTOP-GE2MMDT
- Logon Type: 2 (Interactive)
- Failure Reason: Unknown user name or bad password
- Status Code: 0xC000006D
- Substatus Code: 0xC000006A
- Caller Process: C:\Windows\System32\svchost.exe
- Source IP Address: 127.0.0.1
- Source Port: 0
- Logon Process: User32
- Authentication Package: Negotiate
- Transited Services: -
- Package Name (NTLM only): -
- Key Length: 0

#### Analysis

The Windows Security log recorded a failed interactive logon attempt involving the local user account Favour.

Event ID 4625 indicates that authentication was unsuccessful.

Logon Type 2 identifies the attempt as interactive authentication.

The status code 0xC000006D indicates invalid credentials, while substatus 0xC000006A indicates an incorrect password.

The source IP address 127.0.0.1 is the IPv4 loopback address, suggesting that the authentication attempt originated locally.

Only one matching failed logon event was identified in the available Security log.

#### Authentication Analysis

The Logon Process was recorded as User32, which is consistent with an interactive Windows logon.

The Authentication Package was Negotiate, indicating that Windows used its authentication negotiation mechanism.

No transited services or NTLM-specific package name were recorded.

The Key Length was 0, which does not independently indicate malicious activity.

These findings are consistent with a failed local interactive authentication attempt involving the Favour account.

#### Conclusion

The event is consistent with a failed local interactive logon involving an incorrect password. Only one Event ID 4625 was identified in the available Security log, providing insufficient evidence to conclude that a brute-force attack occurred

## Event Investigation 5

### Event ID 7040 - Windows Service Configuration Change

#### Event Details

- Event ID: 7040
- Event Name: Service Startup Configuration Change
- Log Name: System
- Source: Service Control Manager
- Date and Time: 31/12/2026 11:08:36
- Computer Name: DESKTOP-GE2MMDT
- User: SYSTEM
- Service Name: Background Intelligent Transfer Service (BITS)
- Previous Startup Type: Automatic
- New Startup Type: Manual (Demand Start)
- Event Level: Information

#### Analysis

The Windows System log recorded a change to the startup configuration of the Background Intelligent Transfer Service (BITS).

The service startup type changed from Automatic to Manual.

BITS is a legitimate Windows service used for background file transfers, including Windows Update downloads.

Service configuration changes can occur during legitimate system maintenance, software installation, or administrative activity.

However, similar changes may also occur during unauthorized system modifications.

Event ID 7040 confirms that the service configuration changed but does not independently identify who initiated the change or why.

#### Conclusion

The event is consistent with a Windows service configuration change that may be associated with routine system maintenance.

No specific indicators of malicious activity were identified in the available event details.

Further investigation would require correlating the event with Windows Update activity, administrative actions, and other System log events.
