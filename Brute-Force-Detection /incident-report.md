
# Incident Report – Brute Force Attack Detection

## 1. Incident Information

| Field | Details |
|---|---|
| Incident ID | BF-001 |
| Incident Type | Brute Force Attack |
| Severity | To be determined |
| Target System | Windows 11 |
| Detection Platform | Wazuh SIEM |
| Attacker System | Kali Linux |
| Status | Awaiting Practical Investigation |

## 2. Incident Summary

This investigation focuses on identifying repeated failed authentication attempts against a Windows 11 endpoint.

The activity is simulated from Kali Linux in an authorized home lab environment.

Windows Security events are collected and monitored through Wazuh SIEM.

## 3. Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux |
| Target | Windows 11 |
| SIEM | Wazuh 4.14.4 |
| Monitoring Agent | Wazuh Agent |
| Primary Service | RDP |
| Attack Tool | Hydra |

## 4. Indicators of Suspicious Activity

| Indicator | Observed Value |
|---|---|
| Source IP | To be recorded |
| Target IP | To be recorded |
| Target Username | To be recorded |
| Failed Attempts | To be recorded |
| First Event Time | To be recorded |
| Last Event Time | To be recorded |
| Windows Event ID | 4625 |
| Successful Login | To be investigated |

## 5. Detection Evidence

The following evidence will be collected:

- Windows Security Event ID 4625.
- Wazuh authentication alerts.
- Source IP address.
- Target username.
- Event timestamps.
- Authentication failure details.

## 6. Investigation Findings

### Authentication Analysis

To be completed after practical testing.

### Source IP Analysis

To be completed after practical testing.

### Target Account Analysis

To be completed after practical testing.

### Successful Login Verification

To be completed after reviewing the relevant authentication events.

## 7. MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1110 | Brute Force |
| T1110.001 | Password Guessing |
| T1021.001 | Remote Desktop Protocol |

SSH, if tested separately:

| Technique ID | Technique |
|---|---|
| T1021.004 | SSH |

## 8. Recommended Actions

1. Investigate repeated failed login attempts.
2. Use strong and unique passwords.
3. Apply account lockout policies appropriately.
4. Restrict Remote Desktop access to trusted networks.
5. Monitor authentication activity.
6. Review successful logins after suspicious failures.
7. Keep Windows and security software updated.

## 9. Incident Conclusion

Final incident classification:

To be determined after reviewing the practical evidence.

Detection status:

To be confirmed through Wazuh investigation.

## 10. Evidence

Screenshots and investigation evidence will be stored in:

```text
screenshots/
```

## 11. Analyst Notes

This report documents a controlled cybersecurity exercise performed for SOC Analyst training.

All activities are restricted to authorized lab systems.
