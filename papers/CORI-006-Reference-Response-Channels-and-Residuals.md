# CORI-006 — Reference Response Channels and Residuals

*From Uncertain Rational References to Directional Residual Computation and Growing Reference Intelligence*

**Research series:** DBM-SI No. 119 — Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 · December 22, 2026  
**Status:** Proposed research framework and computational specification; experimental validation pending.

![Reference response channels and residuals](../figures/Fig-005-Reference-Response-Channels-and-Residuals.png)

## Abstract

A collective response cannot reliably be called excessive merely because it differs from a preferred prediction. A reference may be uncertain, conditional on incomplete evidence, dependent on a perspective, or itself affected by collective behavior. This paper proposes the Reference Response Channel (RRC), a time-indexed representation of a qualified range of plausible reference responses, and a directional residual encoding that preserves the distinction between upper and lower departures. The representation supports event extraction, anchor-relative measurement, differential archiving, localization, and conditional response method inheritance. It also enables a second direction of learning: departures may reveal deficiencies in the reference rather than in the observed population. The proposed architecture separates descriptive deviation, subject-specific harm, and causal intervention benefit. A reproducible synthetic example, interface sketch, algorithm, and falsifiable validation plan are provided. No empirical superiority is claimed.

**Keywords:** reference response channel, directional residual, collective inertia, Two-Ways CCC, differential tree, event-relative encoding, method learning, uncertainty, Structural Intelligence.

## 1. A simple story: how much inventory is reasonable?

Imagine a manufacturer receiving news of a possible interruption to its supply chain. Its usual inventory is sufficient for ten days. Some firms increase their inventories to twelve days, others to eighteen, and others to thirty.

Which firms have overreacted?

The answer depends on delivery uncertainty, available substitutes, storage costs, financing constraints, and the consequences of running out. A firm with no alternative supplier may reasonably hold more inventory than a firm with several suppliers. Even for the same firm, a reasonable response is unlikely to be one exact number.

Suppose an analyst, using only information available at the time, constructs a plausible reference range of twelve to eighteen days. An observed inventory of twenty-four days is six days above that range. This is a measurable departure, but not yet proof of irrationality. The analyst may have underestimated the interruption. The extra inventory may protect a particularly vulnerable operation.

The important engineering opportunity is to record the departure, its context, and its subsequent consequences without prematurely resolving every causal question.

This is the transition from an argument about rationality to a computational research object.

## 2. From dual spaces to a response channel

[CORI-005](CORI-005-Rational-and-Observed-Response-Spaces.md) distinguishes the rational reference response space from the observed response space. This paper gives one minimal operational realization of their comparison.

Let a response episode be associated with a subject or population S, a perspective P, granularity G, horizon T, context C, and an information cutoff tau. A reference builder produces a time-indexed interval:

$$
B(t\mid S,P,G,T,C,\mathcal F_\tau)=[L(t),U(t)],\qquad L(t)\le U(t).
$$

Here, the information set F_tau contains only evidence available by the declared cutoff. For a prospective forecast, tau is fixed before the forecast horizon. For an online monitor, tau may advance, but each issued reference is retained as a separate version.

The observed response is Y(t). Before comparing it with B(t), the system must qualify the units, population, aggregation rule, time alignment, event anchor, and perspective. An inventory measure cannot be directly subtracted from a price measure. Nor should a daily observation be compared with an intraday reference without an explicit transformation.

A channel is therefore not just two curves. It is a reference contract containing the conditions under which the curves are meaningful.

### 2.1 What the channel does and does not mean

A reference channel may be constructed from engineering constraints, historical conditional distributions, a mechanistic model, a scenario ensemble, or a declared normative objective. These are different kinds of references. A historical quantile interval is not automatically a rationality interval; a normative tolerance band is not automatically a calibrated prediction interval.

Each channel must declare its semantic type, construction method, intended use, evidence cutoff, and uncertainty. The word *rational* denotes a conditional reference proposal, not a universal verdict.

