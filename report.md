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

3.1 Overview

DNS -- translates domain names into IP addresses
DNS traffic was isolated using the Wireshark display filter: dns
A total of 322 DNS packets were identified in the capture.

3.2 DNS Queries 

3 examples:
mc.yandex.ru A (requests IPv4 address)
play.google.com HTTPS 
unidraw-prod-public.t-static.ru A (requests IPv4 address)

3.3 DNS Response Analysis

- one examinded DNS contained 8 answer records and returned NOERROR (0)
- the DNS response time was 92.330

The presence of A and HTTPS query types illustrates how DNS supports both traditional address resolution and newer mechanisms used by modern web services.


## 4. TCP Connection Analysis

4.1 TCP Three-Way Handshake

TCP establishes reliable connections between devices using a three-way handshake.

One TCP connection was examined between the local device (172.20.10.2) and a remote endpoint (141.8.134.78) over destination port 443.

packet 5948 - SYN - 10.657566s
packet 5966 - SYN, ACK - 10.732704s
packet 5967 - ACK - 10.732912s


4.2 Connection Response Time 

The interval between the initial SYN packet and the corresponding SYN-ACK packet: 10.732704 - 10.657566 = 0.075138 seconds

The measured interval was therefore 75.138 ms.

This represents the time between sending the connection request and receiving the SYN-ACK response. It includes network delay and remote endpoint processing time.


4.3 Interpretation

The capture shows a successful TCP three-way handshake for the examined connection.

The measured SYN-to-SYN-ACK interval provides an indication of how quickly the remote endpoint responded to the connection request.

*This is a measurement from one observed connection and should not be treated as a general measurement of network latency.


## 5. TLS 1.3 Analysis

5.1 Overview

Transport Layer Security is used to secure communication between applications over a network. During the analysis, TLS traffic was examined using Wireshark to identify the handshake process, supported protocol versions, and negotiated cipher suite.


5.2 Client Hello

- The Client Hello message was observed in packet 5972.
- The client initiated the TLS handshake with the remote endpoint 141.8.134.78.
- The Server Name Indication (SNI) field contained: mc.yandex.ru
- The client advertised support for TLS 1.2 and TLS 1.3 through the Supported Versions extension.
- The Client Hello also contained 16 cipher suites, indicating the cryptographic options offered by the client.


5.3 Server Hello

The Server Hello message was observed in packet 5983.

Wireshark displayed TLS 1.2 in the legacy Version field. However, the Supported Versions extension indicated that TLS 1.3 had been negotiated.

The selected cipher suite was: TLS_AES_256_GCM_SHA384. This cipher suite is used by TLS 1.3 and combines AES-256-GCM authenticated encryption with SHA-384 for the associated hash operations.

The legacy Version field is retained for compatibility. Therefore, its TLS 1.2 value does not mean that the connection actually negotiated TLS 1.2.


5.4 Encrypted Handshake Messages

Following the Server Hello, subsequent handshake messages were encrypted.

As a result, Wireshark did not display the Certificate message in the ordinary packet view.

The display filter tls.handshake.type == 11 returned 0 packets in this capture.

This does not mean that the server failed to send a certificate. In TLS 1.3, the Certificate message is normally encrypted after the Server Hello.


5.5 Interpretation

The examined connection successfully negotiated TLS 1.3.

The analysis demonstrated the importance of examining multiple handshake fields rather than relying exclusively on the legacy Version field.

It also illustrated how TLS 1.3 protects handshake information by encrypting messages exchanged after the Server Hello.


## 6. QUIC Traffic Analysis

6.1 Overview

QUIC is a modern transport protocol that operates over UDP. It provides features such as secure connections, reduced connection-establishment latency, and support for multiple independent streams.

QUIC is commonly used by HTTP/3.


6.2 Identifying QUIC Traffic

The Wireshark display filter "quic" identified 9,854 packets in the capture.

Further inspection showed that 835 packets contained QUIC long-header information.

The QUIC version field was examined, and Version 1 was identified in the observed packets.


6.3 UDP Communication

One examined UDP packet showed the following:

Source IP: 83.224.69.225
Source port: 52111
Destination port: 443

UDP port 443 is commonly used by QUIC traffic.


6.4 HTTP/3 Observation

The display filter "http3" returned 0 packets in the capture.

Therefore, although QUIC traffic was identified, HTTP/3 application-layer traffic could not be independently confirmed through this filter.


