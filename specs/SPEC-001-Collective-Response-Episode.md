# SPEC-001 — Collective Response Episode

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0  
**Date:** 2026-12-22  
**Status:** Proposed engineering specification; experimental validation pending  
**Scope:** Domain-independent episode identity, evidence, lifecycle, and extension interfaces

## 1. Purpose

A Collective Response Episode (CRE) is a bounded, versioned representation of a collective response process. It is the common object through which CORI connects observation, reference construction, residual measurement, subject-centric inertia differentiation, localization, response qualification, and growing method intelligence.

An episode is not necessarily an overreaction. It may contain an appropriate response, an insufficient response, an excessive response, a mixture of these under different perspectives, or insufficient evidence to make any classification. The archive must preserve ordinary and unsuccessful cases as well as striking ones.

This specification defines a minimal interoperable record rather than a universal domain ontology. It is intended for an initial implementation using JSON records and ordinary time-series storage, with richer differential structures introduced incrementally.

The normative terms MUST, SHOULD, and MAY indicate requirements, recommended behavior, and optional extensions within this proposed specification.

## 2. A simple motivating story

A manufacturer observes a sudden increase in orders after a shortage announcement. Orders accelerate, peak, and eventually decline. The manufacturer wants to know whether the response is unusual, whether its own supply commitments are threatened, and whether a previously successful response method is applicable.

A market analyst might archive the same process according to demand acceleration. A logistics Brain Unit might archive it according to delivery delays. A risk Brain Unit might organize it according to exposure and liquidity. Each needs its own perspective, but all need to refer to the same underlying episode without silently treating their measurements as interchangeable.

The CRE provides that shared identity. Its perspective records describe different observations and reference channels. Its subject profiles describe different consequences. Its method records describe qualified responses and their evidence. None of these records is required to establish a complete causal mechanism before observation and archiving can begin.

## 3. Structural responsibilities

| Component | Responsibility | MVP requirement |
|---|---|---|
| Identity | Stable episode identifier and revision | Required |
| Scope | Population, domain, observation window | Required |
| Evidence | Source, observation and availability times | Required |
| Trigger | Candidate or qualified triggering events | Optional |
| Observations | Measured response trajectories | At least one for an observed episode |
| Perspectives | Units, granularity, semantics, mapping | Required for each observation |
| Reference | Conditional reference response channel | Optional until measured |
| Residual | Directional deviation and descriptors | Optional until measured |
| Subject profiles | Exposure, harm, preservation constraints | Optional |
| Archive links | Differential tree and node memberships | Optional |
| Method links | Candidate methods, qualification, outcomes | Optional |
| Relations | Parent, overlapping, related episodes | Optional |

An episode MUST NOT be identified solely by a residual vector or a tree node. These are derived representations that may change without changing the identity of the observed process.

## 4. Identity, scope, and temporal semantics

`episode_id` is stable across revisions. `revision` is a positive integer increasing monotonically. The pair `(episode_id, revision)` identifies an immutable published snapshot. A new observation, corrected measurement, or revised reference creates a new revision or an independently versioned linked artifact; it does not silently overwrite prior evidence.

The scope declares the population or collective, domain, observable variables, and temporal boundary. A population can be a market segment, a group of customers, a supply network, or a society of Brain Units. Membership may change over time; the population definition SHOULD therefore include its own version.

Time fields have distinct meanings:

- `event_time`: when an event is estimated to have occurred.
- `observed_at`: when the source recorded the observation.
- `available_at`: when the information became available to the evaluating system.
- `as_of`: the information cutoff of a particular episode snapshot.
- `window_start`, `window_end`: the interval represented by the episode.

All timestamps MUST carry a timezone. The MVP SHOULD normalize timestamps to UTC. The observation interval is half-open `[window_start, window_end)`; an open episode may have a null end. Uncertain event times SHOULD use explicit bounds rather than fabricated precision.

An as-of snapshot MUST NOT expose evidence that became available after its cutoff, including later revisions of a reference model, later labels, or later outcomes. An episode may be retrospectively enriched, but that enriched revision is not a valid substitute for its earlier decision-time snapshot.

## 5. Proposed minimal record

The following JSON is illustrative synthetic data. The referenced artifacts are logical identifiers, not files supplied with this specification.