## 3. Minimal directional residual encoding

For an aligned scalar observation, define the signed exterior residual:

$$
r(t)=\begin{cases}
Y(t)-U(t),&Y(t)>U(t),\\
0,&L(t)\le Y(t)\le U(t),\\
Y(t)-L(t),&Y(t)<L(t).
\end{cases}
$$

Equivalently, define nonnegative upper and lower departures:

$$
r^+(t)=\max(0,Y(t)-U(t)),\qquad r^-(t)=\max(0,L(t)-Y(t)).
$$

Then r = r+ minus r-, and the exterior magnitude is r+ plus r-. The two components should remain separately accessible even when a signed summary is stored.

This encoding has three useful properties. It is zero inside the declared channel, continuous at its boundaries, and preserves the direction of an exterior departure. It is inexpensive to compute and can be used as a first-stage Euclidean feature.

Its limitations are equally important. A zero exterior residual does not imply that the observation is optimal, safe, or identical to the reference center. A positive residual is not necessarily harmful, and a negative residual is not necessarily beneficial. An overly wide channel can conceal meaningful departures.

For these reasons, retain the original observation, channel boundaries, channel width, and, when meaningful, a center-relative displacement. Do not replace the episode with the exterior residual alone.

## 4. From points to residual trajectories

Collective response is a process. The same maximum departure may represent a brief shock or a persistent structural problem.

For an episode with observation times t_0 through t_n, useful descriptors include:

| Descriptor | Meaning |
|---|---|
| Upper and lower peak | Largest directional exterior departures |
| Upper and lower area | Accumulated directional departure over time |
| Exterior duration | Time spent outside the channel |
| Onset and recovery | First qualified departure and subsequent return |
| Direction changes | Transitions between upper and lower departure regimes |
| Residual slope | Rate of departure growth or decay |
| Channel width | Reference tolerance or uncertainty, according to semantic type |
| Missingness and confidence | Limits on the interpretation of the trajectory |

For irregularly sampled data, areas must be time-weighted. Under piecewise-linear interpolation, the upper area is the integral of r+ over the episode; the lower area is the integral of r-. Boundary crossings should be inserted before integrating when they occur between samples. For discrete observations with no justified interpolation, use explicitly declared sample-based summaries instead.

A signed area can cancel opposite departures. Store both directional areas and use signed area only as an additional descriptor.

The choice of duration, smoothing, persistence threshold, and interpolation is part of the method, not a hidden preprocessing detail.

## 5. A reproducible synthetic laboratory

Consider a reference interval [12,18] days of inventory, constant across seven daily observations. This is an illustrative tolerance band, not a fitted prediction interval.

| Day | Observed inventory | Lower | Upper | Signed residual |
|---:|---:|---:|---:|---:|
| 0 | 15 | 12 | 18 | 0 |
| 1 | 18 | 12 | 18 | 0 |
| 2 | 24 | 12 | 18 | 6 |
| 3 | 27 | 12 | 18 | 9 |
| 4 | 21 | 12 | 18 | 3 |
| 5 | 15 | 12 | 18 | 0 |
| 6 | 9 | 12 | 18 | -3 |

The upper peak is 9 days of inventory; the lower peak is 3. The sample-based upper residual sum is 18 and the lower residual sum is 3. These sums are not continuous-time areas.

If the observed inventory is assumed to vary linearly between days, the upper boundary is crossed downward at day 4.5 and the lower boundary at day 5.5. The upper exterior duration is 3.5 days, the lower exterior duration within the observed window is 0.5 days, and the corresponding areas are 17.25 and 0.75 inventory-day × elapsed-day units. The lower departure is right-censored: its recovery has not yet been observed.

A minimal implementation is:

