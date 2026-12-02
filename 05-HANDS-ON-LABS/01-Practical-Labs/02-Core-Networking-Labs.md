# Core Networking Labs

## Lab 1 — Interface inspection
```bash
ip link
ip addr
ip -s link
```
Explain interface state, MTU, address and counters.

## Lab 2 — Connectivity tests
```bash
ping -c 4 <default-gateway-ip>
ping -c 4 1.1.1.1
ping -c 4 example.com
```
Compare local, IP and name-based connectivity. ICMP filtering can affect results.

## Lab 3 — Route selection
```bash
ip route
ip route get 1.1.1.1
```
Explain next hop and selected interface.

## Lab 4 — DNS investigation
```bash
dig example.com
dig example.com A
dig example.com AAAA
dig example.com MX
```

## Lab 5 — Socket inspection
```bash
ss -tuln
sudo ss -tulpn
```
Identify listening services and ports.

## Lab 6 — Path discovery
```bash
tracepath example.com
```
If unavailable, install `traceroute`. Explain why some hops may not respond.
