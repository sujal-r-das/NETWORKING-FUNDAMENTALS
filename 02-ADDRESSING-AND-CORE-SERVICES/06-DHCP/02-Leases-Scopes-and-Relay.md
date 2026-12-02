# DHCP Leases, Scopes and Relay

## Lease lifecycle
A DHCP address is normally leased for a defined period. The client attempts renewal before expiry. If renewal fails, it may attempt rebinding with any available server; eventually the lease can expire.

## Scope / pool planning
A scope defines the subnet and addresses a DHCP server can allocate. Exclude infrastructure/static addresses, set the correct gateway and DNS options, and monitor pool utilisation.

## DHCP relay
DHCP discovery broadcasts generally do not cross routers. A DHCP relay agent forwards client requests to a DHCP server on another subnet and relays responses back.

## Common causes of failure
- DHCP server unavailable or scope exhausted.
- Wrong VLAN or relay configuration.
- Rogue or competing DHCP server.
- Incorrect scope options (gateway, DNS, mask).
- Client cannot reach the local network.
