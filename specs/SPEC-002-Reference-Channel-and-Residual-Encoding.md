# SPEC-002 — Reference Channel and Residual Encoding

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 | **Date:** 2026-12-22  
**Status:** Proposed engineering specification; not an implemented or validated standard  
**Dependencies:** [SPEC-001](SPEC-001-Collective-Response-Episode.md), [CORI-005](../papers/CORI-005-Rational-and-Observed-Response-Spaces.md), [CORI-006](../papers/CORI-006-Reference-Response-Channels-and-Residuals.md)

## 1. Purpose and scope

A collective response episode may contain a price trajectory, a queue length, a demand surge, a network load, or another observable response. A large change alone does not establish overreaction. The system needs a qualified reference against which the change can be interpreted.

This specification defines a Reference Response Channel (RRC), its directional residual encoding, and the interfaces through which these objects participate in event extraction, differential archiving, localization and method learning. The initial implementation is deliberately small: a scalar observation, a bounded reference interval at each sample, explicit units and timestamps, and a reproducible residual calculation. Multivariate channels, probabilistic references and endogenous feedback are extensions, not prerequisites.

The key architectural principle is that a reference channel is an independently versioned intelligence object, not an unquestionable representation of rationality. Its errors and limitations are themselves potential learning resources.

![Reference response channels and residuals](../figures/Fig-005-Reference-Response-Channels-and-Residuals.png)

## 2. Normative conventions and responsibilities

MUST denotes a requirement for the proposed MVP conformance profile; SHOULD denotes a recommended practice; MAY denotes an optional extension. These terms do not imply that a deployed implementation already exists.

| Component | Responsibility |
|---|---|
| Observation provider | Supply measured values, units, event times and availability times |
| Reference builder | Construct and version a conditional reference channel |
| Alignment adapter | Establish compatible perspective, units, granularity and time grid |
| Residual encoder | Calculate signed residuals and preserve missingness |
| Descriptor extractor | Produce qualified trajectory summaries |
| Archive adapter | Register immutable representations and provenance |
| Verification unit | Evaluate reference quality and downstream method utility |

A reference builder MUST NOT silently redefine observations. A residual encoder MUST NOT interpret a deviation as proof of irrationality, harm or causal effect. A response method MUST undergo separate qualification.

## 3. Reference channel contract

For perspective P, granularity G, context C and information snapshot E available at decision time d, define a reference channel:

`B(t | P,G,C,E,d) = [L(t), U(t)]`.

The interval represents the range accepted by a declared reference construction method. Its semantics MUST be identified: for example, engineering tolerance, scenario envelope, empirical prediction interval, or normative policy band. These meanings are not interchangeable. A nominal 90% prediction interval does not establish 90% rationality or 90% safety.

Each channel MUST have a stable identity, immutable version, builder identifier and version, perspective identifier, granularity, quantity, unit, interval semantics, evidence snapshot reference, construction time, decision cutoff, and ordered sample records. Bounds MUST be finite and satisfy L <= U wherever a channel is defined. A center estimate MAY be stored, but if declared as an interval center it MUST lie within the bounds. Missing bounds MUST be explicitly represented and MUST NOT be replaced by zero.

The builder SHOULD record assumptions, calibration domain, uncertainty sources, validity horizon and known failure boundaries. A channel generated after an episode may support retrospective research, but MUST NOT be presented as a channel available before that episode.

## 4. Alignment and qualification

The observation and reference MUST describe compatible quantities and units, with a declared perspective and granularity. Timestamp matching is exact in the MVP. An adapter MAY perform interpolation, resampling or unit conversion in a later profile, provided the transformation and its information availability are recorded. Interpolation using a future observation is not permitted in an as-of-time decision representation.

Alignment produces one of `qualified`, `partial`, `deferred`, or `rejected`. Partial alignment includes explicit valid coverage. A missing observation or reference sample produces an unknown residual, not an in-band classification. An incompatible quantity or an unresolved critical perspective mapping MUST prevent qualified comparison.

Different perspectives can produce different valid channels for the same episode. They SHOULD share episode identity without sharing a forced numerical scale. Pairwise alignment is local and purpose-specific; it is not a declaration that two complete intelligence spaces are equivalent.

## 5. Directional residual encoding

For an aligned observed value y(t), define:

```
r(t) = y(t) - U(t)   if y(t) > U(t)
       0             if L(t) <= y(t) <= U(t)
       y(t) - L(t)   if y(t) < L(t)
```

