# DiodeGuard — Public Documentation

This repository contains **documentation only** for DiodeGuard, the passive AI-assisted cyber-threat monitoring project developed for problem statement P15: *AI-Based Detection of Cyber Threats in Unidirectional IP Traffic*.

## Source and companion project
- Source documentation: [private implementation repository P15](https://github.com/jiten-core/P15)
- Public documentation mirror: [p15-docs](https://github.com/jiten-core/p15-docs)

No application source code, runtime, detector implementation, or deployment secrets are included here. The files were copied from the P15 repository's `main` branch for public reference.

## Documents
| Document | Purpose |
|---|---|
| [Problem Statement](docs/PROBLEM_STATEMENT.md) | Original problem scope and threat categories |
| [PRD](docs/PRD.md) | Product requirements, users, goals and acceptance criteria |
| [TAD](docs/TAD.md) | Technical architecture and implementation design |
| [Architecture](docs/ARCHITECTURE.md) | Components, data flow and system boundaries |
| [Constraints](docs/CONSTRAINTS.md) | Read-only, one-way and metadata-only requirements |
| [Model Plan](docs/MODEL.md) | Feature/model strategy and evaluation |
| [Model Card](docs/MODEL_CARD.md) | Model scope, intended use, limitations and evaluation |
| [Security Review](docs/SECURITY_REVIEW.md) | Threats, safeguards and security considerations |
| [Operations](docs/OPERATIONS.md) | Running, monitoring and operational guidance |
| [Real-World Readiness](docs/REAL_WORLD_READINESS.md) | Deployment gaps and production-readiness checklist |
| [Demo Script](docs/DEMO_SCRIPT.md) | Hackathon demonstration sequence |
| [Pitch Deck Notes](docs/PITCH_DECK.md) | Pitch narrative and presentation content |
| [Hack-A-Throne Submission](docs/HACKATHRONE_2027_SUBMISSION.md) | Submission-oriented project summary |
| [VM Lab Guide](docs/VM_LAB_GUIDE.md) | Safe local demonstration/lab setup |
| [Example Runtime Config](docs/runtime_config.example.json) | Non-secret sample configuration |

## Core safety and architecture commitments
- Passive, one-way telemetry ingestion only.
- No probes, return-path traffic, inline mitigation, or source-side commands.
- TLS/QUIC payloads are not decrypted; only metadata is analyzed.
- Incremental streaming with bounded state and TTL expiry.
- Alerts include class, score/confidence semantics, severity, evidence and explanation.
- The LLM, if enabled, is an analyst aid—not the primary detector.

## Status and claims
This documentation describes design and prototype scope. Throughput, latency, accuracy, and production readiness should only be claimed when backed by reproducible measurements and validation on a stated dataset and machine.

## License
See the companion P15 repository for project licensing information. If reusing these documents independently, confirm the applicable license and attribution requirements first.
