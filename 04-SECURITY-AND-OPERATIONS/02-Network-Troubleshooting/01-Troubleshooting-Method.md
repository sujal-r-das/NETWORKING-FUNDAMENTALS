# Network Troubleshooting Method

Use a repeatable process rather than changing several settings at once.

## Troubleshooting workflow
1. **Identify:** define the issue, start time and affected users/services.
2. **Scope:** one device, one VLAN, one site or all users?
3. **Collect:** IP settings, link state, routes, DNS and error messages.
4. **Isolate:** test one layer/path at a time.
5. **Hypothesise:** state the most likely cause and a test.
6. **Change:** make one controlled change.
7. **Verify:** confirm service restoration and check for side effects.
8. **Document:** root cause, evidence, fix and prevention.

## A practical test ladder
```mermaid
flowchart TD
 A[Check cable / Wi-Fi link] --> B[Check IP and subnet]
 B --> C[Check default gateway]
 C --> D[Test external IP]
 D --> E[Test DNS name]
 E --> F[Check port and application]
```

## Avoid these mistakes
- Assuming a failed ping means the server is down.
- Changing DNS when the host has no route.
- Ignoring subnet masks or default gateways.
- Making multiple changes before identifying the cause.
- Forgetting to verify and document the result.
