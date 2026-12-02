# Port and Service Troubleshooting

## A connection checklist
1. Is the destination host reachable by IP?
2. Is the service running?
3. Is it listening on the expected address and port?
4. Is the client using the correct destination port?
5. Do host firewall, network firewall or security groups allow the traffic?
6. Is the service bound to loopback only (`127.0.0.1`) rather than the required interface?
7. Are return routes and NAT rules correct?

## Useful commands
```bash
sudo ss -tulpn
systemctl status <service-name>
sudo ufw status verbose
nc -vz <host> <port>
```
Use `nc` only to test systems you are authorised to access. A timeout often suggests filtering or routing; connection refused often means the host is reachable but no service accepts the port (or an active reject rule exists).