```python
observed = [15, 18, 24, 27, 21, 15, 9]
lower, upper = 12, 18
positive = [max(0, y - upper) for y in observed]
negative = [max(0, lower - y) for y in observed]
residual = [p - n for p, n in zip(positive, negative)]
assert residual == [0, 0, 6, 9, 3, 0, -3]
assert sum(positive) == 18 and sum(negative) == 3
```

This small example demonstrates why peak-only encoding loses information. It also illustrates why a rebound into a lower departure should not disappear into a signed aggregate.

Now suppose new supplier evidence supports a wider upper reference of 25 on days 2 and 3. The residuals for those days become 0 and 2. This is a different reference version, not a correction to the historical record of what the original monitor knew. Both comparisons are valuable, but for different research purposes.

## 6. Reference construction and uncertainty

CORI should support multiple interchangeable reference builders rather than require a single universal model.

| Builder | Possible use | Principal limitation |
|---|---|---|
| Engineering tolerance | Capacity, inventory, safety constraints | May omit changing environmental conditions |
| Conditional historical quantiles | Repeated comparable episodes | Historical behavior may itself be distorted |
| Mechanistic simulation | Supply, credit, or propagation dynamics | Model misspecification |
| Scenario ensemble | Incomplete mechanisms and alternative futures | Scenario weights may be uncertain |
| Subject objective | Exposure and preservation requirements | Subject-relative rather than population-wide |
| Independent expert references | Competing interpretations | Disagreement cannot always be reduced to one band |

A probabilistic builder may estimate conditional quantiles at specified levels. Coverage must be assessed out of sample and by regime. A deterministic tolerance builder instead needs a justification of its boundaries and a sensitivity analysis. Combining these types without preserving their semantics can produce misleading confidence.

Reference uncertainty is not the same as channel width. A narrow engineering tolerance can be precisely known, while a wide forecast interval may itself be poorly estimated. Store uncertainty about the boundaries separately from the width between them.

When multiple plausible channels disagree, retain the ensemble and compute a residual against each. An observation outside every qualified channel is stronger evidence of robust departure than an observation outside only one, but neither establishes harm or irrationality. Where channels cannot be aligned, preserve their disagreement rather than averaging incompatible quantities.

## 7. Event-relative and anchor-relative expression

A response episode is often better organized around a triggering event than around calendar time. Let t_a be a qualified anchor and define elapsed time s = t - t_a. The reference and observation can then be represented in anchor-relative coordinates.

For a common baseline b and positive scale q, define:

$$
\widetilde Y(s)=\frac{Y(t_a+s)-b}{q},\quad
\widetilde L(s)=\frac{L(t_a+s)-b}{q},\quad
\widetilde U(s)=\frac{U(t_a+s)-b}{q}.
$$

The transformed exterior residual is r/q. The same baseline and scale must be used for all three curves. Preserve the original values and transformation parameters so that economically important absolute differences are not erased. If q is zero or unreliable, reject the normalization or use a separately qualified scale.

Candidate VIP events include TRIGGER, ONSET, ACCELERATION, THRESHOLD-CROSSING, PEAK, DECAY, REBOUND, REVERSAL, RE-ANCHOR, and STABILIZATION. Event detection should use declared persistence and noise rules. In online operation, a peak may only be confirmed after subsequent observations; the detection time and event time must both be recorded.

The compact representation combines an event sequence, adjacent-event differences, and anchor-relative differences. This is the direct research bridge to MCPMA-2027 and the subject of [CORI-007](CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md).

## 8. Multi-perspective channels and differential archiving

A market decline can be compared with an intrinsic-value channel, a macroeconomic scenario channel, a statistical trajectory channel, or a portfolio risk tolerance. Each comparison may produce a different residual without contradiction.

A CORI archive should therefore organize episodes by qualified perspective and granularity before comparing their residual features. A possible first-stage feature vector contains normalized directional peaks, directional areas, duration, and anchor-relative event timing. A second stage can examine original trajectories, reference semantics, context, and method qualifications.

