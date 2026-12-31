
# Attack Simulation – Brute Force Detection

## 1. Objective

The objective of this exercise is to simulate controlled brute-force authentication attempts from Kali Linux against a Windows 11 lab machine.

The generated authentication events will be monitored through Wazuh SIEM.

## 2. Lab Requirements

| Component | Requirement |
|---|---|
| Attacker | Kali Linux |
| Target | Windows 11 |
| Network | Isolated lab network |
| Attack Tool | Hydra |
| Target Service | RDP |
| Monitoring | Wazuh Agent |

## 3. Network Verification

Before starting the simulation:

1. Identify the Kali Linux IP address.
2. Identify the Windows target IP address.
3. Verify that both machines can communicate.
4. Confirm that the Wazuh Agent is running.
5. Confirm that the target service is available.

Kali Linux:

```bash
ip addr
```

Test connectivity:

```bash
ping WINDOWS_IP
```

Check the RDP service:

```bash
nmap -p 3389 WINDOWS_IP
```

Replace `WINDOWS_IP` with the actual Windows lab IP address.

## 4. RDP Preparation

On Windows:

1. Enable Remote Desktop.
2. Create a dedicated lab account.
3. Allow the lab account to use Remote Desktop.
4. Confirm Windows Security auditing.
5. Verify Wazuh Agent connectivity.

Use a dedicated test account, not your personal administrator account.

Keep the test network isolated. Do not expose RDP to the internet.

## 5. Controlled RDP Simulation

Install Hydra on Kali Linux if it is not already installed:

```bash
sudo apt update
sudo apt install hydra
```

Check the installation:

```bash
hydra -h
```

Create a small test password list:

```bash
printf 'WrongPass01\nWrongPass02\nWrongPass03\nWrongPass04\nWrongPass05\n' > lab-passwords.txt
```

Run a limited test against your own Windows lab target:

```bash
hydra -l LABUSER -P lab-passwords.txt -t 1 -f rdp://WINDOWS_IP
```

Replace:

- `LABUSER` with your dedicated test account.
- `WINDOWS_IP` with your Windows lab IP.

This test uses a small list and one task at a time. Confirm your account lockout policy before running it. Stop if the account becomes locked.

Do not use real passwords or third-party password lists.

## 6. SSH Simulation (Separate Scenario)

SSH testing will only be performed after configuring and verifying the Windows OpenSSH Server.

The SSH service must be available and monitored by Wazuh.

Use a separate small test list and a limited test against your own Windows lab IP.

Do not run the RDP and SSH tests simultaneously.

## 7. Expected Results

The expected Windows authentication evidence includes:

- Repeated failed login attempts.
- Event ID 4625.
- Source network address, when recorded.
- Target username.
- Authentication failure information.

## 8. Safety

- Only test your own lab machines.
- Use a dedicated test account.
- Keep the test network isolated.
- Use a small number of attempts.
- Never target public IP addresses.
- Stop immediately if unexpected successful access occurs.

## 9. Evidence Collection

Capture screenshots of:

1. Kali Linux IP address.
2. Windows target IP address.
3. RDP service availability.
4. Hydra controlled simulation.
5. Windows Security Event Viewer.
6. Wazuh detection alerts.

Actual results will be documented after the practical exercise.
