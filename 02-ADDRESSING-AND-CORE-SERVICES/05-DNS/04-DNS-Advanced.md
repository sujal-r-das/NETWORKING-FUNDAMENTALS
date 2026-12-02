# DNS Deep Dive: Caching, Delegation and Security

DNS is a distributed, hierarchical naming system. A recursive resolver performs work for a client, while authoritative name servers publish records for a zone. Delegation connects the DNS hierarchy through NS records and glue records where needed.

## Common record types
- **A / AAAA** — IPv4 / IPv6 address.
- **CNAME** — alias to another DNS name.
- **MX** — mail exchanger for a domain.
- **NS** — authoritative name servers for a zone.
- **TXT** — text data, often used for verification and email policy.
- **PTR** — reverse lookup mapping an address to a name.
- **SRV** — service location information.

## Caching and TTL
Resolvers cache answers according to TTL values. Caching improves speed and reduces repeated queries, but changes may not be visible everywhere until cached records expire. Negative answers can also be cached.

## DNS security concepts
DNSSEC provides data-origin authentication and integrity for DNS data; it does not encrypt DNS queries. DoT and DoH encrypt the transport between a client and resolver, but do not by themselves prove that every returned record is trustworthy.

## Ubuntu tools
```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig +trace example.com
resolvectl status
```

**DNS detective mission:** query A, AAAA and MX records for a domain you are allowed to inspect. Compare TTL values and explain why two clients may temporarily receive different cached answers.
