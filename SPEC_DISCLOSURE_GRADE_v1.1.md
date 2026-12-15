# Disclosure Grade v1.1 Specification (`scoring_v1.1.5`)

**Status:** Frozen for January 2027 public release (Errata v1.1.5; `A+`..`F` bands, `Decimal` `ROUND_HALF_UP`, `user_remediation`; formula weights unchanged).  
**Model Version:** `scoring_v1.1.5`  
**Schema Contract:** `4.2.0-cp1lite`

## 1. Core Formula

For every Layer 2 card or fintech frontend node, the deterministic Disclosure Grade score is computed as:

    score = clamp_int(ROUND_HALF_UP(Decimal(B_arch) * Decimal(K_legal) * Decimal(M_incidents)), 0, 100)

Where:
* `B_arch` is an integer in `[40, 100]` measuring architectural visibility, custody mechanics disclosure, and active L1 issuer linkage.
* `K_legal` is a multiplier in `[0.50, 1.00]` (or capped at `0.30` if a `struck off` regulatory status is documented) measuring legal entity disclosure, custody legal clarity, issuer regulatory verification, yield disclosure completeness, and documented conflicts.
* `M_incidents` is a multiplier in `[0.75, 1.00]` reflecting manually confirmed (`confirmed_l2`) historical incidents or regulatory enforcement actions.

