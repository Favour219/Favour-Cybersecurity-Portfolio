# Windows Authentication Monitoring and Event Correlation

## Objective

Investigate Windows authentication activity by establishing a failed logon baseline, generating a controlled authentication failure, and correlating subsequent successful and failed logon events using Windows Security logs.

## Lab Environment

- Operating System: Windows 10
- Virtual Machine: Windows SOC-Lab
- Computer Name: DESKTOP-GE2MMDT
- Tool: Windows Event Viewer
- Test Account: labuser (Standard User)

## Investigation 1: Controlled Failed Logon

### Investigation Objective

Determine whether Windows records a failed interactive authentication attempt and identify the associated security event.

### Baseline Observation

Before conducting the controlled test, the Windows Security log was filtered for Event ID 4625.

Two failed logon events were identified.

| Date | Time | Event ID | Result |
|------|------|----------|--------|
| 01/09/2026 | 11:46:21 | 4625 | Failed Logon |
| 01/01/2027 | 00:05:02 | 4625 | Failed Logon |

### Controlled Test Procedure

1. Confirmed that the labuser account existed as a local standard user.
2. Locked the Windows VM using Windows + L.
3. Selected the labuser account.
4. Entered one deliberately incorrect password.
5. Observed the message: "The password is incorrect. Try again."
6. Returned to the administrator account (FAVOUR).
7. Opened Event Viewer and filtered the Security log for Event ID 4625.

### Post-Test Observation

After the controlled authentication attempt, the number of Event ID 4625 records increased from two to three.

A new failed logon event was recorded at 05:56:43 on 01/01/2027.

### Event Details

- Event ID: 4625
- Event Name: Failed Logon
- Log Name: Security
- Date and Time: 01/01/2027 05:56:43
- Computer Name: DESKTOP-GE2MMDT
- Account Name: labuser
- Account Domain: DESKTOP-GE2MMDT
- Logon Type: 2 (Interactive)
- Failure Reason: Unknown user name or bad password
- Status Code: 0xC000006D
- Substatus Code: 0xC000006A
- Caller Process: C:\Windows\System32\svchost.exe
- Source Network Address: 127.0.0.1
- Logon Process: User32
- Authentication Package: Negotiate
- Audit Result: Failure

### Analysis

The Windows Security log recorded a failed interactive authentication attempt involving the labuser account.

Event ID 4625 indicates that authentication was unsuccessful.

Logon Type 2 confirms that the attempt involved interactive authentication.

The status code 0xC000006D indicates invalid credentials, while substatus 0xC000006A indicates an incorrect password.

The source network address 127.0.0.1 is the IPv4 loopback address, consistent with locally initiated authentication.

The event count increased from two to three following the controlled test.

The matching account name, timestamp, and authentication failure codes support the conclusion that the event resulted from the deliberately incorrect password entered during the exercise.

### Analyst Conclusion

The controlled test successfully generated a Windows Security Event ID 4625.

The event confirms that Windows recorded the failed interactive authentication attempt involving the labuser account.

No evidence of brute-force activity was identified from this single controlled failure.

## Investigation 2: Authentication Event Correlation

### Investigation Objective

Correlate a controlled failed interactive logon with subsequent Windows authentication events.

### Authentication Timeline

| Date | Time | Event ID | Account | Logon Type | Result |
|------|------|----------|---------|------------|--------|
| 01/01/2027 | 05:56:43 | 4625 | labuser | 2 (Interactive) | Failed |
| 01/01/2027 | 05:58:57 | 4624 | SYSTEM | 5 (Service) | Successful |
| 01/01/2027 | 05:59:18 | 4624 | Favour | 2 (Interactive) | Successful |

### Analysis

The Windows Security log recorded a failed interactive authentication attempt involving the labuser account.

Approximately two minutes later, a successful service logon involving the SYSTEM account was recorded.

A subsequent successful interactive logon involving the Favour account occurred at 05:59:18.

The SYSTEM service logon is distinct from the interactive user authentication events.

The successful Favour logon occurred approximately two minutes and thirty-five seconds after the failed labuser attempt.

Based on the known controlled lab procedure, the sequence is consistent with a deliberately failed labuser authentication followed by a successful administrator sign-in.

However, the event records alone do not establish that the same person initiated both authentication attempts.

### Analyst Conclusion

The observed events are consistent with the controlled authentication exercise performed in the Windows SOC-Lab.

The failed labuser logon and successful Favour logon involved different accounts and should not be interpreted as a successful authentication following a failed password attempt against the same account.

No evidence of brute-force activity was identified in the examined sequence.

Further investigation would require reviewing additional authentication events and source information.

## Lessons Learned

- Windows Event ID 4625 records failed authentication attempts.
- Establishing a baseline helps distinguish existing events from newly generated activity.
- Logon Type 2 identifies interactive authentication.
- Authentication status and substatus codes help explain why a logon failed.
- Event timestamps and account names help correlate security events with known activity.
- A single failed authentication attempt does not independently indicate malicious activity.
- Controlled testing helps validate Windows security logging.
- Authentication events occurring close together do not necessarily involve the same account or represent the same activity.
