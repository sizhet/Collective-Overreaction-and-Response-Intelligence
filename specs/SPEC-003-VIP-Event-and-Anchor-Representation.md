# SPEC-003 — VIP Event and Anchor Representation

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0  
**Date:** 2026-12-22  
**Status:** Proposed engineering specification; MVP-oriented  
**Dependencies:** [SPEC-001](SPEC-001-Collective-Response-Episode.md), [SPEC-002](SPEC-002-Reference-Channel-and-Residual-Encoding.md)  
**Research basis:** [CORI-007](../papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md), [CORI-016](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md)

## 1. Purpose and scope

A collective response is often recorded as a long sequence of observations. Yet a researcher may be interested in only a few structural transitions: the arrival of a trigger, the onset of a response, its acceleration, a threshold crossing, a peak, and a subsequent recovery. The same transitions may appear in a market price, a supply-chain delay, or a collective demand surge.

This specification defines a common representation for those Very Important Point (VIP) events and their geometric relationships. It separates three responsibilities:

- **Event Sequence:** what happened and in what order.
- **Adjacent Delta:** what changed between consecutive selected events.
- **Anchor Delta:** what changed relative to a declared triggering or secondary anchor.

The first supports symbolic search; the second supports local shape comparison; the third supports episode-level framing. None alone establishes causal equivalence or method inheritance qualification.

![Event sequence and anchor-relative encoding](../figures/Fig-006-Event-Sequence-and-Anchor-Relative-Encoding.png)

The MVP uses scalar, timestamped observations and explicit event selections. Automatic extraction, probabilistic anchors, multivariate trajectories, and distributed event-language learning remain extensions. The interfaces below are proposals, not claims of an implemented production system.

## 2. Normative vocabulary and design principles

MUST denotes a requirement for conformance to this proposed MVP contract. SHOULD denotes a recommended default. MAY denotes an optional extension.

An episode retains its shared identity from SPEC-001. A representation is a versioned projection of that episode under a particular perspective, granularity, reference version, and evidence cutoff. Different projections MUST NOT silently overwrite one another.

A VIP is a selected observation or externally evidenced occurrence with structural significance under a declared perspective. It is not necessarily a geometric extremum. An anchor is an explicitly selected event used as a coordinate origin. An anchor is not necessarily the cause of the episode.

Event extraction, anchor selection, encoding, search, and method qualification SHOULD remain independently replaceable. This permits learning one responsibility without rebuilding the entire pipeline.

## 3. Open VIP event language

The initial vocabulary is intentionally small. The following types are suggested semantic primitives rather than an exhaustive ontology.

| Type | Meaning | Example qualification |
|---|---|---|
| TRIGGER | Candidate initiating occurrence | Evidence of occurrence; causality separately assessed |
| ONSET | Beginning of detectable response | Declared threshold and observation window |
| ACCELERATION | Increase in response rate | Rate estimator and minimum duration |
| THRESHOLD-CROSSING | Crossing a declared boundary | Boundary version and direction |
| CASCADE | Propagation across linked units | Propagation evidence, not merely rapid growth |
| PEAK | Local maximum of a selected signal | Confirmation window |
| SATURATION | Diminishing incremental response | Declared slope or capacity criterion |
| DECAY | Declining response magnitude | Direction and persistence criterion |
| REBOUND | Renewed movement following decline | Minimum change criterion |
| REVERSAL | Change in response direction | Sign and confirmation criterion |
| RE-ANCHOR | Candidate new framing origin | Anchor-selection evidence |
| STABILIZATION | Return to a declared stable region | Tolerance and persistence criterion |

A domain plugin MAY add namespaced types such as `supply:CAPACITY_RESTORED` or `market:LIQUIDITY_SHOCK`. It MUST supply a definition, vocabulary version, and mapping status when exporting these events. Unmapped types remain distinct rather than being coerced into a misleading common type.