Euclidean distance is a reasonable inexpensive first-stage baseline when features have compatible scales and missingness is handled explicitly. It is not a universal similarity measure. Event alignment, trajectory comparison, and structural qualification can refine the candidate set.

Two-Ways CCC provides a proposed structural approach to discovering both shared evidence and meaningful differences. Shared trajectory features can support retrieval; differences in reference construction, subject exposure, mechanism evidence, or constraints can disqualify method inheritance. This is an adaptation of existing SI research, not a claim that its performance has already been demonstrated for CORI.

Boundary cases should remain retrievable across neighboring archive cells. SISL-style secondary structures may be evaluated as an optional compensation mechanism when primary partitioning loses relevant candidates.

## 9. Two directions of residual intelligence

A departure creates at least two candidate learning questions:

**Observation-side learning:** Does the collective response contain an unexpected amplification, delay, persistence, or reversal that the current response methods fail to address?

**Reference-side learning:** Does the reference omit relevant evidence, use an inappropriate perspective, underestimate uncertainty, or fail to account for a changed mechanism?

These questions should be pursued independently and then compared. They are not mutually exclusive. A reference can be deficient while an observed response is also excessive relative to a better-qualified reference.

A reference revision must have a reason beyond making the residual smaller. Candidate revisions should be tested on held-out episodes, evaluated for calibration or constraint validity, and penalized for unnecessary width or complexity where appropriate. Otherwise the trivial strategy of widening every channel would appear to solve the problem.

Retain the original reference, revision proposal, evidence, evaluation, and acceptance decision. This creates a growing family of reference methods rather than a continually overwritten baseline.

## 10. Endogenous reference channels

In reflexive systems, observed collective behavior can alter the conditions from which the reference is constructed. A bank run may change liquidity conditions; inventory accumulation may change future supply availability; a price movement may change financing capacity.

A minimal conceptual model is:

$$
X_{t+1}=f(X_t,Y_t,A_t,W_t),\qquad B_{t+1}=g(X_{t+1},\mathcal F_{t+1}).
$$

X denotes environmental state, A qualified actions, and W other influences. The functions are placeholders for domain-specific mechanisms, not identified causal models.

Distinguish an ex-ante reference frozen at the original information cutoff, a contemporaneous updated reference, and a retrospective explanatory reference. Their residuals answer different questions. The frozen reference evaluates original expectations; the updated reference supports current monitoring; the retrospective reference supports learning and explanation.

A useful research residual is the difference between reference versions, including changes in center, width, and qualification conditions. Whether those changes were caused by collective behavior requires additional causal evidence. See [CORI-020](CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md) and [EXT-001](../extensions/EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution.md).

## 11. Three residual responsibilities

Reference departure must not be confused with subject harm or intervention benefit.

1. **Response residual:** the observed departure from a qualified reference channel.
2. **Subject harm residual:** the adverse consequence relative to a declared subject-specific preservation benchmark, with units, horizon, and uncertainty.
3. **Intervention residual:** the expected difference between harm under a qualified no-action alternative and harm under a proposed action.

The third quantity is counterfactual. A before-and-after difference alone does not identify it. Costs, side effects, authority, and constraints must be evaluated separately or included explicitly in a net benefit measure without double counting.

A large response residual may be irrelevant to a protected subject. A small residual may be dangerous to a highly exposed subject. A harmful residual may not be actionable. Conversely, a subject may benefit from changing its own exposure or its link to the environment rather than changing collective behavior.

This separation connects measurement to [CORI-009](CORI-009-Benign-Harmful-and-Actionable-Inertia.md), [CORI-011](CORI-011-Actionable-Harmful-Inertia-Localization.md), and [CORI-012](CORI-012-Object-Link-and-Subject-Intervention.md).

## 12. Proposed representation contract

The following YAML is an illustrative record, not a finalized schema. The detailed interface is reserved for [SPEC-002](../specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md).

