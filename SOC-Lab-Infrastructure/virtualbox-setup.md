# VirtualBox Setup

## Overview

This document explains the virtualization environment used to build my SOC Analyst Home Lab.

Oracle VirtualBox is used to run two virtual machines:

1. Wazuh SIEM Server
2. Kali Linux

The physical host machine runs Windows 11.

## 1. Host Machine

The host system is the physical computer on which Oracle VirtualBox is installed.

| Component               | Configuration     |
| ----------------------- | ----------------- |
| Operating System        | Windows 10/11     |
| Virtualization Software | Oracle VirtualBox |
| Role                    | Host Machine      |

## 2. Oracle VirtualBox

Oracle VirtualBox is used to create, import, and manage virtual machines.

### Installation

1. Download Oracle VirtualBox from its official website.
2. Install VirtualBox on the Windows host.
3. Open Oracle VirtualBox.
4. Verify that the application is working correctly.

Official website:

[https://www.virtualbox.org/](https://www.virtualbox.org/)

## 3. Wazuh SIEM Virtual Machine

The Wazuh SIEM server is deployed using the Wazuh OVA appliance.

### Setup Procedure

1. Download the Wazuh OVA appliance from the official Wazuh documentation.
2. Open Oracle VirtualBox.
3. Select **File → Import Appliance**.
4. Browse and select the downloaded Wazuh OVA file.
5. Review the virtual machine configuration.
6. Import the appliance.
7. Adjust RAM and CPU resources according to available hardware.
8. Start the Wazuh virtual machine.
9. Verify that the Wazuh services are running.

### Purpose

The Wazuh virtual machine acts as the centralized SIEM server in this SOC lab.

It is responsible for security monitoring, log analysis, and threat detection.

## 4. Kali Linux Virtual Machine

Kali Linux is configured as a separate virtual machine in Oracle VirtualBox.

### Setup Procedure

1. Download the Kali Linux VirtualBox image from the official website.
2. Extract the downloaded archive if required.
3. Open Oracle VirtualBox.
4. Import or add the Kali Linux virtual machine.
5. Review its CPU and memory settings.
6. Configure its virtual network adapter.
7. Start Kali Linux.
8. Verify that the operating system boots successfully.

Official website:

[https://www.kali.org/get-kali/](https://www.kali.org/get-kali/)

### Purpose

Kali Linux is used to generate controlled network activity and perform authorized security testing inside the lab.

## 5. Virtual Machine Configuration

The following table records the virtual machines used in this project.

| Virtual Machine | Operating System | Role             |
| --------------- | ---------------- | ---------------- |
| Wazuh VM        | Wazuh OVA        | SIEM Server      |
| Kali VM         | Kali Linux       | Security Testing |

### Resource Allocation

Record your actual VM settings here:

| Resource        | Wazuh VM    | Kali VM     |
| --------------- | ----------- | ----------- |
| RAM             | [Your RAM]  | [Your RAM]  |
| CPU Cores       | [Your CPU]  | [Your CPU]  |
| Disk Size       | [Your Disk] | [Your Disk] |
| Network Adapter | [Your Mode] | [Your Mode] |

## 6. Verification

After setting up both virtual machines:

- Verify that Wazuh starts successfully.
- Verify that Kali Linux boots successfully.
- Check the network adapter configuration.
- Confirm that both virtual machines have valid IP addresses.
- Test network connectivity where permitted by the selected network mode.

## Conclusion

Oracle VirtualBox provides the virtualization environment for this SOC Home Lab. The Wazuh OVA and Kali Linux virtual machines form the initial infrastructure for practical security monitoring and testing.