HARM-ONSET and INTERVENTION-WINDOW events may be added by subject-specific plugins. They MUST identify the subject and relevant harm or actionability profile; they are not properties of the collective trajectory alone.

## 4. Event record contract

| Field | Requirement | Semantics |
|---|---|---|
| event_id | Required | Unique within the episode revision |
| event_type | Required | Versioned vocabulary token |
| event_time | Required | Occurrence time on the declared time axis |
| available_at | Required | Earliest time this event record was available |
| perspective_id | Required | Meaning of the measured signal |
| signal_value | Conditional | Finite numeric value, or null if unavailable |
| residual_value | Conditional | SPEC-002 directional residual, or null |
| evidence_refs | Required | References to supporting evidence |
| status | Required | candidate, confirmed, or withdrawn |
| extractor_version | Required | Extraction rule or model identity |
| uncertainty | Optional | Typed interval or calibrated probability |

A confirmed event MUST have evidence and a declared confirmation rule. A peak observed at time 5 but confirmed at time 7 cannot be used in a query with cutoff 6 as a confirmed peak. A retrospective label may be stored, but MUST NOT be backdated into a historical decision snapshot.

Events at the same occurrence time may coexist. Their deterministic serialization order MUST NOT be interpreted as causal order. A time interval or partial order may be used in a future extension.

## 5. Sequence representation and Dynamic Filler

For a projection with selected events e0 through en, the symbolic sequence is:

```text
S = [(type(e0), id(e0)), ..., (type(en), id(en))]
```

The event IDs preserve traceability. A search pattern may use only event types, with explicit optional tokens, gap constraints, and time windows.

Example:

```text
TRIGGER -> ONSET -> [ACCELERATION optional] -> PEAK -> DECAY
```

A Dynamic Filler is a search-policy construct permitting qualified intermediate events between required pattern tokens. It is not an invented observation. The policy MUST declare allowed types, maximum skipped events, maximum elapsed gap, and whether unknown types are admissible. Unbounded skipping is not an MVP default.

Search results SHOULD retain the matched event IDs and skipped event IDs. A match that skips a safety-relevant threshold crossing may be geometrically plausible but unsuitable for response-method inheritance.

## 6. Adjacent-Delta encoding

For consecutive selected events i-1 and i, with occurrence time t, observed signal y, and signed residual r:

```text
adjacent_dt[i] = t[i] - t[i-1]
adjacent_dy[i] = y[i] - y[i-1]
adjacent_dr[i] = r[i] - r[i-1]
```

The first event has no predecessor and its adjacent deltas MUST be null. A missing endpoint produces a null delta for that component, not zero. A zero elapsed interval is permitted for simultaneous events, but a slope over that interval is undefined.

Adjacent deltas are dependent on the selected event sequence. Inserting an intermediate event changes the local edges. A search result that skips events MUST either recompute deltas between matched endpoints or explicitly retain the original edges; the two conventions MUST NOT be mixed silently.

The encoding MUST identify the signal unit, residual unit, time unit, reference version, and event-selection version. Normalization is optional and MUST retain the original scale and transformation parameters.

## 7. Triggering-anchor relative encoding

For an anchor event a, define:

```text
anchor_dt[i] = t[i] - t[a]
anchor_dy[i] = y[i] - y[a]
anchor_dr[i] = r[i] - r[a]
```

Anchor-relative values may be negative. The anchor itself has zero deltas for known components. If its residual is missing, residual deltas remain unknown, including at the anchor.

An anchor record MUST contain `anchor_id`, `event_id`, `role`, `selection_rule_version`, and evidence references. Suggested roles are primary-trigger, response-onset, secondary-trigger, and recovery-origin.

Multiple anchors MAY coexist. Each produces a separate coordinate view with its own identity. A change of anchor MUST NOT destroy earlier representations. In particular, a later trigger cannot be used to retrospectively improve an earlier online decision without marking the result retrospective.

