# Wazuh SOC Home Lab

A small Security Operations Center (SOC) lab built with Wazuh 5.0 and Kali Linux to detect failed logins and file changes.

## Lab Setup

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| SIEM server | Wazuh 5.0.0 (Amazon Linux 2023), 192.168.56.101 |
| Endpoint | Kali Linux 2026.3 with Wazuh agent, 192.168.56.102 |
| Network | NAT and Host-only adapters |

## What I Did

1. Set up the Wazuh server and Kali Linux virtual machines.
2. Installed the Wazuh agent on Kali and enrolled it with the server.
3. Simulated failed `sudo` logins and investigated the finding.
4. Configured real-time File Integrity Monitoring (FIM) on a test folder.
5. Revoked the enrollment tokens after use.

## Detection Results

| Test | Finding | Level |
|---|---|---|
| 3 wrong `sudo` passwords | Failed authentication attempt | Low |
| New file | File created | Low |
| Edited file | File modified | Medium |
| Removed file | File deleted | Medium |

## FIM Configuration

Added inside `<syscheck>` in `/var/ossec/etc/ossec.conf` on the agent:

    <directories realtime="yes">/home/kali/wazuh-test</directories>

## Skills Practised

SIEM setup, agent deployment, log analysis, alert investigation and file integrity monitoring.

## Screenshots

### 1. Agents connected
<img width="1920" height="1080" alt="Wazuh agents active" src="https://github.com/user-attachments/assets/bd2c2f7a-9ca4-43a5-8112-92f4c9b15384" />

### 2. Failed login alert
<img width="970" height="860" alt="Failed sudo login alert" src="https://github.com/user-attachments/assets/6cd9e452-3180-4ff0-b92d-4e275c14b45e" />

### 3. File Integrity Monitoring results
<img width="1917" height="840" alt="File created, modified and deleted" src="https://github.com/user-attachments/assets/71ac2f32-83c9-457d-a65d-cc1a34d73826" />


