# Network Configuration

## Overview

This document describes the virtual network infrastructure of my SOC Analyst Home Lab.

The lab consists of a Windows host machine and two virtual machines running inside Oracle VirtualBox:

- Wazuh SIEM Server
- Kali Linux

The objective is to establish network connectivity between the lab machines and create an environment for security monitoring and network analysis.

## 1. Network Architecture

The following systems are part of the lab network:

| System        | Role                     |
| ------------- | ------------------------ |
| Windows Host  | Physical host machine    |
| Wazuh VM      | Centralized SIEM Server  |
| Kali Linux VM | Security Testing Machine |

## 2. VirtualBox Network Modes

Oracle VirtualBox provides different networking modes.

### NAT

- Allows a virtual machine to access external networks through the host.
- Useful for downloading updates and software.
- Does not automatically provide direct inbound connectivity from other virtual machines.

### Host-Only Adapter

- Creates a private network between the host and virtual machines.
- Allows communication between connected virtual machines.
- Useful for isolated cybersecurity lab environments.

### Internal Network

- Allows communication between virtual machines connected to the same internal network.
- Does not directly provide host-machine connectivity.
- Useful for isolated lab testing.

### Bridged Adapter

- Connects a virtual machine to the physical network through the host's network adapter.
- Can make the virtual machine accessible on the physical LAN.
- Should be used carefully when conducting security testing.

## 3. Recommended Lab Network

For this SOC lab, a Host-Only network is suitable for private communication between Wazuh and Kali Linux.

An optional NAT adapter can provide internet access when required.

Example configuration:

| Machine       | Adapter 1 | Adapter 2      |
| ------------- | --------- | -------------- |
| Wazuh VM      | Host-Only | NAT (Optional) |
| Kali Linux VM | Host-Only | NAT (Optional) |

Both machines should use the same Host-Only network for direct private communication.

Note: This is a recommended configuration, not a claim about the current settings of the installed virtual machines.

## 4. Network Configuration Steps

### Step 1: Open VirtualBox Network Manager

1. Open Oracle VirtualBox.
2. Open Tools.
3. Select Network.
4. Open the Host-Only Networks section.
5. Create a Host-Only network if one does not already exist.
6. Record the network name and IPv4 configuration.

### Step 2: Configure Wazuh VM

1. Select the Wazuh virtual machine.
2. Open Settings.
3. Select Network.
4. Enable the required network adapter.
5. Select Host-Only Adapter.
6. Select the Host-Only network created earlier.
7. Save the configuration.

### Step 3: Configure Kali Linux VM

1. Select the Kali Linux virtual machine.
2. Open Settings.
3. Select Network.
4. Enable the required network adapter.
5. Select Host-Only Adapter.
6. Select the same Host-Only network.
7. Save the configuration.

### Step 4: Start Both Virtual Machines

Start the Wazuh and Kali Linux virtual machines.

Verify that both systems receive valid IP addresses on the same Host-Only subnet.

## 5. IP Address Configuration

Record the actual IP addresses assigned to your machines.

| Machine                   | IP Address        |
| ------------------------- | ----------------- |
| Windows Host-Only Adapter | 192.168.100.5     |
| Wazuh SIEM Server         | 192.168.100.7     |
| Kali Linux                | 192.168.100.8     |  

These values must be updated after checking the actual network configuration.

## 6. Network Verification

### Kali Linux

Open the Kali Linux terminal and execute:

```bash
ip addr
```

To check the routing table:

```bash
ip route
```

To test connectivity with Wazuh:

```bash
ping -c 4 <WAZUH_IP>
```

Replace `<WAZUH_IP>` with the actual IP address of the Wazuh virtual machine.

### Wazuh Server

Open the Wazuh terminal and execute:

```bash
ip addr
```

To check the routing table:

```bash
ip route
```

To test connectivity with Kali Linux:

```bash
ping -c 4 <KALI_IP>
```

Replace `<KALI_IP>` with the actual Kali Linux IP address.

### Windows Host

Open PowerShell and execute:

```powershell
ipconfig
```

Identify the VirtualBox Host-Only Ethernet adapter and record its IPv4 address.

## 7. Connectivity Testing

After configuring the network, verify the following:

| Test               | Expected Result                        |
| ------------------ | -------------------------------------- |
| Kali IP address    | Valid Host-Only IP                     |
| Wazuh IP address   | Valid Host-Only IP                     |
| Same subnet        | Yes                                    |
| Kali to Wazuh ping | Successful, if ICMP is allowed         |
| Wazuh to Kali ping | Successful, if ICMP is allowed         |
| Windows to Wazuh   | Reachable, if configured and permitted |

## Conclusion

VirtualBox networking provides the communication infrastructure for the SOC Home Lab.

The Wazuh SIEM server and Kali Linux virtual machine can communicate over a private virtual network, allowing controlled security testing and monitoring activities.

