# 7-Layer Infrastructure Dependency Graph Algebra

**Schema Contract:** `4.2.0-cp1lite`  
**Traversal Caps:** `MAX_CASCADE_NODES = 150`, `MAX_CASCADE_EDGES = 400`

## 1. Seven Infrastructure Layers

| Layer | Label | Categories (`CATEGORY_TO_LAYER`) |
| :--- | :--- | :--- |
| `1` | L1 Banks / EMIs | `emi_bin_sponsor`, `program_manager_and_issuer`, `program_manager`, `us_baas_bank`, `uk_clearing_bank`, `eu_baas_bank`, `eu_uk_licensed_bank`, `eu_licensed_bank` |
| `2` | L2 Card / Fintech Frontends | `card_program`, `fintech_frontend` |
| `3` | L3 Settlement Stablecoins | `stablecoin`, `rwa_commodity_token`, `rwa_yield_token` |
| `4` | L4 Reserves / RWA / Vaults / Hedges | `rwa_fund`, `rwa_vault`, `reserve_hedge` |
| `5` | L5 Fiat Rails / IBAN / Ramps | `fiat_rail`, `iban_provider`, `fiat_ramp` |
| `6` | L6 Chains / Spenders / Oracles | `blockchain`, `spender_contract`, `oracle` |
| `7` | L7 Custodians / Prime Brokers | `custodian`, `prime_broker` |

## 2. Confidence & Exposure Semantics

### 2.1 Evidence Confidence Rank
* `L1` / `V1` = `5` (Primary regulatory register, official gazette, verified on-chain state)
* `L2` / `V2` = `4` (Official issuer ToS, fee schedule, audited attestation, BIN disclosure)
* `L3` / `V3` = `3` (Secondary institutional reporting or corroborated third-party record)
* `L4` / `V4` = `2` (Structured external telemetry or uncorroborated single source)
* `L5` / `V5` = `1` (Unverified lead; blocked from production build by CI gate)

Path confidence decays conservatively (minimum rank along the propagation path) with cycle-safe relaxation.

### 2.2 Exposure Priority
* `OPERATIONAL_HALT` (priority `2`): Disruption halts card authorization, issuance, or settlement rails.
* `RESERVE_EXPOSURE` (priority `1`): Disruption impairs backing reserves, liquidity buffers, or custody assets.
* `NONE` (priority `0`): Informational relationship only; does not propagate failure.

## 3. Fail-Closed Propagation Rules (`RELATION_RULES`)

Every edge `relation_type` must be explicitly registered in `RELATION_RULES`. Unknown relation types fail closed and halt build validation.

Direction semantics:
* `forward`: failure at `source` propagates to `target`.
* `reverse`: failure at `target` propagates to `source`.
* `bidirectional`: failure propagates in both directions.
* `none`: non-propagating informational edge.

| `relation_type` | `propagates` | `flow_direction` | `exposure_type` |
| :--- | :--- | :--- | :--- |
| `bin_sponsorship` | `true` | `forward` | `OPERATIONAL_HALT` |
| `bin_sponsorship_and_cascade` | `true` | `forward` | `OPERATIONAL_HALT` |
| `card_issuance` | `true` | `forward` | `OPERATIONAL_HALT` |
| `cascade_impact` | `true` | `forward` | `OPERATIONAL_HALT` |
| `white_label_emi_issuer` | `true` | `reverse` | `OPERATIONAL_HALT` |
| `settlement_liquidity` | `true` | `reverse` | `OPERATIONAL_HALT` |
| `settlement_and_yield` | `true` | `reverse` | `RESERVE_EXPOSURE` |
| `instant_redemption_rail` | `true` | `reverse` | `RESERVE_EXPOSURE` |
| `liquidity_buffer` | `true` | `reverse` | `RESERVE_EXPOSURE` |
| `psm_liquidity_dependency` | `true` | `reverse` | `RESERVE_EXPOSURE` |
| `reserve_allocation` | `true` | `reverse` | `RESERVE_EXPOSURE` |
| `reserve_backing` | `true` | `reverse` | `RESERVE_EXPOSURE` |
| `yield_backing` | `true` | `reverse` | `RESERVE_EXPOSURE` |
| `shared_issuer_group` | `true` | `bidirectional` | `RESERVE_EXPOSURE` |
| `shared_regulatory_perimeter` | `true` | `bidirectional` | `RESERVE_EXPOSURE` |
| `rwa_cashback_reward` | `false` | `none` | `NONE` |
| `fiat_rail_dependency` | `true` | `reverse` | `OPERATIONAL_HALT` |
| `iban_provider` | `true` | `forward` | `OPERATIONAL_HALT` |
| `ramp_dependency` | `true` | `reverse` | `OPERATIONAL_HALT` |
| `chain_deployment` | `true` | `reverse` | `OPERATIONAL_HALT` |
| `spender_contract` | `true` | `reverse` | `OPERATIONAL_HALT` |
| `oracle_dependency` | `true` | `reverse` | `OPERATIONAL_HALT` |
| `custody_dependency` | `true` | `reverse` | `RESERVE_EXPOSURE` |
| `prime_broker_exposure` | `true` | `reverse` | `RESERVE_EXPOSURE` |
| `reserve_custody` | `true` | `forward` | `RESERVE_EXPOSURE` |
| `marketing_partnership` | `false` | `none` | `NONE` |

## 4. Bitemporal Filtering & Regional Intersection

* **Bitemporal Edges:** Every cascade query evaluates edges against `valid_at` (when the relationship existed in reality) and `known_at` (when the relationship was publicly documented), preventing look-ahead bias in historical incident reconstruction.
* **Regional Intersection:** Multi-hop propagation intersects regional scope constraints along the path. Disjoint regional legs (for example, `EEA`-only and `UK`-only) terminate propagation rather than producing false cross-border propagation.
* **Precomputed Static Artifacts:** All cascades are precomputed deterministically at build time. Runtime edge workers never execute unbounded graph traversals.
