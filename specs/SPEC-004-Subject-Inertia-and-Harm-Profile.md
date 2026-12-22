# SPEC-004 — Subject Inertia and Harm Profile

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0  
**Date:** 2026-12-22  
**Status:** Proposed engineering specification; experimental validation pending

## 1. Purpose and scope

A collective response may persist even after its original trigger has disappeared. Such persistence is not necessarily irrational, harmful, or controllable. CORI must represent the collective process independently of its consequences for a particular subject.

This specification defines a lightweight contract for subject-centric inertia differentiation, Subject-Preservation Intelligence (SPI), and Actionable Harmful Inertia Localization (AHIL). It connects the episode identity in SPEC-001, the reference channel in SPEC-002, and the event representation in SPEC-003 to downstream localization, method inheritance, and outcome verification.

The central engineering principle is:

> A subject need not change an object in order to change the object's impact on itself.

The MVP uses explicit records and conservative qualification rules rather than attempting to infer a complete causal model of society.

## 2. A simple motivating example

A transport bottleneck persists for several weeks. A manufacturer with sufficient inventory can tolerate it; another manufacturer faces a production interruption. A third has already qualified an alternative supplier.

The collective inertia is shared. Exposure, harm, and actionability are not. The first subject may monitor the bottleneck, the second may protect its remaining inventory, and the third may change its supply link. None must eliminate the bottleneck itself.

This distinction prevents a common engineering mistake: treating a large observed residual as sufficient justification for intervention. A large residual can be irrelevant to a subject, while a small residual can threaten a critical dependency.

## 3. Four independent intelligence objects

| Object | Responsibility | Does not establish |
|---|---|---|
| Object Inertia Profile | Persistence, direction, duration, feedback and supporting evidence | Subject harm |
| Subject Exposure Profile | Links through which the process affects the subject | Causal effect magnitude |
| Subject Harm Profile | Actual or prospective impairment relative to subject constraints | Feasible intervention |
| Actionability Profile | Available methods, authority, resources, timing and evidence | Permission to execute |

Each object has an independent identity and version. The shared episode ID connects them without requiring a common differential tree or a common numerical representation.

A subject may be an individual, enterprise, portfolio, engineering system, Brain Unit, or authorized organization. Its boundary and legitimate objectives must be explicit. A subject profile must not be treated as authorization to impose harm on other subjects.

## 4. Object Inertia Profile

The object profile records an observed tendency to persist, not a universal physical law. Candidate inertia families include cognitive, informational, behavioral, incentive, resource, organizational, feedback, and historical selection inertia. Multiple families may coexist; their labels are hypotheses unless supported by appropriate evidence.

Required fields:

- `inertia_id`, `version`, `episode_ref`, `perspective_id`;
- `observation_window`, `as_of`, and `evidence_refs`;
- `persistence_descriptor`, including unit and estimation method;
- `direction` and `granularity`;
- `mechanism_status`: unknown, hypothesized, supported, or contested;
- `uncertainty` and `validity_conditions`.

Optional fields include feedback links, decay estimates, threshold events, and candidate MTE history. MTE means Minimal Threshold Evolution. The proposition that inertia partly accumulates through historical threshold selection is a research hypothesis, not a mandatory mechanism assumption.

An inertia profile may be maintained even when no qualified reference channel exists. Conversely, an episode may exhibit a large reference residual without sufficient persistence to qualify as inertia.

## 5. Subject and exposure contracts

A subject profile defines the decision boundary at a specified time. Its preservation contract includes essential functions, resources, rights, risk capacity, response horizon, and future feasible choices. Hard constraints must remain separate from preferences and weighted scores.

An exposure record identifies a directed Object–Link–Subject relationship. Examples include supplier dependency, contractual obligation, portfolio exposure, information dependency, and shared infrastructure. Each link records its type, magnitude where meaningful, unit, validity interval, evidence, and possible alternative links.

