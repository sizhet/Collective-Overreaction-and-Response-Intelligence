# CORI-017 — Growing Response Methods and Outcome Verification

**Collective Overreaction and Response Intelligence (CORI)**  
Part IV — Differential Archiving, Localization, and Growing Method Intelligence  
Version: v0.1.0 | December 22, 2026  
Status: Research proposal and MVP-oriented design; empirical validation pending.

![Growing Response Method Learning](../figures/Fig-012-Growing-Response-Method-Learning.png)

## Abstract

Recognizing collective overreaction and locating actionable harmful inertia are necessary but insufficient for growing response intelligence. A subject must also learn which response methods work, under what conditions, at what cost, and with what consequences for its future freedom. This paper proposes a closed-loop architecture in which method generation, execution, and outcome verification remain independently accountable intelligence responsibilities. Outcome residuals drive conditional inheritance, local adaptation, method branching, and revision of qualification boundaries. The architecture connects the CORI subject-preservation framework with Generalized Event-Residual Method Learning (GERML), Two-Ways CCC, Method Evolution and Transfer (MET), and Brain Unit Society Intelligence (BUSI). A synthetic supply-chain example illustrates the distinction between an observed improvement, a qualified intervention effect, and evidence supporting future method reuse. The proposal is deliberately open to alternative estimators, domain plugins, and distributed verification methods.

**Keywords:** response intelligence, outcome verification, method learning, conditional inheritance, subject preservation, residual-driven growth, GERML, MET, MTE.

## 1. A simple story: the second shortage

A small manufacturer encounters a sudden wave of precautionary purchasing. Suppliers extend delivery times. The manufacturer cannot stop the market-wide purchasing wave, but it can change its relationship to that wave.

During the first shortage, it reschedules production and qualifies an alternative supplier. Production losses appear to decline. During the second shortage, the same manager proposes repeating the method.

Three questions arise. Did the original method actually cause the improvement, or did the shortage naturally subside? Does the alternative supplier remain independent of the original supply bottleneck? Would repeating the method preserve sufficient cash and future operating flexibility?

A conventional archive may contain the statement that the previous response succeeded. A growing intelligence archive should contain the method, its qualification conditions, execution trace, outcome evidence, unresolved uncertainties, and failure boundaries.

The difference is fundamental: a successful episode is not automatically a successful method, and a successful method is not automatically transferable.

## 2. From response execution to method intelligence

CORI proposes that a response method become a persistent, versioned intelligence object rather than disappear after execution. Its identity is distinct from the episode in which it was discovered.

A method object includes:

- the subject and preservation objectives for which it was designed;
- the relevant object, link, and subject intervention targets;
- the triggering event and residual structure;
- required resources, authority, timing, and causal prerequisites;
- executable steps, monitoring conditions, and stopping rules;
- expected outcomes, comparison baseline, and uncertainty;
- observed execution and verification records;
- inheritance conditions, known failures, and lineage.

The proposed growth unit is therefore not simply an action or a learned parameter. It is a qualified relationship between a method, a context, an execution, and evidence about its consequences.

A method may grow by becoming cheaper, more reliable, more transferable, easier to verify, or applicable to a previously inaccessible context. Growth need not mean greater complexity or more aggressive intervention.

## 3. Three independent intelligence responsibilities

Following MET (Method Evolution and Transfer), the response loop separates generation, execution, and verification.

| Responsibility | Primary question | Output |
|---|---|---|
| Generation | What candidate methods could address the localized residual? | Candidate method and qualification contract |
| Execution | Can the qualified method be carried out within current constraints? | Execution trace and observations |
| Verification | What does the evidence establish about outcomes and method validity? | Evidence record, residuals, disposition |

Generation may use historical retrieval, local adaptation, expert rules, optimization, or an LLM. Execution may use a deterministic workflow or an authorized human operator. Verification may use simulation, controlled experiments, observational causal analysis, or independent review.

