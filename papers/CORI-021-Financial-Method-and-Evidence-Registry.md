# CORI-021 — Financial Method and Evidence Registry

**Collective Overreaction and Response Intelligence (CORI)**  
Part V — Multi-Perspective Financial Intelligence and Growing Method Ecology  
Version: v0.1.0 | December 22, 2026  
Status: Research proposal and illustrative engineering specification; empirical validation pending.

## Abstract

Financial history contains more than price trajectories and successful investment stories. It contains conditional methods, failed expectations, changing environments, subject-specific constraints, and evidence about the boundaries of intelligence. This paper proposes the Financial Intelligence Method and Evidence Registry (FIMER), a structured interface for turning such experience into growing method intelligence. FIMER separates historical episodes, method versions, qualification conditions, outcome evidence, and local comparative-advantage claims. It connects multi-perspective differential archiving with Two-Ways CCC, conditional inheritance, and the generation–execution–verification architecture of Method Evolution and Transfer (MET). The registry is intended to support heterogeneous professional Brain Units without forcing their perspectives into a universal ranking. A synthetic example demonstrates how apparently similar episodes may support different inheritance decisions. The proposal does not claim to reproduce proprietary investment algorithms or establish profitable trading methods.

## 1. A simple story: two apparently successful methods

Imagine two research teams observing a sharp market decline. One team studies the relationship between business value and market price. The other studies the short-term statistical structure of the decline. Both report favorable historical outcomes.

A conventional collection of investment stories might record that both teams succeeded. A conventional performance table might rank them by return. Neither representation tells a new subject whether either method is suitable for its own resources, time horizon, obligations, or available information.

Suppose the first method requires a long holding horizon and the ability to withstand further losses. The second requires timely data, reliable execution, and low transaction costs. A subject with a short-term liquidity obligation may be unable to inherit the first method. A subject without the required execution infrastructure may be unable to inherit the second.

The problem is not a shortage of historical examples. It is a shortage of structured intelligence about the conditions under which those examples become usable methods.

FIMER addresses this problem by preserving the relationship between a method, its historical evidence, and its qualification conditions. Its purpose is not to tell every subject what to do. Its purpose is to make historical method intelligence available for qualified localization, comparison, learning, and verification.

## 2. From financial stories to intelligence records

A financial story is often organized around a person, an institution, or a memorable outcome. A FIMER record is organized around an identifiable method version and its evidence-bearing relationships.

The proposed registry separates six objects:

| Object | Responsibility |
|---|---|
| Episode | What happened, when, and under which observable conditions |
| Perspective | Which representation and reference structure were used |
| Method | What procedure was proposed or executed |
| Qualification | Which prerequisites and constraints govern inheritance |
| Evidence | What supports or challenges a claim about the method |
| Advantage claim | Under which conditions the method compares favorably with a baseline |

These objects are connected by stable identifiers rather than duplicated into every record. One episode may support several perspectives. One method may be evaluated across many episodes. One evidence item may challenge multiple claims.

The distinction matters because an attractive narrative is not an executable method, an executable method is not necessarily qualified for a new subject, and a favorable outcome is not necessarily evidence of causal effectiveness.

FIMER is therefore a logical registry, not a requirement for a single centralized database. A relational database, a document store, or a distributed collection of Brain Unit registries may implement the same contract.

## 3. Five open financial intelligence perspectives

The five perspectives introduced in [CORI-018](CORI-018-Five-Financial-Intelligence-Machines.md) provide initial research seeds.

| Perspective seed | Candidate method family | Important qualification dimensions |
|---|---|---|
| Business value and patient capital | Reference-value estimation and price–value comparison | Valuation uncertainty, liquidity, horizon, capital endurance |
| Reflexivity | Feedback-loop recognition and evolving reference analysis | Causal evidence, feedback regime, timing, reversibility |
| Macro-cycle and risk organization | Regime comparison and exposure organization | Economic context, leverage, correlations, funding constraints |
| Statistical residual | Local pattern recognition and systematic response | Data quality, execution latency, costs, stability, capacity |
| Portfolio and platform | Exposure aggregation and risk-aware organization | Mandate, liquidity, common exposures, operational constraints |

