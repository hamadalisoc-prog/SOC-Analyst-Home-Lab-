# Linux Authentication Log Analysis

## 1. Overview

This document explains how to analyze Linux authentication logs using Kali Linux and Wazuh SIEM.

Linux authentication logs contain information about login attempts, SSH connections, authentication failures, and user account activities.

These logs help SOC Analysts identify suspicious authentication behavior and investigate potential unauthorized access.

## 2. Lab Environment

- Operating System: Kali Linux
- SIEM: Wazuh
- Log Monitoring: Wazuh Agent
- Log Source: Linux Authentication Logs
- Virtualization: Oracle VirtualBox

## 3. Objectives

- Understand Linux authentication logs.
- Locate authentication log files.
- Identify successful and failed login attempts.
- Investigate SSH authentication activities.
- Monitor Linux authentication events using Wazuh.
- Identify suspicious login behavior.

## 4. Location of Linux Authentication Logs

On Kali Linux, authentication events are commonly stored in:

```text
/var/log/auth.log
```

This file contains information about authentication activities, including SSH login attempts and sudo usage.

Note: Log availability depends on the installed logging services and configuration.

## 5. Accessing Authentication Logs

Open the Kali Linux terminal.

### Display Recent Authentication Logs

```bash
sudo tail -n 50 /var/log/auth.log
```

### Monitor Authentication Logs in Real Time

```bash
sudo tail -f /var/log/auth.log
```

Press `Ctrl + C` to stop monitoring.

### Search for Failed Authentication Attempts

```bash
sudo grep -i "failed" /var/log/auth.log
```

### Search for Successful SSH Authentication

```bash
sudo grep "Accepted" /var/log/auth.log
```

### Search for Invalid Users

```bash
sudo grep "Invalid user" /var/log/auth.log
```

### Search for Sudo Activities

```bash
sudo grep "sudo" /var/log/auth.log
```

## 6. Important Linux Authentication Log Entries

| Log Entry          | Description                              |
| ------------------ | ---------------------------------------- |
| Accepted password  | Successful SSH password authentication   |
| Accepted publickey | Successful SSH public-key authentication |
| Failed password    | Failed SSH password authentication       |
| Invalid user       | Login attempt using an unknown username  |
| sudo               | Privileged command execution             |
| session opened     | User session started                     |
| session closed     | User session ended                       |

## 7. Understanding Authentication Logs

When analyzing Linux authentication logs, examine the following information:

- Date and timestamp
- Username
- Source IP address
- Authentication method
- Authentication result
- SSH service activity
- Privilege escalation activity

### Example Log Interpretation

The following is an illustrative log entry, not an actual finding from the lab:

```text
Dec 29 10:30:15 kali sshd[1234]:
Failed password for invalid user admin
from 192.168.56.20 port 50234 ssh2
```

Interpretation:

- Service: SSH
- Username: admin
- Authentication result: Failed
- Source IP: 192.168.56.20
- Reason: Invalid user

This type of event should be investigated if it appears unexpectedly or repeatedly.

## 8. Wazuh Integration

Wazuh can collect Linux authentication logs through its agent.

### Step 1: Check Wazuh Agent Status

Run:

```bash
sudo systemctl status wazuh-agent
```

If the agent is installed and running, its service should show active status.

### Step 2: Check Authentication Log Availability

Run:

```bash
sudo ls -l /var/log/auth.log
```

If the file exists, inspect its permissions and contents.

### Step 3: Check Wazuh Agent Configuration

Open the configuration file:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Check for the following log collection configuration:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/auth.log</location>
</localfile>
```

Do not add duplicate entries if this log is already configured.

Save the configuration only if a change is required.

### Step 4: Restart Wazuh Agent

If you changed the configuration, run:

```bash
sudo systemctl restart wazuh-agent
```

Check the service again:

```bash
sudo systemctl status wazuh-agent
```

### Step 5: Verify Events in Wazuh

1. Open the Wazuh Dashboard.
2. Navigate to Security Events.
3. Select your Kali Linux agent.
4. Search for authentication-related events.
5. Review SSH login and authentication failures.
6. Examine timestamps, usernames, and source IP addresses.

## 9. Suspicious Authentication Indicators

During log investigation, look for:

- Repeated failed SSH login attempts.
- Attempts using invalid usernames.
- Unexpected successful SSH logins.
- Unusual source IP addresses.
- Unexpected sudo activities.
- Login activity outside normal usage patterns.

Investigate these indicators in context before deciding whether an incident has occurred.

## 10. Security Recommendations

- Disable unnecessary remote access services.
- Use SSH public-key authentication where appropriate.
- Apply strong password policies.
- Restrict SSH access to trusted sources.
- Monitor authentication logs regularly.
- Keep Linux systems updated.
- Apply least-privilege principles.

## 11. Conclusion

Linux authentication log analysis is an important skill for SOC Analysts.

This activity documents how to locate Linux authentication logs, investigate SSH activities, identify suspicious login behavior, and monitor authentication events through Wazuh.

These techniques support Linux security monitoring and incident investigation.

## Project Status

**Completed**

**Project:** SOC Analyst Home Lab

