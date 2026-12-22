# CORI — Open Residuals and Research Relay

**Collective Overreaction and Response Intelligence (CORI)**  
Version: v0.1.0 | 2026-12-22  
Status: Proposed research agenda; open experimental validation

## 1. Purpose

An open residual is a specifically identified gap between the intelligence currently available and the intelligence required for a qualified task. It may be a mathematical ambiguity, a missing observation, an inadequate localization structure, a failed method, or an uncovered habitat. It is not necessarily a numerical error.

CORI preserves these gaps as first-class research assets rather than concealing them behind a successful demonstration. The objective is to make the next increment of intelligence discoverable, independently testable, and transferable to other research participants.

This document complements [Guiding Principles and High-Water Marks](GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS.md), [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), and [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md). All proposed experiments below remain open; an illustrative construction is not an empirical result.

## 2. Residual registry and priorities

P0 denotes a foundational dependency or a blocking qualification problem. P1 denotes an important expansion that can proceed independently where its prerequisites are available. Priority is not a claim of scientific importance or an execution authorization.

| ID | Open residual family | Priority | Hypotheses | MVP |
|---|---|---|---|---|
| RD-01 | Elegant event-residual representation and localization | P0 | H03, H04 | 1–2 |
| RD-02 | Uncertain and endogenous reference channels | P0 | H01, H03 | 0–1 |
| RD-03 | Actionable Harmful Inertia Localization (AHIL) | P0 | H02, H05 | 0, 3 |
| RD-04 | Object–Link–Subject intervention qualification | P0 | H06, H07 | 4–5 |
| RD-05 | GERML skeleton and domain plugins | P0 | H09 | 6 |
| RD-06 | Financial method and evidence ecology | P1 | H08 | Empirical track |
| RD-07 | Collective method learning | P1 | H10 | 7 |
| RD-08 | Growing actionability and intelligence-society governance | P1 | H05, H06, H10 | 4–7 |

These eight families are stable research identifiers for this release. Sub-residuals may be split or added without renumbering their parents.

## 3. RD-01 — Elegant event-residual representation and localization

**Gap.** A raw curve can contain redundant observations while an event sequence can discard the very geometry that distinguishes two episodes. A useful representation must balance compactness, fidelity, uncertainty and search cost.

**Research tasks.** Develop VIP event extraction under irregular sampling and noise; separate Adjacent-Delta from Triggering-Anchor relative geometry; qualify normalization by perspective and units; preserve alternative anchor hypotheses; investigate Dynamic Filler and optional Half-Magnitude filters without assuming that they preserve recall. Explore Multi-Perspective Differential Trees, Euclidean-assisted localization and secondary boundary compensation using SISL. Keep the original observations accessible for drilldown.

**Experiment.** Generate episodes with controlled shifts in onset, amplitude, duration, sampling density and event omission. Compare exact search, Euclidean distance, kNN and DTW against the MCPMA-inspired three-stage search. Measure recall at fixed candidate budget, latency, memory, offline construction and incremental maintenance cost. Include cases where the nearest qualified episode lies across a cell boundary.

**Failure boundary.** A faster search that systematically loses rare but important episodes is not a qualified improvement. Similarity is not method applicability. Preserve both localization misses and false method transfers as distinct residuals.

**Relay.** MCPMA-2027, TCI, RDI and SISL. Start with [CORI-007](../papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md) and [CORI-014](../papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md).

## 4. RD-02 — Uncertain and endogenous reference channels

**Gap.** A rational/reference response channel is a versioned model, not an observable universal rationality standard. Collective responses can change the conditions used to construct the reference itself.

For observed response y and channel [L,U], the signed residual is y-U above U, y-L below L, and zero inside. A zero residual may result from reference movement rather than recovery. A nonzero residual is not proof of irrationality.

**Research tasks.** Separate observation residual, reference evolution and counterfactual endogenous reference residual. Preserve reference alternatives, uncertainty, provenance and as-of-time information. Investigate interval calibration, change points and feedback models. Do not identify a causal feedback effect from temporal association alone.