These are research abstractions inspired by publicly discussed approaches associated with Warren Buffett, George Soros, Ray Dalio, Jim Simons, and BlackRock. They are neither verified descriptions of proprietary algorithms nor mutually exclusive classifications. BlackRock is an institution with multiple businesses and strategies, not an individual investor or a single investment method.

The registry should admit additional perspectives, including methods that do not depend on collective overreaction. Ordinary risk management, productive economic activity, and beneficial collective inertia may all generate relevant evidence.

## 4. The episode and its evidence snapshot

An episode record should identify the object, event sequence, observation interval, perspective, granularity, and information available at the decision time. It should distinguish event time, observation time, publication time, and ingestion time when these differ.

A minimal episode may contain a trigger, a reference response channel, observed response values, VIP events, adjacent deltas, anchor-relative measures, and uncertainty descriptors. It should retain references to raw observations and the version of the transformation that produced its features.

An as-of-time snapshot is essential. A revised economic series, a later disclosure, or a subsequently estimated reference channel cannot silently become part of an earlier decision record. Such information may be useful for retrospective analysis but must remain distinguishable from evidence available at the original decision time.

A reference channel is conditional on a perspective and a model version. A residual outside that channel is not automatically an irrational response. It may reflect an omitted variable, a structural change, a mistaken reference, or an actual collective deviation.

See [CORI-006](CORI-006-Reference-Response-Channels-and-Residuals.md), [CORI-007](CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md), and [CORI-020](CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md).

## 5. The method record and its inheritance contract

A method record should specify its purpose, required inputs, procedure, expected outputs, and operating boundaries. The record should also identify the method generation, execution, and verification responsibilities separately.

A method may be a complete response procedure, a reusable component, a reference builder, a localization routine, or a qualification rule. It need not be an investment strategy.

The inheritance contract distinguishes hard prerequisites from soft preferences. A missing mandatory input cannot be compensated for by a high similarity score. Unknown authority, unavailable execution capability, or an unresolved preservation constraint should lead to deferral or rejection rather than automatic execution.

The following dispositions are useful: full inheritance, partial inheritance, conditional inheritance, defer, and reject. Each disposition should retain the evidence and residuals that produced it. Partial inheritance may reuse a measurement component while rejecting the associated response procedure.

A method version must not overwrite its predecessor. Parent identifiers, change descriptions, validation results, and rollback conditions make method evolution inspectable. A successful child does not automatically invalidate its parent in every environment.

## 6. Evidence is a first-class intelligence object

A registry that stores only successful outcomes is structurally biased. FIMER should retain favorable, unfavorable, inconclusive, and contradictory evidence.

Each evidence item should declare its provenance, observation interval, availability time, study design, sample coverage, relevant method version, and known limitations. A public narrative, a synthetic demonstration, a retrospective association, and a controlled comparative study must not be treated as interchangeable.

The following evidence kinds are proposed as descriptive categories, not a universal quality ranking:

- Conceptual proposal or public narrative.
- Synthetic demonstration or implementation test.
- Historical descriptive observation.
- Retrospective comparative evaluation.
- Chronological out-of-sample or prospective evaluation.
- Causally informative evaluation with explicit identification assumptions.

An implementation test can establish that a function behaves as specified without establishing financial effectiveness. A prospective evaluation can establish predictive performance without identifying the causal effect of an intervention. A causal study can have limited transferability outside its original population.

Evidence qualification must therefore be claim-specific. The evidence record should state which claim it supports and which claim it cannot support. Multiple records derived from the same underlying dataset should retain a shared provenance group so that repeated reporting is not mistaken for independent confirmation.

## 7. Local comparative advantage as a registry object

Let m denote a method, b a declared baseline, and q a qualification context containing subject, perspective, granularity, time horizon, environment, and information snapshot.

For a loss function expressed in common units, define the proposed local advantage:

```
A(m, b | q) = E[L(b) - L(m) | q]
```

