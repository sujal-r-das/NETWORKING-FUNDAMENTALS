# Zero Trust and Network Segmentation

Zero Trust is a security approach that avoids automatically trusting a user or device simply because it is inside a network. Access decisions should consider identity, device posture, context and policy, then grant only the access required.

Practical network controls include:
- Separate user, server, guest, IoT and management networks.
- Restrict east-west traffic between internal segments.
- Use identity-aware access and MFA for administration.
- Keep network devices patched and configuration backups protected.
- Log important access decisions and review them.

Segmentation reduces blast radius but does not replace endpoint security, identity controls or monitoring.

**Threat-model mission:** imagine a guest device is compromised. Draw which systems it can reach in your proposed network and change the design so it cannot directly access staff laptops or servers.
