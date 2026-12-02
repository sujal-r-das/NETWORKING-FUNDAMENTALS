# Ubuntu Networking Lab Environment

## Safety and scope
Use your own Ubuntu machine, a local virtual machine or a lab network you are authorised to test. Do not scan or capture traffic on networks without permission. Redact public IPs, internal hostnames, MAC addresses and SSIDs before publishing output.

## Install useful tools
```bash
sudo apt update
sudo apt install iproute2 iputils-ping dnsutils traceroute tcpdump net-tools
```
Some tools may already be installed. Prefer modern `ip` and `ss` commands over legacy utilities when possible.

## Baseline capture
```bash
ip -br link
ip -br addr
ip route
ip neigh
resolvectl status
ss -tuln
```
Save observations in a lab journal.
