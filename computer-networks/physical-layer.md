# Physical Layer

## 1. Role of the Physical Layer

The Physical Layer is Layer 1 of the OSI model. It is responsible for transmitting raw bits through a physical medium.

Main responsibilities:

- Representation of bits as electrical, optical, or radio signals
- Bit synchronization
- Data rate specification
- Physical topology and interfaces
- Transmission mode
- Activation and deactivation of the physical connection

The Physical Layer does not understand frames, MAC addresses, IP addresses, or application data.

---

## 2. Analog and Digital Signals

### Analog signal

An analog signal varies continuously with time.

Important properties:

- Amplitude: signal strength
- Frequency: cycles completed per second, measured in hertz
- Phase: position of the waveform relative to time

### Digital signal

A digital signal uses discrete levels to represent information, commonly two levels representing 0 and 1.

### Period and frequency

```text
Frequency = 1 / Period
Period = 1 / Frequency
```

If the frequency is 1 kHz:

```text
Period = 1 / 1000 second = 1 ms
```

---

## 3. Transmission Media

Transmission media are divided into guided and unguided media.

### Guided media

Signals travel through a physical path.

#### Twisted-pair cable

- Two insulated copper wires twisted together
- Twisting reduces electromagnetic interference and crosstalk
- UTP has no additional metallic shielding
- STP includes shielding
- Commonly used in Ethernet and telephone networks

#### Coaxial cable

- Central conductor surrounded by insulation and shielding
- Better resistance to interference than ordinary twisted pair
- Used in cable television and broadband systems

#### Optical fibre

- Transmits data using light
- High bandwidth
- Low attenuation over long distances
- Immune to electromagnetic interference
- Difficult to tap compared with copper media

Types:

- Single-mode fibre: long distance, narrow core
- Multimode fibre: shorter distance, wider core

### Unguided media

Signals propagate through air or space.

- Radio waves
- Microwaves
- Infrared
- Satellite communication

---

## 4. Bit Rate, Baud Rate, Bandwidth and Throughput

### Bit rate

Number of bits transmitted per second.

Unit: bps

### Baud rate

Number of signal units or symbols transmitted per second.

Unit: baud

```text
Bit rate = Baud rate × Bits per symbol
Bits per symbol = log₂(Number of signal levels)
```

Example:

A system operates at 2400 baud using 16 signal levels.

```text
Bits per symbol = log₂(16) = 4
Bit rate = 2400 × 4 = 9600 bps
```

### Bandwidth

In the Physical Layer, bandwidth usually means the range of frequencies a channel can carry.

```text
Bandwidth = Highest frequency − Lowest frequency
```

Unit: Hz

In common networking usage, bandwidth may informally refer to the maximum link capacity in bps. Always check the context.

### Throughput

The actual rate of successfully delivered data.

Throughput is normally lower than the theoretical link capacity because of:

- Protocol overhead
- Congestion
- Retransmissions
- Processing delay
- Noise and errors

### Goodput

Useful application data delivered per second, excluding headers and retransmitted data.

---

## 5. Delay in a Network

### Transmission delay

Time required to place all packet bits onto the link.

```text
Transmission delay = Packet size in bits / Transmission rate
```

Example:

A 1500-byte packet is transmitted on a 6 Mbps link.

```text
Packet size = 1500 × 8 = 12000 bits
Transmission delay = 12000 / 6,000,000
                   = 0.002 s
                   = 2 ms
```

Transmission delay depends on packet size and link rate. It does not depend on physical distance.

### Propagation delay

Time required for a signal to travel from sender to receiver.

```text
Propagation delay = Distance / Propagation speed
```

Example:

Distance = 600 km and propagation speed = 2 × 10⁸ m/s.

```text
600 km = 600,000 m
Propagation delay = 600,000 / (2 × 10⁸)
                  = 0.003 s
                  = 3 ms
```

Propagation delay depends on distance and propagation speed. It does not depend on packet size.

### Processing delay

Time spent examining headers, checking errors, and deciding where the packet should go.

### Queuing delay

Time a packet waits in a queue before transmission. It varies with network traffic.

