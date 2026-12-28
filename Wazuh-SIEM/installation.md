# Wazuh SIEM Installation

This document explains how to deploy the Wazuh SIEM server using the official Wazuh OVA appliance in Oracle VirtualBox.

Unlike a manual Ubuntu installation, this project uses a preconfigured Wazuh OVA virtual machine.

## 1. Lab Requirements

| Component | Description |
|---|---|
| Host OS | Windows |
| Virtualization | Oracle VirtualBox |
| SIEM Server | Wazuh OVA Appliance |
| Endpoint OS | Linux |
| Agent | Wazuh Linux Agent |
| Network | VirtualBox Network |

### Recommended Resources

- RAM: 8 GB or more available for the lab.
- CPU: 4 cores recommended.
- Storage: Sufficient free disk space for both virtual machines.
- Internet connection: Required for downloading the appliance and agent packages.

Actual VM resource allocation depends on your computer's hardware.

## 2. Download Wazuh OVA

Download the official Wazuh OVA appliance from the Wazuh documentation.

Official website:

https://documentation.wazuh.com/

Save the downloaded OVA file on your Windows host.

## 3. Import Wazuh OVA into VirtualBox

1. Open Oracle VirtualBox.
2. Select **File → Import Appliance**.
3. Browse and select the downloaded Wazuh OVA file.
4. Click Next.
5. Review the virtual machine configuration.
6. Adjust RAM and CPU according to available system resources.
7. Select the destination folder for the virtual machine.
8. Click Finish to import the appliance.
9. Wait for the import process to complete.

## 4. Configure Network Settings

The Wazuh Server and Linux Endpoint must communicate over the network.

Configure the network adapters in VirtualBox.

Possible network configurations:

- Bridged Adapter: Allows the VM to communicate with devices on the local network.
- Host-only Adapter: Allows communication between the host and virtual machines on the configured virtual network.
- Internal Network: Allows communication between selected virtual machines.

Choose a network configuration that allows the Linux endpoint to reach the Wazuh server.

If both VMs need internet access, configure an appropriate additional adapter.

**Important:** The Wazuh server and Linux endpoint must be able to reach each other. Verify connectivity before deploying the agent.

## 5. Start Wazuh Server

1. Select the imported Wazuh virtual machine.
2. Click Start.
3. Wait for the appliance to boot.
4. Log in using the credentials provided with the official appliance documentation or release instructions.
5. Identify the server's IP address.

Check the IP address using:

```bash
ip addr
```

Alternatively:

```bash
hostname -I
```

Record the Wazuh server IP address.

Example:

```text
Wazuh Server IP: <WAZUH_SERVER_IP>
```

Replace the placeholder with your actual IP address.

## 6. Access Wazuh Dashboard

Open a browser on your Windows host.

Enter:

```text
https://<WAZUH_SERVER_IP>
```

Replace the placeholder with your Wazuh server IP.

Accept the certificate warning if it is a self-signed certificate and you have verified that you are accessing your own lab appliance.

Log in using the credentials supplied with your Wazuh appliance.

## 7. Verify Installation

Check the following:

- Wazuh virtual machine boots successfully.
- Wazuh services are running.
- The server has a reachable IP address.
- Wazuh Dashboard opens successfully.
- Windows host can communicate with the Wazuh server.

## 8. Next Step

After successfully deploying the Wazuh server, the next step is to install and register the Wazuh Agent on the Linux endpoint.

Refer to:

- [Agent Deployment](agent-deployment.md)
- [Configuration](configuration.md)

## Installation Status

- [x] Downloaded Wazuh OVA
- [x] Imported appliance into VirtualBox
- [x] Configured virtual machine
- [x] Started Wazuh server
- [x] Accessed Wazuh Dashboard

**Note:** Mark the checklist items as completed only after verifying each step in your own lab.