The same subject may have several exposures to one episode. Shared dependencies must be identified before aggregation to avoid double counting. An unknown exposure is not equivalent to zero exposure.

A subject's goals and exposure may change independently of the collective process. Every assessment therefore binds to explicit versions of the subject and link profiles.

## 6. Harm representation

Harm is subject-relative and time-dependent. A harm profile should preserve a vector before attempting aggregation:

`H = (resource_loss, functional_impairment, rights_impact, risk_capacity_loss, option_loss)`

These dimensions are illustrative and extensible. Each component carries a unit, direction, time horizon, evidence reference, uncertainty interval, and assessment status. Incompatible units must not be added directly. A qualified Scoring Tree may combine soft preferences, but must not compensate away a violated hard constraint.

For a scalar loss metric with acceptable upper bound `b`, define the subject harm residual as `max(0, loss - b)`. This is a constraint-relative descriptor, not a causal estimate. A zero residual means only that the specified bound has not been exceeded under the current assessment.

Keep three residuals distinct:

| Residual | Comparison |
|---|---|
| Inertia/response residual | Observed response versus qualified reference channel |
| Subject harm residual | Subject outcome versus preservation boundary |
| Intervention residual | Expected outcome under baseline versus candidate response |

The third requires an explicit counterfactual or a qualified comparative design. A before/after difference alone does not establish intervention effect.

## 7. Benign, harmful, and actionable differentiation

Use two independent axes rather than one permanent label.

| Subject impact | Qualified actionability | Default routing |
|---|---|---|
| Benign or tolerable | Not established | Background monitoring and adaptation |
| Benign or tolerable | Established | Optional preservation or beneficial cooperation |
| Harmful | Not established | Exposure reduction research, monitoring, escalation or deferral |
| Harmful | Established | AHIL candidate and response qualification |
| Unknown or contested | Any | Evidence collection; no automatic intervention |

Background inertia and actionable inertia are engineering routing categories, not immutable object classes. Harmful but currently uncontrollable inertia must remain visible. It may become actionable through new links, resources, methods, or cooperation.

The proposition that most inertia is background inertia is an empirical question, not an acceptance criterion.

## 8. Actionability and preservation contract

Actionability is specific to a candidate method, subject, horizon and context. Record:

- target plane: object, link, subject, or a composition;
- required authority and actual authorization state;
- resource requirements and available capacity;
- intervention window and expected execution duration;
- causal or comparative evidence and its limitations;
- expected benefit, cost, uncertainty, adverse effects and reversibility;
- hard constraints, monitoring requirements and rollback conditions.

A method may be technically feasible but unauthorized, authorized but ineffective, or effective but too costly. These conditions must not collapse into a single score.

For a common monetary loss metric, a proposed conservative screening measure is `V_lower = baseline_loss_lower - action_loss_upper - incremental_cost_upper`. Cost must not already be included in action loss. This is an interval-based screening bound, not a calibrated confidence guarantee. Where uncertainty is correlated or metrics differ, use a qualified joint model or preserve separate dimensions.

No-action is a baseline, not a guarantee of safety. When all options violate hard constraints, return an explicit unresolved preservation conflict.

## 9. Illustrative JSON record

The following synthetic record demonstrates the logical contract. References are illustrative local identifiers, not real evidence or an executable authorization.

