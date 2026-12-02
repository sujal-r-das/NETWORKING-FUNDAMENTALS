# Network Automation Basics

Network automation uses software to make configuration, validation and operations more repeatable.

Common approaches:
- **CLI scripting:** useful for small repeatable tasks, but fragile if output parsing is not handled carefully.
- **APIs:** allow systems to read and change network resources programmatically.
- **Configuration management:** tools such as Ansible apply desired configuration across devices.
- **Infrastructure as Code (IaC):** describes infrastructure declaratively so it can be reviewed and version-controlled.
- **CI/CD:** validates and deploys changes through controlled pipelines.

Good automation includes input validation, secrets management, backups, idempotency, logging, dry-run or plan review, approvals and rollback strategy.

**Mini mission:** write a script that gathers `ip addr`, `ip route` and `resolvectl status` into a timestamped report. Do not make configuration changes in your first automation exercise.