**Experiment.** Compare frozen, exogenously updated and feedback-sensitive references on paired synthetic trajectories with known generating mechanisms. Vary feedback strength and reference misspecification. Measure coverage, width, detection delay, false alarms and sensitivity to alternative reference builders. In empirical work, define the intervention and estimand before choosing identification assumptions; use sensitivity analysis when identification is incomplete.

**Failure boundary.** A channel widened until every observation fits is not informative. A reference reconstructed with future information is not eligible for prospective evaluation.

**Relay.** RIMTE-SI, RDI and reflexivity research; [EXT-001](../extensions/EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution.md). For external causal methodology, see Hernán and Robins, *Causal Inference: What If* (2020), https://miguelhernan.org/whatifbook . This is methodological background, not evidence validating CORI.

## 5. RD-03 — Actionable Harmful Inertia Localization

**Gap.** Persistence, harm and actionability are different properties. The same collective inertia may benefit one subject, harm another and be irrelevant to a third. The proportion of benign or background inertia is an empirical question.

**Research tasks.** Maintain separate Object Inertia and Subject–Inertia Interaction structures. Express exposure, buffering, propagation delay and subject rights. Distinguish signed harm flow from accumulated loss and persistent damage stock. Investigate heterogeneous thresholds and MTE (Minimal Threshold Evolution) as a possible contributor to collective inertia, without treating it as a universal causal explanation.

**Experiment.** Use shared episodes with multiple subject profiles. Compare all-anomaly response, fixed thresholds, subject-aware thresholds and AHIL under equal information and resource budgets. Measure harmful-event recall, unnecessary response cost, cumulative subject loss and missed intervention windows. Include delayed harm after the object residual disappears and cases where apparently beneficial inertia later becomes harmful.

**Failure boundary.** A method that protects one subject by violating another subject's rights is not automatically qualified. Missing evidence must remain unresolved rather than being interpreted as harmlessness.

**Relay.** RIMTE-SI, TCI and RDI; [CORI-011](../papers/CORI-011-Actionable-Harmful-Inertia-Localization.md), [EXT-002](../extensions/EXT-002-Inertia-Harm-Trajectory-Channels.md).

## 6. RD-04 — Object–Link–Subject intervention qualification

**Gap.** The most promising response may act on the object, the interaction link or the subject. Their effects can overlap, interfere or depend on timing. Historical success alone does not establish present qualification.

**Research tasks.** Separate method retrieval, positive qualification evidence, exclusion evidence, comparative evaluation and execution authorization. Formalize Two-Ways CCC and FULL, PARTIAL, CONDITIONAL, DEFER and REJECT inheritance dispositions. Preserve method components and their failure boundaries. Investigate Small-Change responses, reversibility, recovery windows and independent verification.

For comparable loss units and a specified horizon, a conservative modeled advantage may be computed as baseline loss lower bound minus response loss upper bound minus cost and non-overlapping risk allowance. Do not count the same risk twice. Where units cannot be combined legitimately, retain a Scoring Tree with Uncertainty and non-compensatory constraints.

**Experiment.** Compare no action, object intervention, link intervention, subject adaptation and independently qualified compositions. Use paired scenarios with identical initial conditions and exogenous disturbances. Test missing evidence, expired evidence, conflicting permissions, resource scarcity and failed rollback. Compare similarity-only inheritance, positive-only qualification and Two-Ways CCC.

**Failure boundary.** Candidate qualification is not permission to execute. An unidentifiable counterfactual effect remains unknown. A composition cannot inherit the sum of its parents' advantages without separate evidence.

**Relay.** NCII, MET (Method Evolution and Transfer), FIU and DGML-IFL; [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md), [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md).

## 7. RD-05 — Generalized Event-Residual Method Learning

**Gap.** MCPMA and CORI appear to share structural responsibilities, but a common architecture may conceal incompatible domain semantics or impose unnecessary abstraction costs.

