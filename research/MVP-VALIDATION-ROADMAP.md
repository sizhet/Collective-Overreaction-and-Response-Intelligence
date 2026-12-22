# CORI — MVP Validation Roadmap

**Collective Overreaction and Response Intelligence (CORI)**  
Version: v0.1.0 | 2026-12-22 | Status: Proposed engineering and validation plan

## 1. Purpose and scope

The roadmap converts CORI's conceptual assets into independently testable engineering increments. Its purpose is not to build a universal predictor of collective behavior. It is to establish whether a subject can acquire qualified local response intelligence, preserve useful inertia, reduce actionable harm, and grow its future response space under incomplete knowledge.

The first deliverable is a small reproducible laboratory, not a production trading system or autonomous intervention platform. Each increment must produce reusable representations, evidence, failure boundaries and method versions. A failed experiment is a legitimate research output. No stage is considered completed merely because its specification exists.

Companion documents: [Guiding Principles](GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS.md), [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), and [Core Registry](../registry/CORE-CONCEPTS-AND-STRUCTURAL-ALGORITHMS.md).

## 2. Engineering principles

- Start with transparent synthetic episodes and explicit ground truth; introduce real data only after the representation contract is stable.
- Separate representation, retrieval, qualification, authorization, execution and verification. A successful search does not establish method applicability.
- Preserve original observations, as-of-time reference versions and uncertainty. Never silently replace a historical reference with a later estimate.
- Use Small-Change experiments: alter one responsibility or component at a time where feasible.
- Compare against strong, resource-matched baselines, including a no-action alternative.
- Treat MTE (Minimal Threshold Evolution) as local viability and selection; treat MET (Method Evolution and Transfer) as method generation, execution and verification. Neither implies global optimality.
- Keep human authorization and domain safety constraints outside the optimization objective. No simulated qualification grants real-world permission.

## 3. Stage map

| Stage | Deliverable | Primary hypotheses | Proposed gate |
|---|---|---|---|
| MVP 0 | Synthetic episode laboratory | H02 | Reproducible ground truth and failure cases |
| MVP 1 | Event-residual representation | H03 | Correct encoding and calibrated reference evaluation |
| MVP 2 | Differential archive and localization | H04 | Retrieval quality and full lifecycle cost comparison |
| MVP 3 | Subject-centric differentiation | H01, H05 | Harm and actionability evaluated independently |
| MVP 4 | Qualified response comparison | H06 | Constraints, uncertainty and authorization separation |
| MVP 5 | Growing response methods | H07 | Independent inheritance and child-method verification |
| MVP 6 | GERML plugin transfer | H09 | Shared kernel with independently qualified adapters |
| MVP 7 | Brain Unit Society laboratory | H10 | Resource-matched collective learning evaluation |
| Empirical track | Historical and prospective evaluation | H08 and applicable H01–H10 | As-of-time, out-of-sample and independent evidence |

Stages are dependency gates rather than calendar commitments. Independent work may proceed in parallel. H02 begins in MVP 0 but its real-world relevance requires empirical evidence; H01 spans MVP 3–5. All hypotheses remain open at release.

## 4. MVP 0 — Synthetic collective response laboratory

**Input:** seeded generators for normal response, persistent response, delayed propagation, heterogeneous thresholds, information correction and endogenous feedback.

**Build:** a deterministic episode generator with a separate hidden mechanism record, visible observations and reference channel. Include episodes with beneficial persistence, harmful persistence, no actionable response, false alarms, missing data and reference misspecification. Generate multiple subjects for the same episode. Mechanism labels are available to the evaluator, not the response algorithm.

**Output:** versioned episode fixtures, event timestamps, latent causal structure, subject profiles and expected invariants.

**Baselines:** independent threshold agents, fixed response decay and a simple feedback model. Compare heterogeneous threshold selection with matched homogeneous controls for H02.

**Gate:** identical seed and configuration reproduce identical fixtures; timestamps and units are valid; the evaluator can distinguish observation, latent truth and counterfactual simulation. A positive persistence result in a designed generator is not evidence of prevalence in society.

**Failure relay:** revise generator assumptions or add counterexamples rather than tuning the response algorithm to a single constructed mechanism.

## 5. MVP 1 — Event-residual encoding

Implement the Reference Response Channel B(t) = [L(t), U(t)] and signed residual r(t) = y(t)-U(t) above the channel, y(t)-L(t) below it, and zero within it. Preserve channel uncertainty and reference provenance separately. Zero residual does not establish absence of harm.