```json
{
  "schema_version": "0.1.0",
  "profile_id": "SIHP-DEMO-001",
  "version": 1,
  "episode_ref": "EP-DEMO-001@1",
  "as_of": "2026-12-22T12:00:00Z",
  "evidence_mode": "synthetic",
  "inertia": {
    "inertia_id": "IN-001",
    "version": 1,
    "perspective_id": "supply-continuity",
    "direction": "persistent-delay",
    "persistence_descriptor": {"value": 14, "unit": "day"},
    "mechanism_status": "hypothesized",
    "evidence_refs": ["SYN-001"]
  },
  "subject": {
    "subject_id": "MANUFACTURER-B",
    "version": 1,
    "horizon_days": 7,
    "hard_constraints": {"maximum_loss_usd": 10000},
    "preservation_objectives": ["production-continuity", "future-supply-options"]
  },
  "exposure": {
    "link_id": "SUPPLY-LINK-01",
    "version": 1,
    "type": "supplier-dependency",
    "status": "supported",
    "evidence_refs": ["SYN-002"]
  },
  "harm": {
    "metric": "production-loss",
    "unit": "USD",
    "horizon_days": 7,
    "baseline_loss_interval": [12000, 16000],
    "acceptable_upper_bound": 10000,
    "impact_class": "harmful",
    "evidence_refs": ["SYN-003"]
  },
  "actionability": {
    "method_ref": "METHOD-ALT-SUPPLIER@1",
    "target_plane": "link",
    "action_loss_interval": [4000, 6000],
    "incremental_cost_interval": [1000, 2000],
    "feasibility": "supported",
    "authority_status": "pending",
    "comparative_evidence_status": "synthetic",
    "window_status": "open",
    "rollback_plan_ref": "ROLLBACK-DEMO-001",
    "disposition": "candidate-only"
  }
}
```

The baseline harm residual lies between USD 2,000 and 6,000. The conservative net benefit bound is USD 4,000. The upper modeled total action loss is USD 8,000. These synthetic figures pass the illustrative numerical screens, but pending authority and synthetic evidence prevent execution qualification.

## 10. AHIL progressive localization

AHIL is a progressive narrowing of attention rather than a universal causal discovery algorithm.

1. Locate episode-related inertia nodes.
2. Identify subject-linked exposures using typed relationships.
3. Screen for possible preservation violations, retaining uncertainty.
4. Qualify the exposure–harm relationship and evidence.
5. Retrieve candidate object, link and subject response methods.
6. Check feasibility, timing, constraints, comparative evidence and authority.
7. Route qualified candidates to SPEC-006 and SPEC-007; retain exclusions and unresolved residuals.

Two-Ways CCC supports both positive evidence accumulation and negative exclusion. An excluded candidate should carry a reason, such as incompatible horizon, missing evidence, excessive cost, or expired intervention window. Unknown evidence should generally produce deferral rather than permanent rejection.

SISL-style secondary structures may compensate for differential archive boundaries. A neighboring node can contain a relevant exposure or method even when the primary archive partitions it elsewhere.

## 11. Reference Python screening kernel

The following standard-library kernel implements only the scalar numerical and qualification gates. It does not infer causal effects, authenticate authority, or execute actions.

```python
from math import isfinite


def interval(pair):
    if not isinstance(pair, (list, tuple)) or len(pair) != 2:
        raise ValueError("expected two interval endpoints")
    lo, hi = pair
    if any(isinstance(x, bool) or not isinstance(x, (int, float))
           or not isfinite(x) for x in (lo, hi)):
        raise ValueError("invalid endpoint")
    if lo < 0 or hi < lo:
        raise ValueError("invalid nonnegative loss interval")
    return lo, hi


def screen(baseline, action, cost, limit, *, feasibility,
           authority, evidence, window, rollback):
    bl, bu = interval(baseline)
    al, au = interval(action)
    cl, cu = interval(cost)
    if isinstance(limit, bool) or not isinstance(limit, (int, float)) or not isfinite(limit) or limit < 0:
        raise ValueError("invalid limit")
    harm = (max(0, bl-limit), max(0, bu-limit))
    benefit_lower = bl-au-cu
    reasons = []
    if au+cu > limit:
        reasons.append("preservation-bound-not-met")
    if benefit_lower <= 0:
        reasons.append("positive-benefit-not-established")
    if feasibility != "supported":
        reasons.append("feasibility-unqualified")
    if authority != "verified":
        reasons.append("authority-unverified")
    if evidence != "qualified-comparative":
        reasons.append("comparative-evidence-unqualified")
    if window != "open":
        reasons.append("window-unavailable")
    if rollback != "qualified":
        reasons.append("rollback-unqualified")
    return {"harm_interval": harm,
            "benefit_lower": benefit_lower,
            "total_action_loss_upper": au+cu,
            "disposition": "defer" if reasons else "review-eligible",
            "reasons": reasons}


flags = dict(feasibility="supported", authority="pending",
             evidence="synthetic", window="open", rollback="qualified")
r = screen([12000,16000], [4000,6000], [1000,2000], 10000, **flags)
assert r["harm_interval"] == (2000,6000)
assert r["benefit_lower"] == 4000
assert r["total_action_loss_upper"] == 8000
assert r["disposition"] == "defer"
flags.update(authority="verified", evidence="qualified-comparative")
assert screen([12000,16000], [4000,6000], [1000,2000], 10000, **flags)["disposition"] == "review-eligible"
assert screen([12000,16000], [4000,11000], [1000,2000], 10000, **flags)["disposition"] == "defer"
```

