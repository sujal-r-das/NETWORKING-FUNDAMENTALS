# Layer 4 – Transport

## Purpose

Provides communication between processes on end devices, using port numbers and transport protocols.

## Common protocols / standards / examples

- TCP – connection-oriented transport with reliability and ordering
- UDP – connectionless transport with low overhead

## Related devices or functions

- Layer 4 firewalls
- Load balancers operating at Layer 4

## Practical example

TCP can be used for reliable web data delivery; UDP is often used for real-time voice or video where low delay matters.

## Remember

TCP provides acknowledgements, sequencing and retransmission. UDP does not provide those reliability features itself. A TCP PDU is commonly called a segment; a UDP PDU is a datagram.
