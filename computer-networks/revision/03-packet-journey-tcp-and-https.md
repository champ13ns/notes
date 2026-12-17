# 03 — Packet Journey, TCP and HTTPS

## 1. End-to-end communication across multiple routers

Consider a client A and a remote server B.

```text
A -- Wi-Fi -- R1 -- fiber/Ethernet -- R2 -- ... -- R100 -- Ethernet -- B
```

There is no fixed number of possible Internet routes between two endpoints. Available paths depend on topology, connectivity, routing policies and current forwarding information. For a given datagram, each router selects the next hop; different packets can sometimes take different paths.

If exactly 100 routers form a simple chain between A and B, there are 101 logical/physical link connections in the simplified chain. Actual physical infrastructure may include additional switches, wireless bridges and other equipment.

**Every link uses physical transmission.** Layer 1 is not limited to end hosts.

Different links may use different media: radio signals over Wi-Fi, light signals over fiber, or electrical signals over copper.

## 2. What happens inside a router?

An ordinary IP router receives an incoming link frame, extracts the IP packet, performs a forwarding decision and encapsulates the packet for the next link.

```text
              Router
      Incoming          Outgoing
      L1 signals        L1 signals
          |                 ^
      L2 frame          L2 frame
          |                 ^
          +--> L3 routing --+
               / forwarding
```

Typical processing:

1. Receive signals and decode bits (L1).
2. Recover and validate the incoming frame (L2).
3. Extract the IP packet; examine destination IP and find its next hop (L3).
4. Decrement IPv4 TTL or IPv6 Hop Limit; update fields as needed (e.g., IPv4 header checksum).
5. Build a new link-specific frame (L2).
6. Transmit its bits as signals on the outgoing link (L1).

Ordinary forwarding does not require the router to decode the HTTP request or process the TCP connection as an endpoint. Some devices perform additional operations such as NAT, firewall inspection and proxying.

In a routed Ethernet network, source/destination MAC addresses are link-specific and change at routed hops. Source/destination IP addresses normally remain the same end-to-end, except when translation or tunneling changes the relevant headers.

A home Wi-Fi router commonly combines routing, switching, wireless access point and possibly NAT/firewall functions.

## 3. TCP handshake is not an encryption handshake

For conventional HTTPS over TCP, a new connection usually needs TCP establishment followed by TLS establishment before ordinary HTTP request data is exchanged.

An application calls a networking API to open a connection. The operating system or TCP implementation creates the SYN segment at the Transport Layer.

```text
Client A                              Server B
   | ------------ SYN ------------------> |
   | <--------- SYN + ACK ---------------- |
   | ------------ ACK ------------------> |
   |        TCP established                |
```

### Sequence-number example

Assume initial TCP sequence numbers of 100 on A and 500 on B.

| Step | Flags | Sequence | Acknowledgment |
|---|---|---:|---:|
| A -> B | SYN | 100 | — |
| B -> A | SYN, ACK | 500 | 101 |
| A -> B | ACK | 101 | 501 |

A SYN consumes one sequence-number position, even when it carries no application data. ACK indicates the next sequence number the sender of that acknowledgement expects.

The handshake synchronizes the endpoints' initial sequence numbers and establishes TCP connection state. TCP does not reserve a dedicated network circuit and does not, by itself, encrypt or authenticate the application communication.

## 4. Which layers process the SYN?

Application code can initiate the operation, but TCP itself creates connection-control segments. A normal SYN is processed by TCP, IP and the relevant link/physical layers.

```text
Sender                                 Receiver
  L4 TCP generates SYN                  L4 TCP processes SYN
        |                                      ^
  L3 IP packet                          L3 extracts TCP segment
        |                                      ^
  L2 link-layer frame                   L2 extracts IP packet
        |                                      ^
  L1 signal transmission  ==========>   L1 receives signals
```

The receiving TCP implementation produces the SYN-ACK. The higher-layer HTTP request handler does not parse the SYN or generate the TCP acknowledgement. The application can be notified when a connection is ready.

