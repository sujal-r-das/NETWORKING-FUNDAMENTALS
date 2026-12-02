# DNS Records, TTL and Caching

## TTL
Time To Live tells resolvers how long a record may be cached. A lower TTL can make planned changes propagate through caches sooner, but increases query volume. Existing cached data may remain until its TTL expires.

## Recursive vs authoritative
- A **recursive resolver** obtains answers for clients and commonly caches them.
- An **authoritative server** publishes records for a DNS zone.
- A **stub resolver** is the client-side component that sends queries to a resolver.

## Forward and reverse lookup
- Forward: name → address (`A` or `AAAA`).
- Reverse: address → name (`PTR`).

## Example commands
```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig -x 1.1.1.1
dig @1.1.1.1 example.com
```
