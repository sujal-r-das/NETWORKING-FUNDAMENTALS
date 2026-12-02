# Networking Fundamentals | From Packets to Cloud

> 🌐 **Learn it. Draw it. Test it. Troubleshoot it.**  
> A hands-on networking knowledge base built from beginner foundations to cloud networking and automation.

Welcome! This repository is organised as a learning journey rather than a collection of random notes. Each module combines concepts, diagrams, command references, practical labs and challenge tasks. The goal is to understand how data moves—not just memorise definitions.

## 🧭 Explore the course
| Section | What you'll learn |
|---|---|
| [00 — Start Here](00-START-HERE/README.md) | Roadmap, study method and progress system |
| [01 — Foundations](01-FOUNDATIONS/README.md) | Network basics, devices, topologies, OSI and TCP/IP |
| [02 — Addressing & Core Services](02-ADDRESSING-AND-CORE-SERVICES/README.md) | IPv4/IPv6, subnetting, ARP, ICMP, DNS, DHCP, ports and protocols |
| [03 — Network Infrastructure](03-NETWORK-INFRASTRUCTURE/README.md) | Routing, switching, VLANs, NAT, Wi-Fi and architecture |
| [04 — Security & Operations](04-SECURITY-AND-OPERATIONS/README.md) | Security, VPNs, troubleshooting, monitoring and observability |
| [05 — Hands-on Labs](05-HANDS-ON-LABS/README.md) | Ubuntu labs, packet capture, subnetting and troubleshooting missions |
| [05 — Cloud & Automation](05-CLOUD-AND-AUTOMATION/README.md) | Cloud networks, AWS VPC and network automation |
| [06 — Reference](06-REFERENCE/README.md) | Glossary, cheat sheets, challenges and interview practice |

## 🗺️ Learning path
```mermaid
flowchart LR
 A[Foundations] --> B[Addressing & Services]
 B --> C[Infrastructure]
 C --> D[Security & Operations]
 D --> E[Cloud & Automation]
 E --> F[Capstone Project]
```

## 🎮 Make learning fun
Earn XP, complete the challenge board and collect learning badges. Start with the [roadmap](00-START-HERE/LEARNING-ROADMAP.md) and [challenge board](06-REFERENCE/NETWORKING-CHALLENGES.md).

## 🧪 Practical-first approach
Most labs use Ubuntu tools such as `ip`, `ping`, `ss`, `dig`, `curl`, `tracepath` and `tcpdump`, plus Wireshark where appropriate. Save your own lab reports, diagrams and redacted screenshots as evidence of learning.

## 🧱 Repository highlights
- Detailed, topic-based Markdown chapters.
- Mermaid diagrams for packet flow and network architecture.
- Complete **OSI Model** study section with layer notes, diagrams, real-world examples and quiz.
- IPv4/IPv6, subnetting, VLANs, routing, DNS, DHCP, security and Wi-Fi.
- Cloud networking with an AWS VPC focus.
- Ubuntu practical labs, troubleshooting missions and interview questions.

## 📌 Suggested capstone
Design a small training-centre network with separate staff, learner, guest and server segments. Document the topology, VLANs, CIDR plan, routing, DNS/DHCP, firewall policy, monitoring and troubleshooting steps. Then create a cloud equivalent using an AWS VPC design diagram.

## ⚠️ Lab and security note
Only scan, capture or test systems and networks you own or have explicit permission to assess. Redact public IPs, credentials, tokens, MAC addresses and personal information before publishing outputs.

## 🤝 Contributions
Found an error or want to add a lab? See [CONTRIBUTING.md](CONTRIBUTING.md). Keep explanations clear, cite sources where appropriate, include tested commands and state the environment used.

**Learning principle:** Don't just ask “what is this protocol?” Ask “what problem does it solve, where does it operate, what does a packet look like, and how can I verify it?”