The three responsibilities may reside in one implementation during an MVP. Their interfaces and evidence records should nevertheless remain distinct. A generator must not certify its own proposal merely because it is plausible, and an executor must not redefine the success criterion after seeing the result.

## 4. The growing response loop

The proposed lifecycle is:

```mermaid
flowchart TD
 A[New response episode] --> B[Event and residual encoding]
 B --> C[AHIL and differential localization]
 C --> D[Retrieve or generate candidate methods]
 D --> E{Qualification and preservation gates}
 E -->|Pass| F[Authorized execution]
 E -->|Unknown or fail| G[Capability or qualification residual]
 F --> H[Independent outcome verification]
 H --> I[Outcome and method residuals]
 I --> J[Retain, adapt, branch, suspend or retire]
 G --> J
 J --> K[Versioned method and evidence archive]
 K --> C
```

The feedback arrow represents reuse on subsequent episodes, not permission to execute indefinitely within the same episode. Each new action requires current qualification.

The loop also supports observation-only episodes. When intervention is not qualified, the system can still collect evidence, refine reference channels, and identify missing capabilities. No action is a legitimate response disposition.

## 5. Outcome verification begins before execution

Verification is not a retrospective search for favorable numbers. Before execution, the system should register the objective, baseline, observation horizon, metrics, uncertainty treatment, and safety conditions.

For a subject S and context C, let L denote a declared loss function, measured in consistent units over horizon T. Let a be a candidate response and b a feasible baseline, which may be no action or an existing response method.

The target comparative benefit is:

    V(a,b | S,C,T) = E[L(b) - L(a) | S,C,T]

Loss should include intervention cost and relevant downstream consequences, without double counting. Noncommensurable preservation requirements should remain separate constraints rather than be converted into arbitrary monetary values.

Only one potential outcome is normally observed for a particular episode. The counterfactual loss under the alternative method must therefore be estimated or bounded. A before-and-after difference is descriptive evidence, not by itself an intervention effect.

A verification contract must also specify what would count as failure, what evidence is unavailable, and which outcomes require immediate escalation regardless of expected benefit.

## 6. Four outcome residual responsibilities

The following residuals extend, rather than replace, the response, subject-harm, and intervention residuals established earlier in CORI.

| Residual | Definition | Learning responsibility |
|---|---|---|
| Execution residual | Difference between planned and realized execution | Improve feasibility and execution methods |
| Prediction residual | Observed outcome minus predicted outcome | Improve outcome models and uncertainty estimates |
| Comparative-effect residual | Estimated benefit minus expected benefit | Revise method effectiveness claims |
| Qualification residual | Difference between required and established target conditions | Adapt methods or grow subject capability |

For a scalar loss prediction, the prediction residual is `L_observed - L_predicted`. A positive value indicates a worse outcome than predicted under the stated loss convention. The comparative-effect residual is only available when a defensible effect estimate exists.

These residuals should not be merged prematurely. A method can execute exactly as planned but produce poor results. A good outcome can follow defective execution. A favorable comparative effect can coexist with a violated preservation constraint.

## 7. Evidence grades and uncertainty

CORI proposes a practical evidence ladder for method claims. The labels are an initial interface, not a universal ranking of research designs.

| Grade | Evidence type | Permitted interpretation |
|---|---|---|
| E0 | Proposed method or expert conjecture | Candidate only |
| E1 | Synthetic or simulated experiment | Behavior under stated model assumptions |
| E2 | Observed execution and descriptive outcome | Documented association |
| E3 | Qualified comparative observational evidence | Conditional effect estimate with assumptions |
| E4 | Credible controlled or quasi-experimental evidence | Stronger context-specific effect claim |
| E5 | Independent replication across qualified contexts | Evidence for bounded transferability |

Evidence quality also depends on measurement validity, selection bias, sample size, interference, missing outcomes, and relevance to the target. An unsuitable experiment does not automatically outrank a careful observational study. Replication does not establish universal applicability.

Unknown critical conditions should produce a deferred qualification state, not an optimistic default. Uncertainty intervals, assumptions, and provenance travel with the evidence record.

