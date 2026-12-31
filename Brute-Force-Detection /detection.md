
# Brute Force Detection Using Wazuh SIEM

## 1. Objective

The objective is to detect repeated failed authentication attempts against Windows 11 using Wazuh SIEM.

Windows Security events are collected through the Wazuh Agent and analyzed using the Wazuh Dashboard.

## 2. Log Source

Windows Security Event Log.

Primary detection event:

| Event ID | Description |
|---|---|
| 4625 | Failed logon |
| 4624 | Successful logon |
| 4648 | Explicit credentials used |
| 4740 | Account locked out |

## 3. Windows Event Verification

Open Windows Event Viewer.

Navigate to:

```text
Windows Logs
    |
    +-- Security
```

Filter the Security log using Event ID:

```text
4625
```

Review the following fields:

- Account Name
- Logon Type
- Source Network Address
- Failure Reason
- Timestamp
- Workstation Name

## 4. Wazuh Agent Configuration

The Windows Wazuh Agent must collect the Security event channel.

Check the agent configuration file:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Verify that the following configuration exists inside the appropriate configuration section:

```xml
<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Do not create duplicate entries if this channel is already configured.

Restart the Wazuh Agent after a configuration change.

PowerShell:

```powershell
Restart-Service WazuhSvc
```

Verify:

```powershell
Get-Service WazuhSvc
```

## 5. Wazuh Dashboard Investigation

Open the Wazuh Dashboard.

Navigate to:

```text
Threat Hunting
    |
    +-- Events
```

Search for Windows failed logon events using:

```text
data.win.system.eventID:4625
```

Review the available event details.

## 6. Investigation Fields

| Field | Purpose |
|---|---|
| data.win.system.eventID | Windows Event ID |
| data.win.eventdata.targetUserName | Target account |
| data.win.eventdata.ipAddress | Source IP, when available |
| data.win.eventdata.logonType | Authentication type |
| timestamp | Event time |
| agent.name | Reporting endpoint |

Field availability can vary depending on the event and Wazuh version.

## 7. Detection Analysis

A SOC Analyst should investigate:

1. How many failed attempts occurred?
2. Which account was targeted?
3. Which source IP generated the attempts?
4. Did the attempts occur within a short period?
5. Was there a successful login afterward?
6. Was the account locked?
7. Does the activity match the authorized lab simulation?

Repeated Event ID 4625 records are indicators of failed authentication. They do not independently prove a brute-force attack.

## 8. Detection Rule

The initial investigation uses Wazuh's existing Windows Security event decoding and dashboard filtering.

A custom correlation rule can be added later to detect repeated failures.

The rule should:

- Match Windows Event ID 4625.
- Count repeated failures.
- Use an appropriate time window.
- Correlate source IP and targeted account where possible.
- Avoid excessive false positives.

## 9. Expected Detection Outcome

The expected outcome is that Wazuh receives the failed authentication events and provides evidence for SOC investigation.

Actual detection results and alert IDs will be added after testing.

## 10. Conclusion

This exercise demonstrates Windows authentication monitoring, failed login investigation, SIEM log collection, and brute-force detection fundamentals.