Encode VIP events, adjacent deltas, triggering anchors, anchor-relative deltas and basic geometry. Keep raw time and normalized time. Missing observations must not be converted to zero residual. Use explicit tie-breaking and anchor versioning.

**Inputs/outputs:** episode observations and reference builder → versioned event sequence and residual representation with uncertainty and units.

**Baselines:** point reference, fixed band, rolling reference and raw curve representation. Evaluate H03 using held-out reference coverage, interval width, false alarm rate and missed consequential deviations. Coverage alone rewards excessively wide bands; report width and proper interval scores together.

**Gate:** exact arithmetic fixtures pass; reference calibration and detection metrics are reported jointly on held-out episodes; uncertain references remain uncertain. No causal overreaction label is inferred from residual alone.

**Failure relay:** reference builder, event extractor or anchor selector receives a separately typed residual.

## 6. MVP 2 — Differential archiving and localization

Build a small in-memory multi-perspective archive before implementing distributed trees. Use the MCPMA-inspired sequence: event sequence search with adjacent deltas and optional dynamic filler; triggering-anchor framing; fine matching with qualified VIP correspondence and scoring. Two-phase localization may group the first two operations into coarse candidate generation followed by fine verification.

**Inputs/outputs:** versioned episode representations and query perspective → ranked episode candidates, exclusion reasons, exact verification scores and provenance. Shared episode identity does not require shared coordinates across perspectives.

**Baselines:** exact exhaustive search under the same final metric, Euclidean nearest neighbors, kNN and DTW under declared normalization. Compare approximate retrieval against exact ground truth; evaluate DTW as a distinct representation/metric baseline rather than assuming identical rankings.

**Metrics:** recall@k, precision@k where relevance labels exist, p50/p95 latency, index construction, memory, incremental update cost and boundary misses. Include neighboring-cell counterexamples; evaluate SISL-style impacting-point compensation as an optional ablation.

**Gate:** report recall and cost jointly at matched workloads. A proposed initial engineering target is recall@10 ≥ 0.95 and lower query cost than exact search, with build and maintenance costs disclosed. This is a design target, not an achieved result; small archives may favor exhaustive search.

**Failure relay:** distinguish representation failure, indexing failure and fine-match failure. Never repair retrieval by using future outcome labels.

## 7. MVP 3 — Subject-centric harmful inertia localization

Introduce subject profiles, interaction links, exposure, buffers, rights, resource constraints and time horizons. Represent impact (beneficial, neutral, harmful, uncertain) independently of actionability (qualified, unavailable, unresolved). AHIL filters subject-linked harmful inertia and identifies candidate actionable paths without asserting causality from association.

**Inputs/outputs:** episode, subject state and link model → harm trajectory, uncertainty, evidence gaps and actionability profile. Keep instantaneous harm rate separate from cumulative loss; preserve delayed harm after the external residual disappears.

**Baselines:** no response, respond to every anomaly, fixed threshold and subject-aware threshold. H01 compares a partial-mechanism policy with these baselines and a privileged full-mechanism oracle as a diagnostic upper reference, not a deployable competitor. H05 tests whether subject differentiation improves net loss under matched resources.

**Metrics:** missed harmful episodes, unnecessary responses, subject loss, false actionability declarations and evidence acquisition cost. Stratify by subject and mechanism completeness.

**Gate:** fixtures with identical object trajectories but distinct subjects produce distinct harm profiles when justified by the model. Unknown causal evidence remains unresolved. Empirical advantage requires held-out comparisons and guardrail compliance.

**Failure relay:** update link, harm, exposure or qualification model separately; preserve negative examples.

## 8. MVP 4 — Response qualification and intervention windows

Implement independent Object, Link and Subject method spaces, including no action. Each method declares prerequisites, preparation time, effect horizon, costs, downside, rollback, authority and evidence. Compare compositions independently; do not sum parent advantages.

For comparable loss units define conservative modeled advantage A_low = L0_low - La_high - C_high - R_high, where the baseline and response losses exclude separately counted costs and risk charges. Use paired scenario differences when available to avoid unnecessarily loose marginal bounds. If units are not commensurable, use a declared scoring tree and hard constraints instead of arbitrary addition.

**Baselines:** no action, object-only, subject-only, link-only, subject-aware threshold and robust constrained selection. Evaluate H06 by habitat, not a global ranking.

**Gate:** no method violating a hard constraint is qualified; missing evidence produces DEFER unless an independent hard violation requires REJECT. FULL, PARTIAL and CONDITIONAL inheritance dispositions do not confer execution authorization. A sandbox simulation requires a separate simulation permission; real execution is out of scope.

