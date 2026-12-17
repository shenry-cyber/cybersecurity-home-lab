# Project 03 — Windows Event Investigation

## Overview
This personal cybersecurity home-lab exercise used Windows Event Viewer to examine Security logon events and compare a failed authentication event with a successful one on a Windows 11 ARM64 virtual machine.

## Environment
- **Operating system:** Windows 11 ARM64
- **Virtualisation:** UTM
- **Tools:** Windows Event Viewer and Windows Security log
- **Date of exercise:** 20 November 2026

## Objectives
- Locate Windows Security log events.
- Interpret Event ID 4624 (successful logon) and Event ID 4625 (failed logon).
- Review logon type, failure codes, process and network fields.
- Correlate events using timestamps.
- Document findings without over-interpreting isolated events.

## Event ID 4625 — Failed logon

| Field | Observed value |
|---|---|
| Event time | 20 November 2026, 12:34:22 |
| Logon Type | 2 — Interactive |
| Failure Reason | Unknown user name or bad password |
| Status | `0xC000006D` |
| SubStatus | `0xC000006A` |
| Caller Process Name | `C:\Windows\System32\svchost.exe` |
| Workstation Name | `WIN-50T58ESPEI8` |
| Source Network Address | `127.0.0.1` |
| Source Port | `0` |
| Logon Process | `User32` |
| Authentication Package | `Negotiate` |
| Key Length | `0` |

The General view also displayed `WIN-50T58ESPEI8$` in the Subject Account Name field. This is recorded as displayed and should not be confused with the target account without checking the full event fields.

## Event ID 4624 — Successful logon

| Field | Observed value |
|---|---|
| Event time | 20 November 2026, 12:34:27 |
| Account Name | Lab account (redact in public copies) |
| Account Domain | `WIN-50T58ESPEI8` |
| Logon Type | 2 — Interactive |
| Process Name | `C:\Windows\System32\svchost.exe` |
| Source Network Address | `127.0.0.1` |
| Authentication Package | `Negotiate` |
| Key Length | `0` |

## Timeline correlation

| Time | Event | Observation |
|---|---|---|
| 12:34:22 | 4625 — Failed logon | Interactive logon failed; status and substatus recorded |
| 12:34:27 | 4624 — Successful logon | Interactive logon succeeded for the lab account |

The events occurred five seconds apart. Their timing is consistent with the controlled incorrect-password test followed by a successful sign-in. A single failed logon does not establish malicious activity.

## Analyst interpretation
The failed event recorded Status `0xC000006D` and SubStatus `0xC000006A`, consistent with credentials not being accepted because the password was incorrect. The source address `127.0.0.1` is the loopback address, a local host reference; it is not an external attacker address. The process field `svchost.exe` identifies a Windows Service Host process, but its presence alone does not identify the hosted service or indicate malicious behaviour.

## Skills practised
- Windows Security log navigation
- Authentication event investigation
- Event ID 4624 and 4625 interpretation
- Reading status and substatus codes
- Reviewing process and network context
- Correlating timestamps into an event timeline
- Writing cautious, evidence-based conclusions

## Evidence
The `Screenshots/` folder contains:
1. Event ID 4625 — General view and failure information.
2. Event ID 4625 — XML view with structured event fields.
3. Event ID 4624 — General view and successful logon details.
4. Windows Security log overview.

## Conclusion
This personal home-lab exercise provided practical experience investigating Windows authentication events and correlating failed and successful logons. The findings are limited to events observed in this lab and do not represent professional SOC experience.

## Limitations
This was a small controlled exercise on one virtual machine, not a full incident-response investigation or enterprise SOC investigation. The report documents selected event records. The five-second timing is consistent with the controlled test sequence but does not independently prove causation.

## Suggested folder structure
```text
Project 03 – Windows Event Investigation/
├── Report.pdf
├── README.md
└── Screenshots/
    ├── Failed-Logon-Event-4625-General.png
    ├── Failed-Logon-Event-4625-XML.png
    ├── Successful-Logon-Event-4624.png
    └── Security-Log-Overview.png
```

Before publishing, redact usernames, computer names and other identifying details. Keep private originals separately.
