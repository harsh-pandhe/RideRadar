<div align="center">

# RideRadar — ONDC Beckn Cab-Fare & Transit Aggregator

**Live price comparison across Uber, Ola, Rapido, and Namma Yatri with ONDC TRV10 ride-hailing and TRV11 transit-to-QR flows.**

<p>
  <img src="https://img.shields.io/badge/Domain-Urban_Mobility-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-ONDC_Pre--Prod_Ready-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `RideRadar`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `RideRadar-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Commuters waste minutes switching between Uber, Ola, Rapido, and Namma Yatri to compare surge pricing and ETAs—and existing aggregators rarely filter by real-world luggage/payload constraints or unify public transit QR tickets.

### The Solution
**RideRadar** compares live fares across ride-hailing providers on one screen, filters rides by **luggage & payload capacity**, executes real **ONDC Beckn TRV10 (ride-hailing) and TRV11 (transit QR tickets)** flows, and hands off seamlessly to native booking apps.

### Key Capabilities
- **Unified Fare Comparison**: Side-by-side live fare quotes across ride-hailing providers with deep-link booking handoff.
- **Real ONDC Beckn Layer**: Supports TRV10 ride-hailing and full TRV11 public-transit lifecycle (`search -> select -> init -> confirm -> QR ticket`).
- **Practical Differentiators**: Luggage/payload capacity filtering and RSF 2.0-aligned settlement architecture.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **ONDC Protocol Coverage** | `TRV10 + TRV11 + RSF 2.0` | Full `search -> select -> init -> confirm -> QR ticket` lifecycle implemented |
| **Provider Coverage** | `Uber · Ola · Rapido · Namma Yatri` | Live fare comparison + deep-link native handoff |
| **Testing** | `Appium E2E + Live Emulator` | Verified route selection and sorted fare comparison on Android |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  App["Expo Mobile Client"] --> Agg["Fare Aggregator & Luggage Filter"]
  Agg --> Beckn["ONDC Beckn Subscriber (TRV10 / TRV11)"]
  Agg --> Deep["Provider Deep-Link Handoff"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Rider as Rider (Expo App)
  participant Agg as RideRadar Backend
  participant Beckn as ONDC Beckn Gateway (TRV10/11)
  participant Native as Uber / Ola / Rapido App
  Rider->>Agg: Pickup, drop & luggage/payload requirement
  Agg->>Beckn: Signed Beckn search broadcast
  Beckn-->>Agg: Return on_search quotes & transit options
  Agg-->>Rider: Sorted price/ETA comparison
  Rider->>Native: Deep-link handoff or issue TRV11 QR ticket
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> RouteSelected: Pickup + Drop + Luggage Filter
  RouteSelected --> QuotesLoaded: ONDC + Aggregated Fares
  QuotesLoaded --> DeepLinkHandoff: Pick Commercial Cab App
  QuotesLoaded --> TransitConfirmed: ONDC TRV11 -> QR Ticket Issued
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Fare Aggregation Layer** | Python Backend | Normalizes quotes, vehicle categories, and luggage/payload constraints. |
| **ONDC Beckn Subscriber** | TRV10 & TRV11 | Cryptographically signed Beckn callbacks for cab hailing and public transit QR tickets. |
| **Mobile Client** | Expo / React Native | Pickup/drop pin selection, sorted fare cards, and deep-link app handoff. |

### Technology Stack
`Python` `ONDC Beckn Protocol` `Expo / React Native` `Appium E2E`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **ONDC TRV11 QR Lifecycle & Payload Filter** | `Completed` | Full TRV11 flow, luggage filter, and RSF 2.0 settlement alignment. |
| **ONDC Pre-Prod Certification** | `In Progress` | Completing subscriber pre-production compliance checks. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Opened public showcase and ONDC integration docs while securing subscriber keys and core code privately.

### ONDC TRV11 & Payload Filter (2026-08-20)
- Built TRV11 transit lifecycle through QR ticket issuance, added luggage/payload filter, and aligned settlement specs to ONDC RSF 2.0.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Does RideRadar process passenger card payments directly?</strong></summary>

For commercial cab apps it deep-links to native confirmation; for ONDC TRV11 transit it follows ONDC Beckn settlement specs.

</details>

<details>
<summary><strong>Where is the private repo?</strong></summary>

Maintained privately in `RideRadar-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

