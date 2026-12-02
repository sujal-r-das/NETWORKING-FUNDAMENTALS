# Secure Ubuntu Networking Checklist

## Inspect exposure
```bash
ss -tuln
sudo ufw status verbose
ip -br addr
```
Identify services listening on all interfaces and confirm they are intended.

## UFW basics
```bash
sudo ufw status
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status numbered
```
Before enabling a firewall on a remote server, ensure your SSH access is explicitly allowed and that you have console/recovery access. Rules should match your actual service requirements.

## Hardening checklist
- Keep packages and security updates current.
- Disable services that are not needed.
- Use SSH keys and restrict administrative access.
- Avoid exposing databases directly to the Internet.
- Use TLS for services that carry sensitive data.
- Monitor logs and back up configuration.
- Test changes in a safe environment first.
