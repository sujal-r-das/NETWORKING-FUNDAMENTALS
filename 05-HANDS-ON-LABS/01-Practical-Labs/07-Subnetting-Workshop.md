# Lab 07: Subnetting Workshop

## Scenario
A training centre receives `10.20.30.0/24`. Create four equal subnets for classrooms, staff, servers and guest devices.

## Tasks
1. Calculate the new prefix and subnet mask.
2. List each subnet's network address, first/last conventional host and broadcast address.
3. Assign a gateway address in each subnet.
4. Explain why guest devices should not have unrestricted access to the server subnet.
5. Save your answer in a Markdown table.

## Extension
The server team needs 50 hosts, staff needs 25, and two classrooms need 20 each. Design a VLSM plan, largest subnet first. State any assumptions and check that no ranges overlap.

**Hint:** a /26 has 64 total IPv4 addresses and 62 conventional usable host addresses. A /27 has 32 total and 30 conventional usable host addresses.
