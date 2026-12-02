# DNS Labs and Troubleshooting

## Install tools on Ubuntu
```bash
sudo apt update
sudo apt install dnsutils
```

## Lab 1 — Query records
```bash
dig example.com A
dig example.com MX
host example.com
```
Record answer, status and TTL.

## Lab 2 — Compare resolvers
```bash
dig example.com @1.1.1.1
dig example.com @8.8.8.8
```
Different answers can occur due to caching, geographic routing or policy.

## Troubleshooting
- IP works but names fail: check resolver configuration and DNS reachability.
- NXDOMAIN: queried name does not exist according to that DNS view.
- SERVFAIL: resolver could not complete resolution; investigate upstream/authoritative issues.
- Stale result: inspect TTL and caches.
- Check local configuration: `resolvectl status` (on systemd-resolved systems).