6.5 Interpretation

The capture contained a substantial amount of QUIC traffic, demonstrating the presence of modern UDP-based communication.

The observation of QUIC Version 1 provides evidence of the protocol version used by the examined traffic.

This analysis also highlights the distinction between identifying a transport protocol and identifying the application-layer protocol carried over it.


## 7. TCP Performance Analysis

7.1 Overview

Wireshark provides several TCP analysis indicators that help identify potential communication issues, including retransmissions, duplicate acknowledgements, and out-of-order segments.

These indicators were examined to understand the behaviour of TCP connections during the capture.


7.2 Retransmissions

The display filter "tcp.analysis.retransmission" identified 75 packets.

TCP retransmissions occur when previously transmitted data is sent again. They may happen when acknowledgements are delayed or lost, or when network conditions affect packet delivery. The presence itself does not automatically indicate a serious network problem or a security incident.


7.3 Duplicate Acknowledgements

The display filter "tcp.analysis.duplicate_ack" identified 158 packets.

Duplicate acknowledgements occur when a receiver repeatedly acknowledges the last successfully received data while indicating that a later segment may be missing. They can be associated with packet loss or packet reordering, but their presence alone does not establish the cause.


7.4 Out-of-Order Segments

The display filter "tcp.analysis.out_of_order" identified 9 packets.

Out-of-order segments occur when TCP packets arrive in a different sequence from the order in which they were transmitted. This may happen because packets take different network paths or experience different delays. TCP uses sequence numbers to allow the receiving device to reassemble the data in the correct order.


7.5 Interpretation

The capture contained retransmissions, duplicate acknowledgements, and out-of-order segments.

These indicators provide useful information about TCP communication behaviour and can help analysts identify connections that may require further investigation.

However, the observed counts alone are insufficient to establish the severity or root cause of any network performance issue.


## 8. Security Observations

8.1 Encrypted Network Communication

The capture showed TLS 1.3 and QUIC traffic. The use of modern encrypted protocols helps protect data confidentiality and integrity during transmission.

However, encryption also limits the visibility of application-layer information during packet inspection. Without appropriate decryption keys, an analyst may be unable to inspect the contents of encrypted communications.


8.2 DNS Monitoring

DNS queries provide useful information about the domains contacted by a device.

Monitoring DNS traffic can help security analysts identify unusual domain-resolution patterns, unexpected destinations, or potentially suspicious requests.

In this capture, several DNS queries were observed, including requests to Google and Yandex-related domains. Their presence alone does not indicate malicious activity.


8.3 TCP Connection Behaviour

The analysis identified TCP retransmissions, duplicate acknowledgements, out-of-order segments, and connection reset packets. These events can be useful indicators during network troubleshooting and security investigations. However, none of these observations independently establishes malicious activity.


8.4 Security Monitoring Perspective

From a security monitoring perspective, this project demonstrates several useful areas of network visibility: 

- DNS monitoring: observing domain-resolution activity
- Encrypted traffic analysis: identifying TLS versions and connection characteristics
- Protocol monitoring: distinguishing TCP and UDP-based communication
- Network performance monitoring: identifying retransmissions and unusual packet behaviour
- Connection analysis: examining connection establishment and termination


## 9. Limitations

Limited capture duration: The analysis represents approximately three minutes of network activity and may not reflect all communication patterns of the device.

Encrypted traffic: Most application-layer data was encrypted, limiting the visibility of the actual content exchanged.

Limited context: The investigation did not include firewall logs, endpoint security logs, or external threat intelligence.

No active security testing: The project focused on passive traffic analysis and did not involve penetration testing or interaction with third-party systems.

Protocol identification: Although QUIC traffic was identified, HTTP/3 application-layer traffic could not be independently confirmed.


## 10. Conclusion

This project provided practical experience in network traffic analysis using Wireshark.

The investigation covered DNS resolution, TCP connection establishment, TLS 1.3 negotiation, QUIC traffic identification, and TCP performance indicators.

Through the analysis, I developed a better understanding of how network protocols operate, how encrypted communication can be examined, and how packet-level observations can support cybersecurity monitoring.

The project also highlighted the importance of interpreting network indicators in context rather than treating individual anomalies as evidence of malicious activity.

Overall, this work strengthened my practical knowledge of networking and introduced me to techniques relevant to Security Operations Centre (SOC) analysis.
