# Subnetting Practice

Try these before checking the answers.

1. How many total IPv4 addresses are in a `/27`?
2. What is the dotted-decimal mask for `/26`?
3. What is the typical usable host range of `192.168.5.64/26`?
4. How many host bits are available in `/28`?
5. What prefix typically supports at least 50 hosts: `/25`, `/26` or `/27`?
6. Why should VLSM allocations be made largest-first?

## Answers
1. 32. 2. 255.255.255.192. 3. `192.168.5.65`–`192.168.5.126` (broadcast `.127`). 4. 4 bits. 5. `/26` (62 typical usable hosts). 6. Large contiguous blocks are harder to fit after smaller allocations fragment the address space.
