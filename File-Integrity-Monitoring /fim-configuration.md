# FIM Configuration – Windows and Linux

## Overview

This document explains the configuration of File Integrity Monitoring (FIM) using Wazuh Syscheck on Windows and Linux endpoints.

Syscheck is the Wazuh component responsible for monitoring files and directories and identifying changes in their integrity.

## Configuration Objectives

- Enable FIM on Windows and Linux agents.
- Define directories for monitoring.
- Configure real-time monitoring where supported.
- Configure appropriate monitoring options.
- Verify that the agents are monitoring the selected directories.

## 1. Windows Agent Configuration

The Windows Wazuh agent uses the following configuration file:

`C:\Program Files (x86)\ossec-agent\ossec.conf`

The Syscheck configuration is defined inside the existing `<syscheck>` section.

Example configuration:

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>300</frequency>

  <directories check_all="yes" realtime="yes">C:\FIM-Test</directories>

  <directories check_all="yes">C:\Windows\System32\drivers\etc</directories>

  <directories check_all="yes">C:\ProgramData</directories>

</syscheck>
```

## 2. Linux Agent Configuration

The Linux Wazuh agent uses the following configuration file:

`/var/ossec/etc/ossec.conf`

Example configuration:

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>300</frequency>

  <directories check_all="yes" realtime="yes">/etc</directories>

  <directories check_all="yes">/usr/bin</directories>

  <directories check_all="yes">/usr/sbin</directories>

  <directories check_all="yes" realtime="yes">/var/log/fim-test</directories>

</syscheck>
```

## 3. Configuration Parameters

| Parameter | Purpose |
|---|---|
| `<disabled>no</disabled>` | Enables FIM. |
| `<frequency>300</frequency>` | Sets the periodic scan interval in seconds. |
| `check_all="yes"` | Enables comprehensive file attribute checking. |
| `realtime="yes"` | Enables real-time monitoring where supported. |
| `<directories>` | Defines the directories to monitor. |

## 4. Important Notes

- Preserve the existing agent configuration.
- Add monitoring paths inside the existing Syscheck section instead of creating duplicate sections.
- Use appropriate directory paths for each operating system.
- Avoid monitoring excessively large directories during initial testing.
- Ensure the Wazuh agent has the required permissions.
- Use a dedicated test directory to safely generate file changes.

## 5. Verification

After applying the configuration, verify that:

- The Wazuh agent is running.
- The agent is connected to the Wazuh manager.
- Syscheck is enabled.
- The configured directories are being monitored.
- File integrity events are visible in the Wazuh Dashboard.

