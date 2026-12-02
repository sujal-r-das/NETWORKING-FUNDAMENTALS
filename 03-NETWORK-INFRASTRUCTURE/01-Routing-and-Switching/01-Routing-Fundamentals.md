# Routing Fundamentals

Routing is the process of selecting a path for IP packets between networks. Routers use routing tables to select a next hop or outgoing interface.

## Routing table concepts
| Term | Meaning |
|---|---|
| Connected route | Network directly attached to an interface |
| Static route | Manually configured route |
| Dynamic route | Learned through a routing protocol |
| Default route | Used when no more-specific route matches |
| Next hop | Router to which traffic is forwarded next |
| Metric | Value used to compare routes within a routing protocol/table context |

## Longest-prefix match
When multiple routes match a destination, routers generally choose the route with the longest (most specific) prefix. Route preference/administrative distance and metrics help choose between routes to the same prefix, depending on platform.

## Static vs dynamic routing
- Static routes are simple and predictable but require manual updates.
- Dynamic routing protocols exchange reachability information and adapt to topology changes.
- Common protocols include OSPF (interior gateway) and BGP (inter-domain).

## Ubuntu commands
```bash
ip route
ip route get 8.8.8.8
ip -6 route
```
