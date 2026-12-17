# Project 02 — Windows Security Monitoring with Sysmon

## Overview
This project involved installing and verifying Microsoft Sysinternals Sysmon on a Windows 11 ARM64 virtual machine and investigating process activity through the Sysmon Operational log in Windows Event Viewer.

The controlled exercise used Notepad to examine process creation (Event ID 1) and process termination (Event ID 5).

## Environment
- **Operating system:** Windows 11 ARM64
- **Virtualisation:** UTM on an Apple Silicon Mac
- **Monitoring tool:** Microsoft Sysinternals Sysmon (Sysmon64a)
- **Log analysis:** Windows Event Viewer
- **Command-line tool:** Windows PowerShell
- **Log:** Microsoft-Windows-Sysmon/Operational

## Objectives
- Install and verify the Sysmon service.
- Navigate the Sysmon Operational event log.
- Investigate Event ID 1 — Process Create.
- Review Event ID 5 — Process Terminate.
- Identify process paths and parent-child relationships.
- Examine user context, integrity level and timestamps.
- Capture evidence and document findings.

## Lab setup and verification
The ARM64 Sysmon executable, `Sysmon64a.exe`, was run from an elevated PowerShell session with:

```powershell
.\Sysmon64a.exe -i
```

The service was checked using:

```powershell
Get-Service Sysmon64a
```

The supplied PowerShell screenshot shows the service status as **Running**.

## Practical investigation

### Event ID 1 — Process Create
Notepad was deliberately launched from the Windows desktop/Start menu. Its Sysmon process-creation event was located and examined in the General and XML views.

| Field | Finding |
|---|---|
| Process | `Notepad.exe` |
| Parent process | `C:\Windows\explorer.exe` |
| Parent command line | `C:\WINDOWS\Explorer.EXE` |
| User | Lab Windows user (redacted in public report) |
| Integrity level | High |
| Event time | 20 November 2026, 10:03:18 as displayed in Event Viewer |
| Event ID | 1 — Process Create |

The Notepad executable was located within the WindowsApps application directory. The parent-child relationship was consistent with Notepad being launched through the Windows desktop interface.

### Event ID 5 — Process Terminate
Notepad was deliberately closed during the exercise. The Sysmon Operational event list screenshot shows Event ID 5 records. The detailed properties of a selected Event ID 5 record were not captured, so this README does not attribute a specific process identifier or timestamp to a termination event.

## Key learning outcomes
- Understanding Windows process-creation telemetry.
- Learning how process-termination events fit into endpoint monitoring.
- Identifying parent and child processes.
- Interpreting Sysmon event fields.
- Understanding Windows integrity levels.
- Using timestamps to support event timelines.
- Distinguishing normal lab activity from behaviour requiring further investigation.

## Evidence
The `Screenshots/` folder contains:
1. Sysmon Operational log overview.
2. Event ID 1 — Notepad process creation, General view.
3. Event ID 1 — Notepad process creation, XML view.
4. PowerShell service verification showing Sysmon64a running.

## Conclusion
This exercise provided practical experience with Windows endpoint monitoring and process investigation. It demonstrated how Sysmon process telemetry can help an analyst understand process activity and establish context during a security investigation. The Notepad activity was deliberately generated as part of the lab; no claim of malicious activity or host compromise is made.

**Project type:** Personal cybersecurity home-lab exercise.

## Limitations
This was a small, controlled exercise on one lab virtual machine, not a full incident-response investigation or enterprise SOC deployment. Event ID 1 was examined in detail. Event ID 5 was included in the practical exercise, but a detailed selected-event screenshot was not retained. The earlier `softlandingtask.exe` entry was not investigated, so no assessment is made about that process. Sysmon event coverage depends on configuration; this project does not claim that all event types or network connections were logged.

## Suggested folder structure
```text
Project 02 – Windows Security Monitoring with Sysmon/
├── Report.pdf
├── README.md
└── Screenshots/
    ├── Sysmon-Operational-Log.png
    ├── Sysmon-EventID1-Notepad-General.png
    ├── Sysmon-EventID1-Notepad-XML.png
    └── Sysmon-Service-Running.png
```

Before publishing screenshots, review and redact personal account names, machine identifiers and any other unnecessary host details. Keep private originals separately.
