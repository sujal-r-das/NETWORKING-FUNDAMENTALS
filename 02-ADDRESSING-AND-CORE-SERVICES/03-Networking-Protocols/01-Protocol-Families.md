# Networking Protocol Families

A protocol defines message formats, communication rules and expected behaviour between systems. Protocols cooperate across layers.

## Common protocols
| Protocol | Purpose | Common transport / note |
|---|---|---|
| IP | Addressing and packet delivery | IPv4 / IPv6 |
| TCP | Reliable, ordered byte stream | TCP |
| UDP | Lightweight datagrams | UDP |
| ICMP | Network control and diagnostics | IP protocol, not TCP/UDP |
| ARP | IPv4-to-MAC resolution on local link | Ethernet link |
| DNS | Name resolution | Usually UDP/TCP 53 |
| DHCPv4 | Automatic IPv4 configuration | UDP 67/68 |
| HTTP | Web application protocol | TCP 80 traditionally |
| HTTPS | HTTP protected by TLS | TCP 443 traditionally; HTTP/3 uses QUIC over UDP 443 |
| SSH | Secure remote shell | TCP 22 |
| SMTP | Email transfer/submission | TCP ports vary by use |
| NTP | Clock synchronisation | UDP 123 |

## TCP vs UDP
| Feature | TCP | UDP |
|---|---|---|
| Setup | Connection-oriented | Connectionless |
| Delivery | Reliable, ordered byte stream | Best-effort datagrams |
| Mechanisms | Sequence numbers, ACKs, retransmission, flow/congestion control | Minimal transport mechanisms |
| Typical uses | SSH, traditional HTTPS, file transfer | DNS, voice/video, QUIC transport |

UDP does not guarantee delivery or order by itself. Applications may implement their own recovery.