**Rounding & Determinism (`scoring_v1.1.5`):** Unless hard-capped at `0.30` by `struck_off_cap`, `K_legal` is clamped to `[0.50, 1.00]` and quantized to two decimal places (`0.01`) using `Decimal` `ROUND_HALF_UP` (replacing IEEE-754 float banker's rounding). The final score multiplies `Decimal(str(B_arch))`, `Decimal(f"{K_legal:.2f}")`, and `Decimal(f"{M_incidents:.2f}")`, quantizes to the nearest integer (`1`) with `ROUND_HALF_UP`, and clamps to `[0, 100]`.

## 2. Grade Bands

| Score Range | Disclosure Grade |
| :--- | :--- |
| `85 - 100` | `A+` |
| `78 - 84` | `A` |
| `70 - 77` | `B` |
| `60 - 69` | `C` |
| `48 - 59` | `D` |
| `0 - 47` | `F` |

Technical audit bands `A+` through `F` measure completeness of public documentation only; they are not credit ratings, ESG ratings, or measures of safety, solvency, or suitability. Monotonicity is enforced by automated invariant testing across all integer scores `0..100`.

## 3. Component A: Architectural Base (`B_arch`)

`B_arch = min(100, b_vis + b_custody + b_edges)`

### 3.1 Visibility Depth (`b_vis`)

| `visibility_depth` | Points (`b_vis`) |
| :--- | :--- |
| `level_4_rwa_lookthrough` | `70` |
| `level_3_stablecoin_offchain_reserve` / `level_3_stablecoin_reserve` | `60` |
| `level_2_deposit_or_spender_only` / `level_2_deposit_or_spender` | `50` |
| `level_1_blackbox` (or default) | `40` |

### 3.2 Custody Mechanics (`b_custody` and `s_custody_legal`)

If a card-balance custody gap is documented (`card_funds_storage: not_disclosed`, `card balance: not_disclosed`, or `converted to usd on arrival`), `has_card_balance_gap = true`.

| Custody Profile | `b_custody` | `s_custody_legal` |
| :--- | :--- | :--- |
| `not_disclosed` or empty | `0` | `0.00` |
| `safe_smart_account` or `direct_self_custody` (no balance gap) | `20` | `0.10` |
| `self-custody` / `non-custodial` / `smart contract` (no gap, not prepaid/custodial) | `18` | `0.10` |
| `mpc` / `hybrid` / `collateral` / `ssb` / `fdic` / `segregated` / `title transfer` / `non-custodial` / `approve_model` (no gap) | `12` | `0.08` |
| Same hybrid / segregated / `approve_model` category with balance gap | `8` | `0.05` |
| Other disclosed custodial structure | `6` | `0.05` |

### 3.3 Active L1 Issuer Edges (`b_edges`)

| Active L1 Issuer Links | Points (`b_edges`) |
| :--- | :--- |
| `>= 2` active L1 issuers | `10` |
| `1` active L1 issuer | `6` |
| `0` active L1 issuers | `2` |

## 4. Component B: Legal & Disclosure Multiplier (`K_legal`)

`K_legal = 0.50 + s_entity + s_custody_legal + s_issuer_tier + s_yield - p_conflict`

Clamped to `[0.50, 1.00]` rounded to 2 decimal places, unless `struck_off_cap` is triggered, in which case `K_legal = 0.30`.

* **`s_entity` (Legal Entity Disclosure):**
  * `0.12` if `legal_entity` is `disclosed` and includes a verifiable corporate form token (`ltd`, `limited`, `llc`, `inc`, `s.a.`, `s.a.s`, `sas`, `sia`, `uab`, `ag`, `gmbh`, `srl`, `sezc`, `pte`, `plc`, `b.v.`, `corp`, `ehf`) or a registration number (`>= 4` digits).
  * `0.06` if disclosed without a verifiable corporate form token or registration number.
  * `0.00` if `not_disclosed`.
* **`s_issuer_tier` (Best Active L1 Issuer Verification):**
  * `0.18` if linked L1 issuer has `regulator_register_verified` evidence, named regulator, or verified jurisdictions.
  * `0.12` if linked L1 issuer has secondary audit metadata.
  * `0.08` if linked L1 issuer exists without secondary audit metadata.
  * `0.00` if no active L1 issuer link.
* **`s_yield` (Yield Disclosure Completeness, NOT Yield Magnitude):**
  * `0.10` if yield/APY is offered and its underlying terms are `disclosed`.
  * `0.08` if no yield/APY is advertised or referenced.
  * `0.00` if yield/APY is advertised but terms are `not_disclosed`.
  * **Invariance Guarantee:** Changing advertised APY magnitude (for example, `1% APY` vs `99% APY`) produces a score delta of exactly `0`.
* **`p_conflict` (Documented Conflicts & Gaps):**
  * `+0.03` maximum from linked L1 issuer registry conflicts.
  * `+0.05` if card-level conflicts or contradiction markers are documented.
  * `+0.04` if `has_card_balance_gap` is true.
* **`struck_off_cap`:** If either the card operator or a linked L1 issuer has a documented `struck off` registry status, `K_legal` is hard-capped at `0.30`.

## 5. Component C: Operational Incident Multiplier (`M_incidents`)

Starts at `1.00` and applies the minimum (most severe) applicable multiplier across `confirmed_l2` events linked to the node, excluding non-operational event classes (`external_regulatory_action`, `sponsor_supervisory_action`, and `corporate_action`), which are logged neutrally in the event feed and dependency graph without penalizing a card program's `M_incidents`:

* `0.75` for `critical` events involving a `struck off` registry action (evaluated before `user_remediation`).
* For other `critical` events with an explicit `user_remediation` enum (`full`, `partial`, `none`; any other non-empty value fails closed with `ValueError`): `0.95` for `full`, and `0.82` for `partial` or `none`.
* For other `critical` events where `user_remediation` is omitted or empty, a deterministic summary fallback applies: `0.95` when documented refund, reimbursement, migration, or relaunch is present (excluding negated `no ...` phrasing); otherwise `0.82`.
* `0.92` for `warning` events.
* `0.95` if a linked L1 issuer has a documented regulatory precept, fine, or enforcement flag and `M_incidents` would otherwise remain `1.00`.

No ad-hoc `closure_multiplier` is applied in `scoring_v1.1.5`; formal program closures and sunsets are represented strictly through verified `confirmed_l2` events and archived display status.

## 6. Commercial Weight Firewall & Version Roadmap

* **Zero Commercial Weight:** Automated CI invariant tests verify that no affiliate, referral, paid placement, or sponsorship terms exist in the scoring engine, and that injecting commercial metadata fields produces a score delta of `0`.
* **Orthogonal Signals:** Behavioral and operational telemetry (V1 regulatory dispatches, V2 Terms & T&C diffs, official issuer notices, and uptime probes) are displayed strictly as orthogonal badges separate from Disclosure Grade.
* **Post-Release v1.2 Scope:** Any future scoring revision (such as incorporating hard V1/V2 registry facts like GLEIF LEI status, verified EIP-55 contract locks, or replacing `M_incidents` with a primary-source staleness/discrepancy multiplier) will be published as `v1.2` with a dated entry in the public Corrections Log.
