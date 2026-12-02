# CIDR and Subnetting Quick Reference

CIDR notation writes an IP address with a prefix length, such as `192.168.10.0/24`. The prefix says how many leading bits identify the network. The remaining bits are available for host addressing (with IPv4 network and broadcast reservations in conventional subnets).

| Prefix | Total IPv4 addresses | Traditional usable host addresses |
|---:|---:|---:|
| /24 | 256 | 254 |
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /29 | 8 | 6 |
| /30 | 4 | 2 |
| /31 | 2 | 2 on point-to-point links (RFC 3021) |
| /32 | 1 | Single host route |

Formula for conventional IPv4 subnet size: `2^(32 - prefix)` total addresses. For typical subnets with at least two host bits, usable hosts are total minus network and broadcast addresses. Special cases such as /31 and /32 differ.

**Worked example:** `192.168.5.0/26` has 64 addresses per block. The subnet ranges begin at `.0`, `.64`, `.128`, `.192`. For the first block, network is `.0`, broadcast is `.63`, and conventional usable host range is `.1`–`.62`.

**Challenge:** split `192.168.20.0/24` into four equal subnets. Find the new prefix, block size, network and broadcast address for each.
