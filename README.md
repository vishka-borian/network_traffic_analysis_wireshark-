# network_traffic_analysis_wireshark-

Network Traffic Analysis and Security Monitoring Using Wireshark

*the project uses traffic captured from a personal device, no third-party systems were accessed or tested


**Overview:**
In this project network traffic is analyzed using Wireshark. The focus is on identifying used protocols, examinating connection behavior, and troubleshooting if necessary. 



**Objectives:**
- analyze DNS queries and responses
- examine TCP connection (establishment and termination)
- investigate TLS 1.2 and 1.3
- identify QUIC traffic and protocol version
- examine TCP retransmissions, duplicate acknowledgements, and out-of-order segments



**Tools:**
- Wireshark
- TCP/IP
- DNS
- TLS
- QUIC
- HTTP/3



**Key Findings:**
The analysis covered:
- 27,548 captured packets
- 322 DNS packets
- A TCP three-way handshake with a measured SYN-to-SYN-ACK interval of 75.138 ms
- TLS 1.3 negotiation using TLS_AES_256_GCM_SHA384
- 9,854 packets identified by the QUIC display filter
- TCP retransmissions, duplicate acknowledgements, and out-of-order segments

