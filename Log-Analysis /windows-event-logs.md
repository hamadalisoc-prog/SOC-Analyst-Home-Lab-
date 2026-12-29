# Windows Event Log Analysis

## 1. Overview

This document explains how to collect, monitor, and investigate Windows Security Event Logs using Wazuh SIEM.

Windows Event Logs contain important information about user authentication, account activity, system changes, and security events.

The purpose of this activity is to understand Windows security events and identify potentially suspicious login activities.

## 2. Lab Environment

- Windows Host: Windows 10/11
- Wazuh Manager: Wazuh OVA
- Wazuh Agent: Windows Agent
- SIEM Dashboard: Wazuh Dashboard
- Virtualization: Oracle VirtualBox

## 3. Objectives

- Understand Windows Event Logs.
- Monitor successful login attempts.
- Identify failed login attempts.
- Investigate user authentication activities.
- Analyze Windows Security Events through Wazuh.

## 4. Important Windows Security Event IDs

| Event ID | Description                                |
| -------- | ------------------------------------------ |
| 4624     | Successful account logon                   |
| 4625     | Failed account logon                       |
| 4634     | Account logoff                             |
| 4648     | Logon using explicit credentials           |
| 4672     | Special privileges assigned to a new logon |
| 4720     | User account created                       |
| 4726     | User account deleted                       |

## 5. Accessing Windows Event Viewer

Follow these steps:

1. Open Windows.
2. Press `Win + R`.
3. Type `eventvwr.msc`.
4. Press Enter.
5. Navigate to:

```text
Windows Logs → Security
```

6. Select Filter Current Log.
7. Enter the required Event IDs.
8. Review the available security events.

## 6. Checking Events Using PowerShell

Open PowerShell as Administrator.

### Find Successful Login Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
} -MaxEvents 10
```

### Find Failed Login Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 10
```

### Find Account Logoff Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4634
} -MaxEvents 10
```

### Display Recent Security Events

```powershell
Get-WinEvent -LogName Security -MaxEvents 20 |
Select-Object TimeCreated, Id, ProviderName, Message
```

## 7. Wazuh Integration

The Windows Wazuh Agent collects Windows Event Logs and forwards configured events to the Wazuh Manager.

### Step 1: Verify Agent Status

Open PowerShell:

```powershell
Get-Service WazuhSvc
```

The service should show the Running status.

### Step 2: Check Windows Event Collection Configuration

Open the agent configuration file:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Check whether the Security event channel is configured.

A typical configuration entry is:

```xml
<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Do not add duplicate entries if Security collection is already configured.

### Step 3: Check Wazuh Dashboard

1. Open the Wazuh Dashboard.
2. Navigate to Security Events.
3. Select the Windows agent.
4. Search for Windows authentication events.
5. Review Event IDs 4624 and 4625.
6. Examine timestamps, usernames, and logon information.

## 8. Investigation Methodology

During Windows Event Log analysis, examine:

- Event ID
- Event timestamp
- Account username
- Source IP address, when available
- Logon type
- Authentication result
- Related security events

### Suspicious Activity Indicators

- Repeated failed login attempts.
- Unexpected successful logins.
- Login attempts using unknown accounts.
- Unusual login times.
- Unexpected privileged account activity.

A single failed login does not automatically indicate an attack. Investigate the surrounding evidence and event patterns.

## 9. Security Recommendations

- Use strong passwords.
- Enable Multi-Factor Authentication where available.
- Monitor repeated failed login attempts.
- Review privileged account activity.
- Keep Windows and security software updated.
- Regularly review Windows Security Events.

## 10. Conclusion

Windows Event Log analysis is an important SOC Analyst skill.

Through this activity, Windows authentication events, security Event IDs, PowerShell commands, and Wazuh log monitoring are documented.

The investigation methodology helps identify unusual authentication activities and supports security incident investigation.

## Project Status

**Completed**

**Project:** SOC Analyst Home Lab

