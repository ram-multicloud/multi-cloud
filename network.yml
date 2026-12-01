# IP Address Classes and Subnet Masks

## Table of Contents

1. [IPv4 Address Basics](#1-ipv4-address-basics)
2. [Classful Networking (Address Classes)](#2-classful-networking-address-classes)
3. [Subnet Mask](#3-subnet-mask)
4. [Subnet Mask - Formal Length & Notation](#4-subnet-mask---formal-length--notation)
5. [Key Formulas](#5-key-formulas)
6. [Subnetting](#6-subnetting)
7. [VLSM and CIDR](#7-vlsm-and-cidr)
8. [Quick Binary Conversion Method](#8-quick-binary-conversion-method)
9. [IPv6 Note](#9-ipv6-note)
10. [Summary](#10-summary)

---

## 1. IPv4 Address Basics

An IPv4 address is a **32-bit** number, written as four **octets** (8 bits each) in dotted-decimal notation:

```
192.168.10.25  ->  11000000.10101000.00001010.00011001
```

Each octet ranges from 0 to 255. An address has two logical parts:

- **Network portion**: identifies the network.
- **Host portion**: identifies a device within that network.

The **subnet mask** tells us where the split between the two parts lies.

### Diagram: Structure of an IPv4 Address

```
 |<------------------------ 32 bits ------------------------>|

 +----------+----------+----------+----------+
 | Octet 1  | Octet 2  | Octet 3  | Octet 4  |
 | 8 bits   | 8 bits   | 8 bits   | 8 bits   |
 +----------+----------+----------+----------+
 | 192      | 168      | 10       | 25       |   <- decimal
 | 11000000 | 10101000 | 00001010 | 00011001 |   <- binary
 +----------+----------+----------+----------+

 Bit positions within one octet (value of each bit):

 +-----+----+----+----+---+---+---+---+
 | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
 +-----+----+----+----+---+---+---+---+
   b7    b6   b5   b4   b3  b2  b1  b0
```

### Diagram: Network Portion vs Host Portion (/24 example)

```
   192      .   168      .   10       .   25
 +----------+----------+----------+----------+
 | NETWORK  | NETWORK  | NETWORK  |   HOST   |
 +----------+----------+----------+----------+
 |<------------ 24 bits ---------->|<-8 bits->|
        network portion               host portion
```

---

## 2. Classful Networking (Address Classes)

The original (pre-1993) scheme divided the address space into fixed classes, determined by the leading bits of the first octet.

| Class | Leading Bits | First Octet Range | Default Mask | Default Prefix | Network Bits | Host Bits | Networks | Hosts per Network |
|-------|--------------|-------------------|--------------|----------------|--------------|-----------|----------|-------------------|
| A | `0` | 1 - 126 | 255.0.0.0 | /8 | 8 | 24 | 126 | 16,777,214 |
| B | `10` | 128 - 191 | 255.255.0.0 | /16 | 16 | 16 | 16,384 | 65,534 |
| C | `110` | 192 - 223 | 255.255.255.0 | /24 | 24 | 8 | 2,097,152 | 254 |
| D | `1110` | 224 - 239 | N/A | N/A | N/A | N/A | Multicast | N/A |
| E | `1111` | 240 - 255 | N/A | N/A | N/A | N/A | Reserved/Experimental | N/A |

Notes:
- **127.0.0.0/8** is reserved for **loopback** (e.g., 127.0.0.1), so Class A usable first octets are 1-126.
- Hosts per network = 2^(host bits) - 2 (subtract the **network address** and the **broadcast address**).

### Diagram: Class Identification by Leading Bits

```
 First octet (8 bits)

 Class A:  [0]xxxxxxx       0   - 127      (1 - 126 usable)
 Class B:  [10]xxxxxx       128 - 191
 Class C:  [110]xxxxx       192 - 223
 Class D:  [1110]xxxx       224 - 239      (Multicast)
 Class E:  [1111]xxxx       240 - 255      (Experimental)
```

### Diagram: Network/Host Split in Each Class

```
 Class A  (/8)
 +----------+----------+----------+----------+
 |    N     |    H     |    H     |    H     |
 +----------+----------+----------+----------+
 | 8 bits   |        24 host bits             |

 Class B  (/16)
 +----------+----------+----------+----------+
 |    N     |    N     |    H     |    H     |
 +----------+----------+----------+----------+
 |     16 network bits |   16 host bits       |

 Class C  (/24)
 +----------+----------+----------+----------+
 |    N     |    N     |    N     |    H     |
 +----------+----------+----------+----------+
 |         24 network bits         | 8 host   |

 N = Network octet     H = Host octet
```

### Diagram: Share of the IPv4 Address Space

```
 Total space: 2^32 = 4,294,967,296 addresses

 Class A  |##################################################| 50%
 Class B  |#########################                         | 25%
 Class C  |############                                      | 12.5%
 Class D  |######                                            | 6.25%
 Class E  |######                                            | 6.25%
```

### 2.1 Class A
- Format: `N.H.H.H`
- Designed for very large organizations.
- Example: `10.20.30.40` -> network `10.0.0.0`, broadcast `10.255.255.255`.

### 2.2 Class B
- Format: `N.N.H.H`
- Designed for medium-to-large organizations.
- Example: `172.16.5.9` -> network `172.16.0.0`, broadcast `172.16.255.255`.

### 2.3 Class C
- Format: `N.N.N.H`
- Designed for small networks.
- Example: `192.168.1.50` -> network `192.168.1.0`, broadcast `192.168.1.255`.

### 2.4 Class D (Multicast)
- Used to send traffic to a group of hosts (e.g., `224.0.0.5` for OSPF).
- Not assigned to individual hosts.

### 2.5 Class E (Experimental)
- Reserved for research and future use.

### 2.6 Private Address Ranges (RFC 1918)

| Class | Range | CIDR |
|-------|-------|------|
| A | 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 |
| B | 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 |
| C | 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 |

### 2.7 Special Addresses
- `0.0.0.0` - "this host"/default route
- `127.0.0.0/8` - loopback
- `169.254.0.0/16` - link-local (APIPA)
- `255.255.255.255` - limited broadcast

### Diagram: Flowchart to Identify the Class of an Address

```mermaid
flowchart TD
    A[Take the first octet] --> B{Value 1 - 126?}
    B -- Yes --> CA[Class A<br/>mask 255.0.0.0 / 8]
    B -- No --> C{Value = 127?}
    C -- Yes --> L[Loopback<br/>reserved]
    C -- No --> D{Value 128 - 191?}
    D -- Yes --> CB[Class B<br/>mask 255.255.0.0 / 16]
    D -- No --> E{Value 192 - 223?}
    E -- Yes --> CC[Class C<br/>mask 255.255.255.0 / 24]
    E -- No --> F{Value 224 - 239?}
    F -- Yes --> CD[Class D<br/>Multicast]
    F -- No --> CE[Class E<br/>Experimental]
```

---

## 3. Subnet Mask

A **subnet mask** is a 32-bit value that separates the network portion from the host portion of an IP address.

- Bits set to `1` = network (and subnet) portion
- Bits set to `0` = host portion
- The 1s are always **contiguous** and on the left.

Example:

```
IP address : 192.168.10.25   = 11000000.10101000.00001010.00011001
Subnet mask: 255.255.255.0   = 11111111.11111111.11111111.00000000
Network    : 192.168.10.0    = 11000000.10101000.00001010.00000000
```

The **network address** is obtained with a bitwise **AND** of the IP and the mask.

### Diagram: How the Mask Finds the Network Address (Bitwise AND)

```
   IP address    192.168.10.25   11000000.10101000.00001010.00011001
   Subnet mask   255.255.255.0   11111111.11111111.11111111.00000000
                                 ------------------------------------
   AND result    192.168.10.0    11000000.10101000.00001010.00000000
                                 |<-- network part -->|<- host ->|

   AND rule:   1 AND 1 = 1      1 AND 0 = 0
               0 AND 1 = 0      0 AND 0 = 0
```

```mermaid
flowchart LR
    IP["IP address<br/>192.168.10.25"] --> AND(("AND"))
    MASK["Subnet mask<br/>255.255.255.0"] --> AND
    AND --> NET["Network address<br/>192.168.10.0"]
```

### 3.1 Default Masks

| Class | Mask | Binary |
|-------|------|--------|
| A | 255.0.0.0 | 11111111.00000000.00000000.00000000 |
| B | 255.255.0.0 | 11111111.11111111.00000000.00000000 |
| C | 255.255.255.0 | 11111111.11111111.11111111.00000000 |

### Diagram: Layout of a Subnetted Address

```
 Classful:       |<-- Network -->|<------ Host ------>|

 Subnetted:      |<-- Network -->|<- Subnet ->|<-Host->|
                                   (borrowed
                                    host bits)

 The mask grows (more 1s) as bits are borrowed from the host portion.
```

---

## 4. Subnet Mask - Formal Length & Notation

### 4.1 Length
A subnet mask is always **32 bits** long (same as an IPv4 address). The "length" of a mask in formal terms is the **number of contiguous leading 1 bits**, called the **prefix length**.

### Diagram: Prefix Length /26

```
 Bit position: 1        8 9       16 17      24 25      32
               |--------| |--------| |--------| |--------|
 Mask bits:    11111111   11111111   11111111   11000000
               |<------- 26 ones ---------->|<-6 zeros->|
               network + subnet bits          host bits

 Decimal:      255        255        255        192
 Notation:     255.255.255.192  =  /26
```

### 4.2 Notations

| Notation | Example | Description |
|----------|---------|-------------|
| **Dotted-decimal** | `255.255.255.0` | Four octets, each 0-255 |
| **CIDR / prefix** | `/24` | Number of 1-bits in the mask |
| **Binary** | `11111111.11111111.11111111.00000000` | Full 32-bit form |
| **Hexadecimal** | `0xFFFFFF00` | Used in some OS/tools |
| **Wildcard (inverse) mask** | `0.0.0.255` | Bitwise inverse, used in ACLs/OSPF |

Combined address notation: `192.168.10.25/24` (IP address with prefix length).

### Diagram: Same Mask in Every Notation

```
                      +------------------------------------+
                      |   Subnet mask: 24 one-bits         |
                      +------------------------------------+
                                       |
   +------------------+----------------+-----------------+------------------+
   |                  |                |                 |                  |
 Dotted-decimal     CIDR            Binary             Hex             Wildcard
 255.255.255.0      /24     11111111.11111111.      0xFFFFFF00         0.0.0.255
                            11111111.00000000
```

### 4.3 Valid Octet Values in a Mask
Because 1s must be contiguous, each octet of a mask can only be one of:

| Decimal | Binary | 1-bits |
|---------|--------|--------|
| 0 | 00000000 | 0 |
| 128 | 10000000 | 1 |
| 192 | 11000000 | 2 |
| 224 | 11100000 | 3 |
| 240 | 11110000 | 4 |
| 248 | 11111000 | 5 |
| 252 | 11111100 | 6 |
| 254 | 11111110 | 7 |
| 255 | 11111111 | 8 |

Valid vs invalid examples:

```
 VALID  : 11111111.11111111.11110000.00000000   (255.255.240.0)  contiguous 1s
 INVALID: 11111111.11111111.10101000.00000000   (255.255.168.0)  1s are not contiguous
```

### 4.4 CIDR to Subnet Mask Table

| CIDR | Subnet Mask | Host Bits | Total Addresses | Usable Hosts |
|------|-------------|-----------|-----------------|--------------|
| /8 | 255.0.0.0 | 24 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 16 | 65,536 | 65,534 |
| /20 | 255.255.240.0 | 12 | 4,096 | 4,094 |
| /24 | 255.255.255.0 | 8 | 256 | 254 |
| /25 | 255.255.255.128 | 7 | 128 | 126 |
| /26 | 255.255.255.192 | 6 | 64 | 62 |
| /27 | 255.255.255.224 | 5 | 32 | 30 |
| /28 | 255.255.255.240 | 4 | 16 | 14 |
| /29 | 255.255.255.248 | 3 | 8 | 6 |
| /30 | 255.255.255.252 | 2 | 4 | 2 |
| /31 | 255.255.255.254 | 1 | 2 | 2 (point-to-point, RFC 3021) |
| /32 | 255.255.255.255 | 0 | 1 | 1 (single host) |

### Diagram: Hosts Halve with Every Extra Mask Bit

```
 Prefix   Total addresses
 /24      |################################| 256
 /25      |################                | 128
 /26      |########                        |  64
 /27      |####                            |  32
 /28      |##                              |  16
 /29      |#                               |   8
 /30      |#                               |   4
```

---

## 5. Key Formulas

- **Total addresses** in a subnet = `2^(32 - prefix)`
- **Usable hosts** = `2^(32 - prefix) - 2`
- **Number of subnets** (when borrowing `n` bits) = `2^n`
- **Block size (increment)** = `256 - (interesting octet of mask)`
- **Network address** = IP AND mask
- **Broadcast address** = network address with all host bits set to 1
- **First usable host** = network + 1
- **Last usable host** = broadcast - 1

### Diagram: Anatomy of a Subnet

```
 Addresses inside one subnet (example 192.168.1.64/26)

 192.168.1.64   +------------------------+  Network address   (host bits all 0)
 192.168.1.65   |  first usable host     |
 192.168.1.66   |                        |
      ...       |   usable hosts (62)    |
 192.168.1.125  |                        |
 192.168.1.126  |  last usable host      |
 192.168.1.127  +------------------------+  Broadcast address (host bits all 1)
```

---

## 6. Subnetting

**Subnetting** divides one network into smaller networks by borrowing bits from the host portion.

### Diagram: Borrowing Bits (192.168.10.0/24 -> /26)

```
 Last octet of a /24 (before subnetting):
 +---+---+---+---+---+---+---+---+
 | h | h | h | h | h | h | h | h |     8 host bits  -> 1 network of 254 hosts
 +---+---+---+---+---+---+---+---+

 Borrow 2 bits (2^2 = 4 subnets):
 +---+---+---+---+---+---+---+---+
 | s | s | h | h | h | h | h | h |     6 host bits  -> 62 hosts per subnet
 +---+---+---+---+---+---+---+---+
   \_____/
   subnet bits: 00, 01, 10, 11  ->  .0   .64   .128   .192
```

### Worked Example 1
Given: `192.168.1.100/26`

1. Mask = `255.255.255.192` (26 ones).
2. Block size = 256 - 192 = **64**.
3. Subnets in last octet: 0, 64, 128, 192.
4. 100 falls in the **64** subnet.

| Item | Value |
|------|-------|
| Network address | 192.168.1.64 |
| First usable host | 192.168.1.65 |
| Last usable host | 192.168.1.126 |
| Broadcast address | 192.168.1.127 |
| Usable hosts | 62 |

```
 Last octet number line (0 - 255), block size 64:

 0               64              128             192            255
 |---------------|---------------|---------------|---------------|
 |   Subnet 1    |   Subnet 2    |   Subnet 3    |   Subnet 4    |
 |               |       ^                                       |
 |               |    100 is here                                |
```

### Worked Example 2
Split `192.168.10.0/24` into **4 subnets**.

- Need 2 bits (2^2 = 4) -> new prefix **/26** -> mask `255.255.255.192`.

| Subnet | Network | Usable Range | Broadcast |
|--------|---------|--------------|-----------|
| 1 | 192.168.10.0/26 | .1 - .62 | .63 |
| 2 | 192.168.10.64/26 | .65 - .126 | .127 |
| 3 | 192.168.10.128/26 | .129 - .190 | .191 |
| 4 | 192.168.10.192/26 | .193 - .254 | .255 |

```mermaid
flowchart TD
    N["192.168.10.0/24<br/>254 hosts"] --> S1["192.168.10.0/26<br/>hosts .1 - .62"]
    N --> S2["192.168.10.64/26<br/>hosts .65 - .126"]
    N --> S3["192.168.10.128/26<br/>hosts .129 - .190"]
    N --> S4["192.168.10.192/26<br/>hosts .193 - .254"]
```

### Worked Example 3 (Hosts requirement)
Need at least **50 hosts** per subnet.

- 2^6 - 2 = 62 >= 50 -> 6 host bits -> prefix = 32 - 6 = **/26**.

```mermaid
flowchart LR
    A["Need 50 hosts"] --> B["Find smallest n<br/>where 2^n - 2 >= 50"]
    B --> C["n = 6<br/>2^6 - 2 = 62"]
    C --> D["Prefix = 32 - 6 = /26"]
    D --> E["Mask 255.255.255.192"]
```

### Subnetting Procedure (Summary)

```mermaid
flowchart TD
    S([Start]) --> R{Given what?}
    R -- Hosts needed --> H["host bits h: 2^h - 2 >= hosts"]
    R -- Subnets needed --> U["subnet bits n: 2^n >= subnets"]
    H --> P["prefix = 32 - h"]
    U --> P2["prefix = original prefix + n"]
    P --> M[Convert prefix to mask]
    P2 --> M
    M --> B["Block size = 256 - mask octet"]
    B --> L[List network, host range, broadcast]
    L --> E([Done])
```

---

## 7. VLSM and CIDR

- **VLSM (Variable Length Subnet Masking)**: using different mask lengths within the same network to avoid wasting addresses (e.g., /30 for point-to-point links, /24 for LANs).
- **CIDR (Classless Inter-Domain Routing)**: replaces fixed classes with arbitrary prefix lengths (e.g., `203.0.113.0/22`), enabling route **summarization (supernetting)** and slowing IPv4 exhaustion.

### Diagram: VLSM Network Example

```
                        +-----------+
                        |  Router A |
                        +-----------+
                       /      |       \
        10.0.0.0/30  /       |         \  10.0.0.4/30
   (point-to-point) /        |          \ (point-to-point)
                   /         |           \
          +-----------+      |      +-----------+
          | Router B  |      |      | Router C  |
          +-----------+      |      +-----------+
                |            |            |
         10.0.1.0/24   10.0.2.0/25   10.0.3.0/27
         (LAN, 254)    (LAN, 126)    (LAN, 30)
                             |
                       (Router A LAN)

 Different prefix lengths in one network = VLSM
 /30 -> 2 hosts, /27 -> 30 hosts, /25 -> 126 hosts, /24 -> 254 hosts
```

### Summarization Example
Combine `192.168.0.0/24`, `192.168.1.0/24`, `192.168.2.0/24`, `192.168.3.0/24`:

- Common leading bits: 22 -> **192.168.0.0/22** (mask `255.255.252.0`).

```
 Third octet in binary:

 192.168.0.0/24   third octet = 00000000
 192.168.1.0/24   third octet = 00000001
 192.168.2.0/24   third octet = 00000010
 192.168.3.0/24   third octet = 00000011
                                ^^^^^^
                       first 6 bits are the same
                       (16 + 6 = 22 common bits)

 Summary route: 192.168.0.0/22  (covers 192.168.0.0 - 192.168.3.255)
```

```mermaid
flowchart LR
    A["192.168.0.0/24"] --> S["192.168.0.0/22<br/>summary route"]
    B["192.168.1.0/24"] --> S
    C["192.168.2.0/24"] --> S
    D["192.168.3.0/24"] --> S
```

---

## 8. Quick Binary Conversion Method

Powers of two for an octet:

```
128  64  32  16  8  4  2  1
```

Example: 192 = 128 + 64 -> `11000000`.

### Diagram: Converting 200 to Binary

```
 Value to convert: 200

 128  64  32  16   8   4   2   1
  1    1   0   0   1   0   0   0

 200 - 128 = 72   -> 1   (128 fits)
  72 -  64 =  8   -> 1   (64 fits)
   8 <  32        -> 0
   8 <  16        -> 0
   8 -   8 =  0   -> 1   (8 fits)
   0 remaining    -> 0 0 0

 200 = 11001000
```

---

## 9. IPv6 Note

IPv6 addresses are **128 bits** and do not use dotted-decimal masks or classes. Only **prefix length** notation is used, e.g., `2001:db8::/32`. A typical LAN subnet is `/64`.

### Diagram: IPv4 vs IPv6 Address Length

```
 IPv4  |<-------- 32 bits -------->|
       +--------+--------+--------+--------+
       |   8    |   8    |   8    |   8    |
       +--------+--------+--------+--------+

 IPv6  |<------------------------ 128 bits ------------------------>|
       +----+----+----+----+----+----+----+----+
       | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 16 |   8 groups of 16 bits
       +----+----+----+----+----+----+----+----+
       |<--- /64 network prefix --->|<- 64-bit interface ID ->|
```

---

## 10. Summary

- Classes A/B/C define default network/host splits; D is multicast; E is experimental.
- The subnet mask is 32 bits with contiguous 1s marking the network portion.
- Formal notations: dotted-decimal, CIDR prefix (`/n`), binary, hex, and wildcard.
- Modern networks use **classless (CIDR/VLSM)** addressing; classes are mostly of historical and exam importance.

### Diagram: Big Picture

```mermaid
flowchart TD
    IP[IPv4 Address 32 bits] --> CL[Classful: A, B, C, D, E]
    IP --> CD[Classless: CIDR]
    CL --> DM[Default masks /8 /16 /24]
    CD --> SM[Subnet mask / prefix length]
    DM --> SM
    SM --> SN[Subnetting]
    SM --> SU[Summarization]
    SN --> VL[VLSM]
```

