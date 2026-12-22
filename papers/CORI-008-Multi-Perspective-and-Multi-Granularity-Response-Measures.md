# CORI-008 — Multi-Perspective and Multi-Granularity Response Measures

**DBM-SI Research Series No. 119 — Collective Overreaction and Response Intelligence (CORI)**  
**Version:** v0.1.0 | **Date:** December 22, 2026  
**Status:** Proposed research framework; illustrative calculations, pending experimental validation.

## Abstract

A collective response is rarely excessive in every meaningful sense. A market decline may be unusually rapid relative to historical volatility, consistent with a revised valuation model, and damaging to a liquidity-constrained participant. These judgments need not contradict one another. They refer to different perspectives, granularities, reference structures, and subject conditions. This paper proposes a multi-perspective and multi-granularity measurement architecture that preserves these distinctions instead of prematurely collapsing them into a universal overreaction score. It combines reference response channels, directional residuals, VIP event sequences, adjacent-delta and triggering-anchor representations, qualified pairwise alignment, uncertainty-aware scoring trees, and Unaligned AND. The resulting measurement structures are intended to support differential archiving, subject-centric inertia differentiation, conditional method inheritance, and growing response intelligence. A synthetic laboratory illustrates why local comparative advantages can coexist across perspectives. The architecture is a research proposal, not a validated financial prediction or intervention system.

**Keywords:** Structural Intelligence, collective response, perspective, granularity, directional residual, differential tree, Two-Ways CCC, Unaligned AND, method learning.

## 1. One event, several legitimate questions

Imagine a manufacturer observing a sudden increase in the price of a critical component. Its procurement team asks whether the increase is unusually large. Its production team asks whether deliveries will arrive before inventory is exhausted. Its finance team asks whether the firm can absorb higher working-capital requirements. A supplier asks whether the new price reflects a persistent change in production costs.

All four teams observe the same episode. Yet a price-based measure alone cannot answer all four questions. A rapid price increase may be a temporary response to a rumor, a rational adjustment to a real shortage, or a mixture of both. Even an economically justified increase can threaten the manufacturer's continuity.

CORI therefore separates three questions:

1. How does an observed response differ from a qualified reference response?
2. How does that response affect a particular subject through its actual exposure and dependencies?
3. Which available response methods are qualified under the subject's constraints?

The first is the principal responsibility of this paper. The second and third motivate the measurement interfaces developed here and are addressed more fully in CORI-009 through CORI-012.

## 2. From a universal score to a family of measures

Let an episode E contain observations, event timestamps, provenance, and contextual evidence. A measurement is not simply a function of E. It is a conditional operation:

$$
M(E; p,g,h,c,v),
$$

where p denotes a perspective, g a granularity specification, h a temporal horizon, c a context, and v a versioned measurement contract. Subject-specific measures additionally require a subject profile s and exposure relation l.

A perspective determines the question, observable variables, reference model, admissible comparison, and intended use. Granularity determines how observations and structures are resolved or aggregated. Horizon determines the interval over which the question is evaluated. Context identifies relevant conditions, such as market regime or supply constraints.

These dimensions must not be conflated. A daily observation resolution and a one-year evaluation horizon are compatible. A company-level measure can use minute-level market observations. A subject-specific liquidity measure and a market-wide price measure may share a clock without sharing a meaning.

The output is a family of typed measurements, not necessarily a vector in a single Euclidean space. Euclidean encoding becomes appropriate only after the relevant dimensions, units, and comparison contracts have been qualified.

## 3. Perspective families

The following families are proposed as an extensible starting vocabulary.

