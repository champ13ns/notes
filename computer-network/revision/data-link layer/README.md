# Data Link Layer — Revision Notes

Study sequence through Module 4.8.5. Each module explains the underlying mechanism, includes worked examples and highlights common mistakes.

| Module | Topic |
|---|---|
| 4.1 | [Data Link Layer fundamentals](4.1-data-link-layer.md) |
| 4.2 | [Framing and stuffing](4.2-framing-and-stuffing.md) |
| 4.3 | [Error detection: parity, LRC, checksum and CRC](4.3-error-detection.md) |
| 4.4 | [Error correction: Hamming distance, Hamming code and SECDED](4.4-error-correction.md) |
| 4.5 | [Flow control: Stop-and-Wait and Sliding Window](4.5-flow-control.md) |
| 4.6 | [Error control and ARQ](4.6-error-control-arq.md) |
| 4.7 | [Medium Access Control: ALOHA and CSMA](4.7-medium-access-control.md) |
| 4.8.1–4.8.4 | [Ethernet, MAC addressing and frame structure](4.8-ethernet-and-mac-addressing.md) |
| 4.8.5 | [Ethernet minimum frame size derivation](4.8.5-ethernet-minimum-frame-size.md) |

## Quick reference

| Quantity | Formula (under the assumptions in the relevant module) |
|---|---|
| Transmission delay | Tt = L/R |
| Propagation delay | Tp = d/v |
| Guaranteed detection of s bit errors | dmin >= s + 1 |
| Guaranteed correction of t bit errors | dmin >= 2t + 1 |
| Hamming parity bits for m data bits | 2^r >= m + r + 1 |
| Stop-and-Wait utilization | 1/(1 + 2a), a = Tp/Tt |
| Sliding Window utilization | min(1, W/(1 + 2a)) |
| GBN sender window, k sequence bits | W <= 2^k - 1 |
| SR equal sender/receiver windows | W <= 2^(k-1) |
| Pure ALOHA maximum throughput | 1/(2e) ≈ 18.4% |
| Slotted ALOHA maximum throughput | 1/e ≈ 36.8% |
| Ideal CSMA/CD minimum length | L >= 2RTp |
| Untagged Ethernet MAC frame | 64–1518 bytes |

## Remaining roadmap

- [ ] Bridges, switches and MAC learning
- [ ] Collision/broadcast domains and Spanning Tree Protocol
- [ ] VLAN and IEEE 802.1Q
- [ ] Wireless LAN, IEEE 802.11 and CSMA/CA
- [ ] PPP, HDLC and LLC

The remaining modules are intentionally not marked complete.
