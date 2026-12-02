# Networking Troubleshooting Case Studies

## Case 1 — Website opens by IP but not by name
**Evidence:** connectivity to a known IP works; DNS query fails.
**Likely area:** DNS resolver path, configuration or upstream DNS.
**Next tests:** `resolvectl status`, `dig example.com`, query a known alternate resolver if permitted.

## Case 2 — Laptop has 169.254.x.x
**Evidence:** IPv4 link-local address rather than expected DHCP lease.
**Likely area:** DHCP server, VLAN, relay or local link.
**Next tests:** check Wi-Fi/Ethernet association, VLAN, DHCP scope and relay.

## Case 3 — Server reachable but application unavailable
**Evidence:** host responds, but client cannot connect to service port.
**Likely area:** application process, listening address, host firewall, network ACL/security group.
**Next tests:** `systemctl status`, `ss -tulpn`, firewall and service logs.

## Incident report template
- Impact and scope
- Timeline
- Evidence collected
- Root cause (confirmed vs suspected)
- Resolution and verification
- Prevention / follow-up actions
