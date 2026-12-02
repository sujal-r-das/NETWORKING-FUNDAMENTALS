# Firewalls, ACLs and VPNs

## Rule design checklist
1. Identify source, destination, protocol and port.
2. Define the business reason and owner.
3. Allow the narrowest required traffic.
4. Keep rule order and default behaviour clear.
5. Log useful denied/allowed events without overwhelming logs.
6. Review and remove obsolete rules.

## VPN concepts
A Virtual Private Network creates a protected tunnel over another network. Common technologies include IPsec and TLS-based VPNs. VPNs can provide remote-access or site-to-site connectivity.

## Segmentation example
| Zone | Example policy intent |
|---|---|
| Guest Wi-Fi | Internet only; no internal access |
| User LAN | Approved application access |
| Server VLAN | Only required inbound service ports |
| Management | Restricted administrator access |

## Security group vs network ACL (cloud concept)
Cloud platforms commonly offer instance/workload-level security groups and subnet-level network ACLs. Their statefulness, rule ordering and scope vary by provider; read the platform's exact documentation before designing policy.
