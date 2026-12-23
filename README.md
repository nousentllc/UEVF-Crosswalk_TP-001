# UEVF Crosswalk — Valuation Metrics Translation Layer - TP-001

## Research guide

Reviewed 23 December 2026 · [Source revision 054c22417](https://github.com/nousentllc/UEVF-Crosswalk_TP-001/tree/054c22417b67929a29348c18f1a4cec72650b1b0)

### Manuscript and publication

[UEVF valuation crosswalk · TP-001](main.tex) is available as manuscript source. The [catalog](docs/ARTIFACT_CATALOG.md) records the gap in compiled coverage.

### Findings and implications

The crosswalk puts capital, energy and reliability terms on comparable units before adding them to a cost ledger.

### Verification and Lean coverage

Worked conversions and the unit reconciliation table allow an arithmetic check. This repository contains no Lean proof files.

### Negative results and counterexamples

Converting units cannot eliminate a scarcity cost already embedded in another term.

### Open questions

Which market credits overlap with an explicit outage-cost term in a given application?

### Versions and reproduction

Follow one worked example through the unit table, then repeat the double-count check at a second outage valuation. [Recorded file identities](docs/artifact-manifest-2026-12-13.json)

## Manuscripts and preservation · December 13, 2026

[Manuscript and PDF catalog](docs/ARTIFACT_CATALOG.md) · [File identities and compilation gaps](docs/artifact-manifest-2026-12-13.json).

The committed manuscript sources are indexed with their exact identities. A fresh compiled PDF was not established in this reconciliation; the catalog records the observed dependency or build gap.


**Authors:** Justin Candler & Uriel  
**Document:** *Unified Energy Valuation Framework (UEVF) — Crosswalk of Valuation Metrics in UEVF*  
**Date:** Aug 23, 2025  
**Status:** Summary / stack component (supported by upstream technical papers)

## What this is
This repo contains the **UEVF Crosswalk**: a compact, operational translation layer that enforces **dimensional and conceptual consistency** between:

- **Engineering adequacy metrics** (e.g., ELCC, PRM, LOLE, EUE), and
- **Economic valuation metrics** (e.g., ASCDE and EUE×VOLL),

so planners, regulators, and investors can compare portfolios and policy choices using a single, auditable language.

Core idea: ISO/RTO adequacy constructs differ, but they can be expressed in a **common monetized reliability term** and then integrated into a **delivered-cost metric (ASCDE)**.

## Why it matters
Most markets debate adequacy using partial constructs (capacity accreditation, reserve margins, LOLE targets) without a consistent conversion into:
1) **severity** (EUE),  
2) **monetized harm** (VOLL), and  
3) **delivered cost** (ASCDE).

UEVF makes those conversions explicit, repeatable, and defensible—so “adequacy” becomes a transparent cost–risk trade-off, not a rhetorical argument.

## Contents (document map)
The Crosswalk PDF is organized as a tight workflow:

- **Metric Table:** definitions, units, and where each metric lives in UEVF
- **Conversion Pathways:** worked examples for translating across metrics
- **VOLL Sensitivity:** how reliability adders scale with EUE share and VOLL
- **Unit Reconciliation:** consistent conversions ($/MWh, $/MW-yr, $/yr)
- **Double-Count Guardrails:** avoid charging twice for the same physical effect
- **MRV Box:** Marginal Reliability Value as the decision bridge (MC vs MRV)
- **Regional / ISO Comparability:** PJM / CAISO / ERCOT translation framing
- **Dynamic Resources:** storage, DR, DERs, and hybrid portfolio valuation logic
- **Uncertainty Bands:** sampling, process, tail; plus bootstrap protocol
- **Decision Rule:** optimization framing, duals, and capacity price interpretation
- **Stress-Case Tail Modeling:** VaR / CVaR and risk-aware ASCDE extension
- **Benchmarking Across ISOs:** what ISOs do now vs what the crosswalk adds
- **Equity & Distributional Impacts:** sectoral VOLL weighting
- **Market Integration:** capacity, scarcity pricing, transmission planning
- **Resilience Adders:** black-swan regimes treated as priced tail exposure
- **Additional References:** sources consulted but not always cited in-text

## Key definitions (high level)
- **EUE (Expected Unserved Energy):** severity of adequacy failure (MWh/yr)
- **VOLL (Value of Lost Load):** monetization of 1 MWh unserved ($/MWh)
- **Reliability Value:** `RV = EUE × VOLL` ($/yr)
- **Reliability adder:** `RV / annual_load` ($/MWh)
- **ASCDE:** delivered-cost master metric ($/MWh delivered), integrating system costs + reliability term
- **MRV (Marginal Reliability Value):** `MRV = − VOLL · ∂EUE/∂x` (typically $/MW-yr)

Decision rule (conceptual): **invest until marginal cost equals marginal monetized reliability benefit** (MC vs MRV), with an explicit adequacy constraint when binding.

## Canonical ID (stack hygiene)
This document is intended to live inside a larger technical stack. Add a **Canonical ID** in the footer (and optionally in the repo) so downstream citations remain stable across versions.

## How to use
This Crosswalk is a *translation layer* — use it when you need to:
- compare ISO/RTO constructs on a common basis,
- turn adequacy outputs into $-terms (for planning, policy, investment),
- enforce unit consistency and prevent double counting,
- express adequacy choices as explicit marginal decision rules,
- report uncertainty honestly (not just point estimates),
- extend to flexibility, equity weighting, and resilience regimes.

## Citation
Candler, J., & Uriel. (2025, August 23). Unified Energy Valuation Framework (UEVF): Crosswalk of valuation metrics in UEVF (Version 2) [Internal technical report]. Nous Enterprises LLC.


Latex Block

@techreport{CandlerUriel2025UEVF_Crosswalk,
  author      = {Candler, Justin and Uriel},
  year        = {2025},
  title       = {Unified Energy Valuation Framework (UEVF): Crosswalk of Valuation Metrics in UEVF},
  institution = {Nous Enterprises LLC},
  type        = {Internal technical report},
  month       = aug,
  note        = {Version 2; dated Aug 23, 2025. Provides a unified crosswalk linking adequacy metrics (ELCC, PRM, LOLE, EUE) to monetized reliability value (EUE$\times$VOLL) and ASCDE, including unit reconciliation, uncertainty bands, double-count guardrails, MRV/KKT decision rules, and cross-ISO comparability.}
}

## License
Choose the license consistent with your distribution intent:
- **All rights reserved / internal** (default if keeping it stack-private),
- or a permissive license if you want public reuse.

---

*This repository is a summary component supported by upstream technical papers in the UEVF stack.*
