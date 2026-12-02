# Lab 08: The Great Network Troubleshooting Game

Pick one scenario and solve it with evidence. Do not jump straight to rebooting everything.

### Scenario A — Connected, no internet
The laptop has Wi-Fi but cannot open websites. Check address, gateway, public IP reachability and DNS separately.

### Scenario B — IP works, name fails
A service is reachable by IP but not hostname. Investigate resolver configuration, record type, cache and DNS reachability.

### Scenario C — One app is unreachable
Other websites work. Check the target hostname, route, destination port, TLS certificate and application status.

### Scenario D — Slow video calls
Investigate latency, jitter, packet loss, Wi-Fi signal, congestion and competing traffic.

## Score card
- 10 points: define the scope clearly.
- 10 points: collect relevant evidence.
- 10 points: test a reasonable hypothesis.
- 10 points: identify the likely fault without overclaiming.
- 10 points: propose a fix and a verification step.

Write the commands, outputs (redacted), conclusion and what you would monitor afterward.
