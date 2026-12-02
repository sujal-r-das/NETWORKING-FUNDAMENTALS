# Encapsulation: Follow the Data

When an application sends data, each networking layer adds information needed by the next part of the journey. At the receiver, the process is reversed (decapsulation).

```mermaid
flowchart TD
 A[Application data] --> B[Transport: TCP/UDP header + segment/datagram]
 B --> C[Network: IP header + packet]
 C --> D[Data link: frame header/trailer]
 D --> E[Physical: bits/signals]
 E --> F[Network medium]
```

| Layer view | Common data unit | Example information |
|---|---|---|
| Application | Data | HTTP request, DNS query |
| Transport | Segment (TCP) / datagram (UDP) | Source/destination ports |
| Network | Packet | Source/destination IP addresses |
| Data link | Frame | Source/destination MAC addresses |
| Physical | Bits | Electrical, optical or radio signals |

A router normally removes the incoming data-link framing and builds new framing for the next link. The IP packet is forwarded, subject to routing and any required network-layer changes. A switch forwards Ethernet frames within a Layer 2 domain.

**Important:** OSI is a conceptual reference model. Real protocol stacks do not always map perfectly one-to-one to its seven layers.

**Packet detective challenge:** explain why the Ethernet source and destination MAC addresses can change at each routed hop while the end-to-end IP addresses usually remain the same (ignoring NAT and other transformations).
