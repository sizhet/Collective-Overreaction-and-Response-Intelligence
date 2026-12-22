# CORI-007 — Event Sequence and Anchor-Relative Encoding

**DBM-SI Research Series No. 119 · Collective Overreaction and Response Intelligence (CORI)**  
**Version:** v0.1.0 · December 22, 2026  
**Status:** Research proposal and illustrative algorithm specification; empirical validation pending.

![Event sequence and anchor-relative encoding](../figures/Fig-006-Event-Sequence-and-Anchor-Relative-Encoding.png)

## Abstract

Collective responses unfold through events rather than through isolated observations. A shortage rumor, a market announcement, or a disruption of an organizational process may initiate acceleration, threshold crossings, saturation, recovery, and renewed disturbances. Raw trajectories preserve numerical detail but do not necessarily provide an economical language for retrieving comparable historical episodes. This paper proposes a three-part representation: a sequence of Very Important Point (VIP) events, adjacent-event deltas, and triggering-anchor-relative measures. The representation inherits the separation of event-sequence search, anchor-based framing, and fine matching proposed in MCPMA-2027, while adapting the encoded object to collective response and reference-channel residuals. It preserves uncertainty, observation time, provenance, and subject-specific consequences without requiring a complete causal explanation. The resulting representation is intended to support differential archiving, multi-phase localization, conditional method inheritance, and cross-domain method learning. Its computational and predictive advantages remain testable hypotheses.

**Keywords:** VIP events, event language, adjacent delta, triggering anchor, reference response channel, differential tree, collective inertia, method learning, Structural Intelligence.

## 1. A simple story: two shortages

Imagine two towns responding to reports of a possible shortage. In the first town, purchases rise rapidly, reach a peak, and return to normal after a credible supply update. In the second, purchases also rise and fall, but a second rumor interrupts recovery. The absolute purchase volumes differ because the towns differ in population.

A raw point-by-point comparison may emphasize population size or sampling frequency. A normalized curve comparison may reveal similar shapes but conceal the second rumor. A list of event names may identify the interruption but fail to describe its magnitude.

A useful historical archive needs all three kinds of information:

- What happened, and in what order?
- How did the response change between important events?
- How far did the response travel relative to the initiating event?

These questions motivate three complementary encodings. The objective is not to replace raw observations but to make them navigable. Every compressed representation must retain a path back to the underlying evidence.

## 2. From dual response spaces to an event language

[CORI-005](CORI-005-Rational-and-Observed-Response-Spaces.md) distinguishes rational reference and observed response spaces. [CORI-006](CORI-006-Reference-Response-Channels-and-Residuals.md) proposes a reference response channel rather than a uniquely correct reference curve.

For a qualified perspective and compatible units, let the observed response be `y(t)` and the reference channel be `[L(t), U(t)]`. Define the signed exterior residual:

```text
r(t) = y(t) - U(t),  if y(t) > U(t)
       0,            if L(t) <= y(t) <= U(t)
       y(t) - L(t),  if y(t) < L(t)
```

The residual is evidence of departure from a specified reference, not proof of irrationality or harm. A zero exterior residual does not imply identical trajectories: information inside the channel has deliberately been suppressed by this projection.

We therefore preserve separate observed, reference, and residual streams. A VIP event may originate in any stream, or in external evidence such as an announcement. The stream identity is part of the event type. A peak in observed demand need not coincide with a peak in residual demand if the reference is changing.

## 3. VIP events as structural words

A Very Important Point (VIP) is a selected point or bounded interval that carries structural information relevant to a perspective and task. VIP importance is conditional: a small change may be important for a fragile subject, while a large but expected change may be unimportant for another.

The following vocabulary is an initial, extensible proposal.

| Event word | Operational interpretation |
|---|---|
| TRIGGER | External or internal event nominated as an initiating anchor |
| ONSET | First qualified departure or change of regime |
| ACCELERATION | Qualified increase in the rate of response |
| THRESHOLD-CROSSING | Crossing a declared boundary |
| CASCADE | Evidence-supported propagation across multiple participants or nodes |
| PEAK | Qualified local maximum in the selected stream |
| SATURATION | Evidence of a limiting or plateau regime |
| DECAY | Qualified reduction of response magnitude |
| REBOUND | Renewed movement following partial recovery |
| REVERSAL | Qualified change in directional regime |
| RE-ANCHOR | A newly nominated reference event or regime anchor |
| STABILIZATION | Sustained residence in a declared stable region |