## 8. A synthetic supply-chain experiment

Suppose a manufacturer compares three responses to a shortage. All quantities below are illustrative loss units over the same horizon, not empirical observations.

| Method | Operating loss | Response cost | Downstream loss | Total |
|---|---:|---:|---:|---:|
| Baseline: existing procurement | 100 | 0 | 0 | 100 |
| A: internal rescheduling | 72 | 8 | 5 | 85 |
| B: alternative supplier | 45 | 20 | 10 | 75 |
| C: speculative inventory expansion | 30 | 55 | 25 | 110 |

Under these assumed potential outcomes, A improves on the baseline by 15 units, B by 25, and C worsens it by 10. B is attractive only if its independence, quality, liquidity requirements, and timing are qualified.

Now suppose a shared upstream bottleneck raises B's operating loss to 95. Its total becomes 125. The previously favorable method has become unfavorable by 25 units relative to the same illustrative baseline.

The useful learning is not that B is always good or always bad. It is that upstream independence is a material qualification condition. The archive should preserve both the favorable and unfavorable branches and the evidence distinguishing them.

In a real deployment the baseline of 100 would not be directly observable alongside B for the same episode. A suitable comparison design and uncertainty analysis would be required.

## 9. Minimal computational example

The following Python example demonstrates conservative qualification under bounded loss estimates. The intervals are assumed inputs, not statistically estimated confidence intervals. Interval subtraction gives a conservative range without assuming independence.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Candidate:
    name: str
    loss_low: float
    loss_high: float
    prerequisites: tuple
    preservation_ok: bool | None

def qualify(candidate, baseline, min_benefit=0):
    if candidate.loss_low > candidate.loss_high:
        raise ValueError('Invalid candidate interval')
    if baseline[0] > baseline[1]:
        raise ValueError('Invalid baseline interval')
    if candidate.preservation_ok is False or False in candidate.prerequisites:
        return 'reject', None
    if candidate.preservation_ok is None or None in candidate.prerequisites:
        return 'defer', None
    low = baseline[0] - candidate.loss_high
    high = baseline[1] - candidate.loss_low
    if low > min_benefit:
        return 'qualified-candidate', (low, high)
    if high <= min_benefit:
        return 'reject', (low, high)
    return 'defer', (low, high)

baseline = (95, 105)
a = Candidate('reschedule', 80, 90, (True,), True)
b = Candidate('alternate supplier', 70, 80, (None,), True)
c = Candidate('inventory expansion', 105, 115, (True,), True)
assert qualify(a, baseline) == ('qualified-candidate', (5, 25))
assert qualify(b, baseline) == ('defer', None)
assert qualify(c, baseline) == ('reject', (-20, 0))
```

This is a decision-interface demonstration, not a causal estimator or complete Two-Ways CCC implementation. Qualification does not authorize execution. A separate authority and safety check is required.

## 10. Method evolution and controlled proliferation

A verified method can receive one of several dispositions: retain unchanged, adapt locally, create a conditional branch, suspend pending evidence, or retire from active use. Retirement should not erase historical evidence.

Consider the supplier method B. A child method B1 may add a prerequisite for independent upstream capacity. Another child B2 may replace immediate supplier switching with staged qualification and a reversible pilot. Both inherit selected components from B, but neither inherits its effectiveness claim automatically.

Each child should record its parent, changed components, motivation, inherited evidence, non-inherited evidence, and new validation requirements. A Small-Change experiment can isolate one modification where practical. When modifications interact, factorial or other appropriate comparative designs may be necessary.

Controlled proliferation requires a budget for candidate generation, validation, maintenance, and archival storage. Duplicate methods should be detected; branches with insufficient incremental value may be merged or deactivated without losing provenance. The objective is growing qualified capability, not maximizing the number of methods.

## 11. Two-Ways CCC and conditional inheritance

Positive-direction computation identifies reusable method components and satisfied prerequisites. Negative-direction computation seeks disqualifying differences, failed assumptions, unavailable resources, and known failure boundaries.

The two directions must retain distinct evidence. Absence of a detected conflict is not proof that all prerequisites are satisfied. Conversely, a difference between source and target does not automatically prohibit partial inheritance.

The proposed inheritance dispositions follow CORI-015: complete, partial, conditional, deferred, and rejected. Complete inheritance refers to the declared method scope under qualified conditions; it does not imply universal effectiveness.

A qualification residual may be addressed through a new method, a revised link, improved subject capability, or better evidence. Some residuals should remain unresolved rather than trigger costly or unsafe experimentation.

## 12. A versioned outcome record

The following YAML illustrates a candidate schema aligned with the proposed response method and verification contracts.

```yaml
method_id: CORI-METHOD-B1
version: 0.2.0
parent: CORI-METHOD-B@0.1.0
status: candidate
change_reason: upstream_dependency_residual
intervention_space: link
subject_profile: manufacturer-demo
qualification:
  upstream_independence: unknown
  quality_approval: required
  liquidity_floor: required
