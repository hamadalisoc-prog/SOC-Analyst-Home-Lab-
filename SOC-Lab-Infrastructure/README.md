# SOC Lab Infrastructure

## Overview

This directory contains the infrastructure documentation for my Security Operations Center (SOC) Home Lab.

The lab is designed to simulate a basic cybersecurity monitoring environment using Wazuh SIEM, Kali Linux, Oracle VirtualBox, and a Windows host machine.

The primary objective is to build a practical environment for learning security monitoring, network analysis, log collection, threat detection, and incident investigation.

## Lab Environment

The infrastructure consists of the following systems:

| Component | Operating System / Software | Purpose |
|---|---|---|
| Host Machine | Windows 10/11 | Physical host system |
| Virtualization | Oracle VirtualBox | Runs virtual machines |
| SIEM Server | Wazuh OVA | Security monitoring and log analysis |
| Testing Machine | Kali Linux | Security testing and network activity |

## Lab Architecture

The following diagram represents the planned lab infrastructure:

![SOC Lab Architecture] (SOC-Lab-Infrastructure/Lab Architecture.png)

## Infrastructure Components

### 1. Windows Host Machine
- Runs Oracle VirtualBox.
- Manages virtual machines.
- Provides the physical computing environment.

### 2. Wazuh SIEM Server
- Deployed using the official Wazuh OVA.
- Provides centralized security monitoring.
- Collects and analyzes security events.
- Provides dashboards for security investigation.

### 3. Kali Linux
- Used as a testing machine.
- Generates controlled network activity.
- Helps simulate security-related events.
- Used for practical cybersecurity exercises.

### 4. Oracle VirtualBox
- Provides virtualization.
- Manages Wazuh and Kali Linux virtual machines.
- Allows configuration of virtual networking.

## Network Infrastructure

The lab uses VirtualBox virtual networking to connect the virtual machines.

Network configuration, IP addressing, and connectivity testing are documented in:

- [Network Configuration](network-configuration.md)

## VirtualBox Configuration

Details about virtual machine creation, resource allocation, and VM setup are documented in:

- [VirtualBox Setup](virtualbox-setup.md)

## Learning Objectives

- Understand SOC lab infrastructure.
- Learn virtualization and virtual networking.
- Deploy a Wazuh SIEM server.
- Generate and monitor network activity.
- Understand security event collection.
- Practice basic threat detection and investigation.

## Project Status

| Component | Status |
|---|---|
| Windows Host | Configured |
| Oracle VirtualBox | Installed |
| Wazuh OVA | Imported and configured |
| Kali Linux VM | Configured |
| Virtual Network | To be documented and verified |
| Architecture Diagram | Completed |

## Disclaimer

This lab is developed for educational and cybersecurity training purposes only.

All security testing and simulated activities should be performed within authorized lab environments.

## Author
Hamad Ali
SOC Analyst Home Lab Project
