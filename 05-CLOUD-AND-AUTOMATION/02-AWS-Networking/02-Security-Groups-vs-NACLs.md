# AWS Security Groups vs Network ACLs

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | Resource / network interface | Subnet |
| Behaviour | Stateful | Stateless |
| Rules | Allow rules | Allow and deny rules |
| Return traffic | Automatically tracked | Must be allowed by rules in both directions |
| Rule evaluation | All applicable allow rules | Ordered numbered rules; first match applies |

Use security groups as the primary resource-level control in many designs. Use NACLs for additional subnet-level guardrails when there is a clear requirement. Avoid overly broad rules such as allowing all ports from the internet.

**Mini mission:** write rules for a web tier that accepts HTTPS from the internet, an app tier that accepts traffic only from the web tier, and a database tier that accepts only the app tier's database port.