Positive values favor the method under the declared loss function. Costs, risk penalties, and opportunity costs must be included consistently without double counting. An uncertainty interval and evaluation design should accompany the estimate.

If the objectives cannot be reduced to common units without unjustified assumptions, preserve a vector of outcomes and use qualified pairwise comparisons or a Scoring Tree with Uncertainty. Hard preservation constraints remain separate from compensatory scoring.

A claim belongs to a local qualification region, not to the method name alone. A method may outperform a baseline in one region, be inconclusive in another, and fail in a third. The registry must retain all three regions.

This is the practical consequence of [CORI-019](CORI-019-Perspective-Specific-Comparative-Advantages.md): comparative advantage is conditional, local, and evidence-bearing intelligence.

## 8. Multi-perspective differential archiving

FIMER complements rather than replaces the differential archive of [CORI-013](CORI-013-Multi-Perspective-Differential-Archiving.md). The archive organizes searchable representations; the registry organizes the identities, contracts, and evidence behind them.

A differential-tree node may reference a collection of episode IDs, candidate method IDs, qualification regions, outcome summaries, and failure boundaries. The same method may appear in multiple trees through independent index entries. A node is not required to own an exclusive copy of a method.

An MVP may begin with normalized Euclidean features and explicit scale metadata. More specialized metrics, event-sequence matching, and secondary intelligence structures may be introduced when measured localization residuals justify them.

The first phase of localization retrieves candidate regions. The second phase performs finer comparison. Mountain-Echo may extend the search to professional Brain Units with relevant perspectives. Search results remain candidates until method qualification is completed.

Cross-tree mapping should preserve original units and meanings. A value residual and a liquidity residual cannot be added simply because both are numeric. Where alignment is not qualified, an Unaligned AND may combine independently evaluated conditions without inventing a common metric.

## 9. Two-Ways CCC and qualification residuals

Positive qualification evidence identifies shared conditions that support inheritance. Negative qualification evidence identifies incompatibilities, missing prerequisites, and failure boundaries.

For a retrieved method, the registry should expose the common qualified structure and the directional residuals between source and target conditions. For example, a source method may require a data feed that the target lacks; the target may have a liquidity constraint absent from the source study.

The first residual can drive capability acquisition or method substitution. The second may drive a new preservation constraint or a smaller-scale adaptation. Neither should disappear inside a single similarity score.

Two-Ways CCC is used here as a structural interface for these complementary responsibilities, not as a claim that the following illustrative checks implement its complete algorithm. A qualified negative result can save computation and prevent unsuitable method inheritance. An unknown result should be retained as unknown, not treated as proof of incompatibility or permission to proceed.

## 10. A synthetic numerical example

Consider a fictional subject evaluating two candidate methods against a no-change baseline. All losses are synthetic cost units; lower is better. The subject has a ten-day maximum response horizon and a maximum permitted modeled loss of 100 units.

| Record | Required horizon | Estimated total loss | Plausible loss interval | Status |
|---|---:|---:|---:|---|
| Baseline | 0 days | 100 | 90–110 | Comparator |
| Method A | 180 days | 70 | 45–125 | Horizon incompatible |
| Method B | 5 days | 82 | 75–96 | Candidate, if prerequisites verified |
| Method C | 3 days | 78 | 60–120 | Preservation bound not satisfied |

Method A has the lowest point estimate but cannot be inherited under the stated horizon. Method C has a better point estimate than B but exceeds the modeled preservation bound. Method B remains a candidate, not an authorized action. Its expected advantage is 18 cost units relative to the baseline point estimate; the uncertainty of that difference requires paired outcome evidence or an explicit joint model.

The baseline itself is not guaranteed safe. If no candidate satisfies the constraints, the subject must escalate, seek alternatives, or explicitly revise its contract through an authorized process rather than assume that doing nothing is safe.

The example illustrates qualification before ranking. It is not a market backtest or investment recommendation.

## 11. Minimal executable qualification example

The following Python example uses only the standard language. It illustrates hard gates and the preservation of unknown prerequisites.

