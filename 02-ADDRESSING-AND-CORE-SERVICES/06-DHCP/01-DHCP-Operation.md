# Dynamic Host Configuration Protocol (DHCP)

DHCP automatically supplies network configuration to clients, reducing manual configuration and address conflicts. DHCPv4 commonly uses UDP 67 (server) and 68 (client).

## DORA process
1. **Discover:** client broadcasts to find DHCP servers.
2. **Offer:** server offers an address and configuration.
3. **Request:** client requests the offered lease.
4. **Acknowledgement:** server confirms the lease.

```mermaid
sequenceDiagram
 participant C as DHCP Client
 participant S as DHCP Server
 C->>S: DHCPDISCOVER (broadcast)
 S-->>C: DHCPOFFER
 C->>S: DHCPREQUEST
 S-->>C: DHCPACK
```

## Common options
| Option | Information |
|---|---|
| 1 | Subnet mask |
| 3 | Router / default gateway |
| 6 | DNS servers |
| 15 | Domain name |
| 51 | IP address lease time |
| 54 | DHCP server identifier |

DHCP can also provide additional configuration such as NTP servers and routes depending on the environment.
