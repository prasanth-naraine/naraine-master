
# OSI 7-Layer Model – CCNA + Developer

Each layer includes:
- Layer Name
- Layer Number
- CCNA Protocols / Technologies
- Developer Protocols / Technologies
- Why We Use It
- Real-World Example

---

## 1. OSI Model Overview
| Application | 7 | 


---

## 2. Detailed Protocols and Technologies

### Layer 7 – Application Layer

Provides network services that applications use to communicate.

| Protocol | Why Do We Use It? | Real-World Example |
|---|---|---|
| HTTP | Transfers web resources. | Loading a website. |
| HTTPS | Secures HTTP communication. | Online banking. |
| DNS | Converts domain names into IP addresses. | google.com → IP address. |
| DHCP | Automatically assigns IP configurations. | Laptop receives an IP after connecting to Wi-Fi. |
| FTP | Transfers files between systems. | Uploading files to a server. |
| TFTP | Provides simple file transfer without authentication. | Transferring router configuration files. |
| SSH | Provides secure remote administration. | Managing a Cisco router remotely. |
| Telnet | Provides unencrypted remote terminal access. | Accessing a legacy network device. |
| SMTP | Sends emails. | Sending an email through Gmail. |
| IMAP | Synchronizes emails with a mail server. | Accessing emails across multiple devices. |
| POP3 | Downloads emails from a mail server. | Downloading emails to a mail client. |
| SNMP | Monitors and manages network devices. | Monitoring switch status. |
| NTP | Synchronizes system clocks. | Synchronizing router time. |
| WebSockets | Enables two-way real-time communication. | Live chat application. |
| LDAP | Accesses directory services. | Active Directory authentication lookup. |

### Layer 6 – Presentation Layer

Handles data formatting, encryption, decryption and compression.

| Protocol / Technology | Why Do We Use It? | Real-World Example |
|---|---|---|
| TLS | Encrypts communication and provides integrity. | HTTPS encryption. |
| SSL | Older encryption protocol; deprecated. | Legacy secure connections. |
| JSON | Represents structured application data. | REST API response. |
| XML | Represents structured data using tags. | XML configuration or API response. |
| JPEG | Compresses images using lossy compression. | Website photographs. |
| PNG | Supports lossless image compression and transparency. | Website logos. |
| UTF-8 | Encodes text characters. | Displaying multilingual website content. |
| MIME | Identifies content types and supports multimedia email content. | Sending an email attachment. |

### Layer 5 – Session Layer

Establishes, manages and terminates communication sessions.

| Protocol / Technology | Why Do We Use It? | Real-World Example |
|---|---|---|
| NetBIOS | Provides naming and session services. | Legacy Windows network communication. |
| RPC | Allows remote execution of procedures. | Application communicating with a remote service. |
| OAuth 2.0 | Enables delegated authorization. | Login using Google. |
| JWT | Carries signed claims between parties. | API authentication token. |
| Session Tokens | Maintains user session identity. | Staying logged in after authentication. |
| SIP | Establishes and manages communication sessions. | VoIP calls. |

### Layer 4 – Transport Layer

Provides end-to-end data delivery, segmentation, reliability and port-based communication.

| Protocol | Why Do We Use It? | Real-World Example |
|---|---|---|
| TCP | Provides reliable, ordered data delivery. | Downloading a file. |
| UDP | Provides fast, low-overhead transmission. | Online gaming and voice calls. |
| SCTP | Supports reliable multi-stream communication. | Telecom signaling. |
| QUIC | Provides secure, multiplexed transport over UDP. | HTTP/3 communication. |

Important concepts:
- Port Numbers – Identify specific applications or services.
- Three-Way Handshake – Establishes TCP connections using SYN, SYN-ACK and ACK.
- Flow Control – Prevents a sender from overwhelming a receiver.
- Error Recovery – Retransmits lost TCP segments.
- Segmentation – Divides application data into smaller transport units.

### Layer 3 – Network Layer

