# Introduction to Computer Networking

## What is a network?
A computer network is a group of connected devices that exchange data using agreed protocols. A network can be as small as two devices or span the globe.

## Why networks are used
- Communication: messaging, voice and video calls.
- Resource sharing: printers, storage and applications.
- Centralised services: authentication, file servers and databases.
- Internet and cloud access.
- Availability and business continuity through redundant paths.

## Essential terms
| Term | Meaning | Example |
|---|---|---|
| Node | Any network-connected endpoint or device | Laptop, server, printer |
| Link | Connection between network nodes | Ethernet cable, radio link |
| Protocol | Rules for exchanging data | TCP, IP, HTTP |
| Bandwidth | Maximum theoretical capacity | 1 Gbit/s link |
| Throughput | Actual delivered data rate | 720 Mbit/s measured |
| Latency | Time for data to travel | 25 ms round trip |
| Jitter | Variation in packet delay | Unsteady voice call |
| Packet loss | Data packets that fail to arrive | 2% loss |

## Network types
| Type | Coverage | Example |
|---|---|---|
| PAN | Personal range | Phone and earbuds |
| LAN | Building / local site | Office Ethernet |
| WLAN | Wireless LAN | Wi-Fi network |
| MAN | Metropolitan area | City network |
| WAN | Large geographic area | Branches linked across states |

## Network architecture
- **Client-server:** clients request services from centrally managed servers.
- **Peer-to-peer:** endpoints share resources directly.
- **Hybrid:** common environments combine both approaches.

## Topologies
| Topology | Structure | Strength / limitation |
|---|---|---|
| Star | Endpoints connect to a central switch/AP | Easy to manage; central device is important |
| Mesh | Multiple interconnections | Resilient; more links and complexity |
| Bus | Shared backbone | Simple historically; collisions/fault isolation issues |
| Ring | Closed loop | Predictable in some designs; link failure can affect ring |
| Tree | Hierarchical stars | Scales well; depends on backbone design |
| Hybrid | Combination | Flexible; design complexity varies |

## Real-world example
When a laptop opens a cloud dashboard, it uses a local Wi-Fi/Ethernet link, a default gateway, ISP networks, DNS and application servers. Several network technologies cooperate to complete one user action.
