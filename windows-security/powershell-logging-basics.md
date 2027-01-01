# PowerShell Logging Fundamentals

## Objective

Investigate basic PowerShell activity, examine available Windows PowerShell logs, and assess command-level logging visibility in a controlled Windows SOC lab.

## Lab Environment

- Operating System: Windows 10
- Virtual Machine: Windows SOC-Lab
- Computer Name: DESKTOP-GE2MMDT
- User Account: Favour
- Tools: Windows PowerShell and Event Viewer

## Practical Exercise: PowerShell Commands

Five read-only PowerShell commands were executed.

| Command | Purpose | Observation |
|---------|---------|-------------|
| Get-Date | Retrieve system date and time | Successfully displayed the current system date and time |
| Get-Process | Enumerate running processes | Displayed active Windows processes and process IDs |
| Get-Service | Enumerate Windows services | Displayed running and stopped services |
| Get-LocalUser | Enumerate local user accounts | Displayed enabled and disabled local accounts |
| Get-NetTCPConnection | Examine TCP endpoints | Displayed listening TCP endpoints and owning process IDs |

### Process Investigation

The Get-Process output included Windows processes such as:

- powershell
- explorer
- MsMpEng
- svchost
- lsass

These process names are commonly associated with legitimate Windows operations.

However, process names alone cannot establish whether activity is authorized.

### Service Investigation

The Get-Service output showed multiple running and stopped services.

The Background Intelligent Transfer Service (BITS) was running.

This observation was compared with a previous System Event ID 7040 investigation, which recorded a change to the BITS startup configuration.

A service's current running status is different from its configured startup type.

### Local Account Investigation

The Get-LocalUser command identified:

| Account | Enabled |
|---------|---------|
| Administrator | False |
| DefaultAccount | False |
| Favour | True |
| Guest | False |
| labuser | True |
| WDAGUtilityAccount | False |

The results confirmed that the Favour and labuser accounts were enabled.

The Enabled field does not independently indicate administrative privileges.

### Network Connection Investigation

The Get-NetTCPConnection command displayed TCP endpoints in the Listen state.

Observed listening ports included:

- 135
- 139
- 445
- 5040
- 49664–49670

The Listen state indicates that a process is waiting for incoming TCP connections.

It does not establish that an external system has connected.

## PowerShell Logging Investigation

### Log Source

Microsoft-Windows-PowerShell/Operational

### Event ID 4104: Script Block Logging

Event ID 4104 can record PowerShell script block content, including code entered by users and code processed internally by PowerShell modules.

The Operational log contained Event ID 4104 records.

One event examined was recorded on 01/01/2027 at 07:42:17.

The script block contained PowerShell module-related code referencing:

ROOT/StandardCimv2/MSFT_NetUDPSetting

and:

Microsoft.PowerShell.Cmdletization.Cim.CimCmdletAdapter

This activity appeared consistent with Windows networking-related PowerShell module functionality.

However, the visible script block did not establish that the user directly entered the recorded code.

### Historical Script Block Event

Another Event ID 4104 was examined.

- Date and Time: 02/09/2026 12:56:36
- User: DESKTOP-GE2MMDT\Favour
- Log: Microsoft-Windows-PowerShell/Operational

The event contained Windows troubleshooting-related PowerShell functions.

Because the event was historical, it could not be attributed to the current lab exercise.

### Event ID 4103: Module Logging

The PowerShell Operational log was filtered for Event ID 4103.

No matching events were identified in the available log.

This indicates that module logging telemetry was not observed during the investigation.

However, the absence of matching events does not establish that module logging has never occurred.

## Logging Configuration Assessment

### Script Block Logging Policy

The following registry location was checked:

HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging

The Test-Path command returned False.

This indicates that the policy registry key was absent.

### Module Logging Policy

The following registry location was checked:

HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging

The Test-Path command returned False.

This indicates that the policy registry key was absent.

### Logging Visibility Assessment

The presence of Event ID 4104 demonstrated that some PowerShell script block telemetry was available.

However, comprehensive command-level logging was not verified.

The absence of the policy registry keys indicates that enhanced logging was not explicitly configured through those locations.

## PowerShell Command History

The Get-History command displayed eight previously executed commands from the active PowerShell session.

These included:

1. Get-Date
2. Get-Process
3. Get-Service
4. Get-LocalUser
5. Get-NetTCPConnection
6. Get-ItemProperty
7. Test-Path (ScriptBlockLogging)
8. Test-Path (ModuleLogging)

This confirmed that PowerShell retained the commands in the current session.

However, session command history is different from Windows Event Log telemetry.

Command history alone is insufficient for reliable centralized security monitoring.

## Analyst Conclusion

The Windows SOC-Lab successfully executed five read-only PowerShell commands.

PowerShell session history retained the commands executed during the exercise.

The PowerShell Operational log contained Event ID 4104 records, including module-generated script block content.

No Event ID 4103 records were identified in the available log.

The ScriptBlockLogging and ModuleLogging policy registry keys were absent.

These findings demonstrate partial PowerShell telemetry visibility, but comprehensive command-level logging was not established.

Further investigation would require reviewing additional PowerShell logging settings and validating enhanced logging in a controlled lab environment.

## Lessons Learned

- PowerShell provides useful system administration and investigation commands.
- Get-Process helps identify running processes and process IDs.
- Get-Service helps examine Windows service states.
- Get-LocalUser helps establish a local account baseline.
- Get-NetTCPConnection provides visibility into TCP endpoints.
- Event ID 4104 can contain PowerShell script block content.
- Event ID 4103 is associated with module logging.
- Script block events may contain module-generated code rather than directly entered commands.
- Session command history differs from Windows Event Logs.
- Missing logging configuration can create investigation visibility gaps.
- SOC analysts must distinguish observed evidence from assumptions.