| Perspective | Observable or derived structure | Reference question | Typical limitation |
|---|---|---|---|
| Magnitude | Price, demand, participation | Is the amplitude unusual? | Ignores timing and cause |
| Temporal | Speed, duration, recovery | Is the response unusually fast or persistent? | Depends on sampling and horizon |
| Event structure | VIP sequence, anchors, transitions | Does the episode follow a recognizable structural pattern? | Event extraction may be unstable |
| Distribution | Quantiles, dispersion, subgroup responses | Is the aggregate hiding heterogeneous behavior? | Requires representative coverage |
| Propagation | Network reach, transmission lag | How does the response spread? | Observed association is not causation |
| Fundamental or mechanism-aware | Costs, capacity, valuation, causal candidates | Is the response consistent with a qualified explanatory reference? | Model uncertainty and revision |
| Subject exposure | Dependencies, liquidity, resource constraints | What does the episode mean for this subject? | Subject and link dependent |
| Actionability | Available methods, windows, authority | Which response options remain feasible? | Feasibility does not establish efficacy |

The first six families primarily describe the collective response and its context. The last two describe related subject and method responsibilities. They should be linked, not silently substituted for one another.

A perspective can have multiple competing reference builders. For example, historical volatility and a fundamental valuation model may both inform a market magnitude question, but their residuals should remain distinguishable.

## 4. Granularity as a structural choice

Granularity has several independently configurable axes:

- **Temporal resolution:** tick, minute, day, week, or event interval.
- **Temporal horizon:** immediate response, recovery window, business cycle, or longer evolution.
- **Population scope:** individual, subgroup, institution, market, or network.
- **Event resolution:** primitive observation, VIP event, episode, or episode family.
- **Structural resolution:** whole trajectory, segment, channel, differential-tree node, or local residual.

Aggregation is not neutral. A daily average may hide a short-lived liquidity crisis; a market-wide average may hide severe disruption in one sector. Conversely, very fine resolution may amplify noise and create false event boundaries.

A granularity contract should declare its aggregation operator, sampling rules, missing-data policy, minimum evidence coverage, and information lost through compression. A parent measure should retain links to its child evidence rather than pretending that aggregation is reversible.

The proposed architecture supports both top-down drill-down and bottom-up composition. A coarse node can dispatch a query to finer structures when its evidence is insufficient. A fine node can contribute a qualified summary to a broader structure. Neither direction guarantees that a method learned at one resolution transfers to another.

## 5. Reference response channels across perspectives

Following [CORI-005](CORI-005-Rational-and-Observed-Response-Spaces.md) and [CORI-006](CORI-006-Reference-Response-Channels-and-Residuals.md), define a scalar reference channel for a qualified perspective and granularity:

$$
B_{p,g}(t)=[L_{p,g}(t),U_{p,g}(t)].
$$

For observation y(t), the signed outside-channel residual is

$$
r_{p,g}(t)=y(t)-\operatorname{clip}(y(t),L_{p,g}(t),U_{p,g}(t)).
$$

A positive residual lies above the channel; a negative residual lies below it. Zero means the observation lies within this particular channel, not that the response is universally rational or harmless.

Useful descriptors include positive and negative peaks, separate positive and negative integrated residual magnitudes, outside-channel duration, onset time, recovery time, and event-relative geometry. Opposite signs should not cancel unless the intended question explicitly calls for net signed exposure.

For vector-valued responses, a reference may be a feasible region rather than independent scalar intervals. Distance to that region requires a declared metric and a projection rule; correlations and joint constraints may matter. Componentwise clipping is only a baseline for rectangular regions.

Reference channels must retain model version, construction time, conditioning information, and uncertainty semantics. A predictive interval, engineering tolerance, and normative acceptable range are different kinds of reference. Their widths cannot be interpreted interchangeably.

## 6. Event-relative multi-granularity encoding

[CORI-007](CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md) introduces VIP events, adjacent-delta encoding, and triggering-anchor relative encoding. These structures provide a shared language for comparing episodes whose absolute timestamps or amplitudes differ.

For qualified event i with time t_i and measurement x_i, define

$$
D_i=(t_i-t_{i-1},x_i-x_{i-1}),\qquad
A_i=(t_i-t_a,x_i-x_a).
$$

