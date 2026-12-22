# CORI — Claims and Evidence

**Collective Overreaction and Response Intelligence (CORI)**  
**Version:** v0.1.0 | **Date:** 2026-12-22  
**Status:** Theory-first research; specification-oriented; open experimental validation  
**Document role:** Claim registry, evidence boundaries, and validation obligations

## 1. Purpose

CORI investigates how a subject can recognize, localize, and respond to collective inertia without requiring complete knowledge of the mechanisms producing it. Its ambition is not merely anomaly detection or prediction, but growing subject-preserving response intelligence.

This document separates definitions, mathematical consequences, architectural proposals, illustrative demonstrations, and empirical hypotheses. A research high-water mark records an intellectual advance, not a measured performance record. A specification is not an implementation, and a synthetic example is not evidence of real-world causal effectiveness.

Companion documents: [Guiding Principles and High-Water Marks](GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS.md), [Core Concepts and Structural Algorithms](../registry/CORE-CONCEPTS-AND-STRUCTURAL-ALGORITHMS.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), and [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md).

## 2. Evidence classification

The following proposed evidence ladder is local to this release. It records the strength of support for a particular claim under a declared scope, not the prestige of a method or its author.

| Level | Evidence | Minimum requirement |
|---|---|---|
| E0 | Research proposal | Explicit claim, scope, assumptions, and possible counterexample |
| E1 | Formal or logical support | Inspectable derivation under stated assumptions; no empirical inference |
| E2 | Synthetic demonstration | Reproducible constructed data, expected outputs, and boundary tests |
| E3 | Retrospective empirical evaluation | As-of-time data, baselines, held-out evaluation, uncertainty and failure reporting |
| E4 | Prospective or controlled evaluation | Preregistered or frozen protocol, independent outcomes, appropriate causal design where needed |
| E5 | Replicated operational evidence | Independent replication across declared environments, drift monitoring and operational constraints |

These levels are not a universal total order: formal validity and empirical effectiveness are different dimensions. A mathematical identity can remain E1 even when a related empirical claim reaches E4. Evidence must be linked to the exact claim, method version, population, perspective, and time horizon. An E2 example of a qualification gate cannot establish an E3 claim about financial returns.

For v0.1.0, E0 denotes an open proposal; E1 is used only for explicitly derived consequences. Synthetic designs are marked E2-target until their artifacts and results are independently inspected. This document does not certify execution of the repository's examples or claim E3–E5 evidence.

## 3. Claim registry: recognition and representation

| ID | Claim and scope | Current support | Validation obligation |
|---|---|---|---|
| CL-001 | Mechanism-incomplete local comparative intelligence (MICI) is possible in principle when relevant observable structure and a qualified comparison exist. | E0; conceptual argument | H01: compare against mechanism-dependent and observation-only baselines under controlled missing information. |
| CL-002 | Collective inertia can arise from repeated locally viable choices under Minimal Threshold Evolution (MTE). | E0 | H02: distinguish threshold selection from common shocks, imitation and exogenous constraints. |
| CL-003 | A reference response channel separates observed response from an explicitly chosen admissible interval. | E1, definition | Test calibration, uncertainty, reference drift and sensitivity; H03. |
| CL-004 | A nonzero reference residual is not sufficient evidence of irrationality or causal overreaction. | E1, logical limitation | Construct alternative admissible references and causal explanations. |
| CL-005 | Event sequence, adjacent delta and triggering-anchor relative measures may support more efficient localization than raw-curve search alone. | E0; E2-target | H04: compare recall, cost and robustness against Euclidean, DTW and exact search. |
| CL-006 | Multiple perspectives and granularities can retain distinct response information without requiring a single global metric. | E0, architecture | Measure retrieval coverage, mapping errors and cost of maintaining separate indexes. |

Primary research: CORI-001–008; EXT-001; SPEC-001–003; EX-001–002. Mechanism families remain open: cognitive distortion, information asymmetry, threshold heterogeneity, social reinforcement, incentive misalignment, strategic manipulation, structural constraints and endogenous feedback. No family is asserted to explain every episode.

## 4. Claim registry: subject preservation and intervention

