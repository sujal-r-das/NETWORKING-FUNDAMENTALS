# Network Components and Architecture

## Main building blocks
| Component | Role |
|---|---|
| End device | Creates or consumes data |
| NIC | Connects a device to a network; has link-layer identity |
| Switch | Connects devices within a LAN |
| Router | Moves IP packets between networks |
| Access point | Bridges wireless clients to a wired LAN |
| Firewall | Applies traffic policy |
| Server | Provides shared services |
| Transmission medium | Carries signals |

## A simple enterprise layout
```mermaid
flowchart TD
  Internet --> Edge[Edge Router / Firewall]
  Edge --> Core[Core Switch]
  Core --> Access1[Access Switch - Office]
  Core --> Access2[Access Switch - Server Room]
  Access1 --> PCs[User PCs and Printers]
  Access1 --> AP[Wireless Access Point]
  AP --> WiFi[Wireless Clients]
  Access2 --> Servers[Application / DNS / File Servers]
```

## Design considerations
- **Scalability:** allow growth in users, devices and traffic.
- **Availability:** remove single points of failure where required.
- **Security:** segment networks and restrict unnecessary access.
- **Performance:** consider bandwidth, latency, congestion and oversubscription.
- **Manageability:** use documentation, monitoring and consistent addressing.

## Traffic direction
- North-south traffic generally moves between users/data centre and external networks.
- East-west traffic moves between systems within the same environment.
- Both directions need security controls and monitoring.
