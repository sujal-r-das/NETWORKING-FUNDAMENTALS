# Network Types and Topologies

## Network types
- **PAN** — personal devices over a short range, such as Bluetooth accessories.
- **LAN** — devices in a home, lab, office or building.
- **WLAN** — a LAN using wireless access points and Wi-Fi.
- **CAN** — a campus network connecting multiple buildings.
- **MAN** — a network spanning a city or metropolitan area.
- **WAN** — connects networks across large geographic distances; the internet is the best-known example.

These labels describe scope, not a strict speed ranking. A well-designed WAN can be faster than a poorly designed LAN.

## Common topologies
| Topology | Shape | Strength | Trade-off |
|---|---|---|---|
| Star | Devices connect to a central switch/AP | Easy to manage and expand | Central device is important |
| Bus | Devices share one backbone | Simple historical design | Shared medium and fault isolation issues |
| Ring | Each node connects to two neighbours | Predictable path in some designs | A break can disrupt a basic ring |
| Mesh | Nodes have multiple paths | Resilience and alternate routes | More links and complexity |
| Hybrid | Combination of designs | Fits real requirements | Needs thoughtful design |

```mermaid
graph TD
  Internet((Internet)) --> Router[Router / Firewall]
  Router --> Switch[Access Switch]
  Switch --> PC1[PC]
  Switch --> PC2[Server]
  Switch --> AP[Wi-Fi Access Point]
  AP --> Phone[Phone]
  AP --> Laptop[Laptop]
```

## Design questions
Before selecting a topology, ask: How many devices? What availability is needed? How much traffic? What is the budget? How will the network grow? Where should security boundaries sit?

**Mini mission:** draw your home or training-lab network. Label the modem/ONT, router, switch, access point and endpoints. If you don't know a component, mark it as an assumption and verify it.
