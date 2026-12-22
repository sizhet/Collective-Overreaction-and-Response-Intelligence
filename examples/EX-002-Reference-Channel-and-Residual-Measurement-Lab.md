# EX-002 — Reference Channel and Residual Measurement Lab

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 | **Date:** 2026-12-22  
**Status:** Synthetic, reproducible introductory lab; not empirical validation.

![Reference response channels and residuals](../figures/Fig-005-Reference-Response-Channels-and-Residuals.png)

## 1. A small question with large consequences

Imagine a workshop observing the daily order volume for a component after a shortage announcement. Orders rise sharply, remain elevated, and eventually fall below their usual level. Is this collective overreaction? How large is it? When does it begin and end?

A single expected order volume is convenient, but ordinary demand fluctuates. Treating every departure from that number as irrational would confuse ordinary variation with unusual response. CORI therefore introduces a reference response channel: a qualified range of responses compatible with a particular perspective, time horizon and information set.

The channel is not an oracle. An observation outside it is evidence of a discrepancy relative to that reference, not proof of irrationality or harm. The reference itself may be incomplete or wrong.

This lab develops the measurement layer before considering subject-specific harm or intervention. It requires only elementary arithmetic and Python 3.

## 2. Learning objectives

- Construct a scalar reference response channel and a signed residual trajectory.
- Separate positive and negative deviations without cancellation.
- Calculate peak magnitude, area, duration and valid coverage.
- Represent selected VIP events using adjacent and anchor-relative differences.
- Compare reference versions without confusing changed measurement with changed reality.
- Preserve evidence and temporal qualification for differential archiving and later method learning.

## 3. Synthetic episode and evidence boundary

Let day 0 be the trigger: a public shortage announcement. The observation is daily order volume in units per day. The following values are invented for teaching. Assume the initial reference was fixed before the announcement, and that the revised reference is a retrospective candidate, not information available at day 0.

| Day | Observed Y | Lower L | Upper U | Center M |
|---:|---:|---:|---:|---:|
| 0 | 100 | 90 | 110 | 100 |
| 1 | 108 | 90 | 110 | 100 |
| 2 | 135 | 95 | 115 | 105 |
| 3 | 170 | 95 | 115 | 105 |
| 4 | 145 | 95 | 115 | 105 |
| 5 | 112 | 90 | 110 | 100 |
| 6 | 85 | 90 | 110 | 100 |
| 7 | 98 | 90 | 110 | 100 |

The time grid is exact and regular. The observation and reference use the same unit, aggregation window and perspective. Real data must qualify those properties rather than assume them. Day 7 is the final observation, not an additional day of measured exposure.

## 4. Three complementary residual representations

For a valid sample with L <= U, define:

```text
r_center(t) = Y(t) - M(t)
r_plus(t)   = max(0, Y(t) - U(t))
r_minus(t)  = max(0, L(t) - Y(t))
r_signed(t) = r_plus(t) - r_minus(t)
```

Here `r_minus` is a nonnegative magnitude. The signed residual is negative below the channel. Both directional components must be retained when aggregating across time.

| Day | Center residual | Signed channel residual | Positive magnitude | Negative magnitude |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 8 | 0 | 0 | 0 |
| 2 | 30 | 20 | 20 | 0 |
| 3 | 65 | 55 | 55 | 0 |
| 4 | 40 | 30 | 30 | 0 |
| 5 | 12 | 2 | 2 | 0 |
| 6 | -15 | -5 | 0 | 5 |
| 7 | -2 | 0 | 0 | 0 |

Day 1 illustrates the difference: the center residual is 8, but the observation remains within the channel. Day 6 illustrates a negative response discrepancy, which should not disappear merely because earlier positive deviations were larger.

The center and channel encodings are complementary. The first retains within-channel variation; the second expresses boundary exceedance. Neither is universally superior. A downstream task must determine which distinction is useful.

## 5. Trajectory descriptors

