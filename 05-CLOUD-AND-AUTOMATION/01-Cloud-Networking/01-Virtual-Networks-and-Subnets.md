# Virtual Networks and Subnets

Cloud providers offer logically isolated virtual networks. A virtual network has an address range, subnets, route tables, gateways and security controls. The provider's exact implementation and terminology vary.

A subnet is commonly associated with an availability zone or failure domain. Public/private is usually a routing and reachability design choice, not a magical property of the subnet name.

## Design principles
- Plan non-overlapping CIDR ranges across environments and connected networks.
- Separate public entry points from private application and data tiers.
- Keep administrative access restricted.
- Use private connectivity where appropriate.
- Design for multiple availability zones when resilience requires it.

**Mini mission:** plan address ranges for dev, test and production. Ensure they do not overlap with your home or office networks if VPN connectivity may be needed later.
