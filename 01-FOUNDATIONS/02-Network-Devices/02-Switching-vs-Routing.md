# Switching vs Routing

| Feature | Switching | Routing |
|---|---|---|
| Main identifier | Destination MAC address | Destination IP address |
| Typical scope | Same VLAN / LAN | Between IP networks |
| Data unit | Ethernet frame | IP packet |
| Information used | MAC address table | Routing table |
| Example | PC to printer in same VLAN | Office LAN to Internet |

## Example
PC-A `192.168.10.10/24` sends to PC-B `192.168.10.20/24`: the hosts are in the same subnet, so the sender resolves the peer's MAC address and sends the frame through the switch.

PC-A sends to `8.8.8.8`: the destination is outside its subnet, so it sends the frame to the default gateway's MAC address. The router forwards the IP packet onward.

## Common misunderstandings
- A switch does not normally route between VLANs unless it supports Layer 3 routing and is configured for it.
- A router does not replace the need for switching inside most LANs.
- MAC addresses are used for local-link delivery; IP addresses support delivery across networks.