Use left-hold integration on intervals [t_i, t_(i+1)). For this lab, the value at the left endpoint represents the interval. This is an explicit approximation, not a claim that orders remain constant continuously.

```text
A_plus  = sum(r_plus[i]  * dt[i])
A_minus = sum(r_minus[i] * dt[i])
D_plus  = sum(dt[i] for r_plus[i] > 0)
D_minus = sum(dt[i] for r_minus[i] > 0)
```

| Descriptor | Initial channel |
|---|---:|
| Positive peak | 55 units/day |
| Negative peak magnitude | 5 units/day |
| Positive area | 107 units |
| Negative area | 5 units |
| Signed area | 102 units |
| Absolute area | 112 units |
| Positive duration | 4 days |
| Negative duration | 1 day |
| Valid interval coverage | 100% |

The signed area alone conceals the negative excursion. Peak, area and duration also distinguish a brief extreme response from a moderate persistent one. They are not interchangeable scores.

A missing left-endpoint observation invalidates its interval under this integration policy. A production implementation should additionally impose a maximum permissible gap and document whether missing endpoints invalidate neighboring intervals. Unknown is not zero.

## 6. From trajectory to event language

The following events are illustrative annotations, not the output of a validated detector. The trigger is an external event; the other labels are derived from the trajectory. A peak at day 3 is confirmed only when later observations establish a decline. Preserve occurrence time and knowledge time separately.

| Event | Occurrence day | Earliest knowledge day | Y | Signed residual |
|---|---:|---:|---:|---:|
| TRIGGER | 0 | 0 | 100 | 0 |
| ONSET | 2 | 2 | 135 | 20 |
| PEAK | 3 | 4 | 170 | 55 |
| DECAY | 4 | 4 | 145 | 30 |
| REVERSAL | 6 | 6 | 85 | -5 |
| RE-ANCHOR candidate | 7 | 7 | 98 | 0 |

A return inside the channel is not sufficient evidence of lasting stabilization. The final event is only a candidate for further observation. A real VIP extractor should version its rules, thresholds, confirmation delays and vocabulary.

For consecutive selected events, store `(delta_time, delta_Y, delta_r)`; for a triggering anchor at day 0, store `(time_from_anchor, Y_minus_anchor, r_minus_anchor)`.

| Event | Adjacent delta | Trigger-relative delta |
|---|---|---|
| ONSET | (2, 35, 20) | (2, 35, 20) |
| PEAK | (1, 35, 35) | (3, 70, 55) |
| DECAY | (1, -25, -25) | (4, 45, 30) |
| REVERSAL | (2, -60, -35) | (6, -15, -5) |
| RE-ANCHOR candidate | (1, 13, 5) | (7, -2, 0) |

The adjacent representation preserves local change. The anchor-relative representation preserves accumulated change. The original event values remain available for evidence drilldown. Neither representation replaces the full sampled trajectory.

## 7. A second reference: same observations, different residuals

Suppose an analyst later discovers evidence suggesting that ordinary demand may have increased after the announcement. As a sensitivity experiment, raise the upper bound by 20 on days 2 through 4, leaving all other bounds unchanged. This is reference version B; version A remains immutable.

| Descriptor | A | B |
|---|---:|---:|
| Positive peak | 55 | 35 |
| Positive area | 107 | 47 |
| Negative area | 5 | 5 |
| Positive duration | 4 | 3 |
| Absolute area | 112 | 52 |

The observed order volume did not change. The positive area fell by 60 solely because the reference changed. This is not evidence of successful intervention.

For each sample, retain the reference revision vector `(L_B-L_A, U_B-U_A)` and the measurement change `r_B-r_A`. The latter is a reference-sensitive residual difference, not a causal estimate of endogenous reference evolution. Establishing that collective behavior caused the reference to evolve requires additional evidence.

A wider channel mechanically reduces exceedances; it is not automatically a better model. Evaluate candidate channels on independent calibration data, width or sharpness, coverage, downstream localization and decision utility. Never optimize width simply to make residuals disappear.

