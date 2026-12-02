# DHCPv6 and IPv6 Autoconfiguration

IPv6 hosts can configure addresses using **SLAAC** (Stateless Address Autoconfiguration), DHCPv6, or a combination depending on network design and router advertisements.

Router Advertisements (RAs), part of IPv6 Neighbour Discovery, communicate prefix and configuration information. DHCPv6 can provide additional configuration such as DNS server information, depending on client and network configuration.

Do not assume DHCPv6 works exactly like DHCPv4: IPv6 default-router discovery is performed through Router Advertisements, not a DHCPv6 default-gateway option.

## What to inspect
```bash
ip -6 addr
ip -6 route
resolvectl status
```

**Mini mission:** inspect your IPv6 addresses and routes. Identify link-local addresses (often beginning `fe80::`) and any global or unique-local address. If IPv6 is not enabled on your network, document that instead of inventing results.
