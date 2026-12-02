# Network Device Labs

## Lab 1 — Identify local interfaces
```bash
ip -br link
ip -br addr
```
Record interface names, state and assigned IP addresses.

## Lab 2 — Identify the default gateway
```bash
ip route
ip route get 1.1.1.1
```
Identify the default route and outgoing interface.

## Lab 3 — Inspect neighbour (ARP/NDP) entries
```bash
ip neigh
```
Entries may be REACHABLE, STALE, DELAY or FAILED. IPv4 uses ARP; IPv6 uses Neighbor Discovery.

## Lab 4 — Inspect listening services
```bash
ss -tuln
sudo ss -tulpn
```
Use elevated privileges only when process details are required.

## Lab report
Objective · topology · commands · observations · result · issue encountered · conclusion.
