# CORI — Research Relay

**Collective Overreaction and Response Intelligence (CORI)**  
*From Collective Inertia and Subject Preservation to Differential Archiving, Growing Response Methods, and Multi-Perspective Intelligence Ecology*  
DBM-SI No. 119 | v0.1.0 | December 22, 2026

**Status:** Open research workspace; proposed relay architecture. No independent Relay Piece is declared released by this document.

## 1. Purpose

The relay directory is the incremental growth boundary of CORI. The core repository establishes a research framework; a Relay Piece develops a particular unresolved intelligence responsibility without requiring the entire framework to be rewritten.

A relay may contribute a mathematical correction, an alternative reference model, a localization algorithm, a subject-specific response method, a counterexample, a reusable interface, or a reproducible experiment. Its value is determined by its qualified contribution, not its size or agreement with the parent research.

The [Relay Invitation](../RELAY-INVITATION.md) addresses prospective contributors. This document describes how contributions can be organized, qualified, inherited and connected across research repositories. The [Research Compass](../RESEARCH-COMPASS.md) supplies the broader direction; the [Open Residual Registry](../research/OPEN-RESIDUALS-AND-RELAY.md) supplies the stable RD identifiers.

## 2. Relay principles

- **Autonomy:** contributors may challenge assumptions, propose competing methods or work on a single residual.
- **Small-Change:** preserve useful existing intelligence and isolate the smallest meaningful change where practical.
- **Independent qualification:** distinguish positive applicability evidence from exclusion evidence using Two-Ways CCC; retain uncertainty and failure boundaries.
- **Conditional inheritance:** an intelligence increment may be inherited fully, partially or conditionally, deferred, or rejected in a particular context.
- **Evidence preservation:** retain failed experiments, alternative explanations, provenance and the conditions under which a result was obtained.
- **Evolutionary freedom:** a relay should expand qualified research options rather than force every participant into one method, perspective or implementation.

MTE means **Minimal Threshold Evolution**. MET means **Method Evolution and Transfer**. MTE concerns viability and selection under thresholds; MET concerns the evolution and transfer of methods. Neither substitutes for independent evidence or execution authorization.

## 3. Candidate relay entry points

The following are candidate work packages, not assigned RP numbers or completed assets. P0 and P1 inherit the priorities of the open residual registry.

| Residual | Priority | Candidate contribution | Minimum validation |
|---|---|---|---|
| RD-01 | P0 | Compact event-residual encoding and boundary-aware search | Recall and cost against exact search, Euclidean and DTW baselines |
| RD-02 | P0 | Uncertain and endogenous reference channels | Calibration, reference-shift tests and explicit causal assumptions |
| RD-03 | P0 | Actionable Harmful Inertia Localization (AHIL) | Shared episodes with heterogeneous subjects; harmful-event recall and unnecessary response cost |
| RD-04 | P0 | Object–Link–Subject qualification | Paired no-action and response scenarios, hard constraints and exclusion evidence |
| RD-05 | P0 | Generalized Event-Residual Method Learning (GERML) | Cross-domain plugin transfer with semantic compatibility and rejection tests |
| RD-06 | P1 | Financial Intelligence Method and Evidence Registry (FIMER) growth | Point-in-time evidence, matched horizons, costs, risk and failure records |
| RD-07 | P1 | Collective method learning | Isolated versus cooperating units under matched budgets and independent verification |
| RD-08 | P1 | Growing actionability and recursive governance | Repeated episodes, preparation costs, option preservation and lock-in tests |

A contributor can split a residual into sub-residuals, for example RD-04.01 for composition compatibility. The parent identifier should remain stable. A new relay need not resolve its entire parent residual.

## 4. Modular Relay Piece convention

A small contribution may begin as a single Markdown document. When it grows into an independent research unit, the following optional structure is recommended:

```text
relay/
├── README.md
└── RP-<assigned-id>-<descriptive-title>/
    ├── README.md
    ├── ABSTRACT.md
    ├── papers/
    ├── specs/
    ├── examples/
    ├── extensions/
    ├── research/
    │   ├── CLAIMS-AND-EVIDENCE.md
    │   ├── TESTABLE-HYPOTHESES.md
    │   └── OPEN-RESIDUALS-AND-RELAY.md
    └── figures/
```

Create only the directories needed by the contribution. Assign identifiers when a piece is actually registered; do not infer them from RD numbers. The Relay Piece README should explain its parent residual, intelligence responsibility, dependencies, contribution, evidence status, limitations and next research openings. Relative links should resolve within the actual repository. External references should identify the repository and version or commit when available.

This convention is a research organization pattern, not a compulsory software framework.

## 5. Cross-repository intelligence relay

The following map describes proposed intellectual relationships, not verified software dependencies or claims that the external repositories implement CORI.

| Research family | Intelligence inherited by CORI | Candidate feedback from CORI |
|---|---|---|
| RIMTE-SI | Rational and selection spaces, dual residuals, pairwise alignment, MTE | Subject-specific harm, actionable inertia and growing response spaces |
| MCPMA-2027, TCI, RDI | VIP sequence search, anchor-relative geometry, trajectory channels and residual-driven intelligence | Reference-channel residuals, subject interaction channels and GERML generalization |
| SISL | Secondary structures and boundary compensation | Rare harmful episodes missed across differential cells; cost-sensitive compensation tests |
| NCII | Two-Ways CCC and conditional intelligence inheritance | Method applicability failures and qualification residuals |
| MET, DGML-IFL, FIU | Generation–execution–verification separation, counterexample-driven learning and method units | Object–Link–Subject child methods and preparation methods |
| EFI | Open-ended growth, controlled proliferation and evolutionary freedom | Growing actionability, preparation cost and threshold debt |
| MI-SESI | Market event and multi-perspective information structures | FIMER evidence ecology and endogenous reference residuals |
| DSMEI, BUSI | Cross-system Mountain-Echo, caller-side mapping and autonomous cooperation | Collective response learning, consensus inertia and recursive governance |