A cascade cannot be inferred from a steep aggregate curve alone. It requires propagation evidence. Likewise, a trigger label identifies a nominated event, not an established causal mechanism. Event definitions must include detection rules, units, confidence, and evidence requirements.

The vocabulary should remain open to domain-specific words. Supply-chain applications may add DELIVERY-FAILURE or CAPACITY-RESTORATION; financial applications may add POLICY-ANNOUNCEMENT or LIQUIDITY-STRESS. A shared parent type may enable transfer without erasing domain semantics.

## 4. Event records and observation discipline

An event record should distinguish occurrence time from detection time. A peak recognized after a subsequent decline cannot be treated as a confirmed peak at the earlier instant in a historical simulation.

```yaml
id: e-004
word: PEAK
stream: residual
perspective: aggregate-demand
occurrence_time: 4
available_time: 5
value: 30
unit: units-per-day
confidence: illustrative
status: confirmed
extractor_version: vip-demo-v1
reference_version: rrc-demo-v1
evidence_refs: [synthetic-observation-004]
```

Candidate, confirmed, revised, and rejected events should be distinguishable. An uncertain event may have an occurrence interval rather than a single timestamp. Missing values remain missing; they must not be encoded as zero.

An as-of-time query includes only evidence and event versions available at its cutoff. Retrospective annotations can enrich an archive but must remain separate from online features.

## 5. First representation: event sequence

Let an episode have an ordered event sequence `E = (e0, e1, ..., en)`. Its coarse language representation might be:

```text
TRIGGER → ONSET → PEAK → DECAY → STABILIZATION
```

Another episode may contain:

```text
TRIGGER → ONSET → PEAK → DECAY → REBOUND → PEAK → STABILIZATION
```

The sequences share a prefix but differ in their recovery structure. A differential tree can preserve the shared prefix and branch at the distinguishing event. Other perspectives may organize the same episodes by propagation, duration, or subject exposure rather than by prefix.

A search language should support exact words, compatible parent types, optional events, bounded gaps, and partial prefixes. Simultaneous events require a tie policy or a partial-order representation rather than an invented causal order.

Dynamic fillers, inherited conceptually from MCPMA-2027, allow nonessential intervening events within explicit limits. They must not silently skip a safety-critical threshold or a regime-changing trigger. Filler permissions are part of the query contract.

## 6. Second representation: adjacent-event deltas

For each consecutive pair of VIP events in a selected numerical stream, define:

```text
Delta_t[i] = t[i] - t[i-1]
Delta_x[i] = x[i] - x[i-1]
Slope[i]   = Delta_x[i] / Delta_t[i], if Delta_t[i] > 0
```

The adjacent delta describes a local transition: acceleration, decline, recovery, or renewed disturbance. It is useful for distinguishing episodes with identical event words but different transition intensities.

A normalized delta can be formed as `Delta_x[i] / s_x`, where `s_x` is a positive, explicitly qualified scale, such as a pre-trigger baseline or a historical variability estimate. The scale must be available at the query cutoff. Zero or unreliable scales produce an unavailable normalized feature rather than an arbitrary extreme value.

Adjacent deltas can be extended to vectors for multiple aligned variables. The component units and missingness masks must remain explicit. An aggregate score requires justified scaling and weighting.

## 7. Third representation: triggering-anchor-relative measures

Adjacent deltas describe local changes, but they do not directly describe the position of an event relative to the episode origin. For a nominated anchor `a`, define:

```text
Tau[i] = t[i] - t[a]
A[i]   = x[i] - x[a]
```

The normalized coordinates are `Tau[i]/s_t` and `A[i]/s_x` for positive qualified scales. Anchor-relative coordinates make it possible to compare episodes with different starting levels while preserving the magnitude and timing of their departure.

An anchor may be a known announcement, an observed onset, a threshold crossing, or a candidate regime change. These are not interchangeable. Anchor type, evidence, availability time, and confidence must accompany the coordinates.

When several anchors are plausible, maintain separate candidate frames. Do not choose an anchor using future outcomes in an online evaluation. A new disturbance may justify a secondary anchor, but the original frame should remain accessible so that cumulative displacement is not lost.

