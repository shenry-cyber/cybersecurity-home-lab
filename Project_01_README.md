# Project 01 – Wireshark Network Analysis

## Overview
A foundational network traffic analysis lab using Wireshark on a Windows 11 virtual machine running under UTM.

## Lab environment
- **Host:** Apple Silicon Mac
- **Virtualisation:** UTM
- **Guest:** Windows 11
- **Tool:** Wireshark 4.6.10 ARM64
- **Local IPv4 endpoint observed:** `192.168.64.2`

## Analysis results
The supplied PCAPNG file was inspected to validate the capture summary.

| Finding | Result |
|---|---|
| Total packets | 29 |
| Network layer | 28 IPv4; 1 IPv6 |
| IPv4 transport | 28 TCP packets |
| IPv6 protocol | ICMPv6 |
| TCP port 443 filter | 25 matching packets |
| TCP port 80 traffic | 2 packets |
| TCP flags observed | ACK, FIN/ACK, PSH/ACK and RST |

## Wireshark display filter
```wireshark
tcp.port == 443
```
This selects TCP packets where either the source or destination port is 443. It returned 25 packets in this capture.

## Interpretation
The capture contains TCP exchanges using ports 443 and 80. FIN/ACK packets are consistent with connection closure. A TCP RST indicates a reset, but a reset alone is not evidence of malicious activity. Retransmission indicators noted during the Wireshark review also require context.

Port numbers alone do not prove application identity or reveal the content of encrypted traffic. The capture is brief and does not establish the identity or purpose of every remote endpoint. **No confirmed malicious activity was identified from this evidence.**

## Skills demonstrated
- PCAPNG capture handling and preservation
- Wireshark navigation and display filtering
- Basic IPv4, IPv6, TCP and ICMPv6 identification
- Endpoint and port analysis
- TCP flag interpretation
- Evidence-based technical documentation

## Suggested project structure
```text
Project 01 – Wireshark Network Analysis/
├── Report.pdf
├── README.md
├── Screenshot-Guide.pdf
├── Capture/
│   └── original-capture.pcapng
└── Screenshots/
    ├── 01-wireshark-interface.png
    ├── 02-live-capture.png
    ├── 03-tcp-443-filter.png
    └── 04-packet-details.png
```

Keep the original capture unchanged. Use a copy for additional analysis. Before publishing screenshots or packet data, review them for personal information and redact sensitive material.

## Reproduce
1. Open the original PCAPNG file in Wireshark.
2. Confirm the full packet count.
3. Enter `tcp.port == 443` in the display-filter bar.
4. Confirm the filtered packet count.
5. Select representative packets and inspect the packet details pane.

## Limitations
This is a short 29-packet sample. It does not include a longer baseline, DNS correlation, endpoint process telemetry, threat-intelligence enrichment or sufficient application context to attribute every remote endpoint. Treat the results as a foundational traffic-analysis exercise, not a full incident investigation.
