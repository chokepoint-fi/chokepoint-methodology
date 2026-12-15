# Chokepoint Intelligence Methodology

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24872788.svg)](https://doi.org/10.5281/zenodo.24872788)

Open methodological specification, 7-layer dependency graph algebra, and JSON Schema contracts for **Chokepoint** (`https://chokepoint.fi/`), published by **Chokepoint Intelligence**.

This repository contains **methodology and schema definitions only**. It contains zero proprietary datasets, zero raw entity records, zero credentials, and zero non-public personal data.

## Contents

* `SPEC_DISCLOSURE_GRADE_v1.1.md` - Deterministic formula, weights, grade bands (`A+` to `F`), `Decimal` `ROUND_HALF_UP` rounding, `user_remediation` rules, and Commercial Weight Firewall for `scoring_v1.1.5`.
* `SPEC_7LAYER_GRAPH_ALGEBRA.md` - 7-layer infrastructure taxonomy, fail-closed propagation rules (`RELATION_RULES`), bitemporal filtering (`valid_at`, `known_at`), regional intersection, and hub caps (`150` nodes / `400` edges).
* `SPEC_GOVERNANCE_AND_LEGAL.md` - V1-V5 primary-source proof hierarchy, regulatory scope, Commercial Weight Firewall, Right of Reply (`2/10` business days), Corrections Log policy, and coordinated vulnerability disclosure (`ISO/IEC 29147`).
* `schemas/node.schema.json` - Public JSON Schema (Draft 2020-12) for graph nodes (`schema_version: 4.2.0-cp1lite`).
* `schemas/edge.schema.json` - Public JSON Schema (Draft 2020-12) for directed dependency edges.
* `schemas/event.schema.json` - Public JSON Schema (Draft 2020-12) for verified operational and regulatory events.
* `CITATION.cff` - Machine-readable citation metadata for GitHub, Zenodo DOI archival, and ORCID indexing.

## Editorial Independence & Commercial Firewall

* **No paid placement.** Commercial relationships, if any, are disclosed per entity and carry zero weight in `Disclosure Grade v1.1`.
* **Informational and research scope only.** Chokepoint does not provide financial, investment, legal, or tax advice, nor does it rank products by advertised yield or fee marketing claims.
* **Right of Reply:** Factual corrections supported by primary documentation (V1/V2) are handled under a 2-business-day acknowledgment and 10-business-day resolution SLA at `corrections@chokepoint.fi`.

## Permanent Archival & Citation

* **Zenodo Concept DOI (latest version / Schema 4.2.0-cp1lite):** [`10.5281/zenodo.24872788`](https://doi.org/10.5281/zenodo.24872788)
* **Suggested citation:** Chokepoint Intelligence (2026). *Chokepoint Intelligence Methodology v1.1 (Schema 4.2.0-cp1lite)*. Zenodo. https://doi.org/10.5281/zenodo.24872788

## Licensing

* **Specifications and documentation (`*.md`):** Creative Commons Attribution 4.0 International (`CC-BY-4.0`, see `LICENSE-DOCS.md`).
* **JSON Schemas (`schemas/*.json`):** Apache License 2.0 (`Apache-2.0`, see `LICENSE-CODE.md`).

## Contributions & Read-Only Mirror Policy

This repository is published as a **read-only public mirror** of canonical specifications maintained by Chokepoint Intelligence. Unsolicited pull requests are not merged directly; any externally accepted contribution requires a signed CLA/DCO and maintainer review to preserve unambiguous licensing (`CC-BY-4.0` for docs, `Apache-2.0` for schemas). Submit factual corrections or methodology questions via `corrections@chokepoint.fi` (or `team@chokepoint.fi`), and vulnerability reports via `security@chokepoint.fi`.