An externally observed trigger with no aligned signal observation may support temporal framing but not signal-relative geometry. Interpolation, if used, MUST be explicit and versioned.

## 8. Reference channel and residual semantics

For an observed value y and a qualified reference interval [L,U], the signed residual is y-U above U, y-L below L, and zero within the interval. This follows SPEC-002.

The observed signal and its residual are separate channels. A positive change in y does not necessarily imply a positive change in r because the reference channel may also move. An anchor-relative residual difference is not a counterfactual intervention effect.

All residual deltas within a representation MUST use a compatible reference version and measurement semantics. A revised reference produces a new representation. Comparisons between versions require explicit alignment and provenance.

## 9. Illustrative JSON representation

The following synthetic episode uses elapsed hours from an episode origin. Evidence identifiers are illustrative placeholders, not external observations. The cutoff is hour 8.

```json
{
  "representation_id": "VIP-DEMO-001-v1",
  "episode_id": "CRE-DEMO-001",
  "episode_revision": 1,
  "perspective_id": "supply-delay",
  "granularity": "hourly",
  "time_unit": "hour",
  "signal_unit": "delay-hour",
  "residual_unit": "delay-hour",
  "reference_version": "RRC-DEMO-v1",
  "vocabulary_version": "CORI-VIP-0.1",
  "extractor_version": "manual-demo-v1",
  "evidence_cutoff": 8,
  "events": [
    {"event_id":"e0","event_type":"TRIGGER","event_time":0,"available_at":0,"signal_value":10,"residual_value":0,"status":"confirmed","evidence_refs":["demo-0"]},
    {"event_id":"e1","event_type":"ONSET","event_time":2,"available_at":2,"signal_value":14,"residual_value":2,"status":"confirmed","evidence_refs":["demo-1"]},
    {"event_id":"e2","event_type":"PEAK","event_time":5,"available_at":6,"signal_value":22,"residual_value":8,"status":"confirmed","evidence_refs":["demo-2"]},
    {"event_id":"e3","event_type":"DECAY","event_time":8,"available_at":8,"signal_value":16,"residual_value":2,"status":"confirmed","evidence_refs":["demo-3"]}
  ],
  "anchors": [
    {"anchor_id":"a0","event_id":"e0","role":"primary-trigger","selection_rule_version":"manual-v1","evidence_refs":["demo-0"]},
    {"anchor_id":"a1","event_id":"e1","role":"response-onset","selection_rule_version":"manual-v1","evidence_refs":["demo-1"]}
  ]
}
```

The example uses projection-level defaults for perspective and extractor version; each event inherits these values unless explicitly overridden. Overrides that change measurement semantics require a separate projection.

| Event | Adjacent (dt,dy,dr) | Anchor a0 (dt,dy,dr) | Anchor a1 (dt,dy,dr) |
|---|---|---|---|
| TRIGGER | null | (0,0,0) | (-2,-4,-2) |
| ONSET | (2,4,2) | (2,4,2) | (0,0,0) |
| PEAK | (3,8,6) | (5,12,8) | (3,8,6) |
| DECAY | (3,-6,-6) | (8,6,2) | (6,2,0) |

The decay event remains above the initial signal but has returned to the onset residual. This illustrates why the observed signal and residual should not be collapsed into a single measure.

## 10. Minimal Python encoding kernel

The following dependency-free kernel demonstrates the numerical contract. It accepts already qualified scalar events, not raw trajectories. Production validation must additionally check evidence references, units, vocabulary and reference compatibility.

