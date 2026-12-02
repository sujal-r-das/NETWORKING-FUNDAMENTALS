# VLSM and Subnet Design

Variable Length Subnet Masking (VLSM) allows different subnet sizes inside one address block. It reduces wasted address space compared with assigning every subnet the same size.

## VLSM method
1. List each subnet's host requirement.
2. Sort from largest to smallest.
3. Choose the smallest prefix that supports each requirement.
4. Allocate aligned, non-overlapping ranges from the parent block.
5. Reserve room for growth where appropriate.

## Example planning table
| Segment | Host requirement | Suggested prefix | Typical usable hosts |
|---|---:|---:|---:|
| Users | 100 | /25 | 126 |
| Servers | 40 | /26 | 62 |
| Management | 20 | /27 | 30 |
| Point-to-point link | 2 | /30 or /31 | Depends on design |

The actual network IDs must be allocated from the parent block with correct boundaries; this table is sizing only.

## Design checklist
- Avoid overlapping CIDR ranges.
- Document gateway and reserved addresses.
- Keep security zones separate where useful.
- Plan for DHCP pools, static addresses and growth.