**Failure relay:** retain execution, prediction, comparative-effect and qualification residuals; identify whether preparation can open a future window.

## 9. MVP 5 — Conditional inheritance and growing methods

Store versioned mother and child methods, component interfaces, provenance and qualification conditions. Use Two-Ways CCC to examine both supporting commonality and exclusionary differences. Start with explicit rule checks as a proxy, not a claim of complete CCC implementation.

Implement MET's generation, execution and verification responsibilities independently. A child may inherit a qualified component while replacing a failed component. Record a lineage DAG, experimental budget, rollback and retirement conditions. Preserve alternative habitats to avoid premature convergence.

**Baselines:** similarity-only reuse, one-direction qualification, static rules, case-based adaptation and fresh construction. Evaluate H07 with false acceptance, false rejection, coverage, adaptation cost and held-out outcomes. Report risk-coverage curves rather than rewarding blanket rejection.

**Gate:** no unqualified component is silently inherited; child methods receive independent verification on unseen episodes; all versions and failures remain traceable. Compare child versus parent under paired conditions before claiming growth.

**Failure relay:** distinguish qualification, execution, prediction, comparative-effect, localization and coverage residuals. Limit proliferation by resource budget and evidence value, not merely by method count.

## 10. MVP 6 — GERML shared skeleton and object plugins

Transfer the shared event-residual pipeline between a supply-chain laboratory and a synthetic market laboratory, then optionally to engineering or Brain Unit Society. Preserve domain-specific units, semantics and constraints.

The nine proposed plugin responsibilities are Object Adapter, Event Extractor, Anchor Selector, Reference Builder, Residual Encoder, Perspective Provider, Response Method Provider, Outcome Evaluator and Constraint Provider. They may be combined in a small implementation while retaining explicit contracts.

**Baselines:** independent domain implementations and infrastructure-only reuse. Compare shared structural methods at matched functional requirements and test coverage. Measure adapter effort, changed code, semantic defects, runtime and maintenance cost. Record human effort with a consistent accounting protocol.

**Gate:** both domains pass the same interface conformance suite and their own domain-specific tests. No direct cross-domain loss ranking is allowed. A domain method cannot inherit execution qualification from a shared interface. H09 remains unconfirmed until a fair comparative evaluation is performed.

**Failure relay:** isolate interface defects from domain-method defects; revise the smallest shared responsibility that genuinely transfers.

## 11. MVP 7 — Collective response and method learning

Begin with a few independent Brain Units responsible for reference, archive, method and verification. Responsibility types are not a mandatory topology. Use BUSI progressive handshaking, caller-side perspective mapping and DSMEI Calling–Echoing–Grouping–Recalling. Exchange schema, capability, constraints, evidence provenance and commitment boundaries.

Use pairwise alignment and Unaligned AND to retain independent qualifications without forcing a universal score. A verifier must retain the right to reject a proposed composition. Preserve dissent and detect duplicated evidence sources.

**Baselines:** independent units, centralized dispatcher and homogeneous cooperative units, with matched compute, communication and verification budgets. H10 measures qualified output per resource, independent evidence coverage, error propagation, latency and cooperative child-method quality.

**Gate:** reproducible message traces; explicit mapping failures and commitment boundaries; no unauthorized action; independent verification of cooperative methods. Compare organizational overhead as well as benefits. Governance changes themselves require qualification and review.

**Failure relay:** classify partner, semantic, calling-path, method and governance inertia. Preserve useful cooperation while localizing harmful lock-in.

## 12. Empirical validation track

Start after the relevant synthetic gates, not necessarily after all eight stages. For H08 use FIMER's five perspective families as public conceptual inspirations, not replicas of proprietary strategies. Compare within qualified habitats and horizons, including failures, fees, liquidity and transaction costs where applicable.

Use point-in-time datasets, chronological splits, embargoes where overlapping labels require them, and a locked final test set. Record reference versions, data availability, missingness, survivorship and selection effects. Report uncertainty, sensitivity and multiple-comparison handling. Separate predictive evaluation from causal intervention evaluation; the latter needs an identification strategy or an appropriately authorized controlled study.

Evidence progression follows E0 proposal, E1 formal support, E2 synthetic demonstration, E3 retrospective empirical evaluation, E4 prospective or controlled evaluation, and E5 replicated operational evidence. Formal support and empirical evidence are distinct dimensions. No stage automatically promotes a claim to a higher level.