```python
from math import isfinite


def delta(x, y):
    if x is None or y is None:
        return None
    return x - y


def encode(events, anchor_id, cutoff):
    ids = [e['id'] for e in events]
    if len(ids) != len(set(ids)):
        raise ValueError('DUPLICATE_EVENT_ID')
    for e in events:
        if not isfinite(e['t']) or not isfinite(e['available']):
            raise ValueError('INVALID_TIME')
        if e['available'] < e['t']:
            raise ValueError('INVALID_AVAILABILITY')
        for k in ('y', 'r'):
            if e[k] is not None and not isfinite(e[k]):
                raise ValueError('INVALID_VALUE')
    visible = sorted(
        (e for e in events if e['available'] <= cutoff
         and e['status'] == 'confirmed'),
        key=lambda e: (e['t'], e['id']))
    anchor = next((e for e in visible if e['id'] == anchor_id), None)
    if anchor is None:
        raise ValueError('ANCHOR_NOT_QUALIFIED')
    def diff(e, b):
        return tuple(delta(e[k], b[k]) for k in ('t', 'y', 'r'))
    return [dict(id=e['id'],
                 adjacent=None if i == 0 else diff(e, visible[i-1]),
                 anchor=diff(e, anchor))
            for i, e in enumerate(visible)]


events = [dict(id=i, t=t, available=a, y=y, r=r, status='confirmed')
          for i,t,a,y,r in [('e0',0,0,10,0),('e1',2,2,14,2),
                            ('e2',5,6,22,8),('e3',8,8,16,2)]]
rows = encode(events, 'e0', 8)
assert rows[0]['adjacent'] is None
assert rows[2]['adjacent'] == (3,8,6)
assert rows[3]['anchor'] == (8,6,2)
assert encode(events, 'e1', 8)[0]['anchor'] == (-2,-4,-2)
assert len(encode(events, 'e0', 5)) == 2
assert delta(None, 0) is None
assert delta(0, 0) == 0
```

The compact kernel uses aliases `id`, `t`, `available`, `y`, and `r` for the corresponding JSON fields. An adapter is required between the external contract and this kernel. Complexity is O(n log n) for sorting and O(n) for encoding one anchor; already ordered inputs permit linear encoding. Multiple anchors require O(nk) output for k materialized views.

## 11. Search and localization interface

The proposed search pipeline inherits the three-stage MCPMA-2027 design while preserving CORI's two-phase localization abstraction. Stages 1 and 2 may constitute the coarse localization phase; stage 3 constitutes fine comparison.

1. **Event Sequence Search:** match required VIP tokens and qualified fillers.
2. **Triggering-Anchor Framing:** compare anchor-relative duration, magnitude, and direction; optionally apply a validated geometric filter.
3. **Fine Matching:** compare corresponding VIPs, adjacent deltas, residual geometry, and uncertainty using a declared scoring tree.

Half-Magnitude filtering is an optional research adapter, not a universally valid pruning rule. Any hard pruning rule MUST demonstrate that it preserves the required recall under its declared assumptions, or report its measured false-negative trade-off. An uncertain anchor or missing feature should trigger a fallback or deferred comparison, not automatic rejection.

Search returns candidate episode IDs, matched event IDs, anchor correspondence, score components, missing evidence, and qualification status. Episode similarity MUST remain separate from method inheritance qualification under SPEC-006.

## 12. Proposed service operations and errors

| Operation | Input | Output |
|---|---|---|
| extract_events | Episode snapshot, extractor policy | Versioned candidate event set |
| qualify_events | Event set, evidence cutoff | Qualified events and reasons |
| select_anchors | Qualified events, anchor policy | Anchor candidates and evidence |
| encode_projection | Event set, anchor, reference version | Sequence and delta records |
| match_pattern | Pattern, archive scope, budget | Candidate correspondences |
| revise_projection | Prior projection, new evidence | New immutable revision |

Services SHOULD return typed failures: `INVALID_TIME`, `DUPLICATE_EVENT_ID`, `ANCHOR_NOT_QUALIFIED`, `INCOMPATIBLE_UNIT`, `REFERENCE_VERSION_MISMATCH`, `UNKNOWN_EVENT_TYPE`, `INSUFFICIENT_EVIDENCE`, and `BUDGET_EXHAUSTED`. A budget-limited search MUST indicate incomplete coverage. Empty results do not establish that no similar episode exists.