Review eligibility is not execution authorization. The kernel assumes a common currency, horizon, loss definition and non-overlapping cost components; a production adapter must validate these before invocation. Other hard constraints must be evaluated separately.

## 12. Service interfaces and lifecycle

| Proposed operation | Input | Output |
|---|---|---|
| `register_inertia` | Episode, perspective, evidence | Versioned inertia reference |
| `bind_exposure` | Inertia, subject, typed link | Exposure reference |
| `assess_harm` | Exposure, preservation contract, snapshot | Harm profile and uncertainty |
| `localize_actionable_harm` | Harm profile, archive perspectives | Candidate methods and exclusions |
| `qualify_actionability` | Candidate, subject, evidence, constraints | Disposition and reasons |
| `revise_profile` | Prior version, new evidence | New version and invalidation notices |

Use immutable versioned assessments with explicit supersession. A new subject boundary, changed exposure, expired window or revised reference may invalidate downstream qualification. Historical records remain available for as-of-time evaluation. Evidence acquired after the decision cutoff cannot be silently added to the original assessment.

Recommended error classes: `INVALID_PROFILE`, `UNIT_MISMATCH`, `HORIZON_MISMATCH`, `STALE_VERSION`, `EVIDENCE_UNAVAILABLE`, `CONSTRAINT_CONFLICT`, `AUTHORITY_UNVERIFIED`. Distinguish malformed input from a valid but unresolved assessment.

## 13. Growing actionability and method learning

The profile is not only a response input; it is a learning object. Failed qualifications expose specific residuals: insufficient resources, missing alternative links, inadequate causal evidence, excessive latency, or incompatible subject constraints.

These residuals can drive new method proposals. A supplier qualification method may create a new link; a forecasting method may extend the effective response window; a cooperation agreement may expand available capacity. Such changes can increase actionability without changing the original inertia.

MET (Method Evolution and Transfer) organizes generation, execution and verification of these methods. MTE organizes local entry and survival conditions. Keep the two responsibilities distinct. Preserve failed methods and their applicability boundaries in the registry rather than deleting unfavorable evidence.

For Brain Unit societies, a caller may share only the minimum necessary subject and exposure profile through Digital Handshaking. Caller-side mapping translates perspectives; it must not silently relax another unit's constraints or assume shared authority. Independent assessments can remain unaligned and be combined through explicit conditional logic.

## 14. MVP acceptance tests

