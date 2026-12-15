# CodeAlpha Task 1: Basic Network Sniffer

A Python network packet sniffer built using **Scapy**. It captures live
network packets and displays useful details such as IP addresses,
protocols, ports, TCP flags, packet size and payload.

## Features
- Captures live packets from the network
- Shows Source and Destination IP
- Identifies protocol (TCP / UDP / ICMP)
- Shows source and destination ports and TCP flags
- Displays packet size and payload (first 60 bytes)

## Requirements
- Python 3.x
- Scapy
- Npcap (Windows)

## Installation
```
pip install scapy
```
Install Npcap from https://npcap.com (tick "WinPcap API-compatible Mode").

## How to Run
Run the terminal / VS Code as **Administrator**:
```
python sniffer.py
```
Then open any website in your browser to generate traffic.

## Sample Output
![Output](image.png)

## Understanding the Output
- **Source / Destination IP**: where the packet comes from and where it is going
- **Protocol**: TCP, UDP or ICMP
- **Port 443**: HTTPS traffic
- **TCP Flags**: S = SYN (start connection), A = ACK, PA = PSH+ACK (data), FPA = FIN (close connection)
- **Payload `\x17\x03\x03...`**: encrypted TLS data, so the content is not readable

## What I Learned
- How data flows through a network in packets
- Structure of IP and TCP headers
- TCP flags (SYN, ACK, PSH, FIN)
- HTTPS payloads are encrypted (TLS), so content is not readable

## Disclaimer
For educational purposes only. Use only on networks you own or have
permission to monitor.