| ID | Claim and scope | Current support | Validation obligation |
|---|---|---|---|
| CL-007 | Impact and actionability are independent classification axes. | E1, definitional separation | Demonstrate beneficial, neutral, harmful and uncertain cases with different actionability states. |
| CL-008 | The same inertia may produce different subject-specific harm through different exposure and buffering structures. | E1 under explicit interaction models; E2-target | Test heterogeneous subjects and validate exposure estimates. |
| CL-009 | Subject-centric localization may reduce unnecessary response costs relative to responding to every detected anomaly. | E0 | H05: compare total loss, missed harm and monitoring costs. |
| CL-010 | A subject can sometimes reduce harm by modifying its Link or its own state without changing the external object. | E1 under separable interaction assumptions; E2-target | H06: compare object, link and subject interventions under matched constraints. |
| CL-011 | Inertia and harm trajectories can have different peaks, delays and recovery times. | E1 under lagged models; E2-target | Measure temporal alignment and distinguish lag from confounding. |
| CL-012 | Evidence, resources, links, methods and cooperation may expand future actionable space. | E0; E2-target | Compare preparation policies against reactive policies, including preparation cost and lost opportunities. |

Primary research: CORI-009–012; EXT-002–003; SPEC-004, SPEC-007; EX-003–004, EX-008. Subject-Preservation Intelligence (SPI) includes resources, function, rights, action capacity and evolutionary freedom. It is not a guarantee of zero loss. Actionable Harmful Inertia Localization (AHIL) must retain uncertain and deferred cases rather than silently classify them as harmless.

## 5. Claim registry: archive and growing methods

| ID | Claim and scope | Current support | Validation obligation |
|---|---|---|---|
| CL-013 | Multi-perspective differential archives and progressive localization may reduce retrieval cost while retaining useful candidates. | E0 | Compare exact-search recall, latency, memory and update cost; include boundary cases. |
| CL-014 | Curve similarity does not entail method applicability. | E1, logical limitation | Construct similar episodes with incompatible authority, capacity or risk constraints. |
| CL-015 | Two-Ways CCC and conditional inheritance may improve method qualification by retaining positive and exclusion evidence. | E0 | H07: compare false acceptance, false rejection, deferral and qualification cost. |
| CL-016 | Generation, execution and verification can be separated as distinct method-learning responsibilities. | E0, MET architecture | Compare traceability, component reuse and repair cost against monolithic policies. |
| CL-017 | Residual-driven child methods may improve local response intelligence without discarding qualified parent components. | E0; E2-target | Paired, held-out parent–child comparisons with equal budgets and failure reporting. |
| CL-018 | Controlled proliferation may improve habitat coverage while preserving method diversity. | E0 | Measure coverage, redundancy, maintenance cost, threshold debt and premature convergence. |

Primary research: CORI-013–017, CORI-022; EXT-004; SPEC-005–007; EX-005–006, EX-010. Method Evolution and Transfer (MET) concerns generation, execution and verification; Minimal Threshold Evolution (MTE) concerns local viability and selection. They are complementary, not interchangeable.

## 6. Claim registry: financial and collective intelligence

| ID | Claim and scope | Current support | Validation obligation |
|---|---|---|---|
| CL-019 | Financial method advantage is perspective-, subject-, horizon- and constraint-dependent. | E0; E2-target | H08: matched local comparisons with uncertainty, transaction costs and risk. |
| CL-020 | Observed residual, reference evolution and endogenous reference effects require separate records. | E1, definitional distinction | Validate reference calibration and identify causal feedback separately. |
| CL-021 | FIMER can represent method identity, qualification, evidence and failure boundaries without imposing a global ranking. | E0, registry design | Test schema integrity, provenance, versioning and reproducible retrieval. |
| CL-022 | MCPMA and CORI may share a generalized event-residual method-learning skeleton while retaining domain-specific plugins. | E0 | H09: implement matched tasks and measure transfer effort and semantic failures. |
| CL-023 | Heterogeneous Brain Units may improve collective response and learning through qualified cooperation. | E0 | H10: compare isolated, centralized and cooperative units at matched compute and information budgets. |
| CL-024 | A Brain Unit Society can itself exhibit useful or harmful organizational inertia; governance can be a method-learning object. | E0 | Evaluate controlled organizational changes, independent evidence, rights and reversibility. |

Primary research: CORI-018–024; EXT-005–006; SPEC-008; EX-007, EX-009; [FIMER](../registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json). Buffett, Soros, Dalio, Simons and BlackRock provide conceptual inspiration for distinct financial perspectives. These are not reconstructions of proprietary methods or claims of historical investment performance. BlackRock is an institution, not an individual investor.

## 7. Inspectable formal support

### 7.1 Reference residual

