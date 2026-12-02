# Switching, VLANs and Trunks

## VLAN
A Virtual LAN logically separates a switched network into distinct Layer 2 broadcast domains. Devices in different VLANs generally need Layer 3 routing to communicate.

## Access vs trunk ports
- **Access port:** carries traffic for one configured VLAN, typically for an endpoint.
- **Trunk port:** carries multiple VLANs between network devices using VLAN tagging (commonly IEEE 802.1Q).

## Why use VLANs?
- Separate user, server, guest and management traffic.
- Reduce broadcast-domain size.
- Apply different security and quality-of-service policies.

## Inter-VLAN routing
Traffic between VLANs requires a Layer 3 device, such as a router-on-a-stick design or Layer 3 switch with switched virtual interfaces (SVIs). Firewall policy can control which VLANs may communicate.

```mermaid
flowchart TD
 PC1[User PC - VLAN 10] --> SW[Managed Switch]
 PC2[Server - VLAN 20] --> SW
 SW --> L3[Layer 3 Gateway]
 L3 --> FW[Firewall / Other Networks]
```
