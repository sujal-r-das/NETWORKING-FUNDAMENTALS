# VLANs and Inter-VLAN Routing

A VLAN creates a separate Layer 2 broadcast domain on a managed switch. VLANs help organise users, services and security zones without requiring a separate physical switch for every group.

- **Access port:** usually carries traffic for one configured VLAN to an endpoint.
- **Trunk port:** carries multiple VLANs, commonly using IEEE 802.1Q tags.
- **Native VLAN:** the VLAN associated with untagged frames on an 802.1Q trunk; configure consistently and deliberately.
- **Inter-VLAN routing:** Layer 3 routing that allows selected communication between VLANs.

```mermaid
flowchart TD
  R[Layer 3 Router / Switch] --> SW[Managed Switch]
  SW --> A[Access port: VLAN 10 - Users]
  SW --> B[Access port: VLAN 20 - Servers]
  SW --> C[Access point: VLAN 30 - Guest Wi-Fi]
```

VLAN separation is not a complete security boundary by itself. Use firewall/ACL policy to control traffic between VLANs and verify management-plane access.

**Design mission:** create a three-VLAN plan for staff, servers and guests. Choose subnets, default gateways and which flows should be allowed. Draw the topology and explain the policy.
