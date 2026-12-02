# IPv4 Addressing Fundamentals

IPv4 uses 32-bit addresses, normally written as four decimal octets (0–255), for example `192.168.1.25`. An address is interpreted together with its prefix length.

## Network and host portions
For `192.168.1.25/24`, the first 24 bits identify the network and the remaining 8 bits identify the host portion. The network is `192.168.1.0/24`.

## Private IPv4 ranges
| Range | Prefix |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Private addresses are not globally routed on the public Internet. NAT is commonly used at network boundaries for IPv4 Internet access.

## Important IPv4 address types
- **Network address:** identifies a subnet (in conventional subnetting).
- **Broadcast address:** targets all hosts on a subnet (IPv4).
- **Unicast:** one interface.
- **Multicast:** a group of receivers.
- **Loopback:** `127.0.0.0/8`, commonly `127.0.0.1`.
- **Link-local:** `169.254.0.0/16`, often self-assigned when normal configuration fails.

## Public vs private
A public address is globally routable (subject to routing and policy). A private address is intended for internal use and may be reused by many organisations.
