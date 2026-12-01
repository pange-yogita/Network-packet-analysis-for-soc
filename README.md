Network Packet Analysis for SOC Monitoring

Project Overview

This project focuses on Network Packet Analysis for Security Operations Center (SOC) Monitoring.

It connects packet-level visibility, network logs, and endpoint telemetry into an evidence-based investigation workflow.

Objectives

- Review existing packet and endpoint evidence.
- Inspect network traffic using packet analysis tools.
- Document visible protocols, timestamps, and IP addresses.
- Review Zeek network connection logs.
- Analyse Sysmon endpoint events.
- Compare records using matching fields.
- Document findings, limitations, and SOC relevance.

Tools Used

- tcpdump
- Wireshark
- TShark
- Zeek
- Sysmon

Project Files

File| Description
"NPA-SOC_PoC.xlsx"| Proof of Concept and project evidence
"Capstone NPA SOC PPT.pptx"| Project presentation
"sysmon-events.csv"| Sysmon endpoint event data

Scope

The project uses existing saved packet captures, screenshots, Zeek logs, and Sysmon event evidence.

The analysis focuses on evidence review and cross-tool comparison. No unsupported malicious activity or unverified correlation is claimed.

Key Findings

- ICMP Echo Request/Reply traffic was observed.
- Zeek logs contain ICMP, DNS, NTP, and TCP/SSL activity.
- Sysmon Event ID 3 records a TCP network connection.
- Cross-tool correlation remains unverified where matching fields are insufficient.

Conclusion

This project demonstrates an evidence-based approach to network traffic analysis and SOC monitoring by combining packet analysis, network logs, and endpoint telemetry.

The findings distinguish observed activity from confirmed correlation and highlight the importance of accurate evidence documentation.
