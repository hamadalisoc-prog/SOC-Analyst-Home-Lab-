
# Brute Force Attack Detection Using Wazuh SIEM

## Project Overview

This project demonstrates the simulation and detection of brute-force login attempts using Kali Linux, Windows 11, and Wazuh SIEM.

The objective is to understand how repeated failed authentication attempts can be identified, monitored, and investigated by a SOC Analyst.

## Lab Environment

| Component | Description |
|---|---|
| Attacker | Kali Linux |
| Target | Windows 11 |
| SIEM | Wazuh 4.14.4 |
| Monitoring Agent | Wazuh Windows Agent |
| Attack Type | RDP Brute Force |
| Additional Scenario | SSH Brute Force |
| Virtualization | Oracle VirtualBox |

## Project Objectives

- Understand brute-force attacks.
- Simulate controlled login failures from Kali Linux.
- Monitor Windows authentication events.
- Detect repeated failed login attempts using Wazuh.
- Investigate suspicious source IP addresses.
- Analyze Windows Security Event IDs.
- Generate a SOC incident report.
- Understand MITRE ATT&CK mapping.

## Lab Architecture

```text
       Kali Linux
        Attacker
           |
           |
     RDP / SSH Attempts
           |
           v
       Windows 11
         Target
           |
      Wazuh Agent
           |
           v
      Wazuh Manager
           |
           v
      Wazuh Dashboard
           |
           v
     SOC Investigation
```

## Detection Overview

| Event ID | Description |
|---|---|
| 4625 | Failed logon attempt |
| 4624 | Successful logon |
| 4648 | Logon using explicit credentials |
| 4740 | User account locked out |

Event ID 4625 is the primary Windows event used in this project.

## Attack Scenarios

### 1. RDP Brute Force
Controlled authentication failures against the Windows Remote Desktop service.

### 2. SSH Brute Force
Controlled authentication failures against the Windows OpenSSH service, when configured.

## Tools Used

- Kali Linux
- Hydra
- Windows 11
- Wazuh SIEM
- Windows Event Viewer
- PowerShell
- Oracle VirtualBox

## SOC Investigation Workflow

1. Generate controlled authentication failures.
2. Collect Windows Security events.
3. Monitor alerts in Wazuh.
4. Identify the source IP address.
5. Identify the targeted account.
6. Analyze authentication failures.
7. Determine whether a successful login occurred.
8. Document findings and recommendations.

## MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1110 | Brute Force |
| T1110.001 | Password Guessing |
| T1021.001 | Remote Desktop Protocol |
| T1021.004 | SSH |

## Project Results

Results will be documented after completing the practical simulation and detection investigation.

## Screenshots

All practical evidence will be stored in the `screenshots/` directory.

## Disclaimer

This project is developed for educational and defensive cybersecurity training.

All testing is restricted to systems owned or explicitly authorized by the lab operator. No production systems or third-party networks are targeted.
