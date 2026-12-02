# Network Security Principles

Network security protects systems and data from unauthorised access, misuse and disruption. A strong design uses multiple layers of prevention, detection and response.

## Core principles
- **Least privilege:** allow only the access required.
- **Defence in depth:** use multiple independent controls.
- **Segmentation:** separate systems by role and trust level.
- **Secure defaults:** deny unnecessary inbound access.
- **Visibility:** log and monitor important events.
- **Resilience:** prepare backups, recovery and incident procedures.

## Common controls
| Control | Purpose |
|---|---|
| Firewall | Enforce traffic rules |
| IDS | Detect suspicious activity |
| IPS | Detect and block selected threats |
| VPN | Protect traffic across untrusted networks |
| NAC | Control which devices join a network |
| MFA | Strengthen identity verification |
| Network segmentation | Limit lateral movement |
| TLS | Protect data in transit |

## Firewall types
- Stateless packet filtering evaluates packets individually.
- Stateful firewalls track connection state.
- Next-generation firewalls may add application awareness and threat inspection.

## Important distinction
NAT is address translation; it is not a replacement for firewall policy. Encryption protects data confidentiality/integrity in transit but does not prove an endpoint is trustworthy.