```json
{
  "schema_version": "0.1.0",
  "episode_id": "CRE-DEMO-001",
  "revision": 1,
  "domain": "supply_chain",
  "population": {"id": "buyers-demo", "definition_version": "1"},
  "window_start": "2026-01-01T00:00:00Z",
  "window_end": "2026-01-06T00:00:00Z",
  "as_of": "2026-01-06T12:00:00Z",
  "status": "observed",
  "evidence": [
    {
      "evidence_id": "EV-001",
      "source_id": "synthetic-order-log",
      "observed_at": "2026-01-05T12:00:00Z",
      "available_at": "2026-01-05T13:00:00Z",
      "kind": "synthetic",
      "artifact_ref": "demo/orders-v1"
    }
  ],
  "triggers": [
    {"event_id": "T-001", "type": "SHORTAGE_ANNOUNCEMENT", "status": "candidate", "event_time": "2026-01-01T08:00:00Z", "evidence_refs": ["EV-001"]}
  ],
  "observations": [
    {"observation_id": "OBS-001", "perspective_id": "P-DEMAND", "variable": "daily_orders", "unit": "orders/day", "granularity": "P1D", "trajectory_ref": "demo/orders-v1", "evidence_refs": ["EV-001"]}
  ],
  "reference_links": [],
  "residual_links": [],
  "subject_profile_links": [],
  "archive_links": [],
  "method_links": [],
  "relations": [],
  "extensions": {}
}
```

The empty lists are intentional: unknown or not-yet-computed information is not represented as zero, harmless, normal, or qualified. A consumer MUST distinguish an absent measurement from a measured zero.

## 6. Perspective and granularity contracts

Each observation MUST declare a perspective identifier, variable semantics, unit, temporal granularity, and evidence references. A perspective registry SHOULD additionally specify the population aggregation rule, normalization method, missing-data policy, and version of the measurement procedure.

Two observations of the same episode are not automatically comparable. A daily order count and an hourly order rate require a qualified transformation. A weekly average may conceal an intraday peak. A group mean may conceal a vulnerable subgroup. The transformation MUST record its information loss and intended use.

A pairwise alignment record MAY link two perspectives without requiring a global shared metric. Unaligned AND can combine qualified predicates from independent spaces, but MUST preserve unknown predicates and MUST NOT manufacture a numerical distance between incompatible measures.

## 7. Trigger and event interfaces

An episode MAY have no known trigger, one trigger, or several competing candidate triggers. Temporal precedence is not sufficient to establish causation. A trigger record SHOULD distinguish candidate, supported, disputed, and rejected status and retain evidence for and against the interpretation.

VIP events, adjacent deltas, and triggering-anchor relative encoding are defined by [SPEC-003](SPEC-003-VIP-Event-and-Anchor-Representation.md). The episode links to versioned event sequences rather than requiring a single fixed vocabulary.

Anchor selection is a method with its own qualification conditions. A retrospectively identified peak cannot serve as a decision-time anchor before that peak becomes observable. Multiple anchors MAY coexist for different perspectives or secondary triggering events.

## 8. Reference and residual interfaces

A reference response channel is a conditional estimate of an appropriate or expected response range, not an unquestionable statement of rationality. Each reference artifact MUST declare its perspective, units, horizon, model version, evidence cutoff, and uncertainty interpretation.

For a scalar observation `y` and a qualified reference interval `[L,U]`, the signed outside-channel residual is:

```
r = y - U    if y > U
r = y - L    if y < L
r = 0        otherwise
```

The calculation requires `L <= U` and compatible units and temporal support. Zero residual means only that the observation lies inside this particular channel. It does not establish absence of harm or prove rationality.

For example, synthetic daily orders of 160 against a channel of [90, 120] produce a positive residual of 40 orders/day. A second perspective may show normal delivery times. Both results belong to the episode; neither should erase the other.

The episode links reference and residual artifacts as specified in [SPEC-002](SPEC-002-Reference-Channel-and-Residual-Encoding.md). Reference revisions MUST preserve the original as-of measurement. Endogenous reference evolution and causal attribution require separate evidence.

## 9. Subject-centric interfaces

The same collective process can benefit one subject and harm another. The episode MUST therefore keep object observations separate from subject profiles. A subject profile describes exposure, relevant Links, preservation constraints, available capabilities, harm evidence, and response windows.

Three residual responsibilities MUST remain distinguishable:

