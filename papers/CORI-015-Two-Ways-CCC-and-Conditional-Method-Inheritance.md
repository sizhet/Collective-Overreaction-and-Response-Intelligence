# CORI-015 — Two-Ways CCC and Conditional Method Inheritance

**Research project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 | **Date:** 2026-12-22  
**Status:** Research proposal and MVP-oriented algorithm design; comparative advantages remain to be validated.

## Abstract

Historical collective responses provide a rich resource for response intelligence, but similarity between episodes does not establish the transferability of a response method. This paper proposes a two-stage qualification architecture: episode localization followed by conditional method inheritance. Two-Ways CCC organizes both the evidence supporting inheritance and the residuals, counterexamples, and constraints that may prevent it. Drawing on Node CCC Intelligence Inheritance (NCII), the architecture distinguishes complete, partial, conditional, and deferred inheritance from rejection. A method is treated as a structured, versioned object containing its procedure, prerequisites, subject-preservation contract, evidence, and failure boundaries. Differences between source and target contexts become drivers of method adaptation and growth rather than merely penalties in a similarity score. The proposed architecture connects CORI differential archives to Generalized Event-Residual Method Learning (GERML), with explicit separation of method generation, execution, and verification.

![Growing response method learning](../figures/Fig-012-Growing-Response-Method-Learning.png)

## 1. A simple story: the same shortage, a different response

Two manufacturers encounter a wave of precautionary purchasing after a supply disruption. Their observed order trajectories have similar onset, acceleration, peak, and decay events. Both exceed their respective reference response channels. A historical archive therefore retrieves the first manufacturer's episode as a promising neighbor of the second.

The first manufacturer reduced its exposure by switching to an alternate supplier. The second considers inheriting this method. However, the alternate supplier available to the second manufacturer depends on the same upstream factory as its incumbent supplier. A superficially similar response could therefore fail to diversify the actual risk.

The historical episode is relevant. The historical method is not necessarily qualified. Yet its intelligence need not be discarded entirely: checking upstream dependencies, testing supplier capacity, and preparing a reversible transition may remain valuable components.

This distinction motivates the paper: **inheritance is a separate intelligence responsibility from localization.**

## 2. From historical experience to method intelligence

CORI-013 organizes episodes into multi-perspective differential archives. CORI-014 retrieves relevant regions through Two-Phase Localization and Mountain-Echo. Neither operation alone authorizes execution of a retrieved method.

An episode describes what happened, under which reference and observation conditions. A method describes what a subject can do, under which prerequisites, with which expected effects and constraints. An outcome describes what was observed after execution; it does not automatically establish the causal effect of that execution.

The proposed pipeline therefore separates:

1. Episode localization and similarity qualification.
2. Method retrieval and inheritance qualification.
3. Method adaptation or generation.
4. Authorized execution or observation.
5. Outcome verification and comparative evaluation.
6. Versioned method retention, revision, or retirement.

Each stage can have its own method library, cost budget, and failure record. This separation follows the Method Evolution and Transfer (MET) research direction. Minimal Threshold Evolution (MTE), by contrast, concerns selection under thresholds and is not a synonym for MET.

## 3. A response method as a structured object

Represent a versioned method by the tuple

```text
M = (ID, Version, Objective, Procedure, Preconditions,
     SubjectContract, Context, Evidence, FailureBoundaries,
     Monitoring, Rollback, Provenance)
```

The procedure may contain Object, Link, and Subject intervention components. Its objective identifies the intended response, not merely the historical action. Preconditions distinguish necessary conditions from favorable but optional ones. The subject contract defines preservation thresholds, resource budgets, authority, and prohibited effects.

Evidence records must identify the baseline, time of availability, evaluation horizon, uncertainty, and whether the evidence is observational, simulated, experimental, or otherwise qualified. Failure boundaries describe known counterexamples and conditions under which the method should not be reused.

A method is therefore more than a recipe. It is a transferable package of procedural intelligence and qualification intelligence. The package may grow as new evidence becomes available, while previous versions remain traceable.

## 4. Two-Ways CCC as an inheritance interface

For this application, Two-Ways CCC is used as a structural comparison interface with two complementary responsibilities. The positive direction identifies common or sufficiently compatible structures that support inheritance. The negative direction identifies meaningful differences, counterexamples, violated prerequisites, and exclusion conditions.

The following operational representation is proposed for CORI; it is not intended to replace the general SI definition of CCC.

```text
CCC_inherit(source, target, method, perspective)
    -> supporting_evidence
    -> directional_residuals
    -> exclusion_evidence
    -> unresolved_conditions
    -> qualification_status
```

Directional residuals should retain source-only and target-only information. A missing source capability in the target can prevent transfer; a new target capability can enable a better variant. Neither direction is adequately represented by a symmetric distance alone.

