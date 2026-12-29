# File Change Detection – FIM Testing

## Overview

This document explains how File Integrity Monitoring detects file creation, modification, and deletion activities on Windows and Linux endpoints using Wazuh.

The objective is to generate controlled file changes and observe how Wazuh identifies and reports these activities.

## Testing Objectives

- Test file creation detection.
- Test file modification detection.
- Test file deletion detection.
- Observe FIM alerts in Wazuh.
- Understand the information provided by file integrity events.

## 1. Windows File Change Testing

Testing directory:

`C:\FIM-Test`

### File Creation

Create a new test file inside the monitored directory.

Example:

```powershell
New-Item -Path "C:\FIM-Test\test-file.txt" -ItemType File
```

### File Modification

Add content to the existing file.

```powershell
Add-Content -Path "C:\FIM-Test\test-file.txt" -Value "FIM modification test"
```

### File Deletion

Remove the test file.

```powershell
Remove-Item -Path "C:\FIM-Test\test-file.txt"
```

## 2. Linux File Change Testing

Testing directory:

`/var/log/fim-test`

### File Creation

```bash
sudo touch /var/log/fim-test/test-file.txt
```

### File Modification

```bash
echo "FIM modification test" | sudo tee -a /var/log/fim-test/test-file.txt
```

### File Deletion

```bash
sudo rm /var/log/fim-test/test-file.txt
```

## 3. Expected Detection Results

| Activity | Expected FIM Event |
|---|---|
| Creating a file | File added |
| Modifying a file | File modified |
| Deleting a file | File deleted |

## 4. Wazuh Dashboard Investigation

After performing the tests, open the Wazuh Dashboard and review the generated File Integrity Monitoring events.

Navigate to the security events section and search for FIM-related events.

Review the following information:

- Agent name
- Operating system
- File path
- Event description
- File modification details
- Event timestamp
- File hashes, when available

## 5. Security Analysis

As a SOC Analyst, file integrity events provide useful information about changes occurring on monitored endpoints.

For example:

- Unexpected changes to configuration files may indicate suspicious activity.
- New files in sensitive directories may require investigation.
- Deleted system files may indicate accidental or unauthorized activity.

Not every file change represents an attack. SOC analysts should investigate the file path, user activity, event context, and related security alerts before determining whether an event is malicious.

## 6. Learning Outcomes

Through practical testing, I learned how Wazuh detects file creation, modification, and deletion activities on Windows and Linux endpoints.

I also learned how to review file integrity events and understand their importance in endpoint security monitoring.

## Project Result

**File Integrity Monitoring testing completed across Windows and Linux endpoints.**

