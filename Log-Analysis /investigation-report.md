# Log Analysis Investigation Report

## 1. Executive Summary

This report documents the log analysis investigation process performed as part of the SOC Analyst Home Lab project.

The investigation focuses on Windows Security Event Logs and Linux Authentication Logs using Wazuh SIEM.

The main objective is to understand authentication activities, identify suspicious login behavior, and practice security event investigation.

## 2. Investigation Environment

| Component        | Description             |
| ---------------- | ----------------------- |
| SIEM             | Wazuh                   |
| Windows Endpoint | Windows Host            |
| Linux Endpoint   | Kali Linux              |
| Virtualization   | Oracle VirtualBox       |
| Windows Logs     | Windows Security Events |
| Linux Logs       | /var/log/auth.log       |

## 3. Investigation Objectives

- Monitor Windows authentication activities.
- Analyze Linux authentication logs.
- Identify successful and failed login attempts.
- Understand suspicious authentication patterns.
- Review security events using Wazuh.
- Document investigation methodology and recommendations.

## 4. Log Sources

### Windows Security Logs

Windows Security Event Logs provide information about authentication and account activities.

Important Event IDs:

| Event ID | Description                 |
| -------- | --------------------------- |
| 4624     | Successful login            |
| 4625     | Failed login                |
| 4634     | Account logoff              |
| 4648     | Explicit credential logon   |
| 4672     | Special privileges assigned |

### Linux Authentication Logs

Linux authentication logs provide information about user authentication and SSH activities.

Important log entries:

| Log Entry          | Description                 |
| ------------------ | --------------------------- |
| Accepted password  | Successful SSH login        |
| Accepted publickey | Successful key-based login  |
| Failed password    | Failed authentication       |
| Invalid user       | Unknown username attempt    |
| sudo               | Privileged command activity |

## 5. Investigation Methodology

The investigation follows these steps:

### Step 1: Log Collection

- Collect Windows Security Events.
- Collect Linux authentication logs.
- Verify Wazuh agent connectivity.
- Confirm log forwarding to Wazuh Manager.

### Step 2: Event Analysis

Review the following information:

- Event timestamp.
- Username.
- Source IP address.
- Authentication result.
- Event ID or log message.
- Related activities.

### Step 3: Identify Suspicious Activities

Look for:

- Repeated failed authentication attempts.
- Multiple attempts against different usernames.
- Unexpected successful logins.
- Login attempts from unfamiliar IP addresses.
- Unexpected privileged account activities.

### Step 4: Correlation

Compare Windows and Linux authentication events to identify related suspicious activities.

Correlation should consider timestamps, source addresses, usernames, and available evidence. Events from different systems should not automatically be assumed to be related.

### Step 5: Investigation Conclusion

Determine whether the activity appears:

- Normal
- Suspicious
- Potentially malicious
- Inconclusive due to insufficient evidence

## 6. Example Security Event Analysis

The following examples demonstrate how an analyst interprets events. They are illustrative scenarios, not verified findings from the actual lab.

### Case 1: Windows Failed Login

| Field              | Example                |
| ------------------ | ---------------------- |
| Event ID           | 4625                   |
| Activity           | Failed login           |
| Username           | admin                  |
| Result             | Authentication failure |
| Initial assessment | Requires investigation |

**Analysis:**

A failed login event indicates that an authentication attempt was unsuccessful.

The analyst should check whether multiple failures occurred, identify the source of the attempts, and review surrounding events.

### Case 2: Linux Failed SSH Login

| Field              | Example                |
| ------------------ | ---------------------- |
| Service            | SSH                    |
| Activity           | Failed password        |
| Username           | admin                  |
| Result             | Authentication failure |
| Initial assessment | Requires investigation |

**Analysis:**

A failed SSH login indicates an unsuccessful remote authentication attempt.

Repeated attempts from the same source may indicate password-guessing behavior.

### Case 3: Successful Authentication

| Field              | Example                   |
| ------------------ | ------------------------- |
| Activity           | Successful login          |
| Source             | Windows or Linux          |
| Result             | Authentication successful |
| Initial assessment | Verify legitimacy         |

**Analysis:**

A successful login is not automatically suspicious.

The analyst should check whether the username, source, time, and access pattern are expected.

## 7. Investigation Findings

The investigation documentation covers:

1. Windows authentication event analysis.
2. Linux authentication log analysis.
3. Successful and failed authentication interpretation.
4. Suspicious login indicators.
5. Wazuh log monitoring methodology.
6. Cross-platform event investigation.

**Evidence note:** Actual event counts, timestamps, usernames, source IPs, and confirmed security findings must be entered from the captured lab evidence. No unverified attack or detection is claimed in this report.

## 8. Recommendations

Based on the investigation methodology, the following security recommendations are proposed:

- Monitor failed login attempts.
- Investigate unusual authentication patterns.
- Use strong passwords.
- Enable Multi-Factor Authentication where supported.
- Restrict unnecessary SSH access.
- Monitor privileged account activities.
- Review Wazuh security alerts regularly.
- Maintain centralized log collection.
- Preserve relevant evidence during investigations.



## 10. Conclusion

This project documents the process of analyzing Windows and Linux authentication logs using Wazuh SIEM.

It covers security event identification, authentication monitoring, suspicious activity investigation, and basic cross-platform log analysis.

These activities develop practical SOC Analyst L1 skills in log monitoring, security event analysis, and investigation documentation.

## Project Status

**Completed**

**Project:** SOC Analyst Home Lab

