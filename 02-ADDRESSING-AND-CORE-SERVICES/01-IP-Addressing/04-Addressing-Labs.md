# IP Addressing Labs

## Lab 1 — Inspect assigned addresses
```bash
ip -br addr
ip addr show
```
Identify IPv4/IPv6 addresses and prefix lengths.

## Lab 2 — Inspect routes
```bash
ip route
ip -6 route
```
Find the default gateway and connected subnets.

## Lab 3 — Determine the route to a destination
```bash
ip route get 1.1.1.1
```
Record the selected interface and next hop.

## Lab 4 — Check neighbour discovery
```bash
ip neigh
```
Observe learned local-link neighbours after communicating with another local device.