Positive residuals indicate excursions above the reference; negative residuals indicate excursions below it. Define `r_plus = max(r,0)` and `r_minus = max(-r,0)`. Both magnitudes are nonnegative. The sign MUST be retained in the primary representation.

The encoder MUST preserve the original observation and bounds or immutable references to them. A zero residual means only that the observation lies inside the declared band. It does not imply that the subject is safe or that the reference is correct. A signed residual is not a probability of overreaction.

A normalized residual MAY be calculated as `r / s`, where s is a declared positive scale available at decision time. The scale can be a historical robust dispersion estimate or a domain tolerance. Zero, missing or unqualified scales MUST yield an unavailable normalized value. Raw residuals MUST remain accessible. Normalization MUST NOT silently erase amplitude information relevant to response qualification.

## 6. Trajectory descriptors and time semantics

The initial descriptor set contains positive peak, negative peak magnitude, positive area, negative area, excursion duration, valid coverage and observed direction transitions. The negative peak is reported as a magnitude; the signed minimum is a separate optional field.

For the MVP, use left-hold integration over consecutive sample intervals with valid endpoints and an explicitly declared maximum gap. An interval is assigned the residual at its left endpoint. Area has units of quantity multiplied by time; duration has units of time. A final sample has no duration unless a separate observation horizon is declared. Missing endpoints and gaps larger than the configured maximum contribute neither area nor valid duration. They reduce coverage instead.

This convention is a discrete approximation, not a claim about continuous crossing times. Linear interpolation or exact crossing integration MAY be introduced as separately versioned methods. Descriptor comparisons MUST use compatible integration conventions. Positive and negative areas MUST NOT be collapsed into a signed net area alone, because cancellation can conceal large excursions.

VIP event extraction and anchor-relative encoding consume the signed sequence and descriptor provenance. Their detailed contract belongs to [SPEC-003](SPEC-003-VIP-Event-and-Anchor-Representation.md).

## 7. Example interchange record

The following JSON is illustrative. IDs refer to hypothetical objects, not existing datasets. The field names are proposed for this interface and can be mapped into the episode envelope in SPEC-001.

```json
{
  "episode_id": "CORI-DEMO-002",
  "perspective_id": "supply-demand-volume",
  "granularity": "hourly",
  "quantity": "orders_per_hour",
  "unit": "orders/hour",
  "decision_cutoff": "2026-12-22T06:00:00Z",
  "evidence_snapshot_id": "ES-DEMO-002",
  "reference": {
    "channel_id": "RRC-DEMO-002",
    "version": 1,
    "builder_id": "fixed-tolerance-demo",
    "builder_version": "0.1.0",
    "semantics": "engineering_tolerance",
    "constructed_at": "2026-12-22T00:00:00Z",
    "valid_until": "2026-12-22T06:00:00Z"
  },
  "encoding": {
    "version": "0.1.0",
    "integration": "left_hold_valid_endpoints",
    "max_gap_hours": 1,
    "normalization_scale": 10,
    "scale_source": "declared_demo_tolerance"
  },
  "samples": [
    {"hour": 0, "y": 100, "lower": 90, "upper": 110, "r": 0},
    {"hour": 1, "y": 125, "lower": 90, "upper": 110, "r": 15},
    {"hour": 2, "y": 140, "lower": 90, "upper": 110, "r": 30},
    {"hour": 3, "y": 105, "lower": 90, "upper": 110, "r": 0},
    {"hour": 4, "y": 80, "lower": 90, "upper": 110, "r": -10},
    {"hour": 5, "y": null, "lower": 90, "upper": 110, "r": null},
    {"hour": 6, "y": 100, "lower": 90, "upper": 110, "r": 0}
  ],
  "time_origin": "2026-12-22T00:00:00Z",
  "validation_status": "illustrative"
}
```

For brevity, sample availability timestamps are omitted from this teaching record. A conforming operational record MUST carry them directly or through its evidence snapshot. All values in this example are synthetic. The channel is assumed fixed before the observations, while the completed residual record is available only at the stated cutoff.

## 8. Reference implementation of the numerical kernel

The following Python code implements the scalar numerical kernel, not the complete evidence, alignment or storage layer. Time is expressed in hours. Nonfinite values and reversed bounds are rejected. Missing values are represented by `None`.

