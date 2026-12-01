# Basic Network Troubleshooting Using the OSI Model

The OSI model can help organize troubleshooting. Start with the symptoms and test the most likely layer; you do not have to troubleshoot strictly from Layer 1 every time.

| Layer | Example symptom | What to check |
|---|---|---|
| 7 – Application | One website or application does not work | Application settings, service status, URL, application logs |
| 6 – Presentation | Data cannot be decoded or secure connection fails | Supported formats, certificates, TLS configuration, encoding |
| 5 – Session | Session repeatedly disconnects or expires | Login/session timeout, session state, application logs |
| 4 – Transport | Connection or port is unreachable | TCP/UDP choice, listening service, port rules, firewall |
| 3 – Network | Cannot reach a remote IP network | IP address, subnet mask/prefix, default gateway, routes |
| 2 – Data Link | Local link or LAN communication fails | Link status, Wi-Fi association, VLAN, MAC learning |
| 1 – Physical | No link light or weak wireless signal | Power, cable, connector, port, signal and physical damage |

## Simple troubleshooting workflow

1. **Describe the problem:** What works, what fails, and when did it start?
2. **Check physical connectivity:** Cable, power, Wi-Fi signal and link status.
3. **Check local network details:** IP address, subnet and default gateway.
4. **Test reachability:** Try reaching the gateway and then a known remote IP.
5. **Check name resolution:** If an IP works but a domain name does not, investigate DNS.
6. **Check transport and service:** Confirm the required service is running and the port is reachable.
7. **Check the application:** Review configuration, authentication and application logs.

## Useful Ubuntu commands

| Command | Purpose |
|---|---|
| `ip addr` | Display network interfaces and IP addresses |
| `ip route` | Display the routing table |
| `ping <ip-or-hostname>` | Test reachability using ICMP where permitted |
| `ip link` | Show link/interface state |
| `ss -tuln` | Show listening TCP/UDP sockets |
| `traceroute <hostname>` | Show the path toward a destination (install if needed) |
| `dig <domain>` | Query DNS (install if needed) |

> A failed ping does not always mean a host is down; ICMP may be blocked. Use multiple tests and interpret results in context.