D_i preserves local transitions. A_i preserves displacement from the triggering anchor a. Both are needed: two episodes may share local transitions while differing in cumulative displacement, or share final displacement while following different paths.

An event record should distinguish occurrence time from detection time. A peak recognized only after reversal cannot be treated as an available online signal at the peak itself. Candidate anchors and competing event labels should be retained when evidence is ambiguous.

A coarse episode may contain several fine-scale cascades. Its anchor may differ from the anchors of its children. Cross-granularity event correspondence therefore requires explicit mappings, not merely matching event names.

## 7. Synthetic laboratory: one market episode

Consider a fictional component-price index observed at six equally spaced daily timestamps. The historical reference channel is fixed at [98, 104] for illustration. A separate cost-conditioned model, available at the stated observation times, has a changing upper bound as supply costs increase. Its lower bound is 98 throughout this example.

| Day | Observed index | Historical upper | Cost-conditioned upper | Historical residual | Cost-conditioned residual |
|---:|---:|---:|---:|---:|---:|
| 0 | 100 | 104 | 104 | 0 | 0 |
| 1 | 103 | 104 | 105 | 0 | 0 |
| 2 | 112 | 104 | 110 | 8 | 2 |
| 3 | 120 | 104 | 116 | 16 | 4 |
| 4 | 114 | 104 | 116 | 10 | 0 |
| 5 | 106 | 104 | 112 | 2 | 0 |

The historical perspective reports a peak residual of 16 index points; the cost-conditioned perspective reports 4. Using trapezoidal integration over the five daily intervals, the positive residual areas are 35 and 6 index-point-days, respectively. These are different conditional measurements, not competing estimates of a single known truth.

At a coarser resolution, average days 0–2 and days 3–5 separately. The historical residuals computed from the averaged observations and unchanged upper bound are 1 and 9.33 points. Averaging the already-computed daily residuals instead yields 2.67 and 9.33 points. In the first block, the two operations differ because clipping is nonlinear.

This simple example shows why an archive must record whether aggregation occurred before or after residual computation. It also shows why a coarse summary cannot reconstruct the original peak.

Now introduce two fictional subjects. A manufacturer needs 100 units at day 3 and has no fixed-price contract. Another manufacturer has a fixed-price contract covering the same quantity at index 100. If one index point corresponds to one currency unit per component, the first has an incremental purchase cost of 2,000 relative to that contractual benchmark; the second has zero incremental purchase cost under the assumed contract performance. Neither figure is a causal estimate of harm attributable specifically to overreaction. Delivery risk, contract failure, and alternative procurement costs remain outside this calculation.

The same collective response thus has distinct reference residuals and distinct subject exposures. A single universal score would conceal these distinctions.

## 8. Qualified pairwise alignment

Cross-perspective comparison begins with a contract rather than a distance calculation. A pairwise alignment should check:

| Check | Required information |
|---|---|
| Semantic identity | Quantity, definition, direction, intended question |
| Unit compatibility | Units, normalization, conversion assumptions |
| Temporal alignment | Horizon, clock, anchor, as-of-time cutoff |
| Population alignment | Scope, coverage, weighting, subgroup composition |
| Reference alignment | Reference purpose, model version, conditioning |
| Evidence qualification | Provenance, uncertainty, missingness, reliability |

Possible outcomes are `aligned`, `conditionally_aligned`, `unaligned`, and `insufficient_evidence`. A conditional alignment carries its transformation and validity boundary. An unaligned pair is not assigned a fabricated numerical distance.

Normalization may be useful for local Euclidean search, for example by a positive scale estimated from training data. It does not make different meanings identical. A normalized liquidity residual of two and a normalized valuation residual of two are not automatically interchangeable.

The architecture inherits the spirit of pairwise alignment from RIMTE-SI: establish qualified local comparisons before attempting wider composition.

## 9. Unaligned AND and uncertainty-aware scoring

