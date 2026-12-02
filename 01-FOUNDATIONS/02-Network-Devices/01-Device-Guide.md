# Network Device Guide

## Devices at a glance
| Device | Typical layer / role | How it works |
|---|---|---|
| Hub | Physical (L1) | Repeats incoming bits to all ports; largely obsolete |
| Repeater | Physical (L1) | Regenerates a signal to extend a link |
| Bridge | Data Link (L2) | Connects LAN segments and filters frames |
| Switch | Data Link (L2) | Learns MAC addresses and forwards frames |
| Router | Network (L3) | Forwards packets between IP networks |
| Layer 3 switch | L2/L3 | Switching plus hardware-based routing |
| Modem / ONT | Access technology | Terminates ISP cable/DSL/fibre service |
| Access point | L2 wireless bridge | Connects Wi-Fi clients to a wired LAN |
| Firewall | Policy enforcement | Allows/denies traffic according to rules |
| Load balancer | Service delivery | Distributes requests across backend servers |
| Proxy | Application intermediary | Makes requests on behalf of clients |
| Gateway | General term | Connects dissimilar systems/networks; default gateway is next-hop router |

## How a switch learns MAC addresses
1. A frame arrives on a switch port.
2. The switch records the source MAC and incoming port in its MAC address table.
3. It looks up the destination MAC.
4. If known, it forwards to the associated port (within the VLAN).
5. If unknown or broadcast, it floods within the VLAN, excluding the incoming port.

```mermaid
flowchart TD
 A[Frame arrives on port 1] --> B[Learn source MAC -> port 1]
 B --> C{Destination MAC known?}
 C -->|Yes| D[Forward to mapped port]
 C -->|No| E[Flood within VLAN]
```

## Router forwarding basics
A router checks the destination IP address, performs a longest-prefix match against its routing table, selects a next hop or outgoing interface, and forwards the packet subject to policy.

## Home router: all-in-one device
A home gateway often combines routing, Ethernet switching, Wi-Fi access point, firewall, DHCP server and sometimes DNS forwarding/NAT. These are separate functions even when one box provides them.
