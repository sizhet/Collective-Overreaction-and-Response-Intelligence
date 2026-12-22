# CORI-005 — Rational and Observed Response Spaces

## From Collective Choice to Time-Dependent Structural Response Intelligence

**Research series:** DBM-SI No. 119 — Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0  
**Date:** December 22, 2026  
**Status:** Conceptual research proposal and specification-oriented design; experimental validation pending.

## Abstract

A collective response is rarely adequately described by a single decision or a single numerical deviation. It unfolds over time, across heterogeneous subjects, through changing information, constraints, expectations, and feedback. This paper extends the dual-space perspective of Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI) from collective choice to collective response trajectories. It distinguishes a Rational Reference Response Space from an Observed Response Space and proposes qualified perspective alignment as the prerequisite for meaningful residual computation. A rational reference is treated as a conditional, revisable model rather than an unquestionable optimum. The resulting residuals provide structural entry points for differential archiving, event-relative encoding, subject-centric harm assessment, and growing response method intelligence. The architecture explicitly separates descriptive deviation, normative judgment, causal explanation, and intervention qualification. A small numerical laboratory illustrates the proposed computation and its limitations. The research objective is not to eliminate collective inertia, but to enable intelligent subjects to recognize, accommodate, and selectively respond to its consequences while preserving their evolutionary freedom.

**Keywords:** rational response space, observed response space, perspective alignment, reference channel, collective inertia, residual intelligence, MTE, Two-Ways CCC, method learning.

## 1. A Simple Story: How Much Inventory Is Enough?

Imagine a town receiving a credible warning that a road may close for several days. Shops normally sell 100 units of essential goods per day. Households begin purchasing additional supplies. Some buy enough for three days; others buy for two weeks. A shop reports empty shelves, and photographs circulate among residents. The resulting purchasing wave becomes much larger than the initial warning alone might suggest.

Is the collective response irrational?

The answer depends on what residents knew, their available alternatives, the probability and duration of disruption, household needs, and the consequences of running out. Purchasing more than usual is not itself evidence of overreaction. A household with a vulnerable member may reasonably maintain a larger reserve. Moreover, buying early can be individually rational even when simultaneous purchases produce collective shortages.

A useful computational system must therefore distinguish at least three things:

- What actually happened.
- What responses were defensible under the information and constraints available at the time.
- What consequences matter to a particular subject and what responses that subject can qualify.

CORI begins with the first two as distinct but alignable spaces. The third becomes a separate downstream responsibility.

## 2. Inheritance from RIMTE-SI