**Research tasks.** Develop a minimal GERML contract for nine plugin responsibilities: Object Adapter, Event Extractor, Anchor Selector, Reference Builder, Residual Encoder, Perspective Provider, Response Method Provider, Outcome Evaluator and Constraint Provider. Preserve three distinct transfer levels: infrastructure, structural method and domain method. Keep causal and authorization obligations explicit in CORI-specific extensions.

**Experiment.** Implement a market-pattern search plugin and a supply-chain response plugin. Reuse only interfaces and components whose semantics have been qualified. Compare independent implementations, infrastructure-only reuse and GERML structural reuse at matched functional scope. Measure development effort, semantic defects, test coverage, runtime overhead and maintenance cost. Include a deliberately incompatible plugin to verify rejection.

**Failure boundary.** Shared field names are not shared semantics. A plugin interface that silently drops uncertainty or domain constraints fails qualification. Domain-specific methods require new evidence before transfer.

**Relay.** Proposed MCPMA-2027 GERML Relay Piece; [CORI-016](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md), [EXT-006](../extensions/EXT-006-Cross-Domain-Subject-Centric-Response-Intelligence.md). The companion relay number and release version remain to be assigned.

## 8. RD-06 — Financial method and evidence ecology

**Gap.** Intrinsic value, reflexivity, macro-cycle and risk, statistical residuals, and portfolio exposure operate on different horizons, objects and constraints. Their comparative advantages cannot be reduced to a universal ranking.

**Research tasks.** Grow FIMER with public, reproducible method descriptions and versioned evidence. Distinguish publicly inspired research seeds from proprietary strategies. Record unsuccessful methods, transaction costs, liquidity, capacity, survivorship, benchmark selection and information availability. Preserve independent perspectives and pairwise alignment without forcing a total score.

**Experiment.** Use point-in-time datasets and predeclared rolling out-of-sample tests. Compare methods within matched subject profiles, horizons and risk constraints. Report uncertainty and sensitivity to costs and regime changes. Do not tune on the final evaluation set. Where a historical strategy cannot be reconstructed, evaluate only the explicitly specified proxy.

**Failure boundary.** Public reputation, retrospective performance and synthetic registry records do not validate a method. No investment execution is authorized by this research.

**Relay.** MI-SESI, MCPMA-2027 and RIMTE-SI; [FIMER](../registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json), [CORI-021](../papers/CORI-021-Financial-Method-and-Evidence-Registry.md).

## 9. RD-07 — Collective method learning

**Gap.** Cooperation can produce complementary intelligence but also redundant computation, correlated errors, translation loss and consensus inertia.

**Research tasks.** Develop progressive handshaking, caller-side perspective mapping, bidirectional Mountain-Echo and independent evidence preservation. Study pairwise alignment and Unaligned AND for non-identical perspectives. Distinguish collective execution from collective learning: the latter must produce a reusable, qualified change in method or cooperation capability.

**Experiment.** Compare isolated BUs, centralized dispatch, homogeneous cooperation and heterogeneous autonomous cooperation under matched computation, communication and verification budgets. Introduce stale profiles, contradictory evidence and partner failure. Measure task quality, evidence omission, communication overhead, recovery and independently verified child-method improvement.

**Failure boundary.** Agreement is not independent corroboration. More calls or more generated methods are not evidence of greater intelligence. Preserve dissent and provenance.

**Relay.** DSMEI and BUSI; [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md), [CORI-023](../papers/CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society.md).

## 10. RD-08 — Growing actionability and recursive governance

**Gap.** Present actionability is only a snapshot. Preparation may open future intervention windows, while stable cooperation may accumulate threshold debt and lock-in.

**Research tasks.** Learn evidence acquisition, resource preparation, alternative links, faster child methods and partner discovery. Maintain separate potential, qualified and authorized action spaces. Study intervention-window expiry, opportunity cost and the preservation of future options. Apply AHIL recursively to governance, calling paths and resource allocation, while preserving autonomy, rights and legitimate commitments.