```python
def qualify(method, subject):
    reasons = []
    if method['horizon'] > subject['horizon']:
        reasons.append('horizon_incompatible')
    if method['upper_loss'] > subject['loss_limit']:
        reasons.append('preservation_bound_exceeded')
    if reasons:
        return 'reject', reasons
    if method['prerequisites'] is False:
        return 'reject', ['prerequisite_failed']
    if method['prerequisites'] is None:
        return 'defer', ['prerequisite_unknown']
    return 'candidate', []

subject = {'horizon': 10, 'loss_limit': 100}
a = dict(horizon=180, upper_loss=125, prerequisites=True)
b = dict(horizon=5, upper_loss=96, prerequisites=True)
c = dict(horizon=3, upper_loss=120, prerequisites=True)
assert qualify(a, subject)[0] == 'reject'
assert qualify(b, subject)[0] == 'candidate'
assert qualify(c, subject)[0] == 'reject'
assert qualify(dict(b, prerequisites=None), subject)[0] == 'defer'
```

A production implementation would additionally require calibrated uncertainty, data provenance, versioned constraints, execution authorization, and independent verification. A candidate result is not an execution instruction.

## 12. Illustrative registry record

The following YAML is a human-readable example of a logical record. It is not a finalized schema. The companion JSON registry is planned at [registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json](../registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json).

```yaml
method_id: FIMER-DEMO-001
version: 0.1.0
parent_method_ids: []
perspective: statistical-residual
subject_profile: synthetic-subject-01
reference_structure: synthetic-channel-v1
observed_residual: episode-demo-01
inertia_profile: short-horizon-persistence
response_method: fictional-bounded-response
qualification_conditions:
  required_horizon_days: 5
  prerequisite_status: verified-in-demo-only
  modeled_upper_loss_limit: 100
failure_boundaries:
  - unavailable-required-data
  - incompatible-horizon
  - modeled-loss-bound-exceeded
outcome_evidence:
  baseline_loss: 100
  estimated_method_loss: 82
  plausible_method_loss_interval: [75, 96]
  units: synthetic-cost-units
evidence_provenance:
  kind: synthetic-demonstration
  source: CORI-021-section-10
  independent_empirical_evidence: false
validation_status: candidate
execution_authorized: false
```

Real records should reference separate evidence objects and preserve historical availability timestamps. Synthetic values must never be promoted into empirical records by changing a status label alone.

## 13. Registry-driven method learning

The proposed workflow is:

1. Register an episode and freeze its evidence snapshot.
2. Construct qualified perspective-specific representations.
3. Localize candidate differential-tree nodes.
4. Retrieve associated method versions and evidence.
5. Evaluate positive and negative qualification conditions.
6. Compare qualified candidates against declared baselines.
7. Generate an adaptation when a meaningful qualification residual remains.
8. Independently authorize and execute only permitted actions.
9. Verify outcomes and distinguish execution, prediction, comparative-effect, and qualification residuals.
10. Append evidence, update local claims, and retain method lineage.

The generation, execution, and verification responsibilities follow MET (Method Evolution and Transfer). Minimal Threshold Evolution (MTE) is a separate research concept concerning local selection and survival thresholds; it does not substitute for method validation.

A failed method may contribute useful boundary intelligence. A successful method may contribute a narrower claim than originally expected. A repeated qualification gap may justify a new plugin, a new perspective, or a capability-building method. Registry growth is therefore not equivalent to accumulating more records: it requires improvement in the usefulness and reliability of the relationships between records.

## 14. Financial Brain Unit Society and governance

Professional Brain Units may maintain their own registries and expose selected capabilities through Digital Handshaking. A caller can translate its request into the receiving unit's perspective, obtain qualified echoes, and retain their provenance.

A reference unit may challenge a valuation assumption. A statistical unit may report pattern instability. A risk unit may reject an exposure because of a subject-specific constraint. Their contributions need not be forced into a single score.

Registry governance should distinguish proposal, review, publication, authorization, and retirement. A method proposer should not be the sole verifier of its effectiveness. Access control should protect confidential data and respect licenses, contractual rights, and privacy. Distributed evidence sharing need not disclose proprietary source code or private financial records.

