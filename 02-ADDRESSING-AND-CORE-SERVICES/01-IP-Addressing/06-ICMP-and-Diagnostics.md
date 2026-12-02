# ICMP and Network Diagnostics

ICMP carries control and diagnostic messages for IP networks. It is not an application transport protocol like TCP or UDP.

- **Echo request/reply** powers the common `ping` test.
- **Destination unreachable** indicates that delivery could not be completed for a reported reason.
- **Time exceeded** is used when a packet's TTL (IPv4) or Hop Limit (IPv6) reaches zero; traceroute-style tools use this behaviour.

## Useful Ubuntu commands
```bash
ping -c 4 1.1.1.1
tracepath example.com
traceroute example.com   # install traceroute if it is not present
ip route get 1.1.1.1
```

A failed ping does not automatically mean a host is down: firewalls may block echo traffic. Likewise, a successful ping proves only that ICMP echo worked along that path at that moment; it does not prove that a web service is healthy.

**Mini mission:** compare `ping -c 4` to your gateway and a public IP. Record latency and packet loss. If one fails, list at least two possible explanations before drawing a conclusion.