### Total nodal delay

```text
Total delay = Processing + Queuing + Transmission + Propagation
```

---

## 6. Transmission Impairments

### Attenuation

Loss of signal strength as the signal travels through a medium.

For a power ratio:

```text
Gain or loss in dB = 10 log₁₀(Pout / Pin)
```

A negative result indicates loss. Attenuation loss is often stated as a positive magnitude.

Example:

Input = 200 mW, output = 20 mW.

```text
10 log₁₀(20 / 200) = 10 log₁₀(0.1) = −10 dB
```

The signal has experienced 10 dB attenuation.

### Distortion

Different frequency components experience different delays or attenuation, changing the signal's shape.

### Noise

Unwanted energy added to the signal.

Common types:

- Thermal noise
- Induced noise
- Impulse noise
- Crosstalk

### Crosstalk

A signal from one communication path interferes with another path.

---

## 7. Decibels, dBm and SNR

### Decibel

A decibel expresses a ratio logarithmically.

For power:

```text
dB = 10 log₁₀(P2 / P1)
```

Useful values:

| Power ratio | Decibels |
|---:|---:|
| 1 | 0 dB |
| 10 | 10 dB |
| 100 | 20 dB |
| 1,000 | 30 dB |
| 10,000 | 40 dB |

A value of 0 dB means no change in power, not absence of a signal.

### dBm

dBm expresses absolute power relative to 1 mW.

```text
Power in dBm = 10 log₁₀(Power in mW)
```

Therefore:

```text
0 dBm = 1 mW
10 dBm = 10 mW
20 dBm = 100 mW
30 dBm = 1 W
```

### Signal-to-noise ratio

```text
Linear SNR = Signal power / Noise power
SNR in dB = 10 log₁₀(Linear SNR)
Linear SNR = 10^(SNR in dB / 10)
```

If signal and noise powers are already in dBm:

```text
SNR in dB = Signal power in dBm − Noise power in dBm
```

Example:

Signal = −60 dBm and noise = −90 dBm.

```text
SNR = −60 − (−90) = 30 dB
```

An SNR of 0 dB means signal power and noise power are equal.

---

## 8. Nyquist Theorem

Nyquist gives the maximum bit rate of an ideal noiseless, bandwidth-limited channel.

```text
Maximum bit rate = 2B log₂(L)
```

Where:

- B = bandwidth in Hz
- L = number of distinct signal levels

Example:

Bandwidth = 3 kHz and signal levels = 4.

```text
Maximum bit rate = 2 × 3000 × log₂(4)
                 = 6000 × 2
                 = 12000 bps
                 = 12 kbps
```

To find signal levels:

```text
Bit rate = 2B log₂(L)
```

If B = 5 kHz and bit rate = 40 kbps:

```text
40000 = 2 × 5000 × log₂(L)
log₂(L) = 4
L = 2⁴ = 16 levels
```

---

## 9. Shannon Capacity

Shannon gives the theoretical maximum reliable data rate of a noisy channel.

```text
C = B log₂(1 + SNR)
```

Where:

- C = channel capacity in bps
- B = bandwidth in Hz
- SNR must be in linear form

There is no factor of 2 before B in Shannon's formula.

Example:

Bandwidth = 2000 Hz and linear SNR = 31.

```text
C = 2000 × log₂(32)
  = 2000 × 5
  = 10000 bps
  = 10 kbps
```

If SNR is provided in dB, convert it first.

For SNR = 20 dB:

```text
Linear SNR = 10^(20 / 10) = 100
```

### Nyquist versus Shannon

| Property | Nyquist | Shannon |
|---|---|---|
| Channel | Ideal noiseless channel | Noisy channel |
| Formula | 2B log₂(L) | B log₂(1 + SNR) |
| Uses signal levels | Yes | No |
| Uses SNR | No | Yes |
| Result | bps | bps |

Increasing the number of signal levels increases the Nyquist limit. It does not change Shannon capacity when bandwidth and SNR remain constant.

---

## 10. Transmission Direction

### Simplex

Communication occurs in only one direction.

