# 01 — Networking Fundamentals and Switching

## 1. What is a computer network?

A computer network is a collection of interconnected computing devices that communicate and share resources. A local network can operate without an Internet connection. The Internet is an interconnected system of networks.

### Components of data communication

| Component | Meaning |
|---|---|
| Sender | Entity sending data |
| Receiver | Entity receiving data |
| Message | Information being exchanged |
| Transmission medium | Physical or wireless channel carrying signals |
| Protocol | Rules governing communication |

Protocol elements: **syntax** (structure/format), **semantics** (meaning), and **timing** (when and at what rate communication takes place).

### Communication characteristics

- **Delivery:** information reaches the intended destination.
- **Accuracy:** information is delivered without undetected errors.
- **Timeliness:** information arrives within the required time.
- **Latency:** delay experienced by data.
- **Jitter:** variation in packet delay; important in real-time audio/video.
- **Bandwidth:** capacity of a channel; in networking, commonly expressed as a bit rate.
- **Throughput:** actual achieved data transfer rate.

## 2. Types of networks

| Type | Typical scope | Example |
|---|---|---|
| PAN | Personal area | Bluetooth peripherals |
| LAN | Local area | Office Ethernet network |
| WLAN | Wireless local area | Wi-Fi |
| CAN | Campus area | University campus network |
| MAN | Metropolitan area | City-scale network |
| WAN | Wide area | Interconnected branch offices |

These are descriptive categories, not fixed distance limits.

## 3. Transmission modes and media

| Mode | Direction | Example |
|---|---|---|
| Simplex | One direction | Traditional TV broadcasting |
| Half duplex | Either direction, one at a time | Walkie-talkie |
| Full duplex | Both directions simultaneously | Telephone call, full-duplex Ethernet |

A TCP connection provides bidirectional byte streams. Transmission **mode** describes directionality; transmission **medium** refers to copper, optical fiber or wireless channels.

## 4. Network topology

Physical topology describes actual connections; logical topology describes the communication arrangement.

| Topology | Structure | Advantage | Limitation |
|---|---|---|---|
| Bus | Shared backbone | Less cabling | Backbone failure affects network |
| Star | Central connecting device | Easy management and troubleshooting | Central device can be a single point of failure |
| Ring | Closed loop | Orderly access in token-based designs | A break can disrupt a basic unprotected ring |
| Full mesh | Every pair directly connected | Redundant paths | High cabling/port cost |
| Tree | Hierarchical branches | Scalable organization | Higher-level failures affect branches |
| Hybrid | Combined topologies | Flexible design | More complex management |

### Topology calculations

For n devices with one bidirectional link per directly connected pair:

- Full mesh links = n(n-1)/2.
- Full mesh ports per device = n-1.
- Star links = n, when n counts only end devices and excludes the central switch.
- A simple ring with n >= 3 devices has n links.

**Examples:** 12 fully meshed devices require 66 links. If a full mesh has 45 links, n(n-1)=90; 10 x 9 = 90, so n=10.

## 5. Network architecture

- **Client-server:** clients request services from servers (e.g., HTTP API and database server).
- **Peer-to-peer:** peers may both consume and provide resources, without requiring a dedicated central server for the peer communication itself (e.g., distributed file-sharing networks).

## 6. Circuit switching

A circuit-switched connection reserves communication resources along a path before data transfer.

Three phases:

1. Circuit setup (path and resources are allocated).
2. Data transfer through the established circuit.
3. Circuit teardown (resources are released).

```text
A ===== Switch 1 ===== Switch 2 ===== B
             Established circuit
```

**Key distinction:** Intermediate circuit switches do not have to receive and store the entire message before forwarding it. Once the circuit is established, the data stream passes continuously. The complete conversation is not recorded at each exchange.

Historical telephone networks used manual switchboards and later automatic electromechanical or digital telephone exchanges. They did not need IP routers or Wi-Fi to establish circuits.

Reserved resources do not necessarily mean individually dedicated wires. Time slots (TDM) or frequency channels (FDM) can be reserved within a shared physical medium.

**Advantages:** predictable reserved capacity; usually low queuing delay after setup.

**Limitations:** setup time and potentially wasted reserved capacity when the sender is idle.

## 7. Packet switching

Data is transmitted as smaller independently handled units called packets. Links are typically shared by multiple communications.

```text
             R2 ---- R3
            /          \
A ---- R1                 R5 ---- B
            \          /
             R4 -------
```

Packets can take different paths, experience different delays, arrive out of order, or be lost. Many packet networks use store-and-forward at packet granularity; some switching devices also support cut-through approaches.

### Datagram packet switching

- No network-layer circuit setup is required.
- Each datagram carries destination information.
- Routers forward packets using a forwarding table.
- Different packets may follow different routes.
- IP is the standard example.

### Virtual-circuit packet switching

- A logical path is established before packet transfer.
- Packets belonging to the virtual circuit normally follow that logical path.
- Network nodes maintain forwarding information associated with the circuit.
- Dedicated bandwidth is not necessarily reserved.
- Examples include X.25 and Frame Relay.

### Routing vs forwarding

**Routing** computes, discovers and maintains paths. Static routes and protocols such as RIP, OSPF and BGP can populate routing information.

**Forwarding** is the per-packet operation that chooses the next hop/outgoing interface using installed forwarding information, normally with a destination-prefix match.

A router does not usually rerun an entire path-finding algorithm for every incoming packet.

### Out-of-order arrival and recovery

TCP uses sequence numbers to order bytes and deliver an ordered byte stream to the receiving application. Lost data may be retransmitted by TCP. This is a Transport Layer function, not a Physical Layer function.

UDP does not provide built-in ordering or retransmission; an application can implement such functionality if necessary.

IP fragment reassembly, when applicable, is a separate Network Layer function.

**TCP connection-oriented communication does not imply circuit switching:** TCP can run over a connectionless packet-switched IP network without reserving a dedicated path.

## 8. Message switching

A complete message is received, stored at an intermediate node, and then forwarded to the next node.

```text
A -- entire message --> N1
                         | store complete message
                         +-- entire message --> N2
                                                | store complete message
                                                +-- entire message --> B
```

This is store-and-forward at **whole-message** granularity rather than packet granularity.

There is no mandatory reserved end-to-end circuit. Intermediate nodes need sufficient storage and may introduce significant waiting delays. Historical telegraph relay systems illustrate this principle.

## 9. Why packet switching can pipeline data

Consider a 12-unit message crossing three identical links, each transmitting one unit per second. Ignore propagation delay, setup time, overhead and queuing.

- Circuit switching: once set up, the stream can pass continuously; ideal transfer time is 12 seconds.
- Message switching: each of three links transmits the complete message before the next starts; 36 seconds.
- Packet switching: split the message into four equal 3-unit packets. Each packet takes 3 seconds per link. Pipelines allow the links to work simultaneously. Total ideal store-and-forward transfer time = (4 + 3 - 1) x 3 = 18 seconds.

These are simplified teaching assumptions, not real-world performance guarantees.

## 10. Summary comparison

| Property | Circuit switching | Datagram packet switching | Message switching |
|---|---|---|---|
| Path setup | Required | Not required | Not required |
| Reserved resources | Yes | Generally no | No mandatory reservation |
| Transfer unit | Stream | Packet | Whole message |
| Intermediate storage | Usually limited | Packet buffers | Whole-message buffers |
| Delay | More predictable after setup | Variable | Potentially high |
| Example | Traditional telephone network | IP networks | Historical telegraph relays |

**Remember:** Circuit switching reserves resources; packet switching forwards packets; message switching stores and forwards the complete message.
