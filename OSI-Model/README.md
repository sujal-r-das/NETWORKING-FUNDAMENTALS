# Day 03 – OSI Model

A beginner-friendly networking study project covering the **Open Systems Interconnection (OSI) model**, its seven layers, common protocols, practical examples, and basic troubleshooting.

## Learning objectives

- Identify the seven OSI layers in the correct order.
- Explain the main responsibility of each layer.
- Recognize common protocols, standards, and network devices associated with the layers.
- Understand encapsulation and how data moves between devices.
- Use the OSI model as a framework for basic troubleshooting.

## The seven layers

| Layer | Name | Main responsibility | Typical PDU |
|---:|---|---|---|
| 7 | Application | Network services used by applications | Data |
| 6 | Presentation | Data representation, encoding, compression and encryption | Data |
| 5 | Session | Establishes, manages and ends communication sessions | Data |
| 4 | Transport | End-to-end delivery, segmentation, reliability and ports | Segment (TCP) / Datagram (UDP) |
| 3 | Network | Logical addressing and routing between networks | Packet |
| 2 | Data Link | Local-link framing, MAC addressing and error detection | Frame |
| 1 | Physical | Sends raw bits over a transmission medium | Bits |

> The OSI model is a conceptual reference model. Real-world Internet protocols do not always fit neatly into one layer; the model is mainly used to explain networking and troubleshoot problems.

## Project contents

| Folder | Contents |
|---|---|
| [01 – OSI Model Basics](01-OSI-Model-Basics/osi-model-introduction.md) | Introduction, purpose and layer order |
| [02 – Seven Layers](02-Seven-Layers/) | Individual notes for all seven layers |
| [03 – Diagrams](03-Diagrams/) | OSI infographic and data-flow diagram |
| [04 – Protocols and Devices](04-Protocols-and-Devices/protocols-and-network-devices.md) | Common examples mapped to layers |
| [05 – Practical Examples](05-Practical-Examples/real-world-examples.md) | Website access, email and file transfer examples |
| [06 – Troubleshooting](06-Troubleshooting/osi-troubleshooting.md) | Basic symptoms and a troubleshooting approach |
| [07 – Quiz](07-Quiz/osi-model-quiz.md) | Practice questions with an answer key |

## OSI Model infographic

![OSI Model infographic](03-Diagrams/OSI_Model_Infographic.png)

## Data flow diagram

![OSI data flow diagram](03-Diagrams/Data_Flow_Diagram.png)

## Quick memory aid

From Layer 7 to Layer 1:

**Application → Presentation → Session → Transport → Network → Data Link → Physical**

A common mnemonic from Layer 7 down to Layer 1 is:

**All People Seem To Need Data Processing.**

## Key takeaways

- Each layer has a different responsibility.
- The upper layers focus on application-level communication and data representation.
- The Transport layer supports end-to-end communication.
- The Network layer handles logical addressing and routing.
- The Data Link and Physical layers handle communication over a local link and the transmission medium.
- The layers work together; a communication task can involve all seven.

## How to use this repository

1. Read the introduction.
2. Study the seven layer notes in order.
3. Review the diagrams and protocol/device mapping.
4. Read the practical examples and troubleshooting notes.
5. Attempt the quiz without looking at the answer key.

## Learning note

This repository is part of my networking fundamentals learning series. The aim is to build a clear understanding of networking concepts through concise notes, diagrams and practical examples.