**Key insight:** The OSI model is not a rule that every transmitted message must begin at Layer 7. Each layer can generate protocol-specific control information.

Examples:

- TCP SYN: Transport Layer control segment.
- ICMP Echo Request: Network Layer control message.
- Ethernet control frame: Data Link Layer control information.

The lower layers still carry each such PDU across the network.

## 5. TLS establishes secure communication

TLS (Transport Layer Security) protects application communication over an established transport. In the typical TLS 1.3 handshake over TCP, cryptographic parameters are negotiated, shared secret material is established, server identity is authenticated using certificate validation (for a usual certificate-based handshake), and traffic keys are derived.

Simplified full TLS 1.3 handshake (illustrative, omitting details):

```text
Client                               Server
  | ---------- ClientHello -----------> |
  | <--------- ServerHello ------------ |
  | <--- EncryptedExtensions ---------- |
  | <--- Certificate, CertificateVerify |
  | <------------- Finished ----------- |
  | ------------- Finished -----------> |
  |     Protected application data     |
```

The messages after ServerHello in this typical flow are protected with handshake keys. The certificate is used to authenticate the server; the symmetric traffic keys protect subsequent communication. TLS also provides integrity protection. Client authentication is optional and depends on configuration.

TLS handshake messages are carried in transport data, even though they are not an actual HTTP request. Ordinary routers need not understand these messages.

## 6. Actual HTTPS request lifecycle

Example:

```js
const response = await axios.get("https://example.com/users");
```

Assume a fresh HTTP/1.1 or HTTP/2 connection over TCP and TLS, with no proxy or TLS termination until the intended endpoint.

1. Resolve the hostname through DNS if its address is not available in cache.
2. Open a TCP connection to the destination (usually HTTPS port 443).
3. Complete TLS handshake and authenticate the server.
4. Encode the HTTP request and protect it using TLS.
5. TCP transmits the bytes in segments.
6. IP carries the segments in packets; routers forward them hop by hop.
7. Each link encapsulates and physically transmits the appropriate frame.
8. At the receiver, TCP delivers the ordered byte stream; TLS verifies/decrypts protected data; HTTP interprets the request.
9. The server processes the request and sends a response.

Typical protocol stack:

```text
HTTP              Application protocol
TLS               Security between HTTP and transport
TCP               Transport
IP                Network / Internet
Ethernet/Wi-Fi    Link
Signals           Physical
```

If TLS terminates at a reverse proxy or load balancer, the proxy may establish a separate connection to the backend; the above example assumes no such intermediate termination.

## 7. Control information vs actual application data

| Information | Generated/processed by |
|---|---|
| TCP SYN, SYN-ACK, ACK | TCP stack |
| TLS handshake | TLS implementation |
| HTTP request/response | HTTP client/server |
| IP packet forwarding | Host IP stack and routers |
| Link frames/signals | Link-layer and physical interfaces |

A connection can involve substantial network communication before any actual HTTP request has been sent. TCP control packets can carry no application payload; TLS handshake messages themselves are data carried by TCP.

## 8. Important practical variations

- **Connection reuse:** multiple HTTP requests can share an existing TCP/TLS connection; a new handshake is not required for each request.
- **HTTP/3:** uses QUIC over UDP, integrating TLS and transport establishment differently. It does not use the TCP three-way handshake.
- **TCP Fast Open and TLS early data:** some configurations permit limited data during connection establishment or resumption. The normal fresh-connection example above does not assume those mechanisms.
- **Routing:** TCP setup does not establish a reserved end-to-end circuit. IP packet delivery remains packet-switched.

## 9. Key conclusions

1. Every physical link transmits signals, including router-to-router links.
2. Router forwarding uses the lower layers even though the router is conventionally classified as an L3 device.
3. TCP establishes transport state; TLS establishes protected communication.
4. A TCP SYN originates at L4, not L7.
5. Network control traffic can be exchanged before application requests.
6. TCP ordering and IP fragment reassembly are different mechanisms.