Some decisions require several conditions whose underlying measures cannot be mapped to one metric. For instance, a response method may require an event-pattern match, sufficient inventory coverage, legal authority, and a feasible execution window.

CORI proposes using Unaligned AND as a logical composition of independently qualified predicates, without requiring a common metric space. For a conservative qualification gate, each predicate returns `pass`, `fail`, or `unknown`. The conjunction fails if any required predicate fails, passes if all pass, and remains unknown otherwise. Unknown is not permission to execute.

This is a proposed minimal implementation of the broader SI concept, not a claim that every Unaligned AND application must use three-valued logic.

A Scoring Tree with Uncertainty may subsequently compare qualified alternatives. Each leaf should retain its evidence, scale, uncertainty, and interpretation. Hard constraints remain gates rather than compensable weights. Weighted aggregation is allowed only where a declared utility model justifies it; otherwise retain a partial ordering or a Pareto set.

Uncertainty intervals should not be combined as independent probabilities without evidence supporting independence. Shared data sources and correlated model errors can create false confidence.

## 10. Multi-perspective differential archiving

The archive should organize episodes by qualified local structural comparisons rather than force all episodes into a single universal tree.

A proposed node address contains a perspective identifier, granularity contract, reference family, event family, local metric version, and structural node identifier. An episode may participate in several trees through evidence-linked views. Shared episode identity prevents duplication from being mistaken for independent evidence.

Two-Ways CCC supports the discovery of shared structural cores and discriminating residuals in both comparison directions. For example, two episodes may share onset and acceleration but differ in recovery; another pair may share recovery geometry but differ in triggering conditions. These differences can become dispatch features or candidate child nodes.

A first-stage Euclidean search can operate on qualified descriptors. Event correspondence, anchor framing, and fine matching can then refine candidates. Mountain-Echo may dispatch queries to independently organized perspectives. SISL-style secondary structures may compensate for boundary distortion where a nearby episode lies in an adjacent cell.

These are proposed integrations. Their recall, computational cost, and maintenance burden must be compared against simpler indexing baselines. A nearest neighbor is a candidate for further examination, not an automatically inherited method.

## 11. Minimal measurement record

The following YAML is an illustrative interface sketch, not a replacement for the formal CORI specifications.

```yaml
measurement_id: M-EX-008-01
episode_id: synthetic-component-price-01
perspective_id: historical-price-magnitude
granularity:
  observation_resolution: daily
  horizon_days: 5
  population_scope: component-price-index
  aggregation_order: residual_then_summary
reference:
  id: historical-channel-demo
  version: 1
  semantics: illustrative_tolerance
  lower: 98
  upper: 104
  evidence_status: synthetic
as_of: day-5
units:
  amplitude: index_point
  area: index_point_day
residual:
  positive_peak: 16
  negative_peak_magnitude: 0
  positive_area: 35
  negative_area: 0
  integration: trapezoidal
anchor:
  event_id: trigger-01
  time: day-0
  status: assumed_for_demo
uncertainty:
  calibration_status: not_estimated
  missing_fields: []
provenance:
  source: CORI-008-synthetic-lab
  evidence_class: illustrative
qualification:
  comparison_status: conditional
  method_inheritance_status: not_evaluated
```

A production contract should additionally support observation and availability timestamps, reference training cutoffs, coverage, transformations, event extraction versions, uncertainty estimates, and links to raw evidence.

## 12. Reproducible calculation baseline

The following dependency-free Python example reproduces the scalar residual and area calculations. It intentionally omits production concerns such as irregular missing observations, uncertainty calibration, and reference estimation.

