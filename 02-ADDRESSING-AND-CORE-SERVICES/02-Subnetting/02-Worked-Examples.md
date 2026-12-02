# Subnetting Worked Examples

## Example 1 — Split a /24 into four equal subnets
Parent network: `192.168.10.0/24`. Four subnets require borrowing 2 bits, producing `/26`. Each subnet contains 64 addresses (typically 62 usable).

| Subnet | Usable host range | Broadcast |
|---|---|---|
| 192.168.10.0/26 | .1 – .62 | .63 |
| 192.168.10.64/26 | .65 – .126 | .127 |
| 192.168.10.128/26 | .129 – .190 | .191 |
| 192.168.10.192/26 | .193 – .254 | .255 |

## Example 2 — Choose a subnet for 50 hosts
A `/26` has 64 total addresses and typically 62 usable, so it can support 50 hosts. A `/27` has only 30 typical usable addresses and is too small.

## Example 3 — Block size method
For `255.255.255.192`, the interesting octet is 192. Block size = 256−192 = 64. Network boundaries in the last octet are 0, 64, 128 and 192.
