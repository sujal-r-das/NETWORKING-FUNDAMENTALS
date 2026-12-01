# Protocols and Network Devices by OSI Layer

The table below gives common examples often associated with each OSI layer. Some technologies perform functions across more than one layer, so these are learning associations rather than strict boundaries.

| Layer | Common protocols / standards / examples | Common devices or functions |
|---|---|---|
| 7 – Application | HTTP, HTTPS, FTP, SMTP, DNS | Browser, email client, application service |
| 6 – Presentation | TLS/SSL functions, JPEG, PNG, MPEG, UTF-8 | Encoding, encryption and compression functions |
| 5 – Session | RPC, NetBIOS session services | Application session management |
| 4 – Transport | TCP, UDP | Layer 4 firewall, Layer 4 load balancer |
| 3 – Network | IPv4, IPv6, ICMP, OSPF, BGP | Router, Layer 3 switch |
| 2 – Data Link | Ethernet, Wi-Fi MAC, PPP, IEEE 802.1Q | Switch, bridge, NIC |
| 1 – Physical | Ethernet PHY, fiber, copper, radio signalling | Cable, connector, repeater, transceiver, hub |

## Important distinctions

- **IP address:** Logical address used at the Network layer.
- **MAC address:** Link-layer address used for local network delivery.
- **Port number:** Identifies a communication endpoint/process at the Transport layer.
- **Router:** Typically forwards packets using IP routing information.
- **Switch:** A traditional Layer 2 switch forwards Ethernet frames using MAC address information.
- **Access point:** Bridges wireless clients to a wired LAN; it involves both physical and data-link functions.

## Quick memory check

- Need to route between networks? Think **Layer 3**.
- Need to forward a frame within a LAN? Think **Layer 2**.
- Need to identify an application process using a port? Think **Layer 4**.
- Need to check a cable, radio signal or link light? Start at **Layer 1**.