[RIMTE-SI](https://github.com/sizhet/Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies) distinguishes rational evaluation from collective acceptance and selection. A choice that is attractive in one rational space need not cross the acceptance thresholds of heterogeneous participants. Conversely, an accepted choice need not be globally optimal.

CORI inherits this separation and changes the object of study from a selected choice to an unfolding response.

| RIMTE-SI research object | CORI adaptation |
|---|---|
| Rational evaluation space | Rational reference response space |
| Collective selection space | Observed response space |
| Choice or candidate arrangement | Response episode or trajectory |
| Pairwise perspective alignment | Time-, event-, and perspective-qualified alignment |
| Dual residuals | Response residuals and reverse diagnostic residuals |
| Active space approximation | Qualified adaptation, reference revision, or intervention |

MTE means **Minimal Threshold Evolution**. MET means **Method Evolution and Transfer**. The two are distinct: MTE concerns threshold-conditioned evolutionary selection, while MET concerns the discovery, transfer, and evolution of methods.

The extension is a proposed structural transfer, not a claim that collective choice and temporal response are mathematically identical.

![Reference response channels and residuals](../figures/Fig-005-Reference-Response-Channels-and-Residuals.png)

*Figure 5. Conceptual alignment of reference and observed response trajectories. The figure represents a proposed architecture, not empirical observations.*

## 3. The Rational Reference Response Space

### 3.1 A conditional reference rather than absolute rationality

Let a response perspective be defined by

$$
P=(S,O,G,C,H,U),
$$

where $S$ is the evaluating subject, $O$ the response object, $G$ the goal or evaluation criterion, $C$ the constraints and context, $H$ the temporal horizon, and $U$ the measurement convention.

For information available at time $t$, denoted $\mathcal I_t$, define a reference response set

$$
\mathcal R_P(t\mid\mathcal I_t)=\{r: r\text{ satisfies the declared reference criteria}\}.
$$

The set may be constructed from physical constraints, historical episodes, domain models, expert judgment, or combinations of these. Its membership criteria and provenance must be explicit. It need not be convex, continuous, or uniquely determined.

The word rational is operational here: defensible relative to declared assumptions and evidence. It does not imply that a model possesses complete knowledge, that all subjects share its goals, or that the reference is morally authoritative.

### 3.2 Reference families

Different reference builders can coexist:

| Family | Example | Principal limitation |
|---|---|---|
| Physical or resource-constrained | Supply capacity and replenishment | May omit behavioral adaptation |
| Historical | Comparable disruption episodes | Regime changes and selection bias |
| Mechanism-based | Threshold or feedback model | Incomplete causal knowledge |
| Goal-conditioned | Service-level or risk tolerance | Subject-dependent objectives |
| Statistical | Conditional predictive interval | Typicality is not rationality |
| Expert or policy-based | Declared operating guidance | Bias, disagreement, changing authority |

A statistical prediction interval should not silently become a rational reference channel. The former describes expected observations under a model; the latter requires declared evaluative criteria. A reference may use statistical evidence without equating frequency with desirability.

## 4. The Observed Response Space

The observed response space contains evidence of what subjects and systems actually do. It may include quantities, prices, event sequences, resource flows, participation, delays, and interactions.

Represent an episode as

$$
Y_P=\{(t_i,y_i,e_i,q_i):i=1,\ldots,n\},
$$

where $y_i$ is an observation, $e_i$ an optional event label, and $q_i$ a quality or uncertainty record. Missing data, reporting delays, aggregation rules, and revisions must remain visible.

An observed collective trajectory is not necessarily the trajectory of a representative individual. Aggregate stability may conceal severe local variation. An aggregate increase may arise from changing membership rather than changing individual behavior. Consequently, the archive should preserve the population definition and, where lawful and feasible, distributional summaries or subgroup observations.

Observation and reference construction are separate intelligence responsibilities. A reference builder may consume observed evidence, but the system must preserve the information cutoff and distinguish contemporaneous evidence from later revisions.

## 5. Perspective Alignment Before Comparison

A subtraction between two numbers is easy. Establishing that the subtraction means something is harder.

Suppose the reference predicts daily purchases per household while observations report total purchases per store. A numerical residual between them has no defensible interpretation until the populations, denominators, and measurement units are aligned.

A proposed alignment contract includes:

| Alignment dimension | Qualification question |
|---|---|
| Object and population | Are both trajectories about comparable entities? |
| Perspective and goal | What question does the comparison answer? |
| Unit and scale | Are units, normalization, and aggregation compatible? |
| Time and event anchor | Are observations aligned by clock time or comparable event phase? |
| Information cutoff | Could the reference have been constructed at the decision time? |
| Context and constraints | Are relevant supply, access, and regime differences represented? |
| Evidence quality | Is uncertainty acceptable for the intended use? |

Define a partial alignment mapping $A_P$ from reference and observed representations to a shared comparison representation. The mapping may be undefined. An undefined alignment must return an explicit unqualified state rather than a fabricated distance.

When several perspectives are involved, pairwise alignment can preserve useful local comparisons without requiring a universal metric. An Unaligned AND may retain several independently qualified conditions as a conjunction without pretending that their values share a common numerical scale. Pairwise alignment is not automatically transitive; mappings must be checked before composition.

## 6. Reference Channels and Directional Residuals

For a scalar aligned perspective, a simple reference representation is an interval

$$
B_P(t)=[L_P(t),U_P(t)],\qquad L_P(t)\le U_P(t).
$$

For an observed value $y_P(t)$, define the signed outside-channel residual

$$
r_P(t)=\begin{cases}
y_P(t)-U_P(t),&y_P(t)>U_P(t),\\
0,&L_P(t)\le y_P(t)\le U_P(t),\\
y_P(t)-L_P(t),&y_P(t)<L_P(t).
\end{cases}
$$

Positive and negative residuals indicate opposite directions of departure. Their interpretation depends on the perspective: excessive demand, insufficient supply, delayed response, or another domain-specific meaning.

This is a distance to an interval with direction retained. It is not a probability of irrationality, a causal effect, or a measure of harm. A zero residual only means that the observation is within the chosen channel. It does not certify that the reference is correct or that the outcome is safe.

For nonconvex or multidimensional reference sets, nearest-point projections may be nonunique. Preserve candidate projections, metric definitions, and ambiguity instead of forcing a unique signed scalar. [CORI-006](CORI-006-Reference-Response-Channels-and-Residuals.md) develops the channel representation in greater detail.

## 7. Two Directions of Residual Intelligence

The comparison supports two distinct diagnostic questions.

**Reference-to-observation:** Where and how does actual response depart from the declared reference? This direction supports recognition, localization, and candidate response discovery.

**Observation-to-reference:** Which observed evidence challenges the adequacy, coverage, assumptions, or constraints of the reference itself? This direction supports reference revision and method learning.

These are complementary intelligence responsibilities, not merely the same subtraction with reversed sign. A reference may omit a vulnerable population, an emerging supply constraint, or an endogenous feedback mechanism. A persistent residual may therefore reveal a deficient reference rather than a deficient population.

Two-Ways CCC can be investigated as a structural qualification mechanism: identify shared compatible structures in one direction and test exclusions, incompatible conditions, and counterevidence in the other. Its effectiveness in this application remains a research hypothesis. See [CORI-015](CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md).

Reference revision should preserve earlier versions. Otherwise, a model could retrospectively remove every residual by widening its channel, destroying the ability to test prior predictions and response methods.

## 8. A Small Numerical Laboratory

Consider the fictional town from Section 1. Assume an independently declared reference channel for daily demand, in units per day. The channel reflects a hypothetical disruption scenario and a specified reserve policy; it is not fitted to the observed purchases below.

| Day | Lower reference | Upper reference | Observed demand | Signed residual |
|---:|---:|---:|---:|---:|
| 0 | 90 | 110 | 100 | 0 |
| 1 | 110 | 150 | 140 | 0 |
| 2 | 120 | 170 | 230 | +60 |
| 3 | 110 | 160 | 280 | +120 |
| 4 | 100 | 140 | 180 | +40 |
| 5 | 90 | 120 | 105 | 0 |
| 6 | 90 | 110 | 75 | -15 |

For daily bins, the positive residual sum is 220 units and the negative residual magnitude is 15 units. The peak positive residual is 120 units per day. Three daily bins exceed the upper boundary; one falls below the lower boundary.

A net signed sum of 205 units conceals the later negative departure. Therefore, preserve positive and negative components separately, together with event order, peak, duration, and context.

Suppose new evidence shows that the road closure was expected to last longer than initially assumed. An alternative, independently justified reference for days 2 and 3 might have upper boundaries of 210 and 260. The corresponding positive residuals become 20 and 20. This sensitivity demonstrates the importance of reference assumptions. It does not establish which reference is correct.

If that evidence became available only after day 3, the alternative channel must be stored as a retrospective reconstruction, not used to claim that an earlier online decision had access to it.

**Evidence status:** all numbers are synthetic. This laboratory illustrates arithmetic and reference sensitivity only. It does not validate CORI or demonstrate actual collective overreaction.

## 9. From Clock Time to Event-Relative Spaces

Two response episodes may have different calendar dates, durations, and magnitudes while sharing a useful structural pattern. Event-relative alignment makes such comparison possible.

Candidate events include TRIGGER, ONSET, ACCELERATION, THRESHOLD-CROSSING, CASCADE, PEAK, DECAY, REBOUND, and STABILIZATION. An event label is a qualified interpretation, not a mandatory phase of every episode.

For an anchor event at time $t_a$, represent relative time as $\tau=t-t_a$. Adjacent differences $y_i-y_{i-1}$ capture local changes; anchor differences $y_i-y_a$ capture displacement from the selected event. These two representations serve different computational responsibilities and should not be collapsed.

The reference and observation may have different anchor times. Aligning their peaks can support shape retrieval but erase a meaningful delay. Preserve both absolute time and event-relative time, along with the anchor mapping and any permitted deformation.

This is a direct research connection to [MCPMA-2027](https://github.com/sizhet/Market-Curve-Pattern-Match-Algorithm-2027). [CORI-007](CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md) develops VIP event and anchor-relative encoding.

## 10. Multi-Perspective and Multi-Granularity Spaces

A single collective episode can be evaluated from several legitimate perspectives. A shop may observe excess demand, a supplier may observe replenishment pressure, a household may observe insufficient access, and a public authority may observe unequal distribution.

The same trajectory may also have different meanings at different granularities. A one-hour surge can be operationally severe while remaining modest in a monthly aggregate. A long-term adjustment can be beneficial even when it produces short-term disruption.

A proposed archive therefore retains a family of qualified residual trajectories

$$
\mathfrak R=\{(P_k,A_k,r_k,Q_k):k=1,\ldots,m\},
$$

where $Q_k$ records evidence quality, reference uncertainty, and alignment qualification. The collection need not form a single Euclidean vector. Where a common metric is justified, Euclidean differential indexing can be a low-cost first-stage retrieval mechanism; otherwise, separate perspective indexes and explicit mappings are preferable.

This architecture preserves disagreement as a research asset. It avoids turning a dominant reference into a universal definition of rationality. See [CORI-008](CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md).

## 11. From Response Residual to Subject-Centric Intelligence

A response residual is an upstream structural signal. It must not be confused with a subject's harm residual or the effect of an intervention.

| Residual | Question | Evidence requirement |
|---|---|---|
| Response residual | How does observation depart from reference? | Qualified alignment and reference provenance |
| Subject harm residual | What adverse consequence does the subject experience relative to its declared baseline? | Exposure, outcome, and subject criteria |
| Intervention residual | How much harm would a qualified action change? | Counterfactual evidence and uncertainty |

A shop may experience a demand surge as a revenue opportunity, while a household experiences it as loss of access. The shop may later experience replenishment failure. Harm and actionability can therefore change with subject, horizon, and context.

The system should not automatically recommend suppressing a collective response. It may instead identify a change in the link between the subject and the collective process: alternative sourcing, scheduling, communication, or exposure reduction. Object, Link, and Subject response spaces are developed in [CORI-012](CORI-012-Object-Link-and-Subject-Intervention.md).

Subject preservation is not a guarantee of zero loss or permission to externalize harm. Qualified actions must respect applicable authority, rights, safety, and resource constraints.

## 12. Proposed Computational Contract

A minimal episode record could be expressed as follows. This is illustrative YAML, not a finalized schema.

```yaml
episode_id: SYN-TOWN-001
status: synthetic_example
perspective:
  subject: local_shop
  object: daily_collective_demand
  goal: continuity_of_supply
  unit: units_per_day
  horizon: seven_daily_bins
reference:
  id: REF-001
  version: 1
  information_cutoff: day_0
  criteria: hypothetical_reserve_and_supply_policy
  channel: [[90,110], [110,150], [120,170], [110,160], [100,140], [90,120], [90,110]]
observation:
  values: [100,140,230,280,180,105,75]
  provenance: synthetic
alignment:
  status: qualified_for_illustration
  mapping: identity_daily_bins
residual:
  values: [0,0,60,120,40,0,-15]
  positive_sum_units: 220
  negative_magnitude_units: 15
qualification:
  overreaction_judgment: not_established
  causal_mechanism: unknown
  subject_harm: not_assessed
  intervention: not_qualified
```

The explicit negative qualifications are as important as the numerical fields. A downstream component must not silently promote a descriptive residual into an intervention recommendation.

The proposed interfaces will be refined in [SPEC-001](../specs/SPEC-001-Collective-Response-Episode.md) and [SPEC-002](../specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md).

## 13. Algorithmic Skeleton

```text
COMPARE_RESPONSE(episode, reference_family, perspective, as_of):
    observations = select_evidence(episode, as_of)
    candidates = construct_or_retrieve_references(
        reference_family, perspective, as_of)
    results = []
    for reference in candidates:
        alignment = qualify_alignment(reference, observations, perspective)
        if alignment is unqualified:
            record_rejection(reference, alignment.reasons)
            continue
        paired = apply_alignment(reference, observations, alignment)
        residual = compute_directional_residual(paired)
        diagnostics = assess_reference_coverage_and_counterevidence(paired)
        results.append(versioned_record(reference, alignment,
                        residual, diagnostics, evidence_provenance))
    if results is empty:
        return UNQUALIFIED_COMPARISON
    return preserve_perspective_specific_results(results)
```

For $m$ already aligned scalar reference channels and $n$ observations, the pointwise residual stage takes $O(mn)$ time. Reference construction, event alignment, evidence retrieval, and uncertainty propagation may dominate total cost; no end-to-end complexity advantage is claimed.

The first MVP can use a single fixed reference and identity alignment. Subsequent versions can introduce multiple reference builders, event-relative mappings, differential indexes, and reverse diagnostics. Method retrieval and intervention qualification remain separate downstream stages.

## 14. Validation Roadmap

The following hypotheses are proposed, not established results.

| ID | Hypothesis | Test and failure criterion |
|---|---|---|
| H005-01 | Qualified alignment reduces spurious residuals | Inject unit, population, and time mismatches; compare with naive subtraction. Failure: no reduction in false matches at comparable coverage. |
| H005-02 | Reference channels improve useful deviation detection over point references | Compare on labeled synthetic episodes and held-out domain episodes; control channel width. Failure: gains disappear under equal false-alarm rates. |
| H005-03 | Bidirectional diagnostics reveal reference defects | Inject omitted constraints and regime shifts; measure defect detection and false revision rates. Failure: diagnostics cannot distinguish defects from ordinary variation. |
| H005-04 | Event-relative alignment improves retrieval | Compare clock-time Euclidean, DTW, and event-anchor retrieval on held-out episodes. Failure: no gain in retrieval quality or computational cost. |
| H005-05 | Multi-perspective records preserve actionable distinctions | Compare against pooled scores using subject-specific outcome labels. Failure: additional perspectives do not improve relevant discrimination. |
| H005-06 | As-of-time versioning improves evaluation integrity | Compare retrospective and chronological evaluation with controlled leakage. Failure: implementation cannot reconstruct decision-time evidence. |

Use synthetic data for controlled structural tests, then independently documented historical episodes for external evaluation. Report precision, recall, coverage, calibration where applicable, latency, and sensitivity to reference construction. Avoid treating expert labels as unquestionable ground truth; report disagreement and adjudication rules. Split by episode and time rather than randomly mixing adjacent observations from the same event. Compare simple baselines before claiming a structural advantage.

## 15. Open Residuals and Research Relay

1. **Reference qualification:** How can multiple reference builders expose assumptions and uncertainty without requiring complete causal models?
2. **Endogenous reference evolution:** When collective behavior changes underlying conditions, how can reference revision distinguish new evidence from circular justification? See [CORI-020](CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md).
3. **Elegant dual-space encoding:** Which shared event and anchor representations preserve meaningful differences at low computational cost?
4. **Cross-perspective alignment:** How can pairwise mappings and Unaligned AND support cooperation without erasing legitimate disagreement?
5. **Uncertainty and missing evidence:** When should the system abstain rather than return a misleading residual?
6. **Differential archiving:** Which residual features support efficient localization while preserving boundary cases and provenance? See [CORI-013](CORI-013-Multi-Perspective-Differential-Archiving.md).
7. **Method inheritance:** Which additional conditions distinguish a similar episode from one that can safely inherit a response method?
8. **Growing reference intelligence:** Can independent Brain Units improve reference builders through counterexamples, shared evidence, and qualified method transfer while retaining independent perspectives?

These directions are deliberately open. CORI does not require one universal reference model, one metric, or one centralized response authority.

## 16. Research Connections and Conclusion

The proposed architecture draws on the SI research lines of [RIMTE-SI](https://github.com/sizhet/Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies), [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence), [Trajectory Channel Intelligence](https://github.com/sizhet/Trajectory-Channel-Intelligence), [MCPMA-2027](https://github.com/sizhet/Market-Curve-Pattern-Match-Algorithm-2027), and [Contextual Equality, Validation, and Intelligence](https://github.com/sizhet/Contextual-Equality-Validation-and-Intelligence). These are research lineage links, not independent empirical validation. External comparisons should include event studies, time-series forecasting, change-point detection, case-based reasoning, and causal inference; the repository's planned baseline review will develop those comparisons.

The essential contribution proposed here is a separation of responsibilities: construct a conditional reference, preserve observed evidence, qualify their alignment, compute directional residuals, challenge the reference, and pass qualified structural evidence to subject-centric response intelligence.

A collective response need not be understood completely before useful local intelligence can grow. But incomplete understanding must remain visible in every comparison and every downstream decision.

The objective is not to make society conform to a reference curve. It is to make the differences between reference and observation available for disciplined learning, selective response, and the preservation of subject capability and evolutionary freedom.

---

**Previous:** [CORI-004 — Mechanism-Incomplete Comparative Intelligence](CORI-004-Mechanism-Incomplete-Comparative-Intelligence.md)  
**Next:** [CORI-006 — Reference Response Channels and Residuals](CORI-006-Reference-Response-Channels-and-Residuals.md)  
**Repository:** [CORI README](../README.md)
