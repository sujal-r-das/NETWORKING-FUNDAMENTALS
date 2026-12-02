# TCP/IP Model

The TCP/IP model describes the protocol suite used by the Internet. A common four-layer view is shown below. Some references split the Link layer into Data Link and Physical, creating five layers.

| TCP/IP layer | Responsibilities | Examples | Approx. OSI mapping |
|---|---|---|---|
| Application | Services and data formats | HTTP, DNS, SSH, SMTP | L5–L7 |
| Transport | Process-to-process delivery | TCP, UDP | L4 |
| Internet | Logical addressing and routing | IPv4, IPv6, ICMP | L3 |
| Network Access / Link | Local delivery and media access | Ethernet, Wi-Fi | L1–L2 |

```mermaid
flowchart TB
 A[Application: HTTP / DNS / SSH] --> T[Transport: TCP / UDP]
 T --> I[Internet: IPv4 / IPv6]
 I --> L[Network Access: Ethernet / Wi-Fi]
```

## Encapsulation
As data moves down the stack, each layer adds information needed by the receiving layer. At the destination, headers are interpreted and removed in reverse order (decapsulation).

## OSI vs TCP/IP
OSI is a seven-layer reference model useful for learning and troubleshooting. TCP/IP is a practical protocol architecture used by Internet systems. Their layers are related but not a perfect one-to-one mapping.
