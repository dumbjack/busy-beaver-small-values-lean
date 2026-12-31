# Busy Beaver Function — Exact Values BB(2) = 6 and BB(3) = 21 (Lean 4)

## 1. Mathematical Statement

This repository provides a unified Lean 4 / Mathlib formalization of the exact Busy Beaver maximum-shifts values for 2-state and 3-state binary Turing machines from `FormalConjectures/Wikipedia/BusyBeaver.lean`:

1. `BusyBeaver.BB_2`: `BB 2 = 6` (Radó 1962).
2. `BusyBeaver.BB_3`: `BB 3 = 21` (Lin–Radó 1965).

## 2. Background and Significance

The Busy Beaver function $\mathrm{BB}(n)$ (maximum shifts before halting over all halting $n$-state, 2-symbol Turing machines) was introduced by Radó (1962). Both theorems share the exact same vendored Turing machine semantics (`StateTransition`, `Turing.BusyBeaver`, `Candidate`, `BB`) from `FormalConjectures/Wikipedia/BusyBeaver.lean` and use the same symmetry-breaking + decidable/certified non-halting classification architecture.

## 3. Scope and Limitations

This repository formalizes the two known small values `BB 2 = 6` and `BB 3 = 21` (both `EXACT` matches to upstream). It does not formalize `BB 4`, `BB 5`, or open values `BB n` for $n \ge 6$.

## 4. Proof Overview

- `Solution/Defs.lean`: Shared Turing machine definitions, halting-step semantics, `Candidate`, and `BB`.
- `Solution/BB2.lean`: Exhibits the 6-step 2-state witness and proves every halting 2-state machine halts in at most 6 steps.
- `Solution/BB3.lean`: Exhibits the 21-step 3-state witness and proves every halting 3-state machine halts in at most 21 steps via symmetry reduction and non-halting deciders.

## 5. Formalization Contributions

- Formalization of 2 known theorems from `FormalConjectures/Wikipedia/BusyBeaver.lean` in Lean 4.36.0 / Mathlib within a single cohesive package sharing unified definitions in `Solution/Defs.lean`.
- Zero `sorry` in `Solution` (`Challenge.lean` intentionally retains `sorry` placeholders for comparator verification) and dependence strictly on the three standard Lean axioms (`propext`, `Classical.choice`, `Quot.sound`).

## 6. Relationship to Prior Work

Consolidates the following prior standalone repositories (pinned to their exact commit SHAs) prior to Palomar registration:

- [https://github.com/dumbjack/busy-beaver-two-lean/tree/2a23b147e69c8710c4634986bc2a84acaff94a80](https://github.com/dumbjack/busy-beaver-two-lean/tree/2a23b147e69c8710c4634986bc2a84acaff94a80) — Consolidated into unified repository busy-beaver-small-values-lean.
- [https://github.com/dumbjack/busy-beaver-three-lean/tree/3788448fddd27ec265bed6753f910c68fc9e0c1a](https://github.com/dumbjack/busy-beaver-three-lean/tree/3788448fddd27ec265bed6753f910c68fc9e0c1a) — Consolidated into unified repository busy-beaver-small-values-lean.

## 7. Upstream Alignment

All target theorems are verified against `google-deepmind/formal-conjectures` (`FormalConjectures/Wikipedia/BusyBeaver.lean` at commit `384a0d0e79b08027ae992a3feda8fa75c794806a`):

| Theorem | Upstream Source | Alignment | Proof Status |
| --- | --- | --- | --- |
| `BusyBeaver.BB_2` | `FormalConjectures/Wikipedia/BusyBeaver.lean` (`384a0d0e79`) | `EXACT` | `0 sorry` |
| `BusyBeaver.BB_3` | `FormalConjectures/Wikipedia/BusyBeaver.lean` (`384a0d0e79`) | `EXACT` | `0 sorry` |

## 8. Verification

- Local build: `lake build Challenge Solution` passes with 0 errors and 0 warnings (`0 sorry` in `Solution`; `Challenge.lean` intentionally retains `sorry` placeholders for comparator verification).
- Standalone re-compilation (`lake env lean -o`), `#print axioms` (`[propext, Classical.choice, Quot.sound]` only), and `Challenge.lean <-> Solution.lean` `pp.all` parity checks all pass.
- Official Palomar Preflight: triggered via `.github/workflows/palomar-preflight.yml` (pending official verification upon push to `main`).

## 9. Reproduction

- **Lean toolchain**: `leanprover/lean4:v4.36.0`
- **Mathlib revision**: `fc4f59e577feb1a4956671bc04ac18aaaf8cd842` (`leanprover-community/mathlib4`)

```bash
lake build Challenge Solution
```

## 10. Authorship and AI Disclosure

- **Author & Responsible Maintainer**: 洪浩淼 (Hong Haomiao) (`dumbjack`)

Hong Haomiao directed the project, established the research selection criteria, coordinated the AI-assisted workflow, and maintains the repository. Gemini Neon generated and refined the Lean formalization and assisted with verification under human direction.

## 11. References and License

- Tibor Radó, *On Non-Computable Functions*, Bell System Technical Journal 41(3), pp. 877-884 (1962), doi:10.1002/j.1538-7305.1962.tb00480.x. Introduces the Busy Beaver function and establishes small values including the 2-state, 2-symbol case. Target theorems in this unified bundle: BusyBeaver.BB_2, BusyBeaver.BB_3.
- Shen Lin, Tibor Radó, *Computer Studies of Turing Machine Problems*, Journal of the ACM 12(2), pp. 196-212 (1965), doi:10.1145/321264.321270. Establishes the exact 3-state, 2-symbol Busy Beaver values including the maximum shift count BB(3) = 21.
- **google-deepmind/formal-conjectures (FormalConjectures/Wikipedia/BusyBeaver.lean)**: https://github.com/google-deepmind/formal-conjectures/blob/384a0d0e79b08027ae992a3feda8fa75c794806a/FormalConjectures/Wikipedia/BusyBeaver.lean. Source of target statements: BusyBeaver.BB_2, BusyBeaver.BB_3.
- **License**: Apache-2.0 (`LICENSE`). Upstream problem statements and vendored definitions retain their original Apache-2.0 copyright notice (`The Formal Conjectures Authors`).
