# Project 04: Wazuh SIEM and Incident Response

**Project type:** Cybersecurity home lab  
**Platform:** Wazuh 4.14.10, Docker, Windows 11 Pro virtual machine  
**Date:** 22 November 2026

## Overview

This project deployed a local Wazuh SIEM environment and connected a Windows 11 Pro virtual machine as a monitored endpoint. The lab focused on endpoint event collection, Wazuh Threat Hunting and basic investigation of Windows security events.

## Lab environment

- Wazuh 4.14.10: Manager, Indexer and Dashboard deployed with Docker
- Host: macOS on Apple Silicon with Docker Desktop
- Endpoint: Windows 11 Pro virtual machine hosted in UTM
- Wazuh agent: 4.14.10
- Agent name: `WIN-50T58ESPEI8`
- Agent ID: `002`
- Endpoint IP: `192.168.64.2`

## Investigations

### System time change — Rule 60132

- Windows Event ID: `4616`
- Description: System time changed
- Process recorded: `C:\Program Files\Qemu-ga\qemu-ga.exe`
- The QEMU Guest Agent service was checked and found running.
- Assessment: consistent with virtual-machine time synchronisation; not proof of malicious activity.

### Wazuh agent startup — Rule 503

- Description: Wazuh agent started
- Event message: `ossec: Agent started: 'WIN-50T58ESPEI8->any'`
- This confirmed that an agent-startup event was received from the Windows endpoint.

### Failed authentication — Rule 60122

- Windows Event ID: `4625`
- Target account: `senai`
- Status: `0xC000006D`
- Substatus: `0xC000006A`
- Logon type: `2` (interactive)
- Source address: `127.0.0.1` (loopback)
- Two closely related records were observed at `10:16:33.543` and `10:16:33.563` on 22 November 2026.

The substatus is consistent with an incorrect-password failure. The loopback address is local to the machine, not an external attacker address. The two records were only 20 milliseconds apart and are not automatically counted as two distinct attempts.

### Successful authentication — Rule 60118

- Windows Event ID: `4624`
- Target account: `senai`
- Timestamp: `10:16:33.779` on 22 November 2026

The successful-logon record followed the failed-logon records and is consistent with the controlled sign-in exercise.

## Event timeline

| Timestamp | Event | Interpretation |
|---|---|---|
| 08:57:41.754 | Rule 503 — agent started | Agent startup recorded |
| 10:16:33.543 | Rule 60122 / Event 4625 | Failed logon record for `senai` |
| 10:16:33.563 | Rule 60122 / Event 4625 | Closely related failed logon record |
| 10:16:33.779 | Rule 60118 / Event 4624 | Successful logon record for `senai` |

## Key skills demonstrated

- Local SIEM deployment and verification
- Windows endpoint agent connection and monitoring
- Wazuh Threat Hunting and event filtering
- Windows Security Event ID interpretation
- Authentication status and substatus analysis
- Event timeline construction
- Evidence-based investigation and documentation

## Findings and limitations

Wazuh successfully collected and displayed events from the Windows endpoint. The lab demonstrated investigation of agent startup, a system time change, failed authentication and successful authentication.

No confirmed malicious activity was established. The `127.0.0.1` source is a loopback address and should not be represented as an external attacker. Alert severity alone does not establish malicious behaviour. The two failed-logon records were very close together and should not be assumed to represent separate attempts without additional corroboration.

This was a small local home lab, not a production deployment or a test of automated incident response.

## Evidence

See the `Screenshots/` folder for the supporting screenshots. Redact credentials, keys, tokens and other sensitive information before publishing.

Suggested filenames:

1. `01-Wazuh-Agent-Active.png`
2. `02-Agent-Started-Rule-503.png`
3. `03-System-Time-Changed-Rule-60132.png`
4. `04-Failed-Authentication-Rule-60122.png`
5. `05-Successful-Authentication-Rule-60118.png`
6. `06-Threat-Hunting-Dashboard.png`
7. `07-Wazuh-Overview-Dashboard.png`
8. `08-Threat-Hunting-Events-List.png`

## Conclusion

This project provided practical experience using a SIEM to collect, filter and investigate Windows endpoint events. It strengthened understanding of Windows authentication logging, event correlation and evidence-based security analysis.
