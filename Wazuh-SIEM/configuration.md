# Wazuh Agent Configuration

This document explains how to configure the Wazuh Agent on a Linux endpoint and connect it to the Wazuh SIEM server.

The Wazuh server runs using the official OVA appliance, while the Linux machine acts as the monitored endpoint.

## 1. Configuration Overview

The main configuration file for the Wazuh Agent is:

```text
/var/ossec/etc/ossec.conf
```

This file controls agent communication, log collection, and other monitoring settings.

## 2. Check Agent Configuration

Open the Linux terminal.

Use:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Locate the `<client>` section.

The server address must point to your Wazuh OVA appliance.

Example:

```xml
<client>
  <server>
    <address>WAZUH_SERVER_IP</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
  <config-profile>linux</config-profile>
  <notify_time>10</notify_time>
  <time-reconnect>60</time-reconnect>
  <auto_restart>yes</auto_restart>
</client>
```

Replace:

```text
WAZUH_SERVER_IP
```

with your actual Wazuh server IP address.

**Important:** This is an example configuration. Preserve the other existing settings in your original configuration file. Do not replace the entire file with this snippet.

## 3. Configure Log Collection

Wazuh Agent can collect Linux system and authentication logs.

For example, Ubuntu and Debian systems commonly store authentication logs in:

```text
/var/log/auth.log
```

An optional log collection configuration is:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/auth.log</location>
</localfile>
```

Add this section inside the existing `<ossec_config>` root element.

Before adding it, check whether the same log collection entry already exists to avoid duplicates.

Other Linux distributions may use different log file locations, such as `/var/log/secure`.

## 4. Configure File Integrity Monitoring

Wazuh includes File Integrity Monitoring (FIM), which can detect changes to monitored files and directories.

Check the existing configuration for the `<syscheck>` section.

Example:

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>43200</frequency>
  <directories check_all="yes">/etc</directories>
</syscheck>
```

This example enables monitoring of the `/etc` directory.

Preserve existing settings and avoid adding duplicate directory entries.

## 5. Save Configuration

If you are using Nano:

1. Press `CTRL + O` to save.
2. Press Enter.
3. Press `CTRL + X` to exit.

## 6. Restart Wazuh Agent

After making configuration changes, restart the agent:

```bash
sudo systemctl restart wazuh-agent
```

Check the service:

```bash
sudo systemctl status wazuh-agent
```

Expected result:

```text
Active: active (running)
```

## 7. Check Agent Logs

To review agent activity:

```bash
sudo tail -f /var/ossec/logs/ossec.log
```

This helps identify configuration errors, connection problems, and agent communication issues.

Press `CTRL + C` to stop following the log.

## 8. Verify Configuration in Wazuh Dashboard

Open the Wazuh Dashboard.

Navigate to:

**Agents → Agent Management**

Select your Linux endpoint.

Verify:

- Agent status is Active.
- Agent information is displayed.
- Security events are being received.
- Log collection is working as expected.

## 9. Configuration Summary

| Component                 | Configuration                     |
| ------------------------- | --------------------------------- |
| Agent Configuration       | ossec.conf                        |
| Server Address            | Wazuh OVA IP                      |
| Communication Port        | 1514                              |
| Enrollment Port           | 1515, when using agent enrollment |
| Log Collection            | Linux authentication logs         |
| File Integrity Monitoring | /etc directory                    |
| Agent Service             | wazuh-agent                       |

## 10. Configuration Checklist

- [x] Wazuh server IP configured.
- [x] Agent configuration reviewed.
- [x] Log collection configured.
- [x] File Integrity Monitoring reviewed.
- [x] Agent restarted successfully.
- [x] Agent logs checked.
- [x] Dashboard connection verified.

## Conclusion

The Linux endpoint is configured to communicate with the Wazuh SIEM server.

The next stage is to perform controlled security testing, generate test events, and investigate the collected security alerts.
