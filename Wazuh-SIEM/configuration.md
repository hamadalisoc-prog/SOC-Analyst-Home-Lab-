Wazuh SIEM Configuration

Project: SOC Analyst Home Lab  
Platform: Wazuh 5.0.0  
Virtualization: Oracle VirtualBox

Wazuh Server

The Wazuh OVA is deployed in VirtualBox. It includes Wazuh Manager, Wazuh Indexer, Wazuh Dashboard and a local Wazuh Agent.

Server IP is used by endpoints to connect with the Wazuh Manager.

Find the server IP:

```bash
ip -4 addr
```

Access the dashboard:

```text
https://YOUR_WAZUH_SERVER_IP
```

Agent Deployment

Wazuh agents are installed on endpoint machines to collect system logs and security events.

1. Linux Agent Deployment

Open the Wazuh Dashboard.

Go to:

Agents management → Summary → Deploy new agent

Select Linux and copy the enrollment token.

For a supported Debian or Ubuntu endpoint, add the Wazuh repository:

```bash
sudo apt-get update
sudo apt-get install -y gnupg apt-transport-https curl

curl -fsS https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import

sudo chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/production/5.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list

sudo apt-get update
```

Install the agent:

```bash
sudo WAZUH_ENROLLMENT_TOKEN='YOUR_TOKEN' WAZUH_AGENT_NAME='Linux-Endpoint' apt-get install -y wazuh-agent
```

Start the agent:

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Check agent status:

```bash
sudo grep ^status /var/ossec/var/run/wazuh-agentd.state
```

2. Windows Agent Deployment

Open the Wazuh Dashboard.

Go to:

Agents management → Summary → Deploy new agent

Select Windows and copy the enrollment token.

Download the Wazuh Windows Agent MSI installer.

Run PowerShell as Administrator and execute:

```powershell
Start-Process -FilePath ".\wazuh-agent-5.0.0.msi" -ArgumentList '/q WAZUH_ENROLLMENT_TOKEN="YOUR_TOKEN" WAZUH_AGENT_NAME="Windows-Endpoint"' -Wait
```

Start the Wazuh Agent service:

```powershell
Start-Service WazuhSvc
```

Check the service:

```powershell
Get-Service WazuhSvc
```

3. Agent Verification

Open the Wazuh Dashboard.

Go to:

Agents management → Summary

Check the following:

- Linux-Endpoint — Active
- Windows-Endpoint — Active

4. Configuration Files

| Component | Configuration File |
|---|---|
| Wazuh Manager | /etc/wazuh-manager/wazuh-manager.conf |
| Wazuh Agent | /var/ossec/etc/ossec.conf |
| Wazuh Indexer | /etc/wazuh-indexer/opensearch.yml |
| Wazuh Dashboard | /etc/wazuh-dashboard/opensearch_dashboards.yml |

5. Network Communication

Wazuh agents communicate with the Wazuh Manager through TCP port 1517.

6. Final Result

The Wazuh server provides centralized security monitoring. Linux and Windows agents send endpoint information to the Wazuh Manager, where security events can be monitored through the dashboard.