The registry should also preserve disagreement and allow correction. An evidence item may be superseded or withdrawn while its historical existence remains auditable. Correlated evidence, common data sources, and shared infrastructure should be identified to avoid false impressions of collective independence.

See [CORI-023](CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society.md) and the BUSI and DSMEI research directions.

## 15. Testable hypotheses and validation roadmap

| ID | Hypothesis | Proposed evaluation |
|---|---|---|
| FIMER-H01 | Structured qualification reduces unsuitable inheritance | Compare with similarity-only retrieval using labeled incompatibilities |
| FIMER-H02 | Negative evidence improves boundary recognition | Ablate failure records and compare false qualification rates |
| FIMER-H03 | Multi-perspective indexing improves relevant method retrieval | Compare recall and cost with single-perspective archives |
| FIMER-H04 | As-of-time snapshots reduce leakage | Compare chronological evaluations with intentionally contaminated controls |
| FIMER-H05 | Versioned residual-driven adaptation improves local method performance | Compare fixed methods and adapted versions on untouched episodes |
| FIMER-H06 | Independent Brain Unit verification improves evidence reliability | Compare error detection and correlated-failure rates with single-unit review |

Begin with synthetic episodes and explicit ground-truth qualification labels. Next, implement a small registry and compare exact retrieval with differential indexing. Then use appropriately licensed historical data, chronological splits, realistic transaction and operational costs, and predeclared evaluation criteria. Include inactive, failed, and discontinued methods when available to reduce survivorship bias. Report missing coverage rather than infer absent failures.

Measure retrieval recall, false acceptance, false rejection, deferral rate, calibration, query and maintenance cost, and performance relative to declared baselines. For response effectiveness, specify causal assumptions and distinguish observed outcomes from counterfactual estimates. Avoid optimizing and evaluating on the same episodes.

Related research areas include case-based reasoning, model registries, experiment tracking, financial backtesting, causal inference, and continual learning. The comparative novelty of FIMER relative to these areas remains an open research question.

## 16. Open research residuals and relay directions

| Priority | Direction |
|---|---|
| P0 | Minimal interoperable evidence and qualification schema, including as-of-time semantics |
| P0 | Two-Ways CCC interfaces for evidence support, contradiction, and unknown conditions |
| P0 | Failure-boundary learning under sparse and censored historical evidence |
| P0 | Local comparative-advantage estimation with uncertainty and preservation constraints |
| P1 | Cross-perspective evidence translation without loss of original meaning |
| P1 | Endogenous reference evolution and evidence invalidation under reflexivity |
| P1 | Distributed registry governance, provenance deduplication, and collective verification |
| P1 | Controlled method proliferation, lineage compression, retirement, and computational economics |

A particularly important relay is the distinction between a method's historical survival and its verified comparative advantage. MTE may help explain why heterogeneous methods persist, but persistence alone is not evidence of superiority. The next paper develops this distinction into a growing method ecology.

## 17. Conclusion

FIMER proposes a transition from collecting financial stories to organizing conditional method intelligence. Its central object is not a famous investor, a winning strategy, or a global performance ranking. It is the relationship between a method, its evidence, its qualification region, and its evolving boundaries.

**A method registry becomes a growing intelligence structure when it learns not only what a method can do, but also where, when, why, and under which conditions it should not be inherited.**

The proposal connects CORI's event-residual representation, differential archiving, subject preservation, conditional inheritance, and collective learning. Its interfaces are deliberately open to further research and implementation. No empirical comparative advantage is established by this paper.

### Repository navigation

- Previous: [CORI-020 — Reflexivity and Endogenous Reference Residuals](CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md)
- Next: [CORI-022 — MTE Selection and Growing Method Ecology](CORI-022-MTE-Selection-and-Growing-Method-Ecology.md)
- Figure: [Fig-013 — Five Financial Intelligence Perspectives](../figures/Fig-013-Five-Financial-Intelligence-Perspectives.png) (planned)
- Registry: [Financial Method and Evidence Registry](../registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json) (planned)
- Research: [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) and [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md) (planned)
