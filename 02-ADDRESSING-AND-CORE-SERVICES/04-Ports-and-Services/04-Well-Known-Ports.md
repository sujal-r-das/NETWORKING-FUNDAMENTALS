# Well-Known Ports Field Guide

Ports help a host deliver transport traffic to the correct application endpoint. A port number alone does not guarantee which service is running; verify the actual listener.

| Port | Common service | Typical transport |
|---:|---|---|
| 20/21 | FTP data/control (active-mode details vary) | TCP |
| 22 | SSH | TCP |
| 25 | SMTP relay | TCP |
| 53 | DNS | UDP and TCP |
| 67/68 | DHCPv4 server/client | UDP |
| 80 | HTTP | TCP (HTTP/3 differs) |
| 123 | NTP | UDP |
| 143 | IMAP | TCP |
| 443 | HTTPS | TCP; HTTP/3 uses QUIC over UDP 443 |
| 445 | SMB | TCP |
| 3389 | RDP | TCP/UDP depending on implementation |

## Inspect listeners on Ubuntu
```bash
ss -tulpen
sudo ss -lntp
sudo lsof -i -P -n
```

**Security reminder:** expose only services that are needed. Prefer encrypted alternatives and restrict administrative services to trusted networks or VPN access.

**Mini mission:** find one listening service on your machine. Record its protocol, local address, port and process (if visible). Do not stop services unless you know what they do.
