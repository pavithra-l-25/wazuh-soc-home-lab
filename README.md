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