Handles logical addressing and routing packets between different networks.

| Protocol / Technology | Why Do We Use It? | Real-World Example |
|---|---|---|
| IPv4 | Provides 32-bit logical addressing. | 192.168.1.10 |
| IPv6 | Provides 128-bit logical addressing. | 2001:db8::1 |
| ICMP | Reports network errors and supports diagnostics. | Ping command. |
| IGMP | Manages IPv4 multicast group membership. | IPTV multicast. |
| IPsec | Provides IP-level authentication and encryption. | Site-to-site VPN. |
| OSPF | Calculates routes using link-state information. | Enterprise router routing. |
| EIGRP | Provides dynamic routing. | Cisco enterprise networks. |
| RIP | Selects routes using hop count. | Small legacy networks. |
| BGP | Exchanges routing information between autonomous systems. | Internet routing. |
| GRE | Encapsulates packets inside another IP packet. | GRE tunneling. |

Important concepts:
- IP Address – Logical address used to identify a device.
- Subnet Mask – Identifies network and host portions.
- Router – Forwards packets between networks.
- Routing Table – Stores destination networks and next-hop information.
- TTL – Limits packet lifetime to prevent endless routing loops.

### Layer 2 – Data Link Layer

Handles local network delivery, MAC addressing, framing and error detection.

| Protocol / Technology | Why Do We Use It? | Real-World Example |
|---|---|---|
| Ethernet (802.3) | Defines wired LAN communication and framing. | PC communicating with a switch. |
| VLAN (802.1Q) | Separates a LAN into logical broadcast domains. | Separating HR and IT networks. |
| STP (802.1D) | Prevents Layer 2 switching loops. | Redundant switch connections. |
| RSTP (802.1w) | Provides faster spanning-tree convergence. | Faster recovery after link failure. |
| PPP | Provides point-to-point communication. | Serial WAN connections. |
| HDLC | Provides framing over synchronous serial links. | Router serial communication. |
| LACP (802.1AX) | Combines multiple physical links into one logical link. | Switch link aggregation. |
| LLDP | Discovers directly connected network devices. | Identifying neighboring switches. |
| CDP | Discovers directly connected Cisco devices. | Cisco switch neighbor discovery. |
| ARP | Resolves IPv4 addresses into MAC addresses. | Finding the MAC address of a local gateway. |
| Wi-Fi MAC (802.11) | Manages wireless network access at the MAC layer. | Laptop connecting to an access point. |

Important concepts:
- MAC Address – Identifies a network interface on a local link.
- Frame – Data unit transmitted at Layer 2.
- Switch – Forwards frames using MAC addresses.
- Bridge – Connects and filters Layer 2 segments.
- NIC – Provides network connectivity.

### Layer 1 – Physical Layer

Transmits raw binary bits (0s and 1s) through physical media or wireless signals.

| Technology / Device | Why Do We Use It? | Real-World Example |
|---|---|---|
| USB | Transfers data through a physical interface. | Connecting a keyboard. |
| Bluetooth | Provides short-range wireless communication. | Connecting wireless headphones. |
| Wi-Fi PHY (802.11) | Transmits wireless signals using radio frequencies. | Laptop connecting over Wi-Fi. |
| Cat5e Cable | Carries Ethernet signals through copper wires. | Connecting a PC to a switch. |
| Cat6 Cable | Supports higher-performance Ethernet connections. | Office LAN cabling. |
| Fiber Optic Cable (FOC) | Transmits data using light signals. | Connecting two buildings. |
| Coaxial Cable | Carries electrical signals through shielded copper. | Cable internet connection. |
| RJ45 | Provides a common Ethernet cable connector. | Connecting an Ethernet cable to a PC. |
| Hub | Repeats incoming bits to all connected ports. | Legacy Ethernet networks. |
| Repeater | Regenerates signals to extend transmission distance. | Extending a physical network link. |
| Modem | Converts signals for transmission over a communication medium. | Broadband internet connection. |
| SFP / SFP+ | Provides a pluggable network transceiver interface. | Fiber connection on a switch. |
| Patch Panel | Organizes and terminates network cables. | Data center cable management. |

