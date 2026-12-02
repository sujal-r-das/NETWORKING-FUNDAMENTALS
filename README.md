# Networking Fundamentals — Sujal Das's Learning Lab

> **Sujal Das | Networking • Linux • Cloud • DevOps**  
> *Follow the packet. Understand the path. Fix the problem.*

Welcome! I'm **Sujal Das**, a B.Tech graduate from **KDK College of Engineering**. I'm building my skills in Linux, networking, AWS and DevOps, and this repository is where I turn what I learn into something practical and reusable.

I started putting these notes together during my learning and training journey at **Fortune Cloud Technologies**, with guidance from **Gaurav Halnawar**. Rather than keeping disconnected class notes, I wanted one place where I could connect the concepts: what a network does, how a packet moves, where a problem can happen, and how the same ideas show up in cloud infrastructure.

This is a **personal learning project**, not a claim that I've mastered every topic. I'll keep improving it as I practise, test commands, draw diagrams and learn from mistakes.

## A small rule I use: follow one packet

When I study a topic, I try to answer four questions:

1. **What problem does it solve?**
2. **Where does it fit** in the network or OSI/TCP-IP model?
3. **What happens to the packet** as it moves through the system?
4. **How can I check it** using a command, packet capture or a small lab?

If I can explain those four things in my own words, I understand the topic better than if I only memorise a definition.

## Explore the repository

| Section | What I'm learning here |
|---|---|
| [00 — Start Here](00-START-HERE/README.md) | My roadmap, study routine and progress checkpoints |
| [01 — Foundations](01-FOUNDATIONS/README.md) | Network basics, devices, topologies, OSI and TCP/IP |
| [02 — Addressing & Core Services](02-ADDRESSING-AND-CORE-SERVICES/README.md) | IPv4/IPv6, subnetting, ARP, ICMP, DNS, DHCP, ports and protocols |
| [03 — Network Infrastructure](03-NETWORK-INFRASTRUCTURE/README.md) | Routing, switching, VLANs, NAT, Wi-Fi and architecture |
| [04 — Security & Operations](04-SECURITY-AND-OPERATIONS/README.md) | Firewalls, VPNs, troubleshooting, monitoring and observability |
| [05 — Cloud & Automation](05-CLOUD-AND-AUTOMATION/README.md) | Cloud networks, AWS VPC and automation concepts |
| [05 — Hands-on Labs](05-HANDS-ON-LABS/README.md) | Ubuntu commands, packet capture, subnetting and troubleshooting missions |
| [06 — Reference](06-REFERENCE/README.md) | Glossary, cheat sheets, challenges and interview practice |

## My learning setup and focus

- **Linux:** Ubuntu — especially networking commands and understanding what their output tells me.
- **Scripting:** Shell/Bash — useful for repeating checks and automating small tasks.
- **Tools & workflow:** Git and GitHub for version control and documenting progress.
- **Cloud direction:** AWS and cloud networking, including VPC concepts.
- **Long-term direction:** Build a stronger foundation for Cloud and DevOps work.

## A few things worth exploring first

- [The complete OSI Model notes](01-FOUNDATIONS/03-Networking-Models/OSI-Model/README.md) — seven layers, diagrams, examples, troubleshooting and a quiz.
- [Ubuntu practical labs](05-HANDS-ON-LABS/01-Practical-Labs/README.md) — practise with `ip`, `ping`, `ss`, `dig`, `curl`, `tracepath` and `tcpdump`.
- [Learning roadmap](00-START-HERE/LEARNING-ROADMAP.md) — a route from fundamentals to a small network design.
- [Networking challenge board](06-REFERENCE/NETWORKING-CHALLENGES.md) — small missions to test what I've understood.

## The project I want to build towards

My capstone idea is to design a small training-centre network with separate staff, learner, guest and server segments. I'll plan its topology, VLANs, IP ranges, routing, DNS/DHCP, firewall rules and monitoring, then sketch how a similar design could look in an AWS VPC.

## Notes from the lab

This repository should grow with real practice. When I complete a lab, I want to add the command I ran, a short explanation of the output, what surprised me, and what I would check next. Screenshots and diagrams should support the explanation—not replace it.

> **Current mindset:** Learn the concept → draw the path → test it on Ubuntu → explain the result → document the lesson.

## Safety first

I only scan, capture or test systems and networks that I own or have explicit permission to assess. Before publishing lab output, I remove credentials, tokens, public IPs where sensitive, MAC addresses and personal information.

## Connect and feedback

If you're also learning networking, Linux, cloud or DevOps, feel free to explore the notes and share corrections or suggestions. Clear feedback and better explanations are always welcome.

**Maintained by Sujal Das**  
*Built while learning. Improved through practice.*