| ID | Test | Expected result |
|---|---|---|
| AT-01 | Same inertia, two different subjects | Independent harm profiles |
| AT-02 | Unknown exposure | Unknown, not zero |
| AT-03 | Large response residual, no subject exposure | No automatic harm claim |
| AT-04 | Small residual, critical dependency | Harm assessment remains possible |
| AT-05 | Incompatible loss units | Reject scalar aggregation |
| AT-06 | Mismatched horizons | Reject comparison |
| AT-07 | Baseline interval crosses harm boundary | Preserve uncertainty |
| AT-08 | Harmful inertia, no qualified method | Defer and retain residual |
| AT-09 | Positive benefit, hard constraint violation | Not review-eligible |
| AT-10 | Positive benefit, missing authority | Not review-eligible |
| AT-11 | Expired intervention window | Requalification required |
| AT-12 | Revised subject profile | Invalidate dependent assessments |
| AT-13 | Shared dependency counted twice | Detect or prevent duplicate aggregation |
| AT-14 | Future evidence in historical snapshot | Reject point-in-time qualification |
| AT-15 | New alternative link | Reassess actionability independently of inertia |

These are proposed system acceptance tests. The reference kernel covers only a subset; it is not a full implementation of this specification.

## 15. Open research and engineering relay

| Direction | Priority | Research question |
|---|---|---|
| Subject-centric harm semantics | P0 | How can heterogeneous preservation dimensions remain comparable without losing meaning? |
| Exposure and causal qualification | P0 | What minimum evidence supports reliable local harm attribution? |
| AHIL archive design | P0 | Can progressive exclusion reduce search cost while retaining relevant methods? |
| Object–Link–Subject composition | P0 | When do combined interventions outperform single-plane responses? |
| Intervention windows | P0 | How can timing uncertainty be encoded and learned? |
| Growing actionability | P1 | How can new methods expand feasible future choices? |
| Multi-subject conflicts | P1 | How can incompatible preservation contracts be negotiated without forced aggregation? |
| Organizational inertia | P1 | Can Brain Unit societies preserve beneficial cooperation while localizing harmful lock-in? |

Validation should compare against simple exposure screening, static risk thresholds, and conventional constrained decision rules. Report false exclusions, missed harm, unnecessary response cost, constraint violations, calibration and computational cost. Synthetic success does not establish real-world causal or financial advantage.

## 16. Related research and conclusion

- [SPEC-001 — Collective Response Episode](SPEC-001-Collective-Response-Episode.md)
- [SPEC-002 — Reference Channel and Residual Encoding](SPEC-002-Reference-Channel-and-Residual-Encoding.md)
- [SPEC-003 — VIP Event and Anchor Representation](SPEC-003-VIP-Event-and-Anchor-Representation.md)
- [SPEC-005 — Differential Archive and Localization Interface](SPEC-005-Differential-Archive-and-Localization-Interface.md)
- [SPEC-006 — Response Method and Inheritance Contract](SPEC-006-Response-Method-and-Inheritance-Contract.md)
- [SPEC-007 — Intervention and Outcome Verification](SPEC-007-Intervention-and-Outcome-Verification.md)
- [CORI-009 — Benign, Harmful and Actionable Inertia](../papers/CORI-009-Benign-Harmful-and-Actionable-Inertia.md)
- [CORI-010 — Subject Preservation and Evolutionary Freedom](../papers/CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md)
- [CORI-011 — Actionable Harmful Inertia Localization](../papers/CORI-011-Actionable-Harmful-Inertia-Localization.md)
- [CORI-012 — Object, Link and Subject Intervention](../papers/CORI-012-Object-Link-and-Subject-Intervention.md)

![Subject-centric inertia differentiation](../figures/Fig-007-Subject-Centric-Inertia-Differentiation.png)

![Actionable harmful inertia localization](../figures/Fig-009-Actionable-Harmful-Inertia-Localization.png)

The specification preserves the distinction between understanding a collective process and learning how to respond to its consequences. Its purpose is not to maximize intervention, but to improve the subject's ability to recognize relevant harm, qualify feasible responses, preserve essential functions, and grow future options.

All interfaces are proposed for v0.1.0. Figure and downstream document links follow the planned repository structure.