## 8. Reproduce the lab in Python

Save the following code as `lab.py` and run `python3 lab.py`. No external packages are required.

```python
from math import isfinite


def measure(t, y, lo, hi):
    n = len(t)
    if n < 2 or not (len(y) == len(lo) == len(hi) == n):
        raise ValueError("incompatible lengths")
    if not all(isfinite(x) for x in t) or any(
        b <= a for a, b in zip(t, t[1:])
    ):
        raise ValueError("time must be finite and increasing")
    residual = []
    for v, l, u in zip(y, lo, hi):
        if not all(isfinite(x) for x in (l, u)) or l > u:
            raise ValueError("invalid channel")
        if v is None:
            residual.append(None)
        elif not isfinite(v):
            raise ValueError("invalid observation")
        else:
            residual.append(max(0, v-u) - max(0, l-v))
    valid = [r for r in residual if r is not None]
    ap = an = dp = dn = covered = 0
    for i, (a, b) in enumerate(zip(t, t[1:])):
        r = residual[i]
        if r is None:
            continue
        dt = b-a
        covered += dt
        ap += max(0, r)*dt
        an += max(0, -r)*dt
        dp += dt if r > 0 else 0
        dn += dt if r < 0 else 0
    return dict(residual=residual,
                peak_plus=max([0]+valid) if valid else None,
                peak_minus=max([0]+[-r for r in valid]) if valid else None,
                area_plus=ap if covered else None,
                area_minus=an if covered else None,
                duration_plus=dp if covered else None,
                duration_minus=dn if covered else None,
                coverage=covered/(t[-1]-t[0]))


t = list(range(8))
y = [100,108,135,170,145,112,85,98]
lo = [90,90,95,95,95,90,90,90]
hi = [110,110,115,115,115,110,110,110]
a = measure(t,y,lo,hi)
b = measure(t,y,lo,[u+20 if 2<=i<=4 else u for i,u in enumerate(hi)])
assert a['residual'] == [0,0,20,55,30,2,-5,0]
assert (a['peak_plus'],a['peak_minus']) == (55,5)
assert (a['area_plus'],a['area_minus']) == (107,5)
assert (a['duration_plus'],a['duration_minus']) == (4,1)
assert (b['area_plus'],b['duration_plus']) == (47,3)
assert b['peak_plus'] == 35
missing = y.copy(); missing[3] = None
m = measure(t,missing,lo,hi)
assert m['coverage'] == 6/7 and m['area_plus'] == 52
assert measure(t,[None]*8,lo,hi)['area_plus'] is None
try:
    measure(t,y,lo,[0]*8)
except ValueError:
    pass
else:
    raise AssertionError('invalid bounds accepted')
print('A:', a)
print('B:', b)
print('All assertions passed.')
```

The code is a scalar measurement kernel, not a reference estimator, VIP detector, causal model or production service. It assumes qualified input alignment and uses no interpolation.

## 9. Archive-ready teaching record

The following compact JSON illustrates a handoff to differential archiving. It is not a complete normative SPEC-001 or SPEC-002 payload. Production adapters must supply all required identities, provenance and qualification fields.

```json
{
  "episode_id": "CORI-EX002-SYN-001",
  "perspective_id": "order-volume.daily.v1",
  "evidence_status": "synthetic",
  "observation_unit": "units/day",
  "time_unit": "day",
  "observation_days": [0,1,2,3,4,5,6,7],
  "observations": [100,108,135,170,145,112,85,98],
  "reference_id": "REF-A",
  "reference_version": 1,
  "reference_available_day": 0,
  "lower": [90,90,95,95,95,90,90,90],
  "upper": [110,110,115,115,115,110,110,110],
  "measurement_policy": "signed-boundary-residual.left-hold.v1",
  "signed_residual": [0,0,20,55,30,2,-5,0],
  "descriptors": {"area_plus":107,"area_minus":5,"coverage":1},
  "descriptor_available_day": 7,
  "anchor_day": 0,
  "method_qualification": "not_evaluated"
}
```