**Experiment.** Compare reactive-only policies with preparation-aware policies across repeated episodes. Charge preparation and maintenance costs even when no intervention occurs. Compare bounded method proliferation with unrestricted generation and fixed method libraries. Evaluate qualified coverage, option preservation, harmful lock-in, resource consumption and rollback success.

**Failure boundary.** A larger method library or action space is not necessarily better. Preparation can waste resources, and governance revision can destroy useful accumulated intelligence. Rights and safety are hard constraints, not optimization penalties that may be traded away.

**Relay.** EFI, NCII, FIU, BUSI; [EXT-003](../extensions/EXT-003-Intervention-Windows-and-Actionability-Evolution.md), [EXT-004](../extensions/EXT-004-Method-Competition-Cooperation-and-Proliferation.md), [EXT-005](../extensions/EXT-005-Collective-Inertia-in-Brain-Unit-Societies.md).

## 11. Dependency and growth map

The following edges describe proposed research dependencies, not mandatory serial implementation:

```mermaid
graph TD
  R2[RD-02 Reference] --> R1[RD-01 Representation]
  R1 --> R3[RD-03 AHIL]
  R2 --> R3
  R3 --> R4[RD-04 Qualification]
  R1 --> R5[RD-05 GERML]
  R4 --> R5
  R4 --> R6[RD-06 FIMER]
  R5 --> R7[RD-07 Collective Learning]
  R4 --> R8[RD-08 Actionability]
  R7 --> R8
  R8 -. new residuals .-> R3
  R6 -. empirical residuals .-> R2
```

An empirical or theoretical subproblem may proceed in parallel using an explicit substitute for a missing dependency. The future Structural Intelligence Research Dependency and Growth Map may inherit these nodes and edges as candidate assets, with versioned provenance and independently qualified dependency semantics.

## 12. Open residual record contract

The following JSON is a proposed machine-readable record, not a new required repository file.

```json
{
  "residual_id": "RD-04.01",
  "parent_id": "RD-04",
  "version": "0.1.0",
  "priority": "P0",
  "status": "open",
  "responsibility": "method qualification",
  "gap": "Missing evidence for composition compatibility",
  "hypothesis_ids": ["H06", "H07"],
  "dependencies": ["RD-03"],
  "evidence_level": "E0",
  "next_experiment": "Paired component and composition test",
  "baseline": "Independently qualified single methods",
  "failure_boundary": "Incompatible component constraints",
  "execution_authorized": false,
  "relay_targets": ["NCII", "FIU"],
  "owner": null,
  "evidence_refs": []
}
```

A residual may be open, investigating, partially resolved, resolved within scope, blocked, or superseded. Resolution requires a scoped claim, reproducible evidence, a comparator where relevant, explicit limitations and independent review. Never delete a failed experiment merely because a successor succeeds. Reopen a resolved residual when its assumptions or qualification boundaries change.

## 13. Research relay protocol

1. Select a residual or propose a child residual with a stable parent ID.
2. Declare the local perspective, subject constraints, intended intelligence responsibility and dependencies.
3. Specify a small experiment, strong baseline, resource budget and falsification condition before evaluation.
4. Publish inputs, method versions, code or procedure, outcomes, uncertainty and negative evidence, subject to privacy and lawful access.
5. Return a qualified result or a refined residual; distinguish evidence from interpretation.
6. Propose inheritance into CORI or a companion repository. Preserve provenance and require independent qualification before integration.

A relay contribution need not solve the entire parent problem. A counterexample, better metric, narrower qualification condition or reproducible failure is a legitimate contribution. Cross-repository relay does not imply that the receiving project has accepted the proposal.

## 14. Closing research position

The long-term objective is not a universal response algorithm. It is an open ecology of independently growing response intelligence that can preserve subjects, inherit qualified methods and expand future options under explicit constraints.

Preserve the high-water marks, expose the residuals, and let independently verifiable research determine the next increment of intelligence.
