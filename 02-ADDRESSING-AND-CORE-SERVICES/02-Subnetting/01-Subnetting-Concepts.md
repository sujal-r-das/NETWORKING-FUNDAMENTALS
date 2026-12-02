# Subnetting Concepts

Subnetting divides an IP network into smaller logical networks. It helps organise address space, isolate workloads, control broadcast domains and apply security policies.

## CIDR notation
An IPv4 prefix `/n` means n network bits and 32−n host bits. For ordinary subnets, total addresses = `2^(32−n)`; typical usable host count is total minus network and broadcast addresses. Special cases such as `/31` and `/32` have different rules.

| Prefix | Mask | Total addresses | Typical usable hosts |
|---:|---|---:|---:|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

## Subnetting workflow
1. Identify the original network and prefix.
2. Determine the required number of subnets or hosts per subnet.
3. Borrow host bits to create subnet bits.
4. Calculate block size and subnet boundaries.
5. Record network, usable range and broadcast for each subnet.
6. Check that ranges do not overlap and fit inside the parent network.
