# Subnet Masks, Gateways and NAT

## Subnet mask / prefix
The prefix length tells a host which bits identify the network. Example: `/24` equals `255.255.255.0`. A host compares its own network prefix with the destination to decide whether to send directly or use a router.

## Default gateway
The default gateway is the next-hop router used when no more specific route matches. A host sends the Ethernet frame to the gateway's MAC address while keeping the remote destination IP in the IP packet.

## NAT and PAT
- **NAT:** translates IP address information between address realms.
- **PAT (NAT overload):** maps many private connections to a public address using transport ports.
- NAT is commonly used for IPv4 Internet access, but it is not the same thing as a firewall.

```mermaid
flowchart LR
 PC[Private host 192.168.1.20] --> R[Router performs PAT]
 R --> WAN[Public address on Internet]
 WAN --> S[Internet server]
```

## Ubuntu inspection
```bash
ip -br addr
ip route
ip route get 8.8.8.8
```