### 7.1 Complementarity rather than redundancy

With exact values, one fixed anchor, and a complete ordered sequence, adjacent deltas and anchor-relative displacements are algebraically related. Their value is not that they create independent information. Their value is that they expose different computational perspectives for indexing, local transition comparison, and global framing.

For consecutive events, `A[i] - A[i-1] = Delta_x[i]`. This identity is also a useful integrity check. Independent quantization or missing observations can break exact equality; such discrepancies should be recorded rather than hidden.

## 8. Worked synthetic example

Consider an aggregate demand response with a constant reference channel `[95, 105]` units per day. The following VIP observations are synthetic. Assume the trigger is nominated at day zero and the displayed event labels are retrospective annotations.

| Day | Event | Observed y | Residual r | Adjacent delta r | Anchor delta r |
|---:|---|---:|---:|---:|---:|
| 0 | TRIGGER | 100 | 0 | — | 0 |
| 1 | ONSET | 115 | 10 | 10 | 10 |
| 3 | PEAK | 135 | 30 | 20 | 30 |
| 5 | DECAY | 120 | 15 | -15 | 15 |
| 7 | REBOUND | 125 | 20 | 5 | 20 |
| 10 | STABILIZATION | 103 | 0 | -20 | 0 |

The adjacent durations are 1, 2, 2, 2, and 3 days. The corresponding residual slopes are 10, 10, -7.5, 2.5, and approximately -6.67 units per day per day.

The peak exterior residual is 30 units per day. Under piecewise-linear interpolation of the residual samples, the positive residual area is 155 units. This is an illustrative integration convention, not a measured quantity between samples. If the original observed trajectory is interpolated before applying the reference channel, the area may differ near crossings.

The sequence reveals a rebound after decay. Adjacent deltas quantify its local increase of five units per day; the anchor-relative frame shows that the rebound remains below the earlier peak. The final zero residual means only that the observation is inside the reference channel. A stabilization event additionally requires the declared persistence criterion, which cannot be established by this final sample alone. In a real archive it would remain a candidate until subsequent evidence arrived.

This example demonstrates representation, not predictive performance.

## 9. A multidimensional event-residual representation

The initial MVP can use the event sequence, adjacent deltas, and anchor geometry. The extended representation may be organized as:

```text
R = <E, A, G, T, D, P, C, U>
```

| Component | Responsibility |
|---|---|
| E | Event words, order, and event evidence |
| A | Anchor identities and relative coordinates |
| G | Local transition geometry, including adjacent deltas |
| T | Durations, temporal resolution, and observation cutoffs |
| D | Distribution across participants or subgroups |
| P | Propagation evidence and topology |
| C | Context, subject, perspective, and reference version |
| U | Uncertainty, missingness, and qualification status |

These components are not necessarily independent or Euclidean. A typed representation is preferable to forcing every feature into a single vector. A Euclidean projection may be used for economical candidate retrieval when its distortion and coverage are evaluated.

## 10. Multi-phase localization

The proposed transfer from MCPMA-2027 preserves three separable computational responsibilities.

### Phase 1 — Event Sequence Search

Retrieve candidates using event words, compatible types, partial sequences, and permitted dynamic fillers. Adjacent deltas may supply coarse transition constraints. The purpose is economical candidate reduction, not final similarity judgment.

### Phase 2 — Triggering-Anchor Framing

Compare compatible anchor frames and coarse geometry. A Half-Magnitude-style filter may be tested as an optional coarse bound: for a positive query peak magnitude M, candidates with comparable normalized peak magnitude below M/2 can be deprioritized or excluded only when the query contract permits it. This is a proposed adaptation, not a claim that the original MCPMA filter has identical semantics. Hard pruning requires a justified bound or measured recall loss; otherwise retain a fallback search.

### Phase 3 — Fine Matching

Establish qualified VIP correspondences and compare local transitions, anchor-relative geometry, durations, reference uncertainty, and context. A scoring tree may preserve separate evidence dimensions instead of forcing a universal similarity score. Unaligned perspectives remain explicitly unaligned.

CORI-014 develops the relationship between two-phase structural localization and Mountain-Echo. The three computational stages here can be grouped into coarse candidate localization (phases 1–2) and fine qualification (phase 3); the grouping is an interface choice, not a contradiction.