These families are grouped for readability. A specific relay should name the exact inherited component rather than claim inheritance of an entire repository. Research feedback may be bidirectional even when software dependencies must remain acyclic.

## 6. Two immediate cross-repository relay opportunities

### 6.1 RIMTE-SI — CORI research pointer

CORI extends the distinction between rational and observed response spaces toward subject-specific consequences and qualified responses. A lightweight pointer in RIMTE-SI could describe the relationship, identify CORI as the independent research home, and return open questions about threshold heterogeneity, collective inertia and evolutionary freedom.

The pointer should not duplicate CORI's papers or claim that every persistent collective response is caused by MTE. Its exact location and identifier remain to be agreed in the target repository.

### 6.2 MCPMA-2027 — GERML companion

The proposed companion Relay Piece, *Generalized Event-Residual Method Learning*, should investigate a shared algorithm skeleton rather than merely rename market-pattern search. Its nine plugin responsibilities are Object Adapter, Event Extractor, Anchor Selector, Reference Builder, Residual Encoder, Perspective Provider, Response Method Provider, Outcome Evaluator and Constraint Provider.

The reusable sequence is object/event encoding, reference and residual construction, archiving, localization, method retrieval and qualification, generation and execution, verification, and method growth. MCPMA's Event Sequence Search, Triggering-Anchor Framing and Fine Matching are candidate reusable localization responsibilities. CORI adds subject harm, causal intervention qualification, feedback and rights constraints.

Distinguish infrastructure reuse, structural method reuse and domain method reuse. A common interface does not establish common semantics or transferable empirical advantage. Test a deliberately incompatible plugin as well as successful transfer.

See [CORI-016](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md) and [EXT-006](../extensions/EXT-006-Cross-Domain-Subject-Centric-Response-Intelligence.md). The companion is planned outside CORI's 93-file scope; its RP identifier, release and cross-repository links remain unassigned.

## 7. Relay lifecycle and qualification

```mermaid
flowchart TD
    A[Open residual] --> B[Independent contribution]
    B --> C[Evidence and comparator]
    C --> D[Qualification and exclusion checks]
    D --> E[Scoped inheritance decision]
    E --> F[Archive contribution and lineage]
    F --> G[Remaining or new residuals]
    G --> A
    D --> H[Defer or reject within scope]
    H --> G
```

Use the evidence levels defined in [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md): E0 proposal, E1 formal or logical support, E2 synthetic demonstration, E3 retrospective empirical evidence, E4 prospective controlled evidence, E5 replicated operational evidence. A level is not automatically sufficient for a particular claim. Independent review should assess scope, uncertainty, comparators and reproducibility.

Record FULL, PARTIAL, CONDITIONAL, DEFER or REJECT as scoped inheritance dispositions, not universal rankings. Method qualification is separate from execution authorization. Financial and social interventions require appropriate causal evidence, permissions and safeguards. A nonzero response residual is not proof of irrationality; a zero residual is not proof of recovery.

## 8. Lightweight relay record

The following JSON illustrates a proposed contribution record. It is not a formal schema or an actual completed contribution.

```json
{
  "relay_id": null,
  "title": "Boundary-aware event-residual retrieval",
  "parent_residual": "RD-01",
  "source_version": "v0.1.0",
  "status": "proposed",
  "responsibility": "localization",
  "hypothesis_ids": ["H03", "H04"],
  "evidence_level": "E0",
  "baseline": "Exact search under the declared distance",
  "qualification": "DEFER",
  "failure_boundaries": ["Rare qualified episodes lost at cell boundaries"],
  "evidence_refs": [],
  "execution_authorized": false,
  "remaining_residuals": ["Recall and maintenance cost not yet measured"],
  "relay_targets": ["SISL", "MCPMA-2027"]
}
```

Preserve source version, evidence provenance and method lineage when a record evolves. Never silently replace an unsuccessful parent with a successful child. For cross-repository mapping, distinguish Conceptual Inheritance, Structural Algorithm Reuse, Interface Dependency, Validation Dependency and Residual Feedback. These are candidate edge types for the future Structural Intelligence Research Dependency and Growth Map, not its finalized schema.

## 9. Starting points

- [Research Compass](../RESEARCH-COMPASS.md) — priorities and high-water marks.
- [Core Concepts and Structural Algorithms](../registry/CORE-CONCEPTS-AND-STRUCTURAL-ALGORITHMS.md) — canonical terminology and responsibilities.
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md) — falsifiable questions.
- [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md) — comparison design.
- [Implementation Guide](../implementation/README.md) — incremental engineering entry.
- [Research Synthesis and Relay Architecture](../discussions/DISC-004-Research-Synthesis-and-Relay-Architecture.md) — research rationale.
- [CORI-024](../papers/CORI-024-Comparative-Advantages-Open-Residuals-and-Research-Relay.md) — comparative advantages and open research.

No Relay Piece needs to wait for every other piece to mature. A missing dependency can be replaced by an explicit experimental assumption, provided the resulting claim remains within that assumption's scope.

## 10. Closing invitation

> Preserve useful intelligence. Expose meaningful residuals. Qualify independent increments. Let their cooperation grow new intelligence without sacrificing the freedom of their producers.

The relay directory is not a collection of unfinished appendices. It is an open boundary through which CORI can inherit, challenge, transfer and grow intelligence. The objective is not to maximize the number of Relay Pieces, but to enlarge the space of independently qualified research methods and future research possibilities.
