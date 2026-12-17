#  Report

## 1. Introduction
The objective of this project was to conduct a practical analysis of network traffic using Wireshark, focusing on DNS resolution, TCP connections, encrypted communication protocols, and network performance indicators.

The traffic was captured from a personal device during normal network activity. The investigation focused on understanding observed communication patterns rather than actively testing or attacking external systems.

## 2. Methodology

2.1 Tools

Wireshark: Network protocol analyser used to capture, filter, and inspect network packets.
macOS: Operating system on the device used for traffic capture.

2.2 Traffic Collection

Network traffic was captured through the device's Wi-Fi network interface (en0) during approximately three minutes of normal activity.
The capture contained approximately 27,548 packets.

2.3 Analysis Approach

The investigation was divided into the following stages:
- DNS query and response inspection
- TCP three-way handshake analysis
- TLS handshake and cipher suite inspection
- QUIC traffic identification
- TCP retransmission, duplicate acknowledgement, and out-of-order packet analysis
- IPv4 endpoint examination

## 3. DNS Traffic Analysis

## 4. TCP Connection Analysis

## 5. TLS 1.3 Analysis

## 6. QUIC Traffic Analysis

## 7. TCP Performance Analysis

## 8. Security Observations

## 9. Limitations

## 10. Conclusion