---

## 3. Important CCNA Port Numbers

| Protocol | Port | Purpose |
|---|---:|---|
| FTP | 20, 21 | File transfer |
| SSH | 22 | Secure remote access |
| Telnet | 23 | Unencrypted remote access |
| SMTP | 25 | Email sending |
| DNS | 53 | Name resolution |
| DHCP | 67, 68 | Automatic IP assignment |
| TFTP | 69 | Simple file transfer |
| HTTP | 80 | Web communication |
| POP3 | 110 | Email retrieval |
| NTP | 123 | Time synchronization |
| IMAP | 143 | Email synchronization |
| SNMP | 161, 162 | Network monitoring |
| LDAP | 389 | Directory services |
| HTTPS | 443 | Secure web communication |
| SMB | 445 | File and printer sharing |
| SMTPS | 465 | SMTP over implicit TLS |
| SMTP Submission | 587 | Email submission |
| LDAPS | 636 | Secure LDAP |
| FTPS | 989, 990 | FTP over implicit TLS |
| IMAPS | 993 | Secure IMAP |
| POP3S | 995 | Secure POP3 |

---

## 4. Important Differences – CCNA + Developer

| Concepts | Difference |
|---|---|
| DNS vs DHCP | DNS resolves domain names into IP addresses; DHCP assigns IP configurations to devices. |
| TCP vs UDP | TCP prioritizes reliable delivery; UDP prioritizes low-overhead transmission. |
| IP vs MAC | IP identifies a device logically across networks; MAC identifies an interface on a local link. |
| Switch vs Router | Switch primarily forwards frames using MAC addresses; router forwards packets using IP addresses. |
| HTTP vs HTTPS | HTTPS protects HTTP communication using TLS. |
| OAuth vs JWT | OAuth is an authorization framework; JWT is a token format. |
| SSL vs TLS | TLS is the modern replacement for deprecated SSL. |
| JSON vs HTTP | JSON is a data format; HTTP is a communication protocol. |
| FTP vs SFTP | FTP transfers files without built-in encryption; SFTP transfers files securely over SSH. |
| Hub vs Switch | Hub repeats signals to all ports; switch forwards frames based on MAC addresses. |

---

## 5. What to Focus On?

### CCNA – Networking Focus
- Layer 1: Ethernet cables, Fiber, Hubs, Repeaters.
- Layer 2: MAC, VLAN, STP, RSTP, Ethernet, ARP.
- Layer 3: IPv4, IPv6, Subnetting, ICMP, OSPF, EIGRP, BGP, RIP.
- Layer 4: TCP, UDP, Port Numbers.
- Layer 7: DHCP, DNS, SSH, Telnet, SNMP, NTP.

### Developer – Software Development Focus
- Layer 7: HTTP, HTTPS, REST APIs, DNS, SMTP, WebSockets.
- Layer 6: JSON, XML, TLS, UTF-8, MIME.
- Layer 5: OAuth 2.0, JWT, Session Tokens, RPC.
- Layer 4: TCP, UDP, QUIC.
- Layer 3: IP, ICMP, IPsec.

---

## 6. OSI Memory Trick

**All People Seem To Need Data Processing**

1. Application
2. Presentation
3. Session
4. Transport
5. Network
6. Data Link
7. Physical

Remember: OSI is a conceptual reference model. Some protocols and technologies span multiple layers or do not map perfectly to a single layer.

**Important technical notes:**
- ARP operates between Layers 2 and 3.
- TLS is commonly associated with Layer 6, but in practical networking it sits between application protocols and transport.
- OAuth and JWT are application-level technologies, not strictly Session Layer protocols.
- Wi-Fi includes both Physical and Data Link functionality.
- QUIC operates over UDP and integrates transport and security functionality.