```python
import math


def residual(y, lo, hi):
    for v in (y, lo, hi):
        if v is not None and not math.isfinite(v):
            raise ValueError("nonfinite sample")
    if lo is not None and hi is not None and lo > hi:
        raise ValueError("reversed bounds")
    if any(v is None for v in (y, lo, hi)):
        return None
    return y - hi if y > hi else y - lo if y < lo else 0.0


def describe(times, rs, max_gap=1.0):
    if len(times) != len(rs) or not times:
        raise ValueError("invalid sequence lengths")
    if not math.isfinite(max_gap) or max_gap <= 0:
        raise ValueError("invalid gap limit")
    if any(not math.isfinite(t) for t in times):
        raise ValueError("nonfinite time")
    if any(r is not None and not math.isfinite(r) for r in rs):
        raise ValueError("nonfinite residual")
    if any(b <= a for a, b in zip(times, times[1:])):
        raise ValueError("timestamps must increase")
    valid = [r for r in rs if r is not None]
    pa = na = pd = nd = covered = 0.0
    transitions = 0
    for i, (a, b) in enumerate(zip(times, times[1:])):
        dt = b - a
        r, nxt = rs[i], rs[i+1]
        if r is None or nxt is None or dt > max_gap:
            continue
        covered += dt
        pa += max(r, 0) * dt
        na += max(-r, 0) * dt
        pd += dt if r > 0 else 0
        nd += dt if r < 0 else 0
        transitions += int((r > 0 and nxt < 0) or
                           (r < 0 and nxt > 0))
    horizon = times[-1] - times[0]
    return dict(positive_peak=max([0]+valid) if valid else None,
                negative_peak=max([0]+[-r for r in valid]) if valid else None,
                positive_area=pa if covered else None,
                negative_area=na if covered else None,
                positive_duration=pd if covered else None,
                negative_duration=nd if covered else None,
                coverage=covered/horizon if horizon else None,
                direct_sign_transitions=transitions if covered else None)

ys = [100, 125, 140, 105, 80, None, 100]
rs = [residual(y, 90, 110) for y in ys]
assert rs == [0, 15, 30, 0, -10, None, 0]
d = describe(list(range(7)), rs)
assert d["positive_peak"] == 30
assert d["negative_peak"] == 10
assert d["positive_area"] == 45
assert d["negative_area"] == 0
assert d["positive_duration"] == 2
assert d["coverage"] == 4/6
assert residual(90, 90, 110) == 0
assert residual(None, 90, 110) is None
```

The negative peak is observed, but negative area is zero over the covered intervals because the next sample after the negative excursion is missing. This does not establish zero negative exposure over the entire episode. The coverage field and the missing interval MUST accompany the descriptor. The direct sign transition counter deliberately excludes transitions mediated by zero or missing samples; richer event transitions belong to SPEC-003.

## 9. Proposed service interfaces

| Operation | Inputs | Outputs |
|---|---|---|
| build_reference | episode, perspective, snapshot, builder config | immutable channel version or qualification failure |
| qualify_alignment | observation series, channel, cutoff | alignment report and valid sample mask |
| encode_residual | qualified alignment, encoding config | signed sequence and provenance |
| describe_trajectory | residual sequence, integration config | descriptors, coverage, warnings |
| compare_reference_versions | two channels, qualified common grid | bound and center differences, version provenance |
| register_representation | episode ID, channel version, encoding | archive reference or validation error |

Operations SHOULD be deterministic for identical immutable inputs and configuration, except where a stochastic builder explicitly records its seed and model version. Failed operations MUST return a reason code rather than silently producing a plausible default. Suggested codes include `UNIT_MISMATCH`, `PERSPECTIVE_UNQUALIFIED`, `FUTURE_EVIDENCE`, `INVALID_BOUNDS`, `INSUFFICIENT_COVERAGE`, `REFERENCE_EXPIRED`, and `NORMALIZATION_UNAVAILABLE`.

## 10. Versioning and two directions of residual intelligence

A revised channel MUST receive a new immutable version. Historical encodings MUST retain their original reference version. Re-encoding produces a new representation linked to the same episode, not an overwrite. This makes historical decisions reproducible even when later evidence improves the reference.

Two learning directions are distinguished. The first uses response residuals to improve observation, localization and response methods. The second uses calibration errors, systematic reference failures and qualified contradictory evidence to improve the reference builder. Neither direction automatically validates the other.

For two aligned reference versions, store the differences in lower and upper bounds separately. A change in the reference may result from new external information, model revision, changing context, or feedback from collective behavior. A version difference alone cannot identify the causal contribution of feedback. Endogenous Reference Residual (ERR) estimation requires a declared counterfactual or other qualified causal design, as discussed in [CORI-020](../papers/CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md).