The negative direction also supports early exclusion. If an intervention is prohibited, exceeds a hard preservation limit, or requires an unavailable essential capability, expensive fine comparison may be unnecessary. Conversely, absence of evidence is not evidence of absence. Unknown critical conditions require deferral or further investigation.

The two directions must preserve evidence provenance. An inferred commonality and an independently verified commonality should not receive identical qualification status simply because they share a label.

## 5. Two different qualification spaces

Let E_s and E_t be source and target episodes, P a perspective, G a granularity, and K_t the information available at decision time t.

```text
Q_episode = Compare(E_s, E_t | P, G, K_t)
Q_method  = Qualify(M_s, E_t, Subject_t | K_t)
```

The first comparison can use VIP event sequences, adjacent deltas, anchor-relative geometry, residual duration, or other qualified descriptors. The second requires method-specific causal, operational, and preservation conditions.

A high episode score cannot compensate for a failed hard method prerequisite. A low episode score need not exclude a reusable component whose interface and conditions are independently satisfied. For example, a generic inventory audit may transfer across otherwise dissimilar shortage episodes.

This distinction allows two complementary retrieval paths: episode-first retrieval for contextually relevant experience, and method-first retrieval for reusable procedural components. Their union can improve coverage, but any improvement must be measured against retrieval cost and false qualification.

## 6. Five inheritance dispositions

| Disposition | Meaning | Next operation |
|---|---|---|
| Complete | All declared essential conditions for the selected method version are supported in the target | Submit to execution authorization |
| Partial | A separable subset of components is qualified | Compose or adapt a candidate method |
| Conditional | Transfer depends on explicit conditions that can be checked or established | Verify conditions before execution |
| Deferred | Essential evidence is missing or conflicting | Acquire evidence, simulate, or abstain |
| Rejected | A decisive exclusion condition is established | Record failure boundary and consider alternatives |

Complete inheritance is not a claim of guaranteed success. It is a qualification decision relative to declared conditions and available evidence. Authorization, execution monitoring, and verification remain separate responsibilities.

Partial inheritance requires a component dependency check. A procedure cannot safely be decomposed merely because its steps are listed separately. A monitoring component may be reusable while the intervention it monitors is not; a prerequisite check may be useful even when the original method is rejected.

Conditional inheritance differs from deferred inheritance in that the former has a specified route to qualification. Deferred cases may not yet have enough information to formulate such a route.

## 7. Subject preservation and non-compensatory constraints

The target subject is not interchangeable with the historical subject. The same response may preserve one subject's resources while threatening another's liquidity, operational continuity, rights, or future options.

Let F(M,S,C) denote the feasibility predicate for method M, subject S, and context C. Hard constraints must be satisfied before soft comparative scoring. In particular, an expected improvement in one dimension must not automatically compensate for a violation of a declared safety, authority, or preservation threshold.

For qualified alternatives, a simple common-unit evaluation can be written as

```text
V(M) = E[Loss(baseline) - Loss(M)] - Cost(M) - RiskPenalty(M)
```

Loss and cost must not double-count the same consequences. RiskPenalty is a declared decision adjustment, not necessarily an observed cost. When dimensions cannot be meaningfully converted into common units, use a Scoring Tree with Uncertainty and preserve unresolved comparisons. Pairwise alignment and Unaligned AND can combine independently qualified conditions without forcing all perspectives into one metric space.

## 8. Numerical laboratory: a similar episode, three methods

Consider a synthetic target manufacturer with a projected baseline loss of 100 cost units. The following estimates are illustrative and are not empirical intervention effects.

| Candidate | Expected remaining loss | Response cost | Risk penalty | Adjusted total | Qualification |
|---|---:|---:|---:|---:|---|
| A: reschedule production | 72 | 8 | 5 | 85 | Complete candidate |
| B: switch supplier | 45 | 20 | 10 | 75 | Deferred: upstream independence unknown |
| C: accumulate inventory | 30 | 55 | 25 | 110 | Rejected: budget exceeded |

A has an estimated comparative improvement of 15. B appears to improve by 25, but its essential independence condition is unresolved. C is excluded under a response-cost budget of 30 units. The best numerical score is not the best qualified response.

Suppose a later supplier audit confirms shared upstream exposure. B's diversification component is rejected for this target. Its supplier-audit component may still be inherited. If another independent supplier is subsequently qualified, a new B variant can enter the candidate set. This is growing actionability rather than unconditional reuse.

The example also demonstrates why rejected methods should remain in the archive with their failure boundaries. Their residual intelligence can prevent repeated errors and guide new method generation.

## 9. A minimal executable qualification example

