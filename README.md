<div align="center">

# RideRadar — ONDC Beckn Cab-Fare & Transit Aggregator

**Live price comparison across Uber, Ola, Rapido, and Namma Yatri with ONDC TRV10 ride-hailing and TRV11 transit-to-QR flows.**

<p>
  <img src="https://img.shields.io/badge/Status-ONDC_Pre--Prod_Ready-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `RideRadar`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `RideRadar-core`.

## Overview

RideRadar: multi-provider cab fare aggregator and ONDC Beckn subscriber (TRV10 ride-hailing & TRV11 transit QR tickets) with luggage/payload filtering. Public docs & updates.

## Key Capabilities

- **Unified Fare Comparison**: Side-by-side live fare quotes across ride-hailing providers with deep-link booking handoff.
- **Real ONDC Beckn Layer**: Supports TRV10 ride-hailing and full TRV11 public-transit lifecycle (`search -> select -> init -> confirm -> QR ticket`).
- **Practical Differentiators**: Luggage/payload capacity filtering and RSF 2.0-aligned settlement architecture.

## High-Level Architecture

```mermaid
flowchart LR
  App["Expo Mobile Client"] --> Agg["Fare Aggregator & Luggage Filter"]
  Agg --> Beckn["ONDC Beckn Subscriber (TRV10 / TRV11)"]
  Agg --> Deep["Provider Deep-Link Handoff"]
```

## Technology Stack

| Component / Technology |
|---|
| `Python` |
| `ONDC Beckn Protocol` |
| `Expo / React Native` |
| `Appium E2E` |

## Latest Updates

### ONDC TRV11 & Payload Filter (2026-08-20)
- Built TRV11 transit lifecycle through QR ticket issuance, added luggage/payload filter, and aligned settlement specs to ONDC RSF 2.0.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