verification_contract:
  baseline: existing_procurement
  horizon_days: 30
  loss_unit: illustrative_loss_unit
  preservation_gate: mandatory
  estimator: not_selected
outcome_evidence:
  grade: E1
  provenance: synthetic_scenario
  observed_real_world_outcome: null
  assumed_baseline_loss: 100
  assumed_candidate_loss: 75
  assumed_comparative_benefit: 25
  causal_effect_established: false
failure_boundaries:
  - shared_upstream_bottleneck
  - insufficient_qualification_time
inheritance_disposition: deferred
next_step: verify_supplier_independence
```

A production record should additionally carry timestamps, evidence identifiers, versioned reference channels, execution authority, metric definitions, and access controls. Historical snapshots must be immutable or auditable. Later corrections should be appended rather than silently rewriting the original decision context.

## 13. From local verification to collective learning

A Brain Unit Society can distribute verification across professional units. A logistics BU evaluates supplier capacity; a finance BU evaluates liquidity; a quality BU evaluates qualification; a verification BU examines comparative evidence and uncertainty. The caller retains responsibility for perspective mapping and the final authorized decision.

Mountain-Echo calls can request narrowly scoped evidence rather than demand agreement on an entire method. Echoes should contain provenance, scope, uncertainty, and unresolved constraints. Shared evidence must not be counted repeatedly as independent confirmation.

Pairwise alignment supports comparison where metrics and conditions are compatible. Unaligned AND preserves independently necessary constraints, such as quality approval and liquidity preservation, even when no meaningful common score exists.

Independent challenge is especially important when a method becomes organizationally popular. A successful method can itself generate collective inertia. The organization should preserve beneficial routines while retaining the ability to suspend them when qualification conditions change.

## 14. An MVP algorithm skeleton

```text
INPUT: current episode, subject contract, evidence snapshot, method archive
1. Encode events, anchors and reference residuals.
2. Localize actionable harmful inertia and relevant historical nodes.
3. Retrieve candidate methods and generate bounded adaptations.
4. Apply positive and negative qualification evidence.
5. Reject or defer candidates with failed or unknown critical conditions.
6. Compare qualified candidates against feasible baselines.
7. Register verification contract and obtain execution authorization.
8. Execute with monitoring, stopping and rollback conditions.
9. Collect outcomes and estimate effects where evidence permits.
10. Separate execution, prediction, effect and qualification residuals.
11. Retain, adapt, branch, suspend or retire method versions.
12. Archive evidence and update qualified inheritance boundaries.
OUTPUT: response disposition, outcome record, method lineage, open residuals
```

This skeleton is compatible with GERML object plugins. The domain supplies the loss model, action semantics, causal assumptions, observation process, and preservation constraints. The shared skeleton supplies the lifecycle and accountability interfaces.

## 15. Testable hypotheses and validation roadmap

| ID | Hypothesis | Proposed comparison |
|---|---|---|
| H17-01 | Separating execution and outcome residuals improves failure diagnosis | Combined success label versus typed residual records |
| H17-02 | Pre-registered verification contracts reduce retrospective success inflation | Fixed versus retrospectively chosen metrics |
| H17-03 | Conditional inheritance reduces harmful transfer errors | Nearest-episode reuse versus qualified reuse |
| H17-04 | Local method branching improves adaptation efficiency | Full regeneration versus bounded adaptation |
| H17-05 | Independent verification improves detection of unsupported claims | Self-verification versus independent review |
| H17-06 | Preservation-aware growth retains more feasible future choices | Immediate-loss optimization versus constrained response learning |

Validation should begin with synthetic episodes whose potential outcomes are known, then progress to replay with point-in-time evidence and prospective controlled pilots where appropriate. Chronological splits should prevent future information from leaking into retrieval or reference construction. Compare against fixed rules, nearest-neighbor reuse, conventional case-based adaptation, and relevant domain-specific methods.

Measure not only response benefit but also qualification error, false rejection, uncertainty calibration, verification cost, archive maintenance cost, and preservation violations. Report negative results and sensitivity to baseline selection. These hypotheses are proposals, not established findings.

## 16. Open research directions and Relay opportunities

- **RD17-01 — Counterfactual verification (P0):** develop credible estimators and bounds under incomplete mechanisms, interference, and endogenous reference channels.
- **RD17-02 — Residual responsibility decomposition (P0):** distinguish execution failures from model failures and method failures under partial observability.
- **RD17-03 — Conditional method inheritance (P0):** learn minimal sufficient qualification conditions without overfitting to historical success.
- **RD17-04 — Preservation-aware experimentation (P0):** design reversible, bounded experiments that do not sacrifice essential subject capabilities.
- **RD17-05 — Controlled method proliferation (P1):** balance diversity, evidence quality, maintenance cost, and retirement.
- **RD17-06 — Cross-domain GERML transfer (P1):** determine which verification interfaces transfer and which require professional plugins.
- **RD17-07 — Collective verification (P1):** investigate independent evidence, disagreement, provenance, and governance in BUSI.
- **RD17-08 — Growing evolutionary freedom (P1):** test whether method growth expands feasible future action sets rather than merely improving short-term scores.

MTE (Minimal Threshold Evolution) offers a research perspective on how methods may survive local qualification thresholds and accumulate capability. It must not be confused with MET, the method generation, execution, verification, and transfer framework. Passing a local threshold does not prove global optimality or permanent validity.

## 17. Conclusion

The central proposal of this paper is that outcome verification should become a productive intelligence responsibility. Its role is not limited to accepting or rejecting a completed response. It should identify the residuals that make the next generation of response methods more qualified, more economical, and more adaptable.

A growing response system preserves successful methods without worshipping their past success. It retains failures without repeating them blindly. It treats uncertainty as an explicit structural condition and respects the subject's preservation constraints.

**A response method grows when its outcome evidence improves both its capability and the knowledge of its boundaries.**

This closes the core CORI engineering loop and prepares the next research part: multi-perspective financial intelligence and growing method ecology. The financial examples that follow should be treated as sources of candidate method structures and comparative evidence, not as demonstrations that any one strategy is universally superior.

### Repository navigation

- Previous: [CORI-016 — Generalized Event-Residual Method Learning](CORI-016-Generalized-Event-Residual-Method-Learning.md)
- Next: [CORI-018 — Five Financial Intelligence Machines](CORI-018-Five-Financial-Intelligence-Machines.md)
- Foundations: [CORI-010](CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md), [CORI-012](CORI-012-Object-Link-and-Subject-Intervention.md), [CORI-015](CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md)
- Contracts: [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md), [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md), [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md)
- Demonstration: [EX-010](../examples/EX-010-End-to-End-Growing-Response-Intelligence.md)
- Research: [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md), [Open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md)

*Related repository files and figure paths follow the planned CORI v0.1.0 structure; their availability should be checked at release.*
