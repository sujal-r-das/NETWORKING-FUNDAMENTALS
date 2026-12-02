# Common Network Faults and Investigation

| Symptom | Check | Possible cause |
|---|---|---|
| No network link | `ip link`, cable/AP | Cable, NIC, switch port, Wi-Fi disabled |
| 169.254.x.x IPv4 | `ip addr`, DHCP logs | DHCP unavailable or client cannot reach it |
| Local network works, Internet fails | `ip route`, gateway test | Default route, router, ISP |
| IP works, domain fails | `dig`, resolver status | DNS configuration or resolver issue |
| One application fails | `ss`, `nc`, logs | Service stopped, wrong port, firewall |
| Slow connection | latency, loss, link stats | Congestion, interference, errors |
| Intermittent access | logs, route changes | Wi-Fi roaming, unstable link, duplicate IP |

## Ubuntu diagnostic bundle
```bash
ip -br link
ip -br addr
ip route
ip neigh
resolvectl status
ss -tuln
```
Review output before sharing; it can reveal internal IPs, interface names and network details.
