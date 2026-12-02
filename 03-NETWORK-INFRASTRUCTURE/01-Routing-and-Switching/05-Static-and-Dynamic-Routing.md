# Static and Dynamic Routing

A router selects a route using its routing table. The most specific matching prefix (longest-prefix match) is generally preferred, with administrative preference and metrics used to choose among competing routes according to the platform.

- **Static route:** manually configured; predictable and simple, but requires manual updates as networks change.
- **Dynamic routing:** routers exchange reachability information and recalculate paths.
- **OSPF:** link-state interior gateway protocol commonly used within an organisation.
- **BGP:** path-vector protocol used to exchange routing information between autonomous systems and in some internal designs.

## Ubuntu route inspection
```bash
ip route
ip route get 8.8.8.8
ip -6 route
```

A default route (`0.0.0.0/0` for IPv4) is used when no more-specific route matches. Routing decisions are separate from DNS name resolution.

**Mini mission:** inspect `ip route`. Identify the default route, interface and next-hop address. Explain what would happen if the default route disappeared.