Example: traditional radio broadcasting.

### Half-duplex

Communication occurs in both directions, but not simultaneously.

Example: walkie-talkie.

### Full-duplex

Communication occurs in both directions simultaneously.

Example: telephone conversation and modern switched Ethernet.

A 100 Mbps full-duplex link can carry 100 Mbps in each direction simultaneously, producing a theoretical aggregate capacity of 200 Mbps.

---

## 11. Serial and Parallel Transmission

### Serial transmission

Bits are transmitted sequentially over one data path.

Advantages:

- Fewer wires
- Lower clock-skew problem
- Suitable for longer distances
- Modern serial links can operate at very high speeds

Examples: USB and SATA.

### Parallel transmission

Multiple bits are transmitted simultaneously over separate data paths.

A major limitation is clock skew: bits sent together may arrive at slightly different times.

---

## 12. Synchronous and Asynchronous Transmission

### Asynchronous transmission

- Commonly sends one character at a time
- Uses start and stop bits
- May include a parity bit
- Allows gaps between characters
- Example: UART

Efficiency:

```text
Efficiency = Useful data bits / Total transmitted bits × 100
```

Example:

8 data bits + 1 start bit + 1 stop bit:

```text
Efficiency = 8 / 10 × 100 = 80%
```

### Synchronous transmission

- Sends a synchronized stream organized into frames or blocks
- Does not require start and stop bits for every character
- More efficient for continuous data transfer

---

## 13. Physical Layer Devices

### Repeater

- Regenerates a weakened digital signal
- Extends transmission distance
- Works at OSI Layer 1
- Does not use MAC or IP addresses

### Amplifier

- Increases signal amplitude or power
- Commonly associated with analog signals
- Amplifies noise along with the desired signal

A repeater regenerates; an amplifier merely increases amplitude.

### Hub

- Multiport repeater
- Works at Layer 1
- Repeats an incoming signal to all other ports
- Does not maintain a MAC address table
- Does not make forwarding decisions using MAC or IP addresses
- All connected devices share one collision domain
- Shared Ethernet hubs normally operate in half-duplex mode

If eight computers are connected to one hub, the network has one collision domain.

### Modem

Modem means modulator-demodulator.

It converts data into signals suitable for the medium and recovers data from received signals.

---

## 14. Important Device-to-Layer Mapping

| Device | OSI layer | Main function |
|---|---:|---|
| Repeater | 1 | Regenerates signals |
| Hub | 1 | Multiport repetition |
| Modem | 1 | Modulation and demodulation |
| Bridge | 2 | MAC-based forwarding |
| Layer 2 switch | 2 | Intelligent frame forwarding |
| Router | 3 | IP-based packet routing |

A single home networking device may combine modem, router, switch, access-point, and firewall functions.

---

## 15. Formula Sheet

```text
Frequency = 1 / Period

Bit rate = Baud rate × log₂(L)

Transmission delay = Packet size in bits / Link rate

Propagation delay = Distance / Propagation speed

dB = 10 log₁₀(P2 / P1)

dBm = 10 log₁₀(Power in mW)

Linear SNR = Signal power / Noise power

SNR in dB = 10 log₁₀(Linear SNR)

Linear SNR = 10^(SNR in dB / 10)

Nyquist maximum bit rate = 2B log₂(L)

Shannon capacity = B log₂(1 + SNR)

Asynchronous efficiency = Useful bits / Total bits × 100
```

---

## 16. Common Exam Traps

- Bandwidth in Nyquist and Shannon formulas is entered in Hz.
- Nyquist uses signal levels; Shannon uses SNR.
- Shannon's formula uses B, not 2B.
- Shannon requires linear SNR, not SNR in dB.
- 0 dB means a ratio of 1, not zero signal.
- 0 dBm means 1 mW.
- Transmission delay does not depend on distance.
- Propagation delay does not depend on packet size.
- A hub creates one shared collision domain.
- A switch separates collision domains per port.
- A repeater regenerates a signal; an amplifier also amplifies existing noise.
- Full-duplex capacity is available independently in each direction.
