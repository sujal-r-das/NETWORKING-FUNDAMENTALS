# Ports and Services

An IP address identifies a host/interface; a transport port identifies an application endpoint on that host. A socket is commonly described by protocol, IP address and port.

## Port ranges (IANA convention)
| Range | Name |
|---|---|
| 0–1023 | System / well-known |
| 1024–49151 | User / registered |
| 49152–65535 | Dynamic / private (often ephemeral) |

## Common ports
| Port | Protocol | Service |
|---:|---|---|
| 20/21 | TCP | FTP data/control (active-mode details vary) |
| 22 | TCP | SSH |
| 25 | TCP | SMTP relay |
| 53 | UDP/TCP | DNS |
| 67/68 | UDP | DHCPv4 server/client |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 443 | TCP/UDP | HTTPS over TCP; HTTP/3 uses QUIC/UDP |
| 445 | TCP | SMB |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 3389 | TCP/UDP | RDP |

Ports are conventions, not proof of what is running. A service can use a different port if configured.
