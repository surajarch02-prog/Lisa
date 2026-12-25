![LISA](assets/kali-banner.svg)

# LISA (Local Intelligent Assistant)

A personal AI assistant designed to run offline on the user's own device.

**Status:** Rebuilding from scratch, step by step.

LISA and Arch AI are the same assistant. This repository holds the overall plan. The code is developed in [Arch AI](https://github.com/surajarch02-prog/Arch_AI-Autonomous_Assistant).

## Purpose

- Cybersecurity study
- Regular studies
- Learning languages

## Principles

- Offline first: a local model, with no cloud dependency
- Start with one basic assistant that works, then upgrade one part at a time
- Verify every upgrade with logs and tests before calling it done
- No destructive action or database write without clear permission

## Planned Environment

| Item | Choice |
|---|---|
| Device | Android phone (ARM64) |
| Runtime | Kali Linux in PRoot, hosted by Termux |
| Language | Python |
| Model runtime | llama.cpp with a small local model |

## Documents

- [Architecture](docs/architecture.md)
- [Roadmap](docs/roadmap.md)
