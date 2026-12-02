# CYB-001 | Network Traffic & Security Analysis

Independent educational project by Talha Habib. Capture date: 2 December 2026.

## Overview
Passive observation of traffic on a Windows laptop using Wireshark 4.6.10. The study examines protocol distribution, conversations, encryption, TCP diagnostic flags and traffic patterns.

## Results

| Metric | Value |
|---|---:|
| Captured packets | 89,873 |
| Elapsed capture span | 49 min 47 sec |
| Captured bytes | 72,409,137 (72.41 MB) |
| Average packets/sec | 30.1 |
| TCP packets | 69,882 |
| UDP packets | 16,762 |
| QUIC packets | 11,453 |
| TCP conversations | 936 |
| UDP conversations | 848 |

## Documentation
- [Full project report](CYB-001_Network_Traffic_Analysis_Report.pdf)
- [Protocol counts](protocol_statistics.csv)

## Scope and limitations
This is a single observational capture. An extended interval without visible traffic limits interpretation of the elapsed duration. Protocol categories overlap. Diagnostic flags do not establish a cyberattack. The report is based on screenshots; exact retransmission and reset counts are not asserted. No raw capture or private network identifiers are intentionally included in this public package.

## References
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [TCP filter reference](https://www.wireshark.org/docs/dfref/t/tcp.html)