## 13. Lifecycle, provenance, and learning

A projection moves through candidate, qualified, archived, superseded, or withdrawn states. Historical snapshots remain reproducible. Withdrawal removes a projection from ordinary active retrieval without erasing its audit history.

When localization fails, the system should record whether the failure arose from missing events, an unsuitable anchor, incompatible units, an inadequate vocabulary, or an overly aggressive search filter. These are distinct method-learning residuals.

A proposed extractor or anchor policy revision must be evaluated against the previous version on held-out episodes. Improved search accuracy alone is insufficient if the revision introduces lookahead or degrades subject-relevant method qualification. Generation, execution, and verification remain independent responsibilities under MET (Method Evolution and Transfer). MTE (Minimal Threshold Evolution) concerns local selection opportunities and is not a synonym for MET.

## 14. MVP acceptance tests

| ID | Test | Expected behavior |
|---|---|---|
| AT-01 | Four-event example | Exact deltas in Section 9 |
| AT-02 | First event | Adjacent delta null |
| AT-03 | Anchor itself | Zero for known components |
| AT-04 | Missing endpoint | Null, not zero |
| AT-05 | Secondary anchor | Signed pre-anchor coordinates |
| AT-06 | Delayed peak confirmation | Excluded before availability |
| AT-07 | Duplicate event ID | Reject |
| AT-08 | Simultaneous events | Zero time delta; no implied causal order |
| AT-09 | Nonfinite numeric value | Reject |
| AT-10 | Incompatible units | Reject or explicitly map |
| AT-11 | Reference revision | New projection; old snapshot retained |
| AT-12 | Dynamic Filler | Enforce declared gap limits |
| AT-13 | Unknown event token | Preserve namespace or defer mapping |
| AT-14 | Search budget exhausted | Mark partial coverage |
| AT-15 | Similar episode, incompatible method | Separate method rejection |

The numerical assertions in Section 10 cover only a subset of these tests. The remaining tests are proposed integration requirements.

## 15. Open research and engineering relay

| ID | Priority | Research direction |
|---|---|---|
| R-01 | P0 | Compare VIP extraction against raw-curve and change-point baselines |
| R-02 | P0 | Qualify anchor selection under uncertain or multiple triggers |
| R-03 | P0 | Evaluate Dynamic Filler recall, precision and search cost |
| R-04 | P0 | Establish safe conditions for geometric pruning |
| R-05 | P0 | Transfer the shared encoding kernel between MCPMA and CORI plugins |
| R-06 | P1 | Extend to irregular sampling and multivariate trajectory channels |
| R-07 | P1 | Learn cross-perspective vocabulary mappings through Brain Unit cooperation |
| R-08 | P1 | Grow event language from verified method-learning residuals |

Evaluation should use chronological splits, frozen as-of-time snapshots, and declared computational budgets. Compare with Euclidean distance, DTW, symbolic sequence matching, and ablations of adjacent and anchor features. Report recall, precision, latency, storage and maintenance cost, as well as downstream method qualification. No comparative advantage is assumed in advance.

## 16. Conclusion and navigation

A shared event language need not impose a shared domain model. The proposed contract preserves the independence of event semantics, local geometry, anchor geometry, and reference residuals while making their relationships computable.

**The representation should grow when evidence shows that a new distinction improves localization, qualification, or method learning—not merely because more features can be added.**

Previous: [SPEC-002 — Reference Channel and Residual Encoding](SPEC-002-Reference-Channel-and-Residual-Encoding.md).  
Next: [SPEC-004 — Subject Inertia and Harm Profile](SPEC-004-Subject-Inertia-and-Harm-Profile.md).  
Related: [SPEC-005 — Differential Archive and Localization Interface](SPEC-005-Differential-Archive-and-Localization-Interface.md), [CORI-014](../papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md), [CORI-016](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md).

Planned repository links may remain unresolved until the corresponding assets are generated.
