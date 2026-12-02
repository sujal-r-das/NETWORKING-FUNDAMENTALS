# Routing and Switching Labs

## Lab 1 — Read the local routing table
```bash
ip route
ip -6 route
```
Identify connected routes and default route.

## Lab 2 — Ask Linux how it will reach a destination
```bash
ip route get 8.8.8.8
```
Record source address, interface and gateway.

## Lab 3 — Trace the path
```bash
sudo apt update
sudo apt install traceroute
traceroute example.com
```

## Lab 4 — Inspect link statistics
```bash
ip -s link
```
Look for dropped packets and errors; counters need context and may be cumulative.
