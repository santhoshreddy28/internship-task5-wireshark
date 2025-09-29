# Task 5 – Wireshark Packet Capture & Analysis

## Objective
Capture live network packets on Windows using Wireshark, identify different protocols, and analyze basic traffic types.

## Tools
- Wireshark (Windows version with Npcap)

## Steps Performed
1. Installed Wireshark with Npcap on Windows.
2. Opened Wireshark and selected the active network interface (Wi-Fi).
3. Started packet capture.
4. Generated network traffic:
   - `ping google.com` → ICMP + DNS packets
   - `curl http://neverssl.com` → HTTP packets
   - Browsed websites → TCP + DNS traffic
5. Stopped capture after ~1 minute.
6. Applied filters for different protocols:
   - `dns` → Showed domain lookup packets
   - `tcp` → Showed TCP connection packets
   - `icmp` → Showed ping packets (few packets captured due to firewall)
   - `http` → Showed HTTP requests/responses (few packets captured)
7. Took screenshots for each filtered view.
8. Exported capture as `.pcap`.

## Protocols Identified
- **DNS** – Resolves domain names into IP addresses. Observed multiple query and response packets.
- **TCP** – Reliable transport protocol used for web browsing connections (SYN/ACK packets).
- **ICMP** – Ping request and reply packets. Only a few packets captured due to limited ping requests and firewall rules.
- **HTTP** – Web traffic (GET requests and server responses). Only a few packets captured because a small number of requests were made.

---

## Screenshots

### 1️⃣ DNS Packets
![DNS Filter](screenshots/dns_filter.png)

### 2️⃣ TCP Packets
![TCP Packets](screenshots/tcp_filter.png)

### 3️⃣ ICMP Packets
![ICMP Packets](screenshots/icmp_filter.png)

### 4️⃣ HTTP Packets
![HTTP Packets](screenshots/http_filter.png)

---

## Description
This task helped me understand how **network traffic is transmitted in packets**, and how different **protocols like DNS, TCP, ICMP, and HTTP** can be captured and analyzed.  
Even a few packets give insights into the type of communication occurring between my computer and the internet.  

I learned:
- How to use Wireshark on Windows.
- How to apply **filters** to analyze specific protocols.
- How to **export captures** for reporting.
- That **even small traffic generates multiple types of packets**, each serving a different purpose.

---

## Deliverables
- `task5_network_traffic.pcapng` → Packet capture file
- Screenshots → `screenshots/`
- README.md → Explanation and description
