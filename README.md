NETWORKING BASICS FOR CYBER SECURITY

1. Objective
The objective of this task is to understand basic networking concepts and analyze network traffic using Wireshark. This helps in learning how data flows in a network and how it is useful in cyber security.

2. Tool Description (Wireshark)
Wireshark is a network packet analyzer used to capture and examine network traffic in real time. It helps in understanding protocols, detecting security issues, and analyzing communication between devices.

3. Basic Networking Concepts
IP Address
An IP address is a unique address assigned to each device on a network. It helps identify devices and route data correctly.
MAC Address
A MAC address is a hardware address assigned to a network interface. It is used for communication within a local network.
DNS
DNS converts human-readable website names into IP addresses so computers can communicate.
TCP
TCP is a reliable protocol that ensures data is sent and received correctly using a connection-based method.
UDP
UDP is a fast protocol that sends data without establishing a connection. It does not guarantee delivery.



4. Capturing Network Traffic
Wireshark was installed and run on a Windows system. The active network interface was selected and live network traffic was captured while browsing a website.
Observation:
Multiple network packets were captured in real time showing different protocols.

5. Packet Filtering
Filters were used to analyze specific types of traffic.
•	dns filter was used to view DNS queries
•	tcp filter was used to observe TCP connections
•	http filter was used to identify plain-text traffic
Observation:
Filtering helps focus on specific protocols and reduces unnecessary data.

6. TCP Three-Way Handshake
The TCP three-way handshake was observed using TCP filters.
Steps:
1.	SYN – Client requests connection
2.	SYN-ACK – Server accepts request
3.	ACK – Client confirms connection
Observation:
TCP establishes a reliable connection before data transfer.

7. Plain-Text vs Encrypted Traffic
HTTP traffic can be read in plain text, while HTTPS traffic is encrypted and unreadable in Wireshark.
Observation:
Most modern websites use encrypted HTTPS for security.


8. DNS Query Analysis
DNS packets were captured and analyzed.
Observation:
DNS packets show which website name is requested and the IP address returned by the DNS server.

9. Saving Packet Capture
The captured network traffic was saved in .pcapng format for future analysis.

10. Security Observations
•	Network traffic can be monitored using Wireshark
•	DNS queries can reveal accessed websites
•	Encrypted traffic protects sensitive data
•	Packet filtering simplifies analysis

11. Conclusion
This task helped in understanding basic networking concepts and analyzing live network traffic using Wireshark. These skills are important in cyber security for monitoring, analysis, and threat detection.