```python
def residual(y, lo, hi):
    if lo > hi:
        raise ValueError('invalid reference channel')
    return y - min(max(y, lo), hi)


def positive_area(t, r):
    if len(t) != len(r) or len(t) < 2:
        raise ValueError('incompatible series')
    if any(b <= a for a, b in zip(t, t[1:])):
        raise ValueError('timestamps must increase')
    z = [max(0, x) for x in r]
    return sum((b-a)*(u+v)/2
               for a,b,u,v in zip(t,t[1:],z,z[1:]))


t = list(range(6))
y = [100, 103, 112, 120, 114, 106]
for upper in ([104]*6, [104,105,110,116,116,112]):
    r = [residual(x,98,u) for x,u in zip(y,upper)]
    print(max(r), positive_area(t,r))
# Expected: 16 35.0; 4 6.0
```

The area convention integrates the sampled positive residual magnitudes by linear interpolation. A continuous-time model with sign changes between samples may require explicit zero-crossing integration. The convention must be consistent across compared episodes.

## 13. From measurement to growing method intelligence

The proposed processing skeleton is:

```text
observe episode using an as-of-time evidence snapshot
for each registered perspective and granularity:
    qualify observation and reference contracts
    compute directional residuals and event descriptors
    retain uncertainty and provenance
    archive a qualified local view
retrieve candidates through relevant local trees
align comparable views pairwise
retain unresolved and unaligned views
apply subject-specific qualification gates
propose candidate response methods
verify outcomes against declared baselines
record failures, boundaries and measurement residuals
revise candidate measurement contracts under version control
```

The final step is important. Measurement intelligence itself can grow. A failed method transfer may reveal that a missing event, inappropriate aggregation, or neglected exposure dimension was decisive. This is a measurement residual that can drive a new perspective, finer granularity, or a revised reference builder.

However, adding dimensions after observing failures can overfit. New measurement contracts should be evaluated on held-out episodes, with complexity and operating cost accounted for. Historical records must remain reproducible under their original versions.

The shared algorithm skeleton is intended to connect with Generalized Event-Residual Method Learning (GERML). Domain-specific plugins provide event extraction, reference construction, measurement, and evaluation; the common infrastructure handles evidence, localization, qualification, and method growth.

## 14. Professional perspectives and collective intelligence

Different professional approaches to financial markets illustrate the research motivation. Intrinsic-value analysis, reflexivity analysis, macroeconomic cycle analysis, statistical pattern analysis, and portfolio or institutional risk analysis ask different questions. They may operate at overlapping but nonidentical horizons and structural resolutions.

These categories are conceptual mappings inspired by publicly discussed approaches, not reconstructions of proprietary strategies or empirical rankings of investment managers. CORI-018 through CORI-023 develop this topic further.

In a Brain Unit Society, independent professional units may maintain their own measurement contracts and archives. A calling unit can request qualified evidence through cross-system interfaces rather than demand that every unit translate its knowledge into a single global score. DSMEI-style perspective translation and BUSI-style handshaking offer proposed organizational mechanisms for this cooperation.

Disagreement can be a learning resource. If two qualified perspectives produce different conclusions, the society can investigate whether the difference arises from scope, reference assumptions, timing, or genuine unresolved evidence. Consensus should not be manufactured by averaging incompatible measurements.

## 15. Testable hypotheses and validation roadmap

| ID | Proposed hypothesis | Test and baseline |
|---|---|---|
| H008-01 | Multi-perspective measurement improves localization for heterogeneous episode families | Compare retrieval precision and recall with a single descriptor family on held-out episodes |
| H008-02 | Multi-granularity views improve detection of short-lived and persistent residuals | Compare event detection at fixed false-positive rates against one-resolution baselines |
| H008-03 | Explicit alignment reduces invalid cross-context comparisons | Inject unit, scope, horizon and reference mismatches; measure false acceptance and rejection |
| H008-04 | Uncertainty-aware qualification reduces unsafe method inheritance | Compare false qualification and abstention rates with similarity-only retrieval |
| H008-05 | Residual-driven measurement growth improves out-of-sample method selection | Compare versioned adaptive descriptors with fixed descriptors under equal resource budgets |
| H008-06 | Independent perspective units improve collective learning in selected tasks | Compare multi-unit and centralized baselines, including communication cost and correlated errors |