1. Response residual: deviation from a reference channel.
2. Subject harm residual: estimated adverse consequence relative to a declared subject baseline.
3. Intervention residual: comparative effect of an action relative to a qualified alternative or counterfactual.

The first does not establish the second; neither establishes the third. Actionability is conditional on authority, feasibility, cost, risk, timing, and evidence. An unknown critical prerequisite requires deferral rather than automatic authorization.

See [SPEC-004](SPEC-004-Subject-Inertia-and-Harm-Profile.md) and [SPEC-007](SPEC-007-Intervention-and-Outcome-Verification.md).

## 10. Differential archiving and localization

A CRE may belong to several independent differential trees. Each archive link SHOULD identify the archive, perspective, node, index version, episode revision, feature version, and qualification status. A node membership is a derived index entry, not the authoritative observation.

The MVP begins with Euclidean features where units and normalization are qualified. Two-phase localization uses inexpensive candidate retrieval followed by finer comparison. Secondary structures such as Offline Impacting Points Collection (OIPC) MAY compensate for partition-boundary distortion when their recall and maintenance costs justify their use.

Mountain-Echo enables a caller to request local evidence from independent archives or Brain Units. The caller is responsible for qualifying its perspective mapping. Echoes MUST preserve provenance and uncertainty. A missing echo is not negative evidence.

Two-Ways CCC may organize positive correspondence and directional differences for qualification. A similar episode is not necessarily a source of an inheritable method. See [SPEC-005](SPEC-005-Differential-Archive-and-Localization-Interface.md) and [SPEC-006](SPEC-006-Response-Method-and-Inheritance-Contract.md).

## 11. Lifecycle and versioning

| State | Meaning |
|---|---|
| candidate | A potential response process has been identified |
| observed | At least one qualified observation exists |
| measured | At least one compatible reference-residual pair exists |
| archived | At least one qualified archive membership exists |
| closed | The declared observation window is closed |
| withdrawn | Identity or evidence has been invalidated; history retained |

These states are a convenient MVP summary, not a strict universal sequence. Archiving may precede reference construction; a closed episode may later gain new evidence. Independent artifact statuses MUST therefore be retained. Withdrawal does not delete historical decision records.

Method qualification and execution are separate lifecycles. An episode status MUST NOT authorize an intervention. A method may be proposed, deferred, rejected, executed under authorization, verified, revised, or retired independently.

Splitting or merging episodes creates new identities and typed relations such as `split_from`, `merged_from`, `overlaps`, or `related_to`. Original identities remain resolvable. The archive SHOULD avoid double-counting related episodes in evaluation datasets.

## 12. Minimal validation example

The following standard-library Python code illustrates structural checks. It is not a full schema validator or causal qualification engine.

```python
from datetime import datetime


def timestamp(value):
    t = datetime.fromisoformat(value.replace('Z', '+00:00'))
    if t.utcoffset() is None:
        raise ValueError('timezone required')
    return t


def validate_episode(e):
    errors = []
    if not e.get('episode_id') or type(e.get('revision')) is not int or e['revision'] < 1:
        errors.append('invalid identity or revision')
    cutoff = timestamp(e['as_of'])
    start = timestamp(e['window_start'])
    end = timestamp(e['window_end']) if e.get('window_end') else None
    if start > cutoff or (end is not None and end <= start):
        errors.append('invalid observation window')
    if e.get('status') == 'closed' and (end is None or end > cutoff):
        errors.append('closed window unavailable at cutoff')
    evidence = {}
    for item in e.get('evidence', []):
        key = item['evidence_id']
        if key in evidence:
            errors.append('duplicate evidence: ' + key)
        evidence[key] = item
        observed = timestamp(item['observed_at'])
        available = timestamp(item['available_at'])
        if not observed <= available <= cutoff:
            errors.append('invalid evidence timing: ' + key)
    observations = e.get('observations', [])
    if e.get('status') in {'observed', 'measured', 'archived', 'closed'} and not observations:
        errors.append('missing observations')
    for record in observations + e.get('triggers', []):
        refs = record.get('evidence_refs', [])
        if not refs or any(ref not in evidence for ref in refs):
            errors.append('missing or unresolved evidence')
    for obs in observations:
        for field in ('perspective_id', 'variable', 'unit', 'granularity', 'trajectory_ref'):
            if not obs.get(field):
                errors.append('missing observation field: ' + field)
    return errors
```

