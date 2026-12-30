# Home SOC Lab with Wazuh

I built a 3-machine security monitoring lab using Wazuh, a free, open source SIEM. An Ubuntu laptop runs the Wazuh server and two Windows laptops are monitored endpoints.

## Lab setup

| Machine | OS | Role |
|---|---|---|
| Linux laptop | Ubuntu 24.04 | Wazuh server (192.168.88.8) |
| Windows laptop 1 | Windows | Monitored endpoint |
| Windows laptop 2 | Windows | Monitored endpoint |

## What I did

### 1. Installed the Wazuh server
![Dashboard before any agents were added](screenshots/01-dashboard-no-agents.jpg)

### 2. Deployed an agent with PowerShell
![Installing and starting the Wazuh agent](screenshots/02-agent-install.jpg)

### 3. Confirmed both agents were active
![One active agent](screenshots/03-one-agent.jpg)
![Two active agents](screenshots/04-two-agents.jpg)

### 4. Simulated 5 failed logins and detected them
Wazuh showed 5 authentication failures from Windows laptop 1.

![Security events for Windows laptop 1](screenshots/05-security-events.jpg)
![5 authentication failures](screenshots/06-auth-failures.jpg)

## Tools
Wazuh, Ubuntu 24.04, Windows, PowerShell, Firefox

## What I learned
This project taught me how SIEM tools collect and display security events from multiple machines at once. I learned how to deploy monitoring agents, generate real security alerts, and investigate events in a security dashboard.