```yaml
channel_id: RRC-SYN-001
version: 1
status: illustrative
perspective: inventory-adequacy
subject_scope: synthetic-manufacturer
reference_type: engineering-tolerance
units: inventory-days
time_unit: elapsed-days
information_cutoff: synthetic-day-0
anchor:
  event: supply-warning
  time: 0
builder:
  method: declared-constant-band
  calibration_status: not-applicable
  boundary_uncertainty: not-estimated
samples:
  time:     [0, 1, 2, 3, 4, 5, 6]
  lower:    [12, 12, 12, 12, 12, 12, 12]
  upper:    [18, 18, 18, 18, 18, 18, 18]
  observed: [15, 18, 24, 27, 21, 15, 9]
residual:
  signed: [0, 0, 6, 9, 3, 0, -3]
  upper_peak: 9
  lower_peak: 3
  interpolation: piecewise-linear-observation-and-boundaries
  upper_area: 17.25
  lower_area: 0.75
  lower_recovery: right-censored
qualification:
  alignment: synthetic-exact
  causal_status: not-established
  harm_status: not-assessed
  intervention_status: not-qualified
provenance: synthetic-teaching-example
```

Production records should additionally preserve evidence identifiers, observation availability timestamps, reference issue times, missing-data policy, transformation versions, and method lineage. Unknown values should remain unknown rather than silently become zero.

## 13. Minimal computational pipeline

```text
INPUT: episode, perspective, reference builder, evidence cutoff

1. Freeze the available evidence snapshot.
2. Build or retrieve a versioned reference channel.
3. Qualify units, time, population, perspective and granularity.
4. Reject invalid bounds; mark missing or unaligned observations.
5. Compute directional exterior residuals at qualified samples.
6. Extract trajectory descriptors using declared sampling rules.
7. Encode candidate events and anchor-relative features.
8. Archive the episode, reference version, residual and provenance.
9. Retrieve comparable episodes using qualified perspectives.
10. Evaluate observation-side and reference-side learning candidates.
11. Pass qualified candidates to subject harm and method evaluation.
12. Verify outcomes and retain accepted or rejected method revisions.

OUTPUT: evidence-bearing residual episode and learning candidates
```

For n aligned scalar samples, the pointwise residual calculation requires O(n) time. This excludes reference estimation, event extraction, archive retrieval, and validation costs. The low cost of the primitive makes it a useful candidate for in-situ computation, but does not establish the efficiency of the complete architecture.

## 14. Validation roadmap and falsifiable hypotheses

| ID | Hypothesis | Proposed test and failure condition |
|---|---|---|
| H006-1 | A qualified channel improves departure detection over a single reference curve | Compare matched false-alarm and detection rates on synthetic labeled episodes and held-out real episodes; reject if no consistent benefit |
| H006-2 | Directional trajectory descriptors improve retrieval over peak-only encoding | Measure relevant-episode recall at fixed retrieval cost; reject if improvement disappears across regimes |
| H006-3 | Anchor-relative encoding improves transfer across event timing and scale | Compare against absolute-time features with retained absolute-value controls; reject if normalization erases essential distinctions |
| H006-4 | Independent reference-side learning reduces persistent reference error | Compare frozen and adaptively revised builders on future episodes, controlling for width and complexity; reject if apparent improvement is only retrospective |
| H006-5 | Multi-perspective qualification improves method inheritance | Compare outcome quality and false inheritance rates against trajectory-only retrieval; reject if qualification adds cost without benefit |
| H006-6 | Separating response and harm residuals reduces unnecessary responses | Evaluate subject-specific cost and harm in a controlled simulation or appropriately designed empirical study; reject if relevant harms are missed or total cost increases |

Start with the synthetic laboratory and perturb channel width, noise, sampling rate, anchor location, and regime. Next compare fixed thresholds, point-reference residuals, historical quantile bands, and domain-specific reference models. For retrieval, include Euclidean, nearest-neighbor, and DTW baselines with matched data access and tuning budgets.

