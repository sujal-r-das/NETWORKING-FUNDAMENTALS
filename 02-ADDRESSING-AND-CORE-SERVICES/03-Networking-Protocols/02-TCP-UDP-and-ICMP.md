# TCP, UDP and ICMP Explained

## TCP connection setup
TCP commonly establishes a connection using a three-way handshake: SYN → SYN-ACK → ACK. Data transfer then uses sequence numbers and acknowledgements. Connection teardown uses FIN/ACK exchanges (or RST for reset cases).

```mermaid
sequenceDiagram
 participant C as Client
 participant S as Server
 C->>S: SYN
 S-->>C: SYN-ACK
 C->>S: ACK
 C->>S: Application data
```

## UDP
UDP provides source/destination ports, length and checksum, but no built-in connection setup, retransmission or ordering. It is useful when low overhead and timeliness matter or when the application handles reliability.

## ICMP
ICMP reports network-layer errors and diagnostics. `ping` commonly uses Echo Request and Echo Reply. `traceroute`/`tracepath` use TTL/Hop Limit behaviour and related responses to reveal path information. Firewalls may filter ICMP, so a failed ping does not always prove a host is down.
