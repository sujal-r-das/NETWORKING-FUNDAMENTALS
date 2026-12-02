# ARP and IPv6 Neighbour Discovery

## Why address resolution exists
IP identifies a destination at the network layer, but a device on an Ethernet LAN needs a link-layer destination address to deliver a frame to the next hop.

**ARP (Address Resolution Protocol)** maps an IPv4 address to a MAC address on a local network. A host checks its ARP cache; if no usable entry exists, it broadcasts an ARP request. The device owning the IPv4 address can reply with its MAC address.

For traffic outside the local subnet, the host resolves the **default gateway's** MAC address, not the remote server's MAC address.

## IPv6
IPv6 uses **Neighbour Discovery Protocol (NDP)**, which relies on ICMPv6 messages. It supports address resolution, router discovery and neighbour reachability functions. IPv6 does not use ARP.

## Ubuntu commands
```bash
ip neigh                 # show neighbour cache
ip -s neigh              # show neighbour state/statistics
ip route                 # inspect routes and default gateway
sudo ip neigh flush all  # flush cache; use only when you understand the impact
```

**Mini mission:** ping your default gateway, then inspect `ip neigh`. Identify the gateway IP, its link-layer address and neighbour state. Output varies by network and cache state.
