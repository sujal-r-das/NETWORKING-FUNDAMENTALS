# IPv6 Addressing Fundamentals

IPv6 uses 128-bit addresses written in hexadecimal groups separated by colons, for example `2001:db8:1::10`. The `2001:db8::/32` block is reserved for documentation examples.

## Shortening rules
- Leading zeros in a group may be omitted: `0db8` becomes `db8`.
- One consecutive run of zero groups may be compressed using `::` once.

## Common IPv6 address types
| Type | Purpose |
|---|---|
| Global unicast | Globally routable addressing |
| Link-local (`fe80::/10`) | Communication on the local link |
| Unique local (`fc00::/7`) | Private internal addressing |
| Multicast (`ff00::/8`) | One-to-many delivery |
| Loopback (`::1`) | Local host |
| Unspecified (`::`) | No address / unspecified source |

## IPv6 notes
- IPv6 has no broadcast; multicast is used for related functions.
- Neighbor Discovery replaces ARP functionality and supports other link operations.
- SLAAC and DHCPv6 can be used for address configuration.
- NAT is not a fundamental requirement for IPv6 address conservation.

## Ubuntu commands
```bash
ip -6 addr
ip -6 route
ping -6 -c 4 2606:4700:4700::1111
```
