# Wazuh SIEM – SOC Home Lab

<escape>##</escape> 1. Project Overview

This project demonstrates the deployment and practical use of Wazuh SIEM in a cybersecurity home lab.

Wazuh is an open-source security monitoring platform used to collect, analyze, and monitor security events from endpoints.

The main objective is to build a practical SOC monitoring environment and develop SOC Analyst L1 skills.

<escape>##</escape> 2. Project Objectives

- Deploy Wazuh using the official pre-built OVA.
- Import and configure Wazuh in VirtualBox.
- Access the Wazuh Dashboard through a web browser.
- Understand Wazuh Manager, Indexer and Dashboard.
- Monitor endpoint security events.
- Deploy additional Wazuh agents.
- Analyze security alerts.
- Perform practical security investigations.

<escape>##</escape> 3. Lab Environment

| Component | Description |
|---|---|
| Hypervisor | Oracle VirtualBox |
| SIEM Server | Wazuh OVA |
| Server OS | Amazon Linux 2023 (included in OVA) |
| SIEM Platform | Wazuh |
| Attack Machine | Kali Linux |
| Endpoint | Windows (planned) |
| Dashboard | Web Browser |

<escape>##</escape> 4. Wazuh Architecture

The Wazuh deployment contains three main central components:

1. Wazuh Manager
2. Wazuh Indexer
3. Wazuh Dashboard

Additional endpoints communicate with the Wazuh Manager through Wazuh Agents.

<escape>##</escape> 5. Project Modules

- Wazuh OVA Deployment
- VirtualBox Configuration
- Dashboard Access
- Agent Deployment
- Security Event Monitoring
- File Integrity Monitoring
- Log Analysis
- Brute Force Detection
- Alert Investigation

<escape>##</escape> 6. Installation

See [installation.md](installation.md).

<escape>##</escape> 7. Agent Deployment

See [agent-deployment.md](agent-deployment.md).

<escape>##</escape> 8. Configuration

See [configuration.md](configuration.md).

<escape>##</escape> 9. Screenshots

Screenshots will be added after practical implementation.

<escape>##</escape> 10. Learning Outcomes

- Understanding SIEM architecture.
- Deploying a preconfigured SIEM environment.
- Monitoring endpoint activity.
- Understanding security alerts.
- Developing investigation skills.

<escape>##</escape> 11. Project Status

In Progress

<escape>##</escape> Author

Hammad Ali

BSIT Student | Aspiring SOC Analyst | Blue Team Learner

<escape>##</escape> Disclaimer

All security testing is conducted in an authorized and controlled laboratory environment for educational purposes.
