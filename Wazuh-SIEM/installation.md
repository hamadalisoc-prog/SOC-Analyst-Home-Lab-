Wazuh Installation

This document explains how to install the Wazuh server using the official Wazuh OVA file in Oracle VirtualBox.

Requirements

- Oracle VirtualBox
- Wazuh 5.0.0 OVA file
- 8 GB RAM recommended
- 4 CPU cores recommended
- Sufficient free disk space

Downloading Wazuh

Download the Wazuh OVA file from the official documentation:

https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html

Importing the OVA File

1. Open Oracle VirtualBox.
2. Click File.
3. Select Import Appliance.
4. Browse and select the downloaded Wazuh OVA file.
5. Click Next.
6. Review the virtual machine settings.
7. Click Finish.
8. Wait for the import process to complete.

Virtual Machine Settings

- RAM: 8 GB, if available.
- CPU: 4 cores, if available.
- Network Adapter: Bridged Adapter.
- Graphics Controller: VMSVGA.

Starting the Wazuh Server

1. Select the imported Wazuh virtual machine.
2. Click Start.
3. Wait for the system to boot.
4. Log in using the initial credentials provided in the official OVA documentation.

Finding the Server IP Address

Run the following command inside the Wazuh virtual machine:

```bash
ip -4 addr
