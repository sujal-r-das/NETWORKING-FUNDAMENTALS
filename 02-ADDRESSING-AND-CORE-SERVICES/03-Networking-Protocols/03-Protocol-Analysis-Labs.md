# Protocol Analysis Labs

## Lab 1 — Observe DNS traffic (optional packet capture)
Install Wireshark or `tcpdump` only if needed and capture on your own device/network.
```bash
sudo apt update
sudo apt install tcpdump
sudo tcpdump -ni any port 53
```
In another terminal, run `dig example.com`. Stop capture with Ctrl+C.

## Lab 2 — Inspect TCP/UDP sockets
```bash
ss -tuna
ss -tlpn
```

## Lab 3 — Test ICMP reachability
```bash
ping -c 4 1.1.1.1
```
Compare packet loss and round-trip time. Remember that ICMP can be filtered.

## Lab 4 — Trace a path
```bash
sudo apt install traceroute
traceroute example.com
```
Some hops may not respond because routers rate-limit or filter probe traffic.