Use chronological splits, point-in-time evidence, and episode-level grouping to avoid leakage. Report calibration where meaningful, interval width, false alarms, missed departures, retrieval quality, runtime, and downstream response outcomes separately. Include negative results and sensitivity to reference assumptions. Causal intervention claims require an additional identification strategy and are outside the scope of a detection-only benchmark.

## 15. Open residuals and research relay

| Direction | Open research question |
|---|---|
| RD-01 — Elegant expression | What is the smallest event-residual representation that retains method-relevant differences? |
| RD-02 — Reference intelligence | How can competing uncertain references grow without rewarding arbitrary channel widening? |
| RD-03 — Boundary intelligence | How should uncertain, discontinuous, or multimodal reference sets be represented beyond a scalar interval? |
| RD-04 — Temporal qualification | How can online event detection and reference revision preserve causal ordering and avoid look-ahead? |
| RD-05 — Endogenous references | How can feedback-induced reference changes be distinguished from exogenous changes and model error? |
| RD-06 — Subject-centric response | Which departures matter to a particular subject, and when does actionability itself grow? |
| RD-07 — Method transfer | Which reference and residual structures can be inherited across market, supply-chain, and other domains? |
| RD-08 — Collective reference learning | How can independent Brain Units challenge and improve reference methods without suppressing qualified disagreement? |

A natural next step is to implement a small reference-builder interface and a directional residual primitive, then connect them to the VIP and anchor encoding in CORI-007. GERML, the companion research direction in MCPMA-2027, can test whether the shared algorithm skeleton survives a change of domain-specific object plugins.

## 16. Conclusion

The Reference Response Channel changes the computational question from whether a collective response matches one supposedly correct trajectory to where, when, and under which qualified reference it departs from a plausible range.

The resulting residual is an evidence-bearing research object. It can be measured, archived, localized, challenged, and used to propose methods. Its meaning remains conditional on the reference, the subject, and the available evidence.

The larger opportunity is not merely to compute departures more accurately. It is to let the reference intelligence and response intelligence learn from one another while preserving the distinction between observation, harm, and causal intervention. This is a proposed route toward growing response intelligence under incomplete knowledge.

## Research connections

- [CORI-005 — Rational and Observed Response Spaces](CORI-005-Rational-and-Observed-Response-Spaces.md)
- [CORI-007 — Event Sequence and Anchor-Relative Encoding](CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md)
- [CORI-008 — Multi-Perspective and Multi-Granularity Response Measures](CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md)
- [CORI-013 — Multi-Perspective Differential Archiving](CORI-013-Multi-Perspective-Differential-Archiving.md)
- [EX-002 — Reference Channel and Residual Measurement Lab](../examples/EX-002-Reference-Channel-and-Residual-Measurement-Lab.md)
- [RIMTE-SI](https://github.com/sizhet/Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies) — dual-space alignment and Minimal Threshold Evolution (MTE).
- [MCPMA-2027](https://github.com/sizhet/Market-Curve-Pattern-Match-Algorithm-2027) — event and anchor-based pattern localization.
- [TCI](https://github.com/sizhet/Trajectory-Channel-Intelligence) — trajectory channel intelligence.
- [RDI](https://github.com/sizhet/Residual-and-Directional-Intelligence) — residual and directional intelligence.
- [SISL](https://github.com/sizhet/Secondary-Intelligence-Structure-Library) — secondary structural compensation.
- [MET](https://github.com/sizhet/Method-Evolution-and-Transfer) — Method Evolution and Transfer, distinct from MTE.

Related established research families for future comparison include statistical prediction intervals, quantile regression, statistical process control, event studies, change-point detection, robust control, and case-based reasoning. A systematic literature comparison is reserved for the repository's related-work research asset; this paper does not claim novelty over all of those families.

---
*CORI v0.1.0 — Open research proposal. All numerical data in this paper are synthetic. Relative links to planned repository assets become active when those assets are generated.*
