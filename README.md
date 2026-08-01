# 🌐 Computer Networking Fundamentals

> Notes from the **Computer Networking Fundamentals** course — [freeCodeCamp](https://www.youtube.com/@freecodecamp) (YouTube)

A structured summary covering networking theory, architectures, IPv4 addressing, subnetting, and error/flow control — from the OSI model up to reliable data delivery.

---

## 📑 Table of Contents

- [1. Network Foundations](#1-network-foundations)
  - [1.1 What is a Computer Network?](#11-what-is-a-computer-network)
  - [1.2 Components of Data Communication](#12-components-of-data-communication)
  - [1.3 Metrics of Effectiveness](#13-metrics-of-effectiveness)
  - [1.4 Transmission Modes](#14-transmission-modes)
- [2. Network Architecture & Topologies](#2-network-architecture--topologies)
  - [2.1 Physical Topologies](#21-physical-topologies)
  - [2.2 The OSI Model](#22-the-osi-model)
- [3. IPv4 Addressing](#3-ipv4-addressing)
  - [3.1 Addressing Structure](#31-addressing-structure)
  - [3.2 Classful Addressing](#32-classful-addressing)
  - [3.3 Reserved Addresses](#33-reserved-addresses)
  - [3.4 Classless Addressing (CIDR)](#34-classless-addressing-cidr)
- [4. Subnetting & Supernetting](#4-subnetting--supernetting)
  - [4.1 Subnetting](#41-subnetting)
  - [4.2 VLSM](#42-variable-length-subnet-masking-vlsm)
  - [4.3 Supernetting](#43-supernetting)
- [5. Identification & Protocols](#5-identification--protocols)
  - [5.1 The Identification Process](#51-the-identification-process)
  - [5.2 Common Port Numbers](#52-common-port-numbers)
- [6. Error & Flow Control](#6-error--flow-control)
  - [6.1 Error Control](#61-error-control)
  - [6.2 Delays in a Network](#62-delays-in-a-network)
  - [6.3 Stop and Wait ARQ](#63-stop-and-wait-arq)
- [📌 Cheat Sheet](#-cheat-sheet)
- [🔗 Resources](#-resources)

---

## 1. Network Foundations

### 1.1 What is a Computer Network?
A computer network is a **telecommunication framework** that allows digital devices (*nodes*) to interact over wired or wireless media. Its primary purpose is **sharing hardware and software resources**.

### 1.2 Components of Data Communication
Every communication exchange relies on five essential components:

| # | Component | Role |
|---|---|---|
| 1 | **Sender** | Source of the message |
| 2 | **Receiver** | Destination of the message |
| 3 | **Message** | The data being transmitted |
| 4 | **Medium** | The physical/wireless transmission path |
| 5 | **Protocols** | Predefined rules for formatting, timing, and interpreting data |

### 1.3 Metrics of Effectiveness
A network is judged on four dimensions:

- **Delivery** — data reaches the correct destination
- **Accuracy** — data arrives without errors
- **Timeliness** — data arrives within a useful deadline
- **Jitter** — minimal variation in packet arrival delay (critical for audio/video)

### 1.4 Transmission Modes

| Mode | Directionality | Example |
|---|---|---|
| **Simplex** | One-way only | TV, Radio |
| **Half-Duplex** | Two-way, one direction at a time | Walkie-talkie |
| **Full-Duplex** | Two-way, simultaneously | Telephone |

---

## 2. Network Architecture & Topologies

### 2.1 Physical Topologies

| Topology | Structure | Pros | Cons |
|---|---|---|---|
| **Mesh** | Every node ↔ every node | Highly fault-tolerant | Expensive, complex `n(n-1)/2` links |
| **Star** | All nodes → central hub | Easy to install/manage | Hub = single point of failure |
| **Bus** | Shared backbone cable | Cheap, simple | Backbone failure = network down |
| **Ring** | Closed loop, each node = repeater | Predictable data flow | One break can disrupt the ring |
| **Tree / Hybrid** | Hierarchical or mixed | Scalable, flexible | More complex to design |

> **Mesh link formula:** for `n` nodes → `n(n-1)/2` total links (nC2)

### 2.2 The OSI Model
The **Open System Interconnection (OSI)** model, proposed by ISO, standardizes communication between different systems via **7 layers**:

| Layer | Name | Function |
|---|---|---|
| 7 | **Application** | Direct interaction with software |
| 6 | **Presentation** | Encryption & data formatting |
| 5 | **Session** | Manages communication sessions |
| 4 | **Transport** | End-to-end delivery (segmentation) |
| 3 | **Network** | Logical addressing & routing (IP) |
| 2 | **Data Link** | Node-to-node delivery (MAC/framing) |
| 1 | **Physical** | Raw bit transmission over media |

🧠 *Mnemonic: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing*

---

## 3. IPv4 Addressing

### 3.1 Addressing Structure
An IPv4 address is a **32-bit** logical address, split into **four 8-bit octets** (0–255 each), divided into:
- **Network ID (NID)** — identifies the network
- **Host ID (HID)** — identifies the device within that network

### 3.2 Classful Addressing

| Class | Leading Bits | NID/HID Split | First Octet Range | Typical Use |
|---|---|---|---|---|
| **A** | `0` | 8-bit NID / 24-bit HID | 1–126 | Large orgs (e.g. NASA) |
| **B** | `10` | 16-bit NID / 16-bit HID | 128–191 | Mid-sized orgs (e.g. TCS) |
| **C** | `110` | 24-bit NID / 8-bit HID | 192–223 | Small organizations |
| **D** | `1110` | N/A | 224–239 | Multicasting |
| **E** | `1111` | N/A | 240–255 | Research / future use |

### 3.3 Reserved Addresses

| Address | Meaning |
|---|---|
| `0.0.0.0` | Default route / DHCP client |
| `127.x.x.x` | Loopback (self-test); not usable as a source IP |
| All 0s in HID | Represents the Network ID itself |
| All 1s in HID | Direct Broadcast Address (DBA) |
| `255.255.255.255` | Limited Broadcast Address |

### 3.4 Classless Addressing (CIDR)
**CIDR (Classless Inter-Domain Routing)** was introduced to reduce the massive address wastage of classful addressing. It uses **slash notation**: `a.b.c.d/n`, where `n` = number of network (prefix) bits — allowing flexible, right-sized address blocks.

---

## 4. Subnetting & Supernetting

### 4.1 Subnetting
Splitting a large network into smaller sub-networks by **borrowing bits from the Host ID**.

| ✅ Advantages | ❌ Disadvantages |
|---|---|
| Easier maintenance & administration | More identification overhead |
| Better security via isolation | More address wastage (each subnet loses an NID + DBA) |
| Reduced network congestion | Higher hardware cost (routers/switches) |

### 4.2 Variable Length Subnet Masking (VLSM)
Allows **different-sized subnets** within the same network, matching block sizes to actual host requirements — minimizing wasted addresses.

### 4.3 Supernetting
The inverse of subnetting — combines multiple smaller networks into one larger block by **borrowing bits from the Network ID**.

**Conditions for supernetting:**
1. Blocks must be **contiguous**
2. Number of blocks must be a **power of two**
3. Supernet size must be **divisible by the first block ID**

---

## 5. Identification & Protocols

### 5.1 The Identification Process
To deliver data to the correct process on a remote machine, three identifiers are used in sequence:

1. **Network Identification** → Logical/IP Address
2. **Host Identification** → Physical/MAC Address (48-bit), resolved via **ARP** (Address Resolution Protocol)
3. **Process Identification** → Port Number (16-bit)

### 5.2 Common Port Numbers

| Protocol | Port |
|---|---|
| FTP | 20, 21 |
| SMTP | 25 |
| DNS | 53 |
| HTTP | 80 |
| POP | 110 |
| IMAP | 143 |

---

## 6. Error & Flow Control

### 6.1 Error Control
Errors are classified as:
- **Single-bit error** — one bit flipped
- **Burst error** — two or more bits flipped

Detection relies on **redundancy** (extra bits added to form a code word):

| Technique | Description |
|---|---|
| **Parity (Simple/2D)** | Ensures even/odd count of 1s; 2D parity can detect *and* correct single-bit errors |
| **Checksum** | Sums data blocks and sends the 1's complement as a check |
| **CRC (Cyclic Redundancy Check)** | Modulo-2 division; very effective for **burst errors** |
| **Hamming Code** | Corrects `k` bits given a minimum Hamming distance `d_min = 2k + 1` |

### 6.2 Delays in a Network

| Delay Type | Formula / Description |
|---|---|
| **Transmission Delay** | `Message Length / Bandwidth` |
| **Propagation Delay** | `Distance / Speed` |
| **Queuing Delay** | Time waiting in a buffer |
| **Processing Delay** | Time to process headers & detect errors |

### 6.3 Stop and Wait ARQ
The simplest flow control protocol: the sender transmits **one frame**, then waits for an **ACK** before sending the next.

To prevent deadlocks and handle loss:
- **Timeout Timers** — resend if no ACK arrives in time
- **Sequence Numbers** — detect duplicate / out-of-order frames

---

## 📌 Cheat Sheet

```text
OSI Layers (top → bottom):
Application → Presentation → Session → Transport → Network → Data Link → Physical

IPv4 Address = 32 bits = 4 octets (0–255 each)
CIDR notation = a.b.c.d/n   (n = network bits)

Mesh links = n(n-1)/2

Delay = Transmission + Propagation + Queuing + Processing
```

---

## 🔗 Resources
- 📺 Course video — freeCodeCamp (YouTube)
- 📘 [OSI Model — Wikipedia](https://en.wikipedia.org/wiki/OSI_model)
- 📘 [CIDR — Wikipedia](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)

---

### 🛠 About this repo
Personal study notes compiled while completing the *Computer Networking Fundamentals* course. Organized for quick reference and future review.
