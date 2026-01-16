# DNS-Packet-Analysis
The objective of this lab section is to analyze a Domain Name System (DNS) packet captured in Wireshark in order to understand how DNS name resolution works at the network and transport layers, and to interpret DNS responses in a real network environment.
# DNS Packet Analysis Lab

## Objective
The objective of this lab is to analyze a **Domain Name System (DNS) packet** captured using Wireshark. This lab demonstrates:

- How DNS name resolution works at the **network** and **transport** layers.  
- How to interpret DNS responses in a real network environment.  
- How DNS traffic can be monitored for security purposes.

---

## Environment

- **Tool Used:** Wireshark  
- **Capture Interface:** Wi-Fi  
- **Protocol Filter:** `udp.port == 53`  
- **Client IP Address:** `172.20.10.xxx` *(anonymized)*  
- **DNS Server IP Address:** `172.20.10.xxx` *(anonymized)*  

---

## Step 1: Capture DNS Traffic

1. Open Wireshark and select the **Wi-Fi interface**.  
2. Apply the display filter:  

```text
udp.port == 53
Perform a DNS lookup from the client device, e.g., ping www.google.com or open it in a browser.

Identify the DNS response packet corresponding to your query.

Screenshot Placeholder:

Step 2: Network Layer Analysis (IPv4)
Inspect the IPv4 header of the selected DNS response packet.

Field	Value
IP Version	IPv4
Source IP	172.20.10.xxx
Destination IP	172.20.10.xxx
TTL	64
Fragmentation	Not fragmented

Observations:

The packet originated from the DNS resolver and reached the client successfully.

TTL value of 64 is typical for Linux-based systems and local gateways.

Screenshot Placeholder:

Step 3: Transport Layer Analysis (UDP)
Check the UDP header to confirm source and destination ports.

Field	Value
Protocol	UDP
Source Port	53 (DNS)
Destination Port	56276 (ephemeral client port)

Observations:

DNS commonly uses UDP for fast, low-overhead queries.

The ephemeral destination port shows this packet is a response to the client query.

Screenshot Placeholder:

Step 4: Application Layer Analysis (DNS)
Review the DNS section of the packet.

Field	Value
Message Type	DNS Response
Transaction ID	0x3a20
Query Type	HTTPS (SVCB)
Queried Domain	www.google.com

DNS Answer Section
Field	Value
Record Type	A (IPv4 address)
Resolved IP	216.58.223.196

Observations:

DNS successfully resolved the domain name to an IP.

Transaction ID matches the query, confirming legitimacy.

Screenshot Placeholder:

Step 5: Payload and Visibility
The packet payload reveals the domain in plaintext: www.google.com.

Indicates traffic is unencrypted (not using DoH or DoT).

Screenshot Placeholder:

Step 6: Security Relevance
Even normal DNS responses can be monitored for cybersecurity threats:

Malicious domain resolution

DNS spoofing attempts

Command-and-control (C2) beaconing

DNS tunneling activity

Monitoring DNS is critical for SOC analysts and network security operations.

Step 7: Conclusion
The analyzed packet demonstrates successful DNS name resolution.

www.google.com was resolved to 216.58.223.196 and returned to the client.

The lab reinforces the importance of DNS traffic analysis in cybersecurity monitoring.

