# Network Monitoring and Observability

Monitoring helps answer: Is the network available? Is it performing well? Where is the bottleneck? What changed?

## Key signals
- **Availability:** reachability, interface state, service checks.
- **Latency:** time for traffic to travel between endpoints.
- **Packet loss:** packets that fail to reach the destination.
- **Jitter:** variation in packet delay; important for voice/video.
- **Throughput:** actual data delivered over time.
- **Interface errors/drops:** clues about cabling, congestion, duplex or device limits.

## Common tools and protocols
- `ping`, `tracepath`, `mtr` — path and reachability diagnostics.
- `ss`, `ip -s link` — sockets and interface counters.
- SNMP — device monitoring and telemetry (secure versions/configuration matter).
- Syslog — central collection of device events.
- NetFlow/IPFIX — traffic-flow metadata, not full packet payload capture.
- Prometheus/Grafana — examples of metrics collection and visualisation ecosystems.

**Mini mission:** collect baseline ping latency and interface counters, then create a tiny table with timestamp, target, latency, loss and observation. Never treat one measurement as a complete performance diagnosis.