## 11. Differential archiving and Two-Ways CCC

A differential archive may organize shared event prefixes, shared anchor geometry, or common transition patterns into reusable nodes. Distinguishing evidence becomes a branch rather than requiring duplication of every episode.

For example, a recovery branch may distinguish uninterrupted decay from rebound after decay. A separate subject-centric tree may distinguish episodes that are harmless from episodes that threaten a subject's operating capacity. The same episode can participate in both trees through a stable identity.

Two-Ways CCC (Common Concept Core) provides a proposed qualification perspective: identify shared evidence that supports comparison and distinguishing evidence that limits it. A shared event sequence is not sufficient if reference construction, subject exposure, or causal conditions differ materially.

Boundary effects are also important. Quantized duration or magnitude bins can separate nearby episodes. SISL-style secondary structures and neighboring-cell retrieval may be evaluated to compensate for this distortion. Candidate recall must be measured against a suitable exhaustive baseline.

## 12. From pattern retrieval to response method inheritance

The retrieved episode is an evidence source, not an instruction to repeat its historical response. A response method must carry its own qualification conditions, resource constraints, authority requirements, outcome evidence, and failure boundaries.

A method that reduced losses during a temporary supply disruption may be unsuitable when the disruption reflects a permanent capacity change. Even identical VIP sequences do not establish identical mechanisms.

The proposed learning loop separates method generation, execution, and verification, following MET (Method Evolution and Transfer). MTE (Minimal Threshold Evolution) is a distinct concept concerning selection and evolution under thresholds; it is not an abbreviation for method transfer.

Subject harm and intervention effects are separate from the response residual. In particular, an intervention effect requires a defensible counterfactual comparison. Before-and-after event geometry alone does not establish causality.

## 13. Minimal implementation sketch

```python
def encode_events(events, anchor_id, cutoff, scale_x):
    # Input events are already extracted and version-qualified.
    visible = [e for e in events if e['available_time'] <= cutoff]
    visible.sort(key=lambda e: (e['time'], e['id']))
    anchor = next((e for e in visible if e['id'] == anchor_id), None)
    if anchor is None:
        return {'status': 'anchor_unavailable'}
    if any(e['stream'] != anchor['stream'] for e in visible):
        return {'status': 'incompatible_streams'}
    rows = []
    previous = None
    for e in visible:
        x, t = e['value'], e['time']
        dx = None if previous is None else x - previous['value']
        dt = None if previous is None else t - previous['time']
        ax = x - anchor['value']
        rows.append(dict(id=e['id'], word=e['word'],
                         adjacent_delta=dx, adjacent_duration=dt,
                         slope=dx/dt if dt is not None and dt > 0 else None,
                         anchor_delta=ax, anchor_duration=t-anchor['time'],
                         normalized_anchor=ax/scale_x if scale_x > 0 else None))
        previous = e
    return {'status': 'encoded', 'anchor': anchor_id, 'rows': rows}
```

This sketch assumes finite scalar values, one version per event identity, compatible units, a qualified positive scale or zero indicating unavailable normalization, and a single numerical stream. Production implementations must validate these assumptions, handle missingness, preserve provenance, and represent simultaneous events without treating tie order as causal. Event extraction itself is deliberately outside this function.

A minimal archive contract should include episode identity, perspective, granularity, event extractor version, reference version, anchor candidates, encoded features, evidence pointers, and as-of-time cutoff. See the planned [VIP Event and Anchor Representation specification](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md).

## 14. Generalized Event-Residual Method Learning (GERML)

The same skeleton may support market curve patterns, collective response episodes, supply-chain disturbances, and organizational process trajectories:

```text
Object adapter → Event extraction → Reference/residual construction
→ Anchor framing → Differential archive → Localization
→ Method qualification → Execution/observation → Verification → Growth
```

The reusable interfaces should not require identical domain semantics. An object plugin defines its event vocabulary, anchor policy, reference construction, subject constraints, and outcome evaluator. Some domains do not need a reference channel; the contract should permit an explicitly absent reference rather than fabricate one.

CORI adds particular responsibilities for uncertain references, subject harm, endogenous feedback, and intervention qualification. The shared skeleton is a proposed transfer hypothesis, to be developed in [CORI-016](CORI-016-Generalized-Event-Residual-Method-Learning.md) and the companion GERML Relay Piece in MCPMA-2027.

