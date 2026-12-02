# Network Performance and Core Troubleshooting

## Performance measures
| Measure | What it tells you | Common impact |
|---|---|---|
| Bandwidth | Link capacity | Limits maximum transfer rate |
| Throughput | Actual transfer rate | Congestion, protocol overhead |
| Latency | Delay | Distance, queues, processing |
| Jitter | Delay variation | Voice/video quality |
| Packet loss | Missing packets | Retransmissions, choppy media |

## Troubleshooting sequence
1. Define the symptom and scope: one device, one subnet or everyone?
2. Check physical/Wi-Fi link and interface state.
3. Verify IP address, prefix and default gateway.
4. Test local gateway reachability.
5. Test an external IP address.
6. Test DNS name resolution.
7. Check routes, ports, firewall policy and service health.
8. Record evidence and confirm the fix.

## Ubuntu commands
```bash
ip -br link                 # interface state
ip -br addr                 # assigned addresses
ip route                   # routing table
ping -c 4 <gateway-ip>      # local gateway test
tracepath example.com       # path discovery (install if needed)
ss -s                       # socket summary
```

## Important distinction
If `ping 1.1.1.1` works but `ping example.com` fails, investigate DNS. If both fail, DNS alone is unlikely to be the root cause. ICMP may be filtered, so use multiple tests.
