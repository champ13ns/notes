# 02 — OSI and TCP/IP Models

## 1. Why use layered networking?

Communication involves data representation, application protocols, process identification, routing, framing and signal transmission. Dividing responsibilities into layers reduces complexity and enables interoperable implementations.

The OSI (Open Systems Interconnection) model is an ISO reference model, not a single protocol. Real networking stacks do not always map perfectly to its seven layers.

Conceptually, adjacent layers provide services to one another; peer layers communicate using corresponding protocols.

## 2. Overview

| Layer | Name | Main responsibility | PDU |
|---|---|---|---|
| 7 | Application | Network services used by applications | Data |
| 6 | Presentation | Representation, encoding, compression, encryption | Data |
| 5 | Session | Dialog/session management and synchronization | Data |
| 4 | Transport | Process-to-process communication | TCP segment / UDP datagram |
| 3 | Network | Logical addressing and routing | Packet / IP datagram |
| 2 | Data Link | Local-link delivery and framing | Frame |
| 1 | Physical | Transmission of bits as signals | Bits |

Mnemonic: All People Seem To Need Data Processing.

## 3. Application Layer (L7)

Application protocols define how applications exchange meaningful messages.

| Protocol | Function |
|---|---|
| HTTP | Web request/response communication |
| HTTPS | HTTP protected by TLS |
| FTP | File transfer |
| SMTP | Mail transfer |
| POP3 / IMAP | Mail retrieval and access |
| DNS | Name resolution |
| DHCP | Automatic host configuration |
| SSH | Secure remote access |
| SNMP | Network management |

A browser or Express server is an application; HTTP is an application-layer protocol.

## 4. Presentation Layer (L6)

- Data representation and translation (e.g., character encoding).
- Serialization and interpretation of structured data.
- Compression and decompression.
- Encryption and decryption.

Encryption is commonly associated with the presentation function in the OSI model. In the practical Internet stack, TLS sits above the transport protocol and below application protocols such as HTTP; it is not necessary to force it into one exact OSI layer.

## 5. Session Layer (L5)

- Establish, manage and terminate communication sessions.
- Dialog control.
- Synchronization and checkpointing where implemented.
- Support resumption/recovery when the relevant protocol provides it.

A session protocol may allow a long transfer to resume from a previously confirmed checkpoint. An HTTP authentication session/JWT or a TCP connection should not automatically be equated with the OSI Session Layer.

## 6. Transport Layer (L4)

Provides process-to-process transport between hosts. Ports help the operating system deliver traffic to the appropriate socket.

Example: one host can run HTTP on 4000, Redis on 6379, Kafka on 9092 and MongoDB on 27017 (illustrative configured ports).

Key functions, depending on protocol:

- Port addressing and multiplexing/demultiplexing.
- Segmentation and reassembly.
- Connection establishment and termination.
- Flow control, reliability, ordered delivery and congestion control (TCP).

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Interface | Ordered byte stream | Datagrams |
| Reliable delivery | Reliability mechanisms and failure reporting | No built-in guarantee |
| Retransmission | Built in | Not built in |
| Header size (minimum) | 20 bytes | 8 bytes |

TCP is not a message-delimited protocol: application protocols may need framing to recover their own message boundaries.

## 7. Network Layer (L3)

Provides IP addressing, packet forwarding and communication across interconnected networks.

- Logical addresses: IPv4 and IPv6.
- Routing and next-hop selection.
- Best-effort IP delivery.
- ICMP network control and diagnostic messages.
- IP fragmentation/reassembly where applicable.

A router forwards packets based primarily on Layer 3 information. Forwarding is distinct from route discovery and calculation.

Routing protocols and their actual encapsulation differ: OSPF is carried directly above IP, RIP uses UDP, and BGP uses TCP. All support routing functions, but they do not all occupy the same wire position.

## 8. Data Link Layer (L2)

Provides delivery across a local link, using the relevant technology's frames.

- Framing and local-link addressing.
- Error detection (e.g., Ethernet FCS).
- Media access control.
- Link-level reliability/flow control where the technology provides them.

In IEEE 802 terminology, MAC (Media Access Control) and LLC (Logical Link Control) are sublayers.

A conventional Ethernet switch forwards frames using destination MAC information. A bridge is another Layer 2 forwarding device.

## 9. Physical Layer (L1)

Moves encoded/modulated bits across a transmission medium.

- Copper: electrical signals.
- Optical fiber: light signals.
- Wireless: radio signals.

Functions include signal encoding, synchronization, electrical/optical/radio characteristics, interfaces and bit rates.

Hubs and repeaters operate primarily at Layer 1. A repeater regenerates/retransmits signals rather than performing IP routing.

Every actual link in a multi-hop network requires physical transmission, not just the first and last links.

## 10. Encapsulation and decapsulation

Encapsulation is the process of carrying a higher-layer PDU as the payload of a lower-layer protocol. Lower-layer protocols may add headers, trailers or other link-specific fields.

```text
Application:                    [Data]
Transport:         [TCP Header][Data]
Network: [IP Header][TCP Header][Data]
Link: [MAC Header][IP Header][TCP Header][Data][FCS]
Physical: encoded bits/signals on the medium
```

Receiver-side decapsulation reverses the process. TCP reconstructs the ordered byte stream; the application protocol interprets its own message format.

### Size calculation

Assume an untagged Ethernet frame carrying IPv4 and TCP without options, with 100 bytes of application data.

| Component | Bytes |
|---|---:|
| Application data | 100 |
| TCP header | 20 |
| IPv4 header | 20 |
| Ethernet header | 14 |
| Ethernet FCS | 4 |
| Total frame size | 158 |

The preamble, start-frame delimiter and interframe gap are not counted in this frame length. TLS, IP/TCP options, VLAN tags, padding or different link technologies can change the actual overhead.

**Important:** Actual network packets are generally much smaller than large application messages; segmentation and MTU constraints apply.

## 11. Addressing at each layer

| Address/identifier | Scope |
|---|---|
| Domain/URL | Application service or resource |
| Transport port | Socket/process endpoint |
| IP address | Network-layer endpoint |
| MAC address | Local link (Ethernet/Wi-Fi) |

For a remote destination, the first Ethernet frame generally targets the local router's MAC address, while the IP packet targets the remote destination IP address.

## 12. TCP/IP model

The four-layer representation is common; a five-layer teaching model also exists.

| OSI | TCP/IP (four layers) |
|---|---|
| Application, Presentation, Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link, Physical | Link / Network Access |

TCP/IP is a practical Internet protocol suite and associated layered model. Its application layer includes protocols and libraries that perform functions associated with the top three OSI layers.

## 13. Device comparison

| Device | Primary forwarding layer | Decision basis |
|---|---|---|
| Hub/repeater | L1 | Signal regeneration/repetition |
| Ethernet switch | L2 | Destination MAC |
| IP router | L3 | Destination IP and forwarding table |

Device classification refers to its main forwarding function, not the only layers it uses. Routers also require L1 and L2 to receive and transmit data. Modern multifunction devices can perform additional higher-layer processing.

## 14. Concept checklist

- Physical Layer physically transfers the bits.
- Data Link Layer provides local-link frame delivery.
- Network Layer forwards packets across different networks.
- Transport Layer provides communication between processes/sockets.
- TCP segments are ordered at Layer 4, not Layer 1.
- IP fragment reassembly is a distinct Layer 3 operation.
- An OSI PDU does not have to originate at Layer 7. Lower layers generate their own control messages.
