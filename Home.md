# Bachmach PQC IoT Sentinel — Wiki

> **Post-quantum hardened IoT telemetry and green-energy monitoring for Bakhmach Business Hub, Chernihiv Oblast, Ukraine**

## Quick Navigation

| Section | Description |
|---|---|
| [Architecture](Architecture) | System design, edge/gateway/core layers |
| [Hardware BOM](Hardware-BOM) | Bill of Materials for ESP32, RP2040, sensors |
| [PQC Benchmarks](PQC-Benchmarks) | ML-KEM-768 / ML-DSA-65 performance on embedded HW |
| [Financing Memo](Financing-Memo) | Grant strategy: MaJoR FSTP, BRAVE1 Tier-2, EDF COPILOT |
| [Roadmap](Roadmap) | Q2–Q4 2026 milestones and TRL progression |
| [Setup Guide](Setup-Guide) | Flashing firmware, NATS bridge, OPA config |
| [Security Policy](Security-Policy) | Vulnerability reporting and disclosure |

## Project Overview

**Bachmach PQC IoT Sentinel** is a TRL 3–4 open-source platform that combines:

- **Post-Quantum Cryptography (PQC)** — NIST FIPS 203/204 (ML-KEM-768, ML-DSA-65) via liboqs, ported to ESP32-S3 and RP2040
- **Green-energy telemetry** — real-time monitoring of solar panels, micro-grids, biomass generators at Bakhmach Business Hub
- **Civic IoT integrity** — tamper-evident environmental sensors for Chernihiv Oblast reconstruction grants
- **Defence-adjacent resilience** — BRAVE1 Tier-2 pilot for field telemetry with quantum-safe comms

## Current Status (March 2026)

| Milestone | Status |
|---|---|
| NEMS stiction mitigation protocols (lab, TRL 3) | ✅ Complete |
| ESP32 ML-KEM/ML-DSA port & benchmark | ✅ Complete |
| CI pipeline (liboqs build + PQC benchmark) | ⚠️ Pending (billing) |
| CodeQL security scanning | ✅ Enabled |
| Secret scanning & Dependabot | ✅ Enabled |
| Q2 2026: Field tests at Bakhmach Hub (TRL 4) | 🔜 Planned |
| Q3 2026: Whitepaper + external pilots | 🔜 Planned |
| Q4 2026: Grafana monitoring integration | 🔜 Planned |

## Grant Programmes

- **MaJoR FSTP NEMS-COPILOT** — EDF cascade funding for MEMS/NEMS reliability
- **BRAVE1 Tier-2** — Defence-adjacent IoT security (Ukraine defence tech programme)
- **EDF MaJoR** — European Defence Fund IoT resilience
- **Bachmach Hub** — Local green-energy and civic reconstruction

**Funding target:** EUR 60,000 seed phase

## Contact

- Email: romanchaa997@auditorsec.com
- Telegram: [@audityzerbot](https://t.me/audityzerbot)
- Location: Bakhmach, Chernihivska Oblast, Ukraine

---
*Last updated: March 2026 · License: MIT*