```python
from dataclasses import dataclass

@dataclass
class Candidate:
    name: str
    loss: float
    cost: float
    risk: float
    required: dict  # True, False, or None (unknown)

def qualify(m, budget=30, baseline=100):
    if m.cost > budget or any(v is False for v in m.required.values()):
        return 'rejected', None
    if any(v is None for v in m.required.values()):
        return 'deferred', None
    return 'complete_candidate', baseline - m.loss - m.cost - m.risk

methods = [
    Candidate('A', 72, 8, 5, {'schedule_feasible': True}),
    Candidate('B', 45, 20, 10, {'upstream_independent': None}),
    Candidate('C', 30, 55, 25, {'storage_feasible': True}),
]
for m in methods:
    print(m.name, qualify(m))
```

Expected output:

```text
A ('complete_candidate', 15)
B ('deferred', None)
C ('rejected', None)
```

This example demonstrates non-compensatory gating and three-valued evidence. It does not implement a full CCC engine, partial inheritance, causal estimation, or a production authorization system. Those responsibilities belong to later implementation work.

## 10. A candidate inheritance record

```yaml
inheritance_id: CORI-INH-DEMO-001
source_episode: synthetic-shortage-001
target_episode: synthetic-shortage-002
method_id: supplier-diversification
method_version: 0.1.0
perspective: supply-dependency
intervention_space: link
episode_qualification:
  status: candidate
  support: [similar-onset, similar-peak, similar-decay]
method_qualification:
  status: deferred
  positive_evidence: [alternate-supplier-identified]
  negative_evidence: []
  unresolved_conditions: [upstream-independence]
  required_checks: [dependency-audit, capacity-verification]
  transferable_components: [supplier-audit-procedure]
  execution_authorized: false
subject_contract:
  maximum_response_cost: 30
  unit: synthetic-cost-unit
evidence:
  type: synthetic
  causal_effect_validated: false
  as_of: 2026-12-22
next_operation: investigate-upstream-dependencies
```

The record preserves the difference between a retrieved candidate, a qualified component, and an authorized action. It also provides a minimal interface for a future method inheritance contract under SPEC-006.

## 11. Residual-driven method adaptation

A source-target difference can have several roles: irrelevant variation, a parameter adjustment, a missing capability, a structural incompatibility, or a new opportunity. The adaptation engine should classify the difference before proposing changes.

A small-change adaptation may replace a supplier identifier, alter a threshold, or modify a scheduling window. A structural adaptation may introduce a dependency audit or a new coordination Link. More extensive changes may require a new method rather than a descendant version of the original.

NCII-inspired inheritance should retain a lineage linking the original method, inherited components, modifications, evidence, and validation results. Weak evidence may justify a candidate branch but not unrestricted operational inheritance. New branches should be evaluated against the parent and relevant baselines under declared conditions.

Controlled proliferation is important. Without pruning, many slightly different methods may consume archive and verification resources without increasing capability. Retention should depend on distinct qualified coverage, useful residual evidence, or demonstrated comparative improvement. A failed variant may be retained as a counterexample rather than as an executable method.

## 12. Per-node inheritance and cross-tree calling

A differential-tree node may maintain local method candidates, evidence summaries, qualification conditions, and known exclusions. Parent nodes can offer broader method components; child nodes can preserve specialized conditions. Inheritance across nodes is not automatic: the target context must still satisfy the method contract.

Multi-directional inheritance permits sibling nodes or nodes in other perspectives to supply useful components. A supply-dependency tree may discover an upstream constraint absent from a trajectory-shape tree. A subject-preservation tree may reveal a resource limit absent from both.

Mountain-Echo can distribute the qualification task. A Calling Driver declares the method, target context, unresolved conditions, and budget. Independent Brain Units return qualified evidence and counterexamples. Caller-Side Perspective Mapping translates their responses into the caller's qualification interface while preserving original provenance and uncertainty.

Conflicting echoes should trigger further comparison or deferral, not automatic majority voting. An Unaligned AND can enforce independently verified necessary conditions across heterogeneous perspectives. Unknown conditions remain unknown until resolved.

## 13. Integrated algorithm skeleton

```text
INPUT: target episode, subject contract, as-of evidence, budget
1. Localize candidate episodes in qualified perspectives.
2. Retrieve associated methods and independently reusable components.
3. Establish source-target perspective alignment.
4. Apply cheap negative CCC checks to hard exclusions.
5. Collect positive CCC support and directional residuals.
6. Request additional evidence for unresolved critical conditions.
7. Classify complete, partial, conditional, deferred, or rejected.
8. Generate adapted candidates from qualified components and residuals.
9. Requalify every generated candidate and its dependencies.
10. Compare feasible alternatives, including no action.
11. Obtain execution authorization; monitor and roll back if required.
12. Verify outcomes against a qualified baseline and causal design.
13. Archive results, failure boundaries, and method lineage.
OUTPUT: qualified candidates, unresolved residuals, evidence and growth tasks
```

