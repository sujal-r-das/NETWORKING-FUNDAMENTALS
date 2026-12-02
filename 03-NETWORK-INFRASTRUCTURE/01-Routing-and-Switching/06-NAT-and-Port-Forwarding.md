# NAT, PAT and Port Forwarding

Network Address Translation (NAT) modifies address information as packets pass through a network device. In many home and small-office networks, private IPv4 devices share one public IPv4 address using **PAT** (Port Address Translation), which tracks transport ports to distinguish connections.

- **Static NAT:** a fixed mapping between addresses.
- **Dynamic NAT:** maps from a pool of public addresses.
- **PAT/NAPT:** many private endpoints share an address using port mappings.
- **Port forwarding:** directs selected inbound traffic to an internal host/service.

NAT is not the same thing as a firewall. NAT may reduce direct inbound reachability in common setups, but security policy must still be enforced explicitly.

**Mini mission:** draw how a laptop with a private address reaches a public website through a home router. Label the inside address, translated public address and source port. Do not expose a service to the internet just to experiment; use a controlled lab.