A production validator must additionally validate types, schema versions, reference integrity, artifact content hashes, permissions, measurement compatibility, and point-in-time provenance throughout linked artifacts. Malformed timestamps should be converted into structured validation errors at the API boundary.

## 13. Suggested storage and API boundaries

A lightweight implementation can use an append-only JSON episode store, a separate trajectory store, and a relational index for artifact links. The following operations are proposed interfaces, not implemented endpoints.

| Operation | Result |
|---|---|
| `create_episode(scope, evidence)` | Stable identity and initial revision |
| `append_revision(id, expected_revision, patch)` | New immutable revision or conflict |
| `get_episode(id, revision)` | Exact snapshot |
| `get_as_of(id, cutoff)` | Latest eligible snapshot, or not available |
| `attach_artifact(id, revision, artifact)` | Qualified link or explicit rejection |
| `query_candidates(perspective, features, cutoff)` | Candidate archive memberships |
| `record_outcome(method_execution, evidence)` | Versioned outcome artifact |

Concurrent updates SHOULD use optimistic revision checks. Artifact links MUST identify exact versions. A point-in-time query MUST check availability of the linked artifacts as well as the episode revision. Access controls SHOULD apply to evidence and derived artifacts; shared episode identity does not imply unrestricted sharing of private subject information.

## 14. MVP acceptance tests

| Test | Expected behavior |
|---|---|
| A01 — Stable identity | A correction creates a revision without changing episode identity |
| A02 — Temporal leakage | Evidence available after `as_of` is rejected |
| A03 — Missing data | Unknown reference is not encoded as zero residual |
| A04 — Multiple perspectives | Independent measurements coexist without forced aggregation |
| A05 — Unit mismatch | Incompatible reference-residual computation is rejected |
| A06 — Multiple subjects | Different harm profiles coexist for the same episode |
| A07 — Archive rebuild | Reindexing does not alter source episode evidence |
| A08 — Method boundary | Similarity alone does not authorize method inheritance or execution |
| A09 — Revision reproducibility | Earlier as-of results remain reconstructible |
| A10 — Cross-domain plugin | A second domain can use the core identity and evidence contract |
| A11 — Split and merge | Lineage remains resolvable and duplicate evaluation is prevented |
| A12 — Access control | Unauthorized consumers cannot retrieve protected evidence |

These are proposed acceptance criteria, not completed integration tests. The initial milestone should prioritize A01–A06 and A09 before introducing distributed archives or autonomous response workflows.

## 15. Open extension and research relay

The `extensions` object MAY contain namespaced plugin data. Plugins MUST NOT redefine core identity, temporal semantics, or evidence status. Unknown extensions SHOULD be preserved during round trips. A shared field should be promoted into the core only when evidence from multiple domains demonstrates reusable structural intelligence.

Important open directions include episode boundary discovery, overlapping collective processes, uncertain trigger attribution, multi-granularity aggregation loss, endogenous reference evolution, incremental differential indexing, cross-BU identity reconciliation, and privacy-preserving evidence exchange.

The GERML research relay should test whether this contract can support both market curve pattern matching and collective response intelligence without requiring either domain to discard its specialized representation. The success criterion is qualified reuse, not identical schemas everywhere.

MTE (Minimal Threshold Evolution) concerns local entry and selection conditions in a growing method ecology. MET (Method Evolution and Transfer) concerns method generation, execution, verification, adaptation, and transfer. The episode provides evidence for both research axes without conflating their responsibilities.

## 16. Related research and next specification

- [CORI-001 — Collective Overreaction and Response Intelligence](../papers/CORI-001-Collective-Overreaction-and-Response-Intelligence.md)
- [CORI-007 — Event Sequence and Anchor-Relative Encoding](../papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md)
- [CORI-013 — Multi-Perspective Differential Archiving](../papers/CORI-013-Multi-Perspective-Differential-Archiving.md)
- [CORI-016 — Generalized Event-Residual Method Learning](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md)
- [CORI-017 — Growing Response Methods and Outcome Verification](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md)
- [Fig-001 — CORI Overview](../figures/Fig-001-CORI-Overview.png)
- Next: [SPEC-002 — Reference Channel and Residual Encoding](SPEC-002-Reference-Channel-and-Residual-Encoding.md)

The CRE is deliberately modest: a stable identity, qualified observations, versioned evidence, and open structural links. Its intelligence emerges through the methods and organizations that progressively learn to measure, localize, respond to, and learn from the episode.
