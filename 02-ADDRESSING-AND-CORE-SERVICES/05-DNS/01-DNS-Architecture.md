# Domain Name System (DNS)

DNS translates human-readable names into records used by applications, most commonly IP addresses. It is a distributed, hierarchical naming system.

## Resolution path
1. Application asks the local stub resolver.
2. The configured recursive resolver checks its cache.
3. If needed, it queries the DNS hierarchy: root → TLD → authoritative server.
4. The authoritative server returns the requested record.
5. The recursive resolver caches the answer according to its TTL and returns it.

```mermaid
flowchart TD
 Client --> Recursive[Recursive Resolver]
 Recursive --> Root[Root DNS]
 Root --> TLD[TLD DNS]
 TLD --> Auth[Authoritative DNS]
 Auth --> Recursive
 Recursive --> Client
```

## Common DNS record types
| Record | Purpose |
|---|---|
| A | Name to IPv4 address |
| AAAA | Name to IPv6 address |
| CNAME | Alias to another name |
| MX | Mail exchanger |
| NS | Authoritative name server |
| TXT | Text data; often verification and email policy |
| PTR | Reverse lookup |
| SOA | Zone authority and timing metadata |
| SRV | Service location |

DNS usually uses UDP port 53 for ordinary queries and TCP 53 for cases such as zone transfers or responses requiring TCP. Encrypted DNS options include DoT and DoH.
