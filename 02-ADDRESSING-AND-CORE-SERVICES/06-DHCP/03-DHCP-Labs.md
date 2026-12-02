# DHCP Labs

## Lab 1 — Inspect your current lease configuration
```bash
ip -4 addr
ip route
resolvectl status
```
Record address, prefix, gateway and DNS servers.

## Lab 2 — Inspect NetworkManager connections
```bash
nmcli device status
nmcli connection show
nmcli connection show --active
```

## Lab 3 — Renew a DHCP lease (NetworkManager-managed interface)
Use the desktop network menu or reconnect the relevant NetworkManager connection. Avoid bringing down a remote interface if you are connected over SSH.

## Lab report
Identify the client configuration source, lease details if available, and whether gateway/DNS settings match the expected subnet.