## 15. Testable hypotheses and validation design

| ID | Hypothesis | Proposed test |
|---|---|---|
| ERE-H01 | Event words reduce search cost while retaining relevant candidates | Compare indexed retrieval with exhaustive retrieval at matched recall |
| ERE-H02 | Adjacent deltas distinguish meaningful local transitions | Ablate adjacent features on episodes with similar event sequences |
| ERE-H03 | Anchor frames improve cross-scale episode comparison | Compare qualified anchor normalization against unaligned and baseline-normalized trajectories |
| ERE-H04 | Combined representations improve retrieval qualification | Compare event-only, geometry-only, and combined encodings |
| ERE-H05 | Uncertainty-aware multi-anchor search improves robustness | Perturb anchors, reference channels, and observation noise; measure recall and cost |
| ERE-H06 | Typed interfaces permit useful cross-domain method transfer | Implement two plugins and measure shared code, adaptation effort, and qualified outcome performance |

Baselines should include Euclidean distance on compatible sampled trajectories, dynamic time warping (DTW), event edit distance, and nearest-neighbor retrieval. Compare computational cost, candidate recall, ranking quality, compression distortion, and downstream method qualification separately.

Use synthetic episodes with known perturbations first, then point-in-time historical data. Split by episode and time to avoid overlapping-window leakage. Freeze extractor thresholds and normalization rules before held-out evaluation. Report failures, ambiguous anchors, and the costs of maintaining secondary indexes. No empirical result is claimed in this paper.

## 16. Open residuals and research relay

1. **Growing VIP language:** Can new event words emerge from recurring unexplained residual structures while preserving stable type identities and backward compatibility?
2. **Anchor discovery:** How can competing anchors be nominated, compared, and revised without retrospective leakage?
3. **Reference co-evolution:** How should archived residual encodings be updated when a reference channel changes, while retaining historical as-of-time versions?
4. **Multi-granularity event correspondence:** How can a sequence of fine events correspond to a single coarse event without erasing relevant local evidence?
5. **Economical geometric filtering:** Which bounds permit safe pruning, and when must approximate filters be compensated by secondary search?
6. **Multi-stream event organization:** How should partially ordered events, propagation evidence, and asynchronous observations be represented?
7. **Subject-centric event importance:** Can harm onset, intervention windows, and exposure transitions become a separate learnable VIP perspective?
8. **Method-oriented encoding growth:** Can verification failures identify missing event distinctions and drive the evolution of the encoding itself?

The last direction is especially important. A representation should not grow merely because more features can be added. It should grow when evidence shows that a missing distinction limits localization, method qualification, or response performance. Controlled changes, versioned evaluation, and rollback make this a method-learning problem in its own right.

## 17. Conclusion

Event sequence, adjacent-event delta, and triggering-anchor-relative encoding offer three complementary views of collective response. They provide a proposed bridge between continuous observations and searchable structural experience, while preserving the distinction between observed behavior, reference deviation, subject harm, and causal intervention effects.

The aim is not a universal event vocabulary or a single optimal distance. It is an open computational language through which specialized intelligence can archive experience, discover relevant differences, qualify inherited methods, and improve its own representation over time.

## Related research and repository navigation

- [CORI-005 — Rational and Observed Response Spaces](CORI-005-Rational-and-Observed-Response-Spaces.md)
- [CORI-006 — Reference Response Channels and Residuals](CORI-006-Reference-Response-Channels-and-Residuals.md)
- [CORI-008 — Multi-Perspective and Multi-Granularity Response Measures](CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md)
- [CORI-013 — Multi-Perspective Differential Archiving](CORI-013-Multi-Perspective-Differential-Archiving.md)
- [MCPMA-2027](https://github.com/sizhet/Market-Curve-Pattern-Match-Algorithm-2027) — event sequence search, anchor framing, and fine matching.
- [Trajectory Channel Intelligence](https://github.com/sizhet/Trajectory-Channel-Intelligence) — trajectory and channel perspectives.
- [Secondary Intelligence Structure Library](https://github.com/sizhet/Secondary-Intelligence-Structure-Library) — secondary structure compensation.
- [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer) — separable method-learning responsibilities.

Relative links to planned CORI assets become active as those assets are generated. The SI repository links identify conceptual dependencies, not independent empirical validation.