Archive version B separately under the same episode identity, with its own reference availability and measurement provenance. Do not overwrite A or expose B to a historical query that predates its availability. A query at day 2 must also exclude the full-episode descriptors and the future-confirmed peak.

## 10. What this means for Structural Intelligence

The episode now has several useful views: event sequence, local geometric changes, anchor-relative geometry, directional residual trajectory and aggregate descriptors. These can enter different differential trees without requiring a single universal feature vector.

A low-cost first phase may compare qualified event words or normalized Euclidean descriptors. A second phase may compare trajectories and anchor geometry in greater detail. Boundary effects and missed candidates motivate secondary intelligence structures. Any retrieved method still requires independent qualification using subject constraints, positive evidence and exclusion evidence (Two-Ways CCC).

A residual is not a loss estimate. A buyer, supplier and inventory-rich workshop may experience the same observed trajectory differently. Subject harm, intervention feasibility and comparative effect belong to subsequent layers. This separation is central to CORI and to the proposed GERML shared algorithm skeleton.

## 11. Reader experiments and open Relay

| Exercise | Research question | Priority |
|---|---|---|
| E1 | Compare a narrow channel, a wide channel and a center line on held-out episodes. Does localization improve at matched coverage? | P0 |
| E2 | Use irregular timestamps and compare left-hold with trapezoidal integration. Which assumptions change area and duration? | P0 |
| E3 | Remove peak observations and test missing-data policies without treating unknown as zero. | P0 |
| E4 | Add a second anchor at a qualified supply announcement. Does multi-anchor encoding improve retrieval recall? | P0 |
| E5 | Build a reference using only information available at each historical query time. Compare against a deliberately retrospective baseline to detect leakage. | P0 |
| E6 | Separate exogenous reference revisions from hypothesized reflexive feedback using a synthetic causal simulator. | P1 |
| E7 | Ask independent Brain Units to construct different qualified channels; preserve disagreements and compare downstream utility rather than averaging blindly. | P1 |

A useful contribution includes the data generator or evidence provenance, reference construction rule, time and unit semantics, comparison baseline, uncertainty, failure cases and reproducible results. A negative result is a valuable research residual.

## 12. Acceptance checklist and limitations

- Reproduce both reference versions and all directional descriptors.
- Confirm that within-channel observations produce zero boundary residual, including exact boundaries.
- Confirm that missing observations reduce coverage and do not silently become zero.
- Preserve both reference versions and their knowledge-time boundaries.
- Distinguish event occurrence from confirmation time.
- Do not infer irrationality, subject harm or intervention success from channel exceedance alone.

The example demonstrates arithmetic and interface semantics only. It does not establish empirical superiority over point forecasts, calibrated prediction intervals, anomaly detectors or other baselines. Reference estimation, multivariate channels, uncertainty propagation, dynamic VIP extraction and causal qualification remain open work.

## 13. Related reading

- [CORI-005 — Rational and Observed Response Spaces](../papers/CORI-005-Rational-and-Observed-Response-Spaces.md)
- [CORI-006 — Reference Response Channels and Residuals](../papers/CORI-006-Reference-Response-Channels-and-Residuals.md)
- [CORI-007 — Event Sequence and Anchor Relative Encoding](../papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md)
- [CORI-020 — Reflexivity and Endogenous Reference Residuals](../papers/CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md)
- [SPEC-002 — Reference Channel and Residual Encoding](../specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md)
- [SPEC-003 — VIP Event and Anchor Representation](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md)
- Next lab: [EX-003 — Benign and Harmful Inertia Lab](EX-003-Benign-and-Harmful-Inertia-Lab.md)

**Takeaway:** Measure the response against a qualified reference, preserve directional differences, and allow both the response intelligence and the reference intelligence to grow from evidence.
