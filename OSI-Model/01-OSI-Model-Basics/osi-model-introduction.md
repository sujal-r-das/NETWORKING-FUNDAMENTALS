# OSI Model – Introduction

## What is the OSI model?

The **Open Systems Interconnection (OSI) model** is a seven-layer reference model that explains how data can be communicated between devices over a network.

It divides network communication into smaller functions. Each layer has a specific responsibility and works with the layers above and below it.

## Why is it useful?

- **Learning:** Makes networking easier to understand by separating responsibilities.
- **Standardization:** Provides a common way to describe network functions.
- **Troubleshooting:** Helps narrow down where a communication problem may be occurring.
- **Communication:** Gives network professionals a shared vocabulary.

## Seven layers (top to bottom)

| No. | Layer | Main idea |
|---:|---|---|
| 7 | Application | Network services for user applications |
| 6 | Presentation | Data format, translation, compression and encryption |
| 5 | Session | Starts, manages and ends sessions |
| 4 | Transport | End-to-end data delivery |
| 3 | Network | IP addressing and routing |
| 2 | Data Link | Frames and local MAC addressing |
| 1 | Physical | Transmission of bits |

## How to remember the order

Top to bottom (7 → 1):

**All People Seem To Need Data Processing**

Bottom to top (1 → 7):

**Please Do Not Throw Sausage Pizza Away**

## Important note

The OSI model is a teaching and troubleshooting framework. Modern Internet networking is commonly described using the TCP/IP model, and some real protocols span or combine functions that the OSI model separates.
