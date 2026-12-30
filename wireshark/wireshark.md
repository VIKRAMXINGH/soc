import pypandoc

markdown = r"""# Wireshark – Complete Notes (Beginner to SOC Analyst)

**Topics:** Wireshark, Packet Analysis, PCAP, Display Filters, Capture Filters, Network Protocols, SOC Investigation  
**Level:** Beginner to Advanced

---

## 1. What is Wireshark?

Wireshark is an open-source network protocol analyzer used to capture, inspect, and analyze network traffic. It helps network administrators and SOC analysts investigate communication between devices.

### Main uses
- Capture live network traffic.
- Analyze TCP, UDP, HTTP, HTTPS, DNS, DHCP, ARP, and other protocols.
- Investigate suspicious IP addresses and ports.
- Troubleshoot network connectivity.
- Analyze PCAP files.
- Identify unusual network behavior.
- Investigate possible data leakage and malware communication.

## 2. Wireshark Interface

| Section | Description |
|---|---|
| Menu Bar | Contains File, Edit, View, Capture, Analyze, Statistics, and other menus |
| Toolbar | Quick access to common actions |
| Interface List | Displays available network interfaces |
| Display Filter Bar | Filters captured packets |
| Packet List | Displays captured packets |
| Packet Details | Shows protocol fields of the selected packet |
| Packet Bytes | Shows raw packet data in hexadecimal and ASCII |

### Important menus

| Menu | Purpose |
|---|---|
| File | Open, save, and export capture files |
| Edit | Find packets and configure preferences |
| View | Customize packet display |
| Capture | Start, stop, and configure captures |
| Analyze | Follow streams and configure protocol analysis |
| Statistics | Protocol hierarchy, conversations, endpoints, and more |

## 3. Wireshark File Formats

| Extension | Description |
|---|---|
| `.pcap` | Packet capture file format |
| `.pcapng` | PCAP Next Generation; common Wireshark capture format |
| `.cap` | Generic packet capture extension; actual format depends on the source |
| `.dump` | Generic dump file; not necessarily a packet capture |
| `.csv` | Exported tabular data |
| `.txt` | Exported packet details or text |
| `.json` | Structured exported data, depending on export method |

**Important:** PCAP and PCAPNG store packet capture data. CSV, TXT, and JSON files may contain exported or summarized information. A file extension alone does not guarantee the file's actual format.

## 4. Starting and Saving a Capture

1. Open Wireshark.
2. Select the active network interface, such as Wi-Fi or Ethernet.
3. Double-click the interface or click Start.
4. Generate network traffic.
5. Click Stop.
6. Save the capture using **File → Save As**.

### Capture options

| Option | Description |
|---|---|
| Interface | Selects the network adapter |
| Capture Filter | Limits which packets are captured |
| Promiscuous Mode | Requests packets beyond those addressed to the adapter, where supported |
| Monitor Mode | Enables wireless monitor capture, where supported |
| Stop Capture | Stops packet capture |

**Note:** Promiscuous mode does not automatically expose all traffic on a switched network. Wireless monitor mode also depends on adapter and driver support.

## 5. Capture Filters vs Display Filters

| Feature | Capture Filter | Display Filter |
|---|---|---|
| When applied | Before or during capture | After packets are captured |
| Purpose | Controls which packets are recorded | Controls which recorded packets are displayed |
| Syntax | BPF syntax | Wireshark display-filter syntax |
| Can recover excluded packets? | No | Yes, if they were captured |
| Example | `tcp port 80` | `tcp.port == 80` |

### Capture filter examples

| Filter | Description |
|---|---|
| `host 192.168.1.10` | Capture traffic to or from an IP |
| `src host 192.168.1.10` | Capture traffic from a source IP |
| `dst host 192.168.1.10` | Capture traffic to a destination IP |
| `net 192.168.1.0/24` | Capture traffic involving a network |
| `tcp` | Capture TCP packets |
| `udp` | Capture UDP packets |
| `icmp` | Capture ICMP packets |
| `port 80` | Capture traffic using port 80 |
| `tcp port 443` | Capture TCP traffic using port 443 |
| `udp port 53` | Capture UDP traffic using port 53 |
| `portrange 1-1024` | Capture traffic using ports 1–1024 |
| `not arp` | Exclude ARP packets |
| `tcp and port 80` | Capture TCP traffic on port 80 |

### Display filter examples

| Filter | Description |
|---|---|
| `ip` | Show IPv4 packets |
| `ipv6` | Show IPv6 packets |
| `tcp` | Show TCP packets |
| `udp` | Show UDP packets |
| `icmp` | Show ICMP packets |
| `dns` | Show DNS packets |
| `http` | Show dissected HTTP packets |
| `tls` | Show TLS packets |
| `arp` | Show ARP packets |
| `dhcp` | Show DHCP packets |
| `tcp.port == 80` | Show TCP packets using port 80 |
| `udp.port == 53` | Show UDP packets using port 53 |
| `ip.addr == 192.168.1.10` | Show packets involving an IP |
| `ip.src == 192.168.1.10` | Show packets from a source IP |
| `ip.dst == 192.168.1.10` | Show packets to a destination IP |
| `tcp.len > 1000` | Show TCP segments with payload length above 1000 bytes |
| `frame.len > 1000` | Show frames larger than 1000 bytes |

## 6. Display Filter Operators

| Operator | Description | Example |
|---|---|---|
| `==` | Equal to | `tcp.port == 443` |
| `!=` | Not equal to | `tcp.port != 80` |
| `>` | Greater than | `frame.len > 1000` |
| `<` | Less than | `frame.len < 100` |
| `>=` | Greater than or equal | `tcp.port >= 1024` |
| `<=` | Less than or equal | `frame.len <= 1500` |
| `&&` | Logical AND | `tcp && ip` |
| `||` | Logical OR | `dns || http` |
| `!` | Logical NOT | `!arp` |
| `contains` | Searches for a byte/string sequence | `http contains "login"` |
| `matches` | Regular-expression matching | `http.host matches "example"` |
| `in` | Matches a value in a set | `tcp.port in {80 443}` |

### Combining filters

```wireshark
ip.addr == 192.168.1.10 && tcp
```
Shows TCP traffic involving the specified IP.

```wireshark
dns || http
```
Shows DNS or HTTP packets.

```wireshark
tcp.port == 80 || tcp.port == 443
```
Shows TCP traffic using ports 80 or 443.

```wireshark
ip.src == 192.168.1.10 && tcp.dstport == 443
```
Shows TCP traffic from the specified source IP to destination port 443.

## 7. IP Address Filters

| Filter | Description |
|---|---|
| `ip` | IPv4 traffic |
| `ipv6` | IPv6 traffic |
| `ip.addr == 10.10.20.200` | Traffic involving a particular IP |
| `ip.src == 10.10.20.200` | Source IP |
| `ip.dst == 10.10.20.200` | Destination IP |
| `ip.src == 192.168.1.10 && ip.dst == 192.168.1.20` | Traffic between two specified IPs |
| `ip.ttl < 10` | IPv4 packets with TTL below 10 |
| `ip.flags.mf == 1` | IPv4 packets with More Fragments flag set |
| `ip.frag_offset > 0` | Non-initial IPv4 fragments |

## 8. TCP Filters and Flags

TCP (Transmission Control Protocol) is a connection-oriented transport protocol.

### TCP filters

| Filter | Description |
|---|---|
| `tcp` | All TCP packets |
| `tcp.port == 80` | TCP port 80 |
| `tcp.port == 443` | TCP port 443 |
| `tcp.srcport == 443` | Source port 443 |
| `tcp.dstport == 443` | Destination port 443 |
| `tcp.flags.syn == 1` | TCP SYN packets |
| `tcp.flags.ack == 1` | TCP ACK packets |
| `tcp.flags.fin == 1` | TCP FIN packets |
| `tcp.flags.reset == 1` | TCP RST packets |
| `tcp.analysis.retransmission` | TCP retransmissions |
| `tcp.analysis.duplicate_ack` | Duplicate ACK analysis |
| `tcp.analysis.lost_segment` | Packets identified as lost segments |
| `tcp.len > 0` | TCP packets containing payload |

### TCP flags

| Flag | Meaning | Purpose |
|---|---|---|
| SYN | Synchronize | Starts a TCP connection |
| ACK | Acknowledgment | Acknowledges received data |
| FIN | Finish | Gracefully closes a connection |
| RST | Reset | Resets a connection |
| PSH | Push | Requests delivery of buffered data to the application |
| URG | Urgent | Indicates urgent data |

### TCP three-way handshake

1. **SYN** – Client requests a connection.
2. **SYN-ACK** – Server acknowledges and responds.
3. **ACK** – Client acknowledges the response.

Useful filters:

```wireshark
tcp.flags.syn == 1
```
Shows SYN packets.

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```
Shows initial SYN packets, useful for investigating connection attempts.

```wireshark
tcp.flags.reset == 1
```
Shows TCP reset packets.

```wireshark
tcp.analysis.retransmission
```
Shows packets Wireshark identifies as retransmissions.

## 9. UDP Filters

UDP (User Datagram Protocol) is a connectionless transport protocol.

| Filter | Description |
|---|---|
| `udp` | All UDP packets |
| `udp.port == 53` | UDP port 53 |
| `udp.srcport == 53` | Source port 53 |
| `udp.dstport == 53` | Destination port 53 |
| `udp.port == 67 || udp.port == 68` | DHCP traffic |
| `udp.port == 123` | NTP traffic |
| `udp.length > 1000` | UDP datagrams with length above 1000 bytes |

## 10. HTTP Filters

HTTP (Hypertext Transfer Protocol) is an application-layer protocol commonly used for web communication.

### HTTP methods

| Method | Description |
|---|---|
| GET | Requests a resource |
| POST | Sends data to a server |
| PUT | Creates or replaces a resource |
| PATCH | Partially updates a resource |
| DELETE | Deletes a resource |
| HEAD | Requests headers without the response body |
| OPTIONS | Requests supported communication options |

### HTTP display filters

| Filter | Description |
|---|---|
| `http` | Dissected HTTP packets |
| `http.request` | HTTP requests |
| `http.response` | HTTP responses |
| `http.request.method == "GET"` | GET requests |
| `http.request.method == "POST"` | POST requests |
| `http.request.method == "PUT"` | PUT requests |
| `http.request.method == "DELETE"` | DELETE requests |
| `http.host` | HTTP host field |
| `http.request.uri` | HTTP request URI |
| `http.user_agent` | User-Agent header |
| `http.response.code == 200` | HTTP 200 responses |
| `http.response.code == 301` | HTTP 301 redirects |
| `http.response.code == 302` | HTTP 302 redirects |
| `http.response.code == 303` | HTTP 303 redirects |
| `http.response.code == 403` | HTTP Forbidden responses |
| `http.response.code == 404` | HTTP Not Found responses |
| `http.response.code >= 500` | HTTP server error responses |
| `http.request.uri contains "login"` | Requests with login in URI |

### HTTP login investigation

```wireshark
http
```
Displays dissected HTTP packets.

```wireshark
ip.addr == 10.10.20.200
```
Displays packets involving the target IP.

```wireshark
http.request.method == "POST"
```
Displays HTTP POST requests.

```wireshark
http.request.uri contains "login"
```
Finds requests whose URI contains `login`.

```wireshark
http.response.code == 303
```
Finds HTTP 303 responses.

```wireshark
http.request.method == "POST" && http.request.uri contains "login"
```
Finds login-related POST requests.

**Important:** A `303 See Other` response may indicate a redirect after a login submission, but it does not independently prove authentication succeeded. Check the complete request/response sequence, redirect destination, cookies, session behavior, and application context.

### Follow HTTP Stream

1. Select an HTTP packet.
2. Right-click the packet.
3. Select **Follow → HTTP Stream**.
4. Inspect the client request and server response.

This can reveal HTTP headers, request parameters, and unencrypted application data. HTTPS application data remains encrypted unless valid decryption secrets are available.

## 11. HTTPS and TLS Filters

HTTPS protects HTTP communication using TLS encryption.

| Filter | Description |
|---|---|
| `tls` | TLS traffic |
| `tls.handshake` | TLS handshake packets |
| `tls.handshake.type == 1` | Client Hello |
| `tls.handshake.type == 2` | Server Hello |
| `tls.handshake.type == 11` | Certificate message |
| `tls.record.content_type == 22` | TLS handshake records |
| `tls.record.content_type == 23` | TLS application data records |

### TLS handshake overview

1. Client Hello.
2. Server Hello.
3. Certificate and key agreement, depending on TLS version and cipher suite.
4. Handshake completion.
5. Encrypted application data.

**Note:** TLS 1.2 and TLS 1.3 handshakes differ. TLS 1.3 encrypts more handshake messages than TLS 1.2. A packet capture does not normally reveal HTTPS passwords or page contents without suitable decryption secrets.

## 12. DNS Filters

DNS (Domain Name System) translates domain names into IP addresses.

| Filter | Description |
|---|---|
| `dns` | All DNS packets |
| `dns.flags.response == 0` | DNS queries |
| `dns.flags.response == 1` | DNS responses |
| `dns.qry.name` | DNS query name |
| `dns.qry.name == "example.com"` | Query for a specific domain |
| `dns.flags.rcode == 0` | Successful DNS response |
| `dns.flags.rcode == 3` | NXDOMAIN response |
| `dns.count.answers > 0` | DNS packets with answers |
| `udp.port == 53` | UDP DNS traffic |
| `tcp.port == 53` | TCP DNS traffic |

### DNS investigation examples

```wireshark
dns.flags.response == 0
```
Shows DNS queries.

```wireshark
dns.flags.response == 1
```
Shows DNS responses.

```wireshark
dns.qry.name contains "suspicious"
```
Searches query names containing the specified text.

```wireshark
dns.flags.rcode == 3
```
Shows NXDOMAIN responses.

**SOC tip:** High-volume DNS requests, unusual domain patterns, and repeated NXDOMAIN responses may deserve investigation. They are not proof of malicious activity on their own.

## 13. DHCP Filters

DHCP (Dynamic Host Configuration Protocol) assigns IP configuration to clients.

| Filter | Description |
|---|---|
| `dhcp` | DHCP packets |
| `bootp` | BOOTP/DHCP packets in applicable Wireshark versions |
| `udp.port == 67` | DHCP server port |
| `udp.port == 68` | DHCP client port |

### DHCP DORA process

1. Discover – Client searches for a DHCP server.
2. Offer – Server offers an IP address.
3. Request – Client requests the offered address.
4. Acknowledgment – Server confirms the lease.

## 14. ARP Filters

ARP (Address Resolution Protocol) maps IPv4 addresses to MAC addresses on a local network.

| Filter | Description |
|---|---|
| `arp` | All ARP packets |
| `arp.opcode == 1` | ARP requests |
| `arp.opcode == 2` | ARP replies |
| `arp.src.proto_ipv4 == 192.168.1.10` | ARP packets from a particular sender IP |
| `arp.dst.proto_ipv4 == 192.168.1.1` | ARP packets targeting a particular protocol address |

**SOC investigation:** Look for unexpected changes in IP-to-MAC mappings, repeated unsolicited ARP replies, or multiple devices claiming the same IP. Validate against the network environment before concluding ARP spoofing.

## 15. ICMP Filters

ICMP (Internet Control Message Protocol) is used for network diagnostics and error reporting.

| Filter | Description |
|---|---|
| `icmp` | IPv4 ICMP traffic |
| `icmpv6` | IPv6 ICMP traffic |
| `icmp.type == 8` | Echo Request |
| `icmp.type == 0` | Echo Reply |
| `icmp.type == 3` | Destination Unreachable |
| `icmp.type == 11` | Time Exceeded |

## 16. FTP Filters

FTP (File Transfer Protocol) is used for file transfer.

| Filter | Description |
|---|---|
| `ftp` | FTP control traffic |
| `ftp.request.command == "USER"` | FTP username command |
| `ftp.request.command == "PASS"` | FTP password command |
| `ftp.request.command == "RETR"` | File download request |
| `ftp.request.command == "STOR"` | File upload request |
| `tcp.port == 21` | FTP control connection |
| `tcp.port == 20` | Traditional FTP data port |

**Security note:** Traditional FTP does not encrypt credentials or data. Prefer secure alternatives such as SFTP or FTPS.

## 17. SMB and Kerberos

### SMB filters

SMB (Server Message Block) is used for network file sharing.

| Filter | Description |
|---|---|
| `smb` | SMB traffic |
| `smb2` | SMB2/SMB3 traffic |
| `tcp.port == 445` | SMB over TCP |
| `smb2.cmd == 5` | SMB2 Create command |
| `smb2.cmd == 8` | SMB2 Read command |
| `smb2.cmd == 9` | SMB2 Write command |

### Kerberos filters

Kerberos is a network authentication protocol commonly used in Active Directory environments.

| Filter | Description |
|---|---|
| `kerberos` | Kerberos traffic |
| `tcp.port == 88` | TCP Kerberos |
| `udp.port == 88` | UDP Kerberos |
| `kerberos.msg_type == 10` | AS-REQ |
| `kerberos.msg_type == 11` | AS-REP |
| `kerberos.msg_type == 12` | TGS-REQ |
| `kerberos.msg_type == 13` | TGS-REP |

**SOC tip:** Unusual Kerberos request patterns, service ticket activity, and authentication failures can be investigated alongside domain controller logs.

## 18. Follow Stream – TCP, UDP, and HTTP

Follow Stream reconstructs application conversations from captured packets.

| Option | Description |
|---|---|
| Follow TCP Stream | Reconstructs TCP conversation |
| Follow UDP Stream | Reconstructs UDP conversation |
| Follow HTTP Stream | Reconstructs HTTP conversation |
| Follow TLS Stream | Inspects TLS stream records; application content remains encrypted without decryption |

### How to use

1. Select a relevant packet.
2. Right-click.
3. Select **Follow**.
4. Choose the stream type.
5. Review the conversation.

```wireshark
tcp.stream eq 0
```
Displays packets belonging to TCP stream number 0.

```wireshark
udp.stream eq 0
```
Displays packets belonging to UDP stream number 0.

Stream numbers are capture-specific. Use the number shown in your own packet details.

## 19. Wireshark Statistics

| Feature | Description |
|---|---|
| Protocol Hierarchy | Shows protocol distribution in the capture |
| Conversations | Shows communication between endpoints |
| Endpoints | Lists network endpoints |
| I/O Graphs | Visualizes packet or byte rates over time |
| Flow Graph | Shows communication sequence |
| Expert Information | Highlights possible network or protocol issues |
| Packet Lengths | Displays packet size distribution |
| DNS Statistics | Summarizes DNS activity |
| HTTP Statistics | Summarizes HTTP requests and responses |

### Menu paths

- `Statistics → Protocol Hierarchy`
- `Statistics → Conversations`
- `Statistics → Endpoints`
- `Statistics → I/O Graphs`
- `Analyze → Expert Information`

## 20. Export Objects

Wireshark can reconstruct and export supported objects from certain protocols.

**Menu path:** `File → Export Objects`

| Export option | Description |
|---|---|
| HTTP | Extracts supported HTTP objects |
| SMB | Extracts supported SMB objects |
| TFTP | Extracts supported TFTP objects |
| IMF | Extracts supported Internet Message Format objects |

**Important:** Exporting files from a PCAP can expose malware or sensitive data. Do not execute extracted files. Analyze them in a controlled environment.

## 21. Security Investigation – Common Attack Patterns

These filters help identify suspicious traffic during authorized network investigations. A filter is an investigation starting point, not proof of an attack.

### A. Brute-force investigation

Possible indicators:
- Repeated authentication attempts.
- Many failed login responses.
- Repeated connections from the same source.
- Attempts against multiple accounts.

Useful filters:

```wireshark
http.request.method == "POST"
```

```wireshark
http.request.uri contains "login"
```

```wireshark
ip.src == 192.168.1.50 && http.request.method == "POST"
```

For SSH:

```wireshark
tcp.port == 22
```

For RDP:

```wireshark
tcp.port == 3389
```

**Investigation:** Check source IP, timestamps, frequency, response behavior, and authentication logs. Encrypted SSH/RDP traffic does not expose passwords in a normal packet capture.

### B. Port scanning investigation

Possible indicators:
- One source connecting to many destination ports.
- Repeated SYN packets.
- Multiple connection attempts with no completed handshake.

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

```wireshark
tcp.flags.reset == 1
```

```wireshark
tcp.analysis.retransmission
```

Review `Statistics → Conversations` and group traffic by source and destination.

### C. SYN flood investigation

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Look for:
- Unusually high SYN packet volume.
- Many incomplete connection attempts.
- Unusual source IP distribution.
- Traffic spikes over a short period.

A high SYN count alone does not prove a SYN flood. Compare it with normal traffic patterns and server-side evidence.

### D. DDoS investigation

Useful filters:

```wireshark
tcp
```

```wireshark
udp
```

```wireshark
icmp
```

```wireshark
http.request
```

Use `Statistics → I/O Graphs` to investigate traffic spikes and `Statistics → Conversations` to identify dominant sources and destinations.

### E. Suspicious DNS investigation

```wireshark
dns
```

```wireshark
dns.flags.rcode == 3
```

```wireshark
dns.qry.name
```

Investigate:
- Unusual domain names.
- High DNS query volume.
- Repeated failed domain lookups.
- Unusual query lengths and patterns.
- Unexpected DNS servers.

### F. Possible data exfiltration

```wireshark
tcp.len > 1000
```

```wireshark
frame.len > 1400
```

```wireshark
dns
```

Investigate:
- Unusual outbound traffic volume.
- Unexpected destinations.
- Large uploads.
- Repeated transfers.
- Unusual DNS patterns.

Large packets or outbound traffic alone do not establish data exfiltration.

### G. Possible Command and Control (C2)

```wireshark
dns
```

```wireshark
tls
```

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Look for:
- Repeated periodic connections.
- Unusual external IP addresses.
- Unexpected domains.
- Unusual ports.
- Similar-sized repeated network communications.

Correlate network indicators with endpoint process information and threat intelligence.

## 22. HTTP Login Investigation – Practical Example

Suppose a lab capture contains the following information:

| Field | Example |
|---|---|
| Target IP | `10.10.20.200` |
| Login URI | `/login` |
| HTTP method | POST |
| Response code | 303 |

### Step 1: Find HTTP traffic

```wireshark
http
```

### Step 2: Filter the target IP

```wireshark
ip.addr == 10.10.20.200
```

### Step 3: Find POST requests

```wireshark
http.request.method == "POST"
```

### Step 4: Find login requests

```wireshark
http.request.uri contains "login"
```

### Step 5: Find HTTP 303 responses

```wireshark
http.response.code == 303
```

### Step 6: Combine request filters

```wireshark
ip.addr == 10.10.20.200 &&
http.request.method == "POST" &&
http.request.uri contains "login"
```

### Step 7: Follow HTTP Stream

Right-click the relevant packet → **Follow → HTTP Stream**.

Check:
- Request method.
- Login URI.
- HTTP response code.
- Redirect location.
- Session cookies.
- Application response.

**SOC Analyst takeaway:** A 303 redirect can occur after a successful login, but it can also occur in other application workflows. Confirm the outcome using the complete HTTP conversation and application-side evidence.

## 23. PCAP Analysis Workflow

When you receive a PCAP file from a SOC alert or incident investigation, follow this process:

1. Open the PCAP in Wireshark.
2. Check the capture start and end times.
3. Open Protocol Hierarchy.
4. Identify the main source and destination IPs.
5. Review Conversations and Endpoints.
6. Filter DNS, TCP, UDP, HTTP, and TLS traffic.
7. Investigate suspicious connections.
8. Follow relevant streams.
9. Check Expert Information.
10. Record findings and supporting packet details.

### Useful PCAP filters

```wireshark
dns || http || tls
```

```wireshark
tcp.analysis.flags
```

```wireshark
ip.addr == 10.10.20.200
```

```wireshark
tcp.stream eq 0
```

## 24. TShark Command-Line Tools

TShark is Wireshark's command-line packet analyzer. It is useful for automation and PCAP investigations.

| Command | Description |
|---|---|
| `tshark -v` | Displays version |
| `tshark -D` | Lists capture interfaces |
| `tshark -i 1` | Captures on interface 1 |
| `tshark -r file.pcap` | Reads a capture file |
| `tshark -r file.pcap -q` | Reads capture without packet-by-packet output |
| `tshark -r file.pcap -Y "dns"` | Displays DNS packets |
| `tshark -r file.pcap -Y "http"` | Displays HTTP packets |
| `tshark -r file.pcap -Y "tcp"` | Displays TCP packets |
| `tshark -r file.pcap -T fields -e ip.src -e ip.dst` | Extracts source and destination IP fields |
| `tshark -r file.pcap -Y "tcp.port == 443"` | Filters TCP port 443 |
| `tshark -r file.pcap -Y "tcp" -w output.pcapng` | Writes matching packets to a capture file |

### Practical examples

Read a PCAP:

```bash
tshark -r capture.pcap
```

Filter DNS packets:

```bash
tshark -r capture.pcap -Y "dns"
```

Filter failed DNS responses:

```bash
tshark -r capture.pcap -Y "dns.flags.rcode == 3"
```

Extract source and destination IPs:

```bash
tshark -r capture.pcap -T fields -e ip.src -e ip.dst
```

Extract HTTP requests:

```bash
tshark -r capture.pcap -Y "http.request"
```

Save filtered TCP packets:

```bash
tshark -r capture.pcap -Y "tcp" -w tcp_traffic.pcapng
```

## 25. Quick Revision – Important Wireshark Filters

| Category | Filter |
|---|---|
| All IPv4 | `ip` |
| All IPv6 | `ipv6` |
| TCP | `tcp` |
| UDP | `udp` |
| DNS | `dns` |
| HTTP | `http` |
| HTTPS/TLS | `tls` |
| ARP | `arp` |
| ICMP | `icmp` |
| DHCP | `dhcp` |
| FTP | `ftp` |
| SMB | `smb || smb2` |
| Kerberos | `kerberos` |
| Specific IP | `ip.addr == 192.168.1.10` |
| Source IP | `ip.src == 192.168.1.10` |
| Destination IP | `ip.dst == 192.168.1.10` |
| Port 80 | `tcp.port == 80` |
| Port 443 | `tcp.port == 443` |
| Port 53 | `udp.port == 53` |
| Initial SYN | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| TCP Reset | `tcp.flags.reset == 1` |
| Retransmission | `tcp.analysis.retransmission` |
| HTTP POST | `http.request.method == "POST"` |
| HTTP GET | `http.request.method == "GET"` |
| HTTP 200 | `http.response.code == 200` |
| HTTP 403 | `http.response.code == 403` |
| HTTP 404 | `http.response.code == 404` |
| HTTP 500+ | `http.response.code >= 500` |
| DNS queries | `dns.flags.response == 0` |
| DNS responses | `dns.flags.response == 1` |
| DNS NXDOMAIN | `dns.flags.rcode == 3` |
| Large TCP payload | `tcp.len > 1000` |
| Large frame | `frame.len > 1400` |

## 26. Common Wireshark Interview Questions

**Q1. What is Wireshark?**  
Wireshark is an open-source network protocol analyzer used to capture and inspect network packets.

**Q2. What is a PCAP file?**  
A PCAP file stores captured network packets for later analysis.

**Q3. What is the difference between capture and display filters?**  
Capture filters decide which packets are recorded. Display filters decide which recorded packets are shown.

**Q4. What is the difference between TCP and UDP?**  
TCP is connection-oriented and provides reliable, ordered delivery. UDP is connectionless and does not guarantee delivery or ordering.

**Q5. What is Follow TCP Stream?**  
It reconstructs a TCP conversation so an analyst can inspect communication between endpoints.

**Q6. What is a TCP three-way handshake?**  
It is the connection-establishment process involving SYN, SYN-ACK, and ACK.

**Q7. What is DNS?**  
DNS translates domain names into IP addresses and can also provide other resource records.

**Q8. What is ARP spoofing?**  
ARP spoofing involves sending forged ARP messages to manipulate IP-to-MAC mappings on a local network.

**Q9. What is a retransmission?**  
A retransmission occurs when TCP resends data, commonly because an acknowledgment was not received within the expected time.

**Q10. What is Protocol Hierarchy?**  
It displays the protocols found in a capture and summarizes their packet or byte distribution.

**Q11. How do you investigate a suspicious IP?**  
Filter with `ip.addr == x.x.x.x`, review conversations, identify ports and protocols, inspect streams, and correlate with endpoint and security logs.

**Q12. Can Wireshark show HTTPS passwords?**  
Normally no. HTTPS encrypts application data. Decryption requires appropriate session secrets or other valid decryption access.

**Q13. What is the difference between PCAP and PCAPNG?**  
Both store packet captures. PCAPNG supports additional metadata and multiple interface information, while classic PCAP has a simpler structure.

**Q14. How do you identify a possible port scan?**  
Look for a source making connection attempts to many destination ports or hosts, then correlate SYN, RST, and connection behavior.

**Q15. What is Expert Information?**  
It highlights potential packet and protocol issues, such as retransmissions, malformed packets, and other noteworthy conditions.

## 27. SOC Analyst Wireshark Investigation Checklist

### Initial Investigation
- [ ] Open the PCAP file.
- [ ] Identify capture time range.
- [ ] Review Protocol Hierarchy.
- [ ] Identify source and destination IPs.
- [ ] Review Conversations and Endpoints.
- [ ] Identify unusual ports and protocols.

### Network Investigation
- [ ] Review TCP connections.
- [ ] Check SYN and RST traffic.
- [ ] Investigate retransmissions.
- [ ] Review DNS queries and responses.
- [ ] Inspect HTTP requests and responses.
- [ ] Review TLS handshake information.
- [ ] Check ARP behavior.

### Security Investigation
- [ ] Look for unusual login activity.
- [ ] Check repeated authentication attempts.
- [ ] Investigate possible port scans.
- [ ] Review unusual outbound connections.
- [ ] Investigate suspicious DNS domains.
- [ ] Check possible data exfiltration.
- [ ] Look for potential C2 traffic.

### Evidence Collection
- [ ] Record source IP.
- [ ] Record destination IP.
- [ ] Record source and destination ports.
- [ ] Record timestamps.
- [ ] Record protocol.
- [ ] Record relevant packet numbers.
- [ ] Save relevant filtered PCAP.
- [ ] Document investigation findings.

### Final Assessment
- [ ] Correlate with endpoint logs.
- [ ] Correlate with SIEM alerts.
- [ ] Validate indicators.
- [ ] Document false-positive possibilities.
- [ ] Escalate when necessary.

## 28. Recommended Learning Order

| Stage | Topics | Priority |
|---|---|---|
| Beginner | Interface, packets, PCAP, basic filters | High |
| Networking | TCP, UDP, DNS, DHCP, ARP, ICMP | High |
| Traffic Analysis | Handshake, flags, streams, HTTP/TLS | High |
| Security | Brute force, scans, suspicious DNS, DDoS | High |
| Advanced | Export Objects, TShark, complex PCAP analysis | Medium |
| SOC | IOC identification, evidence collection, reporting | High |

**Practice recommendation:** Start with `ip.addr`, `tcp`, `dns`, `http`, `tcp.flags.syn`, `http.request.method`, `http.response.code`, and `tcp.stream`. Practice them on authorized lab traffic and sample PCAP files.

**Keep Learning, Keep Practicing, and Stay Ethical.**
"""

output_path = "/mnt/data/Wireshark_Complete_Notes.md"
pypandoc.convert_text(markdown, "md", format="md", outputfile=output_path, extra_args=["--standalone"])
print(f"Created: {output_path}")
