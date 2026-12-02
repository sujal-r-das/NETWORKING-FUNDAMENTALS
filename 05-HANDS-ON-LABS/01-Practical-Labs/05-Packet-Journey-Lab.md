# Lab 05: Follow a Packet to a Website

## Objective
Observe the stages involved when your Ubuntu machine connects to a website.

## Tools
`ip`, `ip route`, `resolvectl`, `dig`, `ping`, `tracepath`, `curl`, `ss`.

## Procedure
1. Record your interface and address: `ip -br addr`.
2. Record the default route: `ip route`.
3. Inspect resolver configuration: `resolvectl status`.
4. Query DNS: `dig example.com`.
5. Check reachability: `ping -c 4 example.com` (remember ICMP may be filtered).
6. Inspect the path: `tracepath example.com`.
7. Inspect an HTTPS response: `curl -I https://example.com`.
8. Check active sockets while loading a page: `ss -tupn` (some process details may require elevated privileges).

## Lab report
- What IP address did DNS return?
- Which interface and gateway are used?
- Did the path reveal intermediate hops?
- What HTTP status did the server return?
- Which results were inconclusive, and why?

Never publish your public IP, private network details or sensitive command output without reviewing it first.
