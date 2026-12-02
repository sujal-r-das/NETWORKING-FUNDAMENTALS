# Encapsulation, Decapsulation and PDUs

## Data units
| Layer / function | Common data unit |
|---|---|
| Application | Data / message |
| TCP transport | Segment |
| UDP transport | Datagram |
| IP | Packet |
| Ethernet | Frame |
| Physical medium | Bits / symbols |

## Sender-to-receiver flow
```mermaid
flowchart TD
 A[Application data] --> B[TCP/UDP header added]
 B --> C[IP header added]
 C --> D[Link header and trailer added]
 D --> E[Bits transmitted]
 E --> F[Receiver decapsulates in reverse order]
```

## Key points
- A transport port identifies an application endpoint on a host.
- An IP address identifies a network interface for IP delivery.
- A link-layer address is used for delivery on the local link.
- Routers normally remove the incoming link-layer frame and create a new frame for the next link; the IP packet is forwarded (with fields such as TTL/Hop Limit updated).
- Encapsulation adds overhead, so application payload is smaller than the total transmitted frame.