## 11. Subject-centered and multi-perspective boundaries

Response residual, subject harm residual and intervention residual MUST remain separate types. A large positive response residual may be harmless or beneficial to a particular subject. Harm depends on exposure, constraints and the Object–Link–Subject interaction. An intervention effect requires a qualified comparison against a baseline, not simply a before-and-after reduction in response residual.

Each professional Brain Unit MAY maintain its own reference builder and archive. Cross-unit exchange SHOULD include channel semantics, units, granularity, version, evidence cutoff and uncertainty. The caller is responsible for qualifying perspective translation. Incompatible views MAY be retained as separate evidence and combined through qualified logical conditions rather than averaged into a misleading universal score.

## 12. MVP acceptance tests

| ID | Test | Expected result |
|---|---|---|
| T01 | Observation above upper bound | Positive residual |
| T02 | Observation below lower bound | Negative residual |
| T03 | Observation exactly on either bound | Zero residual |
| T04 | Missing observation or bound | Unknown residual |
| T05 | Reversed or nonfinite bounds | Rejection |
| T06 | Incompatible units without adapter | Alignment rejected |
| T07 | Evidence available after cutoff | As-of-time qualification rejected |
| T08 | Missing endpoint or excessive gap | Interval excluded; coverage reduced |
| T09 | Zero normalization scale | Normalized value unavailable |
| T10 | Reference revision | New version; original encoding retained |
| T11 | Different interval semantics | No unqualified cross-channel comparison |
| T12 | Response residual falls after action | No automatic causal or harm-reduction claim |
| T13 | Duplicate or unordered timestamps | Numerical kernel rejects input |
| T14 | Entire sequence missing | Peaks and integrated descriptors unavailable |

T01–T05, T08, T13 and T14 are numerical-kernel tests; the remaining tests require integration components. The table is a proposed acceptance plan, not a report of completed system validation.

## 13. Validation roadmap and computational economics

Start with fixed synthetic channels and known excursions. Compare descriptor outputs against hand calculations, then test missingness, irregular sampling, and alternative integration conventions. Next evaluate channel calibration on chronological holdouts using coverage and width jointly; a wider channel can trivially reduce residuals without improving reference intelligence. For nonprobabilistic channels, use domain-specific qualification criteria instead of nominal coverage calibration.

Compare the channel representation against a single reference curve and raw trajectory baselines on downstream event retrieval and method qualification. Record false exclusions, retrieval recall, latency, memory and offline construction cost. The scalar kernel is linear in the number of aligned samples; reference construction, sorting, mapping and indexing costs are separate. No end-to-end efficiency advantage is asserted before measurement.

## 14. Open research and engineering relay

1. **P0 — Reference semantics:** develop qualified builders for distinct tolerance, prediction and scenario channels.
2. **P0 — Uncertainty:** propagate observation and reference uncertainty without confusing unknown with zero.
3. **P0 — Event encoding:** discover which residual descriptors improve VIP extraction and anchor-relative localization.
4. **P0 — Reference evolution:** distinguish model revision, exogenous change and endogenous feedback.
5. **P1 — Multi-granularity:** investigate aggregation loss and cross-scale residual qualification.
6. **P1 — Secondary structures:** compensate archive boundaries using SISL-inspired structures with measured maintenance costs.
7. **P1 — Collective reference intelligence:** compare independent builders and preserve qualified disagreements.
8. **P1 — GERML transfer:** test whether the numerical interface can be reused across domains without erasing domain semantics.

## 15. Integration and conclusion

The channel and residual encoding form a small, independently testable bridge between the episode object and the growing method intelligence pipeline. The interface deliberately preserves evidence, uncertainty, perspective and version identity. Its purpose is not to impose a universal definition of rational response, but to make conditional comparisons reproducible and available for further learning.

**A reference channel must be as open to qualification and improvement as the response methods that depend on it.**

Related specifications: [SPEC-001](SPEC-001-Collective-Response-Episode.md) · [SPEC-003](SPEC-003-VIP-Event-and-Anchor-Representation.md) · [SPEC-004](SPEC-004-Subject-Inertia-and-Harm-Profile.md) · [SPEC-005](SPEC-005-Differential-Archive-and-Localization-Interface.md) · [SPEC-007](SPEC-007-Intervention-and-Outcome-Verification.md).

Related research: [CORI-008](../papers/CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md) · [CORI-016](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md) · [EXT-001](../extensions/EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution.md) · [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md).

Some linked assets are planned repository components and may not yet exist at the time of drafting.
