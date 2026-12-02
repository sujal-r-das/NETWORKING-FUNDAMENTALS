# Lab 06: First Steps with Wireshark

Wireshark is a packet analyser that lets you inspect traffic visible to the selected capture interface. Capture only traffic you own or are authorised to inspect.

## Suggested safe exercise
1. Install Wireshark using your Ubuntu package manager or the official project instructions.
2. Start a capture on your active interface.
3. Visit a test website or run `ping` to a permitted target.
4. Stop the capture and save it locally.
5. Try display filters:
   - `dns` — DNS packets.
   - `icmp` — ICMP traffic.
   - `tcp` — TCP traffic.
   - `tcp.port == 443` — TCP traffic using port 443.
   - `ip.addr == 192.168.1.1` — traffic involving an example IP (replace it).
6. Select a packet and inspect Ethernet, IP and transport headers.

## What to notice
- DNS query and response fields.
- Source and destination IP addresses.
- TCP SYN, SYN-ACK and ACK handshake flags when visible.
- Retransmissions, resets and timing.

HTTPS payload is encrypted; a packet capture normally shows metadata and encrypted records, not readable page contents. Be careful with captures: they may contain personal or confidential metadata.
