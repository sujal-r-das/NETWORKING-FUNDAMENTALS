# AWS VPC Fundamentals

Amazon VPC lets you define a logically isolated virtual network for AWS resources.

Core building blocks:
- **VPC CIDR:** address range allocated to the virtual network.
- **Subnet:** range within the VPC, associated with an Availability Zone.
- **Route table:** rules that direct subnet traffic to targets.
- **Internet Gateway (IGW):** enables internet connectivity for resources with appropriate routes and public addressing.
- **NAT Gateway:** allows instances in private subnets to initiate outbound IPv4 connections without accepting unsolicited inbound internet connections.
- **Security Group:** stateful, instance/resource-level virtual firewall.
- **Network ACL:** stateless subnet-level traffic filter.

A subnet is not public just because it is named `public`; its route table must provide a route to an Internet Gateway, and resources need appropriate addressing and security rules.

**Lab plan:** draw a VPC with two Availability Zones, public and private subnets, a load balancer, application tier and database tier. Add route tables and security-group flows. Review AWS pricing before creating resources and delete lab resources when finished.