The process can stop at any stage if the expected value of additional computation is insufficient, provided that mandatory safety checks are not bypassed. No action, observation, or escalation can be legitimate outputs. The algorithm should not be designed to force an intervention whenever an episode is retrieved.

## 14. Method learning and growing actionability

The inheritance process generates two kinds of intelligence growth. The first improves the response method itself: better conditions, more reliable components, or lower execution cost. The second improves the subject's ability to qualify and execute future methods: better observations, new capabilities, stronger cooperation, or improved dependency knowledge.

The second kind connects directly to CORI-009 through CORI-012. A currently unqualified method may reveal a capability gap that is worth addressing independently of the current episode. A subject can acquire a new supplier-audit capability, for example, and thereby enlarge its future feasible response space.

MTE provides a research lens for the selection of locally viable methods under changing thresholds. MET provides the method generation, execution, and verification architecture. EFI provides the broader concern with preserving and growing future evolutionary freedom. These connections are proposed research interfaces, not established empirical laws.

## 15. Testable hypotheses and validation design

| ID | Hypothesis | Primary evaluation |
|---|---|---|
| H15-01 | Separate method qualification reduces false transfer relative to episode similarity alone | False qualification rate at matched coverage |
| H15-02 | Negative CCC gating reduces computation without unacceptable loss of qualified candidates | Cost, latency, qualified recall |
| H15-03 | Directional residuals improve adaptation relative to symmetric distance alone | Out-of-sample method utility and failure rate |
| H15-04 | Partial inheritance improves useful component reuse | Qualified coverage, adaptation cost, dependency violations |
| H15-05 | Versioned failure boundaries reduce repeated transfer errors | Recurrence of known failure modes |
| H15-06 | Cross-perspective evidence improves qualification under heterogeneous contexts | Calibration, abstention, net utility and coordination cost |

Begin with synthetic episodes whose prerequisites and failure conditions are known. Then use timestamped historical data and controlled simulations, followed by appropriately authorized prospective tests where feasible. Compare with nearest-neighbor reuse, rule-only qualification, and no-action baselines. Ablate positive evidence, negative gating, component inheritance, and cross-tree calls separately.

Use chronological splits and preserve as-of-time information. Evaluate rejected and deferred candidates as well as accepted ones to avoid selection bias. Report uncertainty, false rejection, missed opportunities, execution cost, and harmful outcomes. Observational before-after differences must not be interpreted automatically as causal intervention benefits.

## 16. Open research and Relay directions

- **P0 — Typed CCC inheritance interfaces:** formalize supporting, excluding, and unresolved evidence across structural types without losing directional information.
- **P0 — Component dependency intelligence:** discover when partial inheritance preserves essential procedural dependencies.
- **P0 — Qualification under uncertainty:** develop calibrated evidence thresholds, abstention policies, and efficient investigation methods.
- **P0 — Residual-driven method generation:** distinguish parameter changes from structural changes and verify newly generated methods independently.
- **P1 — Per-node method ecology:** study local specialization, cross-node transfer, and controlled proliferation.
- **P1 — Growing actionability:** measure whether capability acquisition expands feasible future responses at acceptable cost.
- **P1 — Collective qualification:** compare independent Brain Unit evidence with centralized qualification, including coordination overhead and correlated errors.
- **P1 — GERML transfer:** identify which inheritance interfaces are genuinely domain-independent and which must remain Object Plugins.

These directions are deliberately open. The MVP should first establish a transparent qualification and verification loop rather than attempt unrestricted autonomous intervention.

## 17. Conclusion

A historical episode can be similar without its response method being transferable. Two-Ways CCC offers a proposed structural interface for identifying both reusable intelligence and the differences that limit reuse. Conditional inheritance turns those differences into explicit qualification tasks, adaptation opportunities, and failure boundaries.

The central proposition is that **the residual between a retrieved method and its target qualification conditions can itself become a driver of growing method intelligence.**

CORI thus moves from differential archiving and localization toward an open, versioned, subject-aware method ecology. The next paper generalizes this architecture into GERML, separating the shared learning skeleton from domain-specific Object Plugins.

## Repository navigation

- Previous: [CORI-014 — Two-Phase Localization and Mountain-Echo](CORI-014-Two-Phase-Localization-and-Mountain-Echo.md)
- Next: [CORI-016 — Generalized Event-Residual Method Learning](CORI-016-Generalized-Event-Residual-Method-Learning.md)
- Related: [CORI-010 — Subject Preservation](CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md), [CORI-012 — Object, Link and Subject Intervention](CORI-012-Object-Link-and-Subject-Intervention.md)
- Engineering: [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md), [EX-006](../examples/EX-006-Historical-Response-Method-Inheritance-Lab.md)
- Research: [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

*Repository-relative links include planned assets that may not yet exist in the current release preparation stage.*
