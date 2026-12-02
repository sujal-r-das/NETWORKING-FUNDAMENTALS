# Networking Command Cheat Sheet (Ubuntu)

| Goal | Command | What it helps inspect |
|---|---|---|
| Addresses | `ip -br addr` | Short interface/address view |
| Routes | `ip route` | IPv4 routing table |
| IPv6 routes | `ip -6 route` | IPv6 routing table |
| Neighbours | `ip neigh` | ARP/NDP neighbour cache |
| Link state | `ip -s link` | Interface state and counters |
| Reachability | `ping -c 4 HOST` | ICMP echo test |
| Path | `tracepath HOST` | Path/MTU diagnostics |
| DNS | `dig NAME` | DNS query and response |
| Resolver | `resolvectl status` | systemd-resolved status |
| Sockets | `ss -tulpen` | Listening TCP/UDP sockets |
| HTTP | `curl -I URL` | Response headers/status |
| Capture | `sudo tcpdump -i IFACE` | Live packet capture (authorised traffic only) |

Replace `HOST`, `NAME`, `URL` and `IFACE` with real values. Some commands may need installation or elevated privileges. Review output before sharing it publicly.