Begin with synthetic episodes containing known event boundaries and deliberately conflicting reference models. Then use historical data with point-in-time availability and chronological train/validation/test partitions. Overlapping episode windows should be separated or purged to reduce leakage. Compare Euclidean retrieval, DTW, and k-nearest neighbors before adding complex tree structures.

Report accuracy, calibration, recall, abstention, latency, archive size, and maintenance cost. For response experiments, include no-action and simple-rule baselines, execution costs, and separate causal qualification. No result in this paper establishes that the proposed architecture outperforms these alternatives.

## 16. Open residuals and research relay

1. **Perspective discovery:** Can a system identify missing measurement questions from repeated method failures without uncontrolled proliferation?
2. **Adaptive granularity:** Can it choose when to drill down or aggregate under a computation budget while preserving critical events?
3. **Cross-scale correspondence:** How should event identities and reference channels be mapped across resolutions when aggregation changes their semantics?
4. **Reference uncertainty:** How can competing and endogenous reference models be calibrated and revised without erasing genuine deviations?
5. **Local metric learning:** When does a learned Euclidean embedding preserve the distinctions needed for response qualification?
6. **Unaligned composition:** How can logical gates and uncertainty-aware scoring trees cooperate without hiding disagreement or inventing commensurability?
7. **Growing actionability:** Can new subject links, resources, or methods turn previously background inertia into qualified actionable structures?
8. **Collective measurement learning:** How can independent Brain Units exchange evidence and measurement improvements while retaining local expertise and provenance?

The first four directions are immediate engineering research priorities. The remaining directions connect measurement growth to broader SI method learning and collective intelligence. Priority is a proposed planning choice, not a ranking established by experiments.

## 17. Conclusion

A collective response is not adequately characterized by one number. Its structural meaning depends on the question, reference, granularity, horizon, and context. Its significance to a subject additionally depends on exposure and available response methods.

CORI proposes preserving these differences as first-class computational structures. Qualified local measures can be searched, aligned, archived, challenged, and improved. Unaligned measures can cooperate through explicit logical and organizational interfaces without being forced into a false common metric.

The long-term objective is not merely a richer description of collective behavior. It is a growing measurement infrastructure that supports subject preservation, conditional method inheritance, and the cooperation of specialized intelligence units.

## Research connections

- [CORI-005 — Rational and Observed Response Spaces](CORI-005-Rational-and-Observed-Response-Spaces.md)
- [CORI-006 — Reference Response Channels and Residuals](CORI-006-Reference-Response-Channels-and-Residuals.md)
- [CORI-007 — Event Sequence and Anchor Relative Encoding](CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md)
- [CORI-009 — Benign, Harmful and Actionable Inertia](CORI-009-Benign-Harmful-and-Actionable-Inertia.md)
- [CORI-013 — Multi-Perspective Differential Archiving](CORI-013-Multi-Perspective-Differential-Archiving.md)
- [CORI-019 — Perspective-Specific Comparative Advantages](CORI-019-Perspective-Specific-Comparative-Advantages.md)
- [RIMTE-SI](https://github.com/sizhet/Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies)
- [MCPMA-2027](https://github.com/sizhet/Market-Curve-Pattern-Match-Algorithm-2027)
- [SISL](https://github.com/sizhet/Secondary-Intelligence-Structure-Library)
- [BUSI](https://github.com/sizhet/Brain-Unit-Society-Intelligence)

**Figure connections:** [Fig-005 — Reference Response Channels and Residuals](../figures/Fig-005-Reference-Response-Channels-and-Residuals.png); [Fig-006 — Event Sequence and Anchor Relative Encoding](../figures/Fig-006-Event-Sequence-and-Anchor-Relative-Encoding.png); [Fig-013 — Five Financial Intelligence Perspectives](../figures/Fig-013-Five-Financial-Intelligence-Perspectives.png). Planned repository assets may not yet exist during initial generation.

**Terminology note:** MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer. The two concepts are distinct.