For a valid interval B(t) = [L(t), U(t)] with L <= U and observation y(t), define r = y - U above U, r = y - L below L, and r = 0 inside the interval. Then |r| equals the scalar distance to B. This follows directly from projection onto a closed interval. It does not establish that B is rational, calibrated, or causally appropriate. A missing reference is unknown, not a zero residual.

### 7.2 Subject interaction

In a stipulated model H = max(0, eI - b), I is nonnegative inertia, e is nonnegative exposure and b is nonnegative buffering in compatible units. For fixed I and b, reducing e cannot increase H. This establishes a conditional possibility for Link intervention, not an empirical causal estimate. Feedback, substitution, costs and third-party harms may invalidate the simplified model.

### 7.3 Qualification before ranking

A method is a candidate only if its required gates pass. Unknown evidence produces deferral unless a hard failure already warrants rejection. FULL, PARTIAL and CONDITIONAL inheritance dispositions describe what can be reused, not permission to execute. For a common loss unit, conservative modeled net advantage can be defined as baseline lower bound minus candidate upper bound minus incremental cost and risk not already included in loss. If bounds are marginal rather than joint, the resulting bound is conservative only under the declared joint uncertainty assumptions. Incompatible units require a qualified multi-criteria comparison rather than arbitrary addition.

## 8. A small synthetic evidence record

Consider a fixed external inertia I = 50 and subject buffer b = 10. Exposure 0.5 gives harm 15; exposure 0.3 gives harm 5. A stipulated Link modification costs 4 loss units, giving modeled net advantage 6. If the modification costs 12, net advantage is -2. If exposure evidence is missing, defer. If authority is absent, execution is prohibited regardless of modeled advantage.

This constructed example illustrates CL-008 and CL-010 only under the specified model. It is not a causal experiment, a recommendation, or proof that Link intervention generally dominates object intervention.

```python
def harm(i, e, b):
    return max(0, e*i-b)

assert harm(50, .5, 10) == 15
assert harm(50, .3, 10) == 5
assert harm(50, .5, 10)-harm(50, .3, 10)-4 == 6
assert harm(50, .5, 10)-harm(50, .3, 10)-12 == -2
```

## 9. Evidence contract and provenance

Every future evidence record should include a stable evidence ID, claim IDs, method and data versions, evidence level, observation cutoff, perspective, subject constraints, assumptions, baseline, metric definitions, uncertainty, results including failures, reproducibility artifacts, reviewer and limitations. Preserve raw observations separately from interpretations and counterfactual estimates. Record data access rights and applicable privacy restrictions.

```json
{
  "evidence_id": "CORI-EV-SYN-001",
  "claim_ids": ["CL-008", "CL-010"],
  "level": "E2",
  "scope": "constructed scalar interaction model only",
  "data_origin": "synthetic",
  "baseline_harm": 15,
  "candidate_harm": 5,
  "incremental_cost": 4,
  "modeled_net_advantage": 6,
  "causal_effect_established": false,
  "execution_authorized": false
}
```

## 10. Experimental discipline

Freeze information available at decision time. Separate training, qualification and evaluation episodes by time and related-event groups. Compare against simple baselines before adding structural complexity. Report negative results, missing data, selection effects, computational cost and uncertainty. Financial evaluations require realistic fees, slippage, liquidity, survivorship and look-ahead controls. Intervention studies require an appropriate counterfactual design; prediction accuracy alone cannot establish intervention benefit. Do not force a common score across incompatible perspectives. For cooperative intelligence, control information access, compute and communication budgets; test correlated errors and independent dissent.

## 11. Claim revision and research relay

Retain stable claim IDs. Append revisions with date, scope, supporting and opposing evidence, and reason for change. A failed test may narrow, challenge or supersede a claim; it must not disappear from the record. Keep contradictory evidence available for Two-Ways CCC and future method learning. Prioritize reference calibration, event-residual retrieval, subject harm attribution, intervention qualification and GERML transfer (P0); then financial method evidence, collective learning and growing actionability/governance (P1).

The H01–H10 labels refer to the planned hypothesis series, not completed tests. The CL numbering is a proposed local registry for this release. Cross-document IDs and relative links should be reconciled during release review.

## 12. Closing principle

**Preserve the distinction between what is proposed, what follows from assumptions, what is demonstrated in a constructed environment, and what survives independent empirical testing.**

CORI seeks qualified local intelligence under incomplete knowledge. Its own research must practice the same discipline: retain uncertainty, expose failure boundaries, and grow methods through independently inspectable evidence.
