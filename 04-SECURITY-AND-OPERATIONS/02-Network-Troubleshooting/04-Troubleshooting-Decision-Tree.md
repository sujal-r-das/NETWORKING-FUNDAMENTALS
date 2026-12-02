# Troubleshooting Decision Tree

When a user says “the internet is down”, narrow the problem one layer at a time.

```mermaid
flowchart TD
 A[Start: what exactly fails?] --> B{Link / Wi-Fi connected?}
 B -- No --> C[Check cable, radio, adapter, AP]
 B -- Yes --> D{Has a valid IP and route?}
 D -- No --> E[Check DHCP, address, gateway]
 D -- Yes --> F{Can reach gateway?}
 F -- No --> G[Check local link, VLAN, gateway]
 F -- Yes --> H{Can reach public IP?}
 H -- No --> I[Check routing, firewall, ISP]
 H -- Yes --> J{Does DNS resolve?}
 J -- No --> K[Investigate resolver and DNS policy]
 J -- Yes --> L[Check target service, TLS, proxy, app]
```

## Evidence-first checklist
- Define scope: one device, one VLAN, one site or everyone?
- Capture exact error, timestamp and recent changes.
- Check physical/link state, IP configuration and routes.
- Test by IP and by hostname to separate routing from DNS.
- Check service port and application response.
- Change one thing at a time and record the result.

**Mission:** choose a scenario from `03-Case-Studies.md`. Write a hypothesis, a test, expected evidence and next step. Avoid random resets before collecting useful evidence.