## 13. Minimal executable qualification fixture

This illustrative fixture tests a small conservative qualification rule, not the full CORI architecture. Loss bounds exclude the separately specified costs and risk charges. All amounts are synthetic local loss units. The baseline lower bound is 60; budget is 12; maximum preparation time is two days; minimum advantage is two units.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Method:
    name: str
    loss_upper: float
    cost: float
    risk: float
    days: int
    evidence: bool
    permission: bool = False

def qualify(m):
    advantage = 60 - m.loss_upper - m.cost - m.risk
    if m.cost > 12 or m.days > 2 or advantage < 2:
        return 'REJECT', advantage, False
    if not m.evidence:
        return 'DEFER', advantage, False
    return 'CANDIDATE', advantage, False

methods = [
    Method('object', 35, 15, 2, 3, True),
    Method('link', 40, 8, 2, 2, False),
    Method('subject', 48, 5, 1, 1, True),
    Method('link-confirmed', 40, 8, 2, 2, True),
]
results = [qualify(m) for m in methods]
assert results == [('REJECT', 8, False), ('DEFER', 10, False),
                   ('CANDIDATE', 6, False), ('CANDIDATE', 10, False)]
assert qualify(Method('late', 20, 2, 0, 3, True))[0] == 'REJECT'
assert qualify(Method('low-value', 59, 1, 0, 1, True))[0] == 'REJECT'
assert all(not r[2] for r in results)
assert qualify(Method('permission-only', 40, 8, 2, 2, False, True))[0] == 'DEFER'
```

The fixture shows how new evidence can expand a candidate set without changing the external inertia. The permission field is deliberately not consumed by the qualification function: authorization is a separate responsibility. A production implementation must validate numerical domains, model provenance, rights, safety and all other applicable constraints.

## 14. Experiment record and stage promotion

Every experiment should produce a machine-readable record. Example (planned, not executed):

```json
{
  "experiment_id": "CORI-MVP4-001",
  "stage": 4,
  "hypotheses": ["H06"],
  "status": "planned",
  "evidence_level": "E0",
  "dataset_version": null,
  "method_version": "0.1.0",
  "baseline": "no-action",
  "seed": 42,
  "primary_metric": "paired_net_subject_loss_reduction",
  "minimum_effect": 2,
  "guardrails": ["budget", "time", "rights", "downside"],
  "result": null,
  "execution_authorized": false
}
```

Freeze the primary metric, meaningful effect threshold and guardrails before evaluation. Report supported, contradicted or inconclusive relative to the registered hypothesis and uncertainty; a guardrail failure is separately recorded. A stage promotion requires reproducible artifacts, baseline results, negative cases, independent review and documented residuals. It does not require a positive hypothesis result: a well-characterized failure can justify a revised stage or a different research branch.

## 15. Implementation organization and resource priorities

Proposed lightweight implementation layout (future files, not part of the current release inventory):

```text
implementation/
  README.md
  cori_lab/
    episodes.py
    encoding.py
    archive.py
    subjects.py
    qualification.py
    learning.py
    plugins.py
    cooperation.py
  tests/
  fixtures/
  experiments/
```

Use Python standard library first, deterministic fixtures and JSON records. Add numerical or indexing libraries only when a measured need appears. Prioritize MVP 0–4 and a minimal MVP 5 loop; then develop the GERML transfer and collective learning experiments. Keep empirical evaluation as a separate track. No staffing, schedule or budget commitment is implied by this sequence.

## 16. Open residuals and research relay

P0: reference uncertainty and endogenous reference identification; event/anchor stability; differential boundary compensation; subject harm attribution; intervention qualification; shared plugin semantics. P1: method habitat coverage and proliferation economics; financial perspective evidence; cooperative learning and governance overhead. These priorities complement the existing research directions rather than replacing their IDs.

Relay results to RIMTE-SI (selection and local viability), MCPMA-2027 (GERML shared skeleton), NCII (conditional inheritance), SISL (boundary compensation), MET/FIU (method generation and composition), EFI (evolutionary freedom), and DSMEI/BUSI (cross-system cooperation). Cross-repository versions and links require release-time verification.

**High-water mark:** Build the smallest independently verifiable response-intelligence loop, preserve its qualified intelligence, and let its measured residuals determine the next increment of growth.

This roadmap is a proposal. The embedded fixture demonstrates only a stipulated qualification rule; no full MVP, empirical comparative advantage, or autonomous intervention capability is claimed.
