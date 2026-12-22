# SPEC-005 — Differential Archive and Localization Interface

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 | **Date:** 2026-12-22  
**Status:** Proposed engineering specification; experimental validation pending.

![Differential archiving and multi-phase localization](../figures/Fig-011-Differential-Archiving-and-Multi-Phase-Localization.png)

## 1. Purpose and motivating story

A manufacturer observes a sudden increase in supplier lead times. Its historical archive contains a transport disruption, a demand surge and a temporary reporting error. All three episodes have similar rising curves. Yet the first may justify changing routes, the second renegotiating delivery schedules, and the third checking data quality before acting.

A useful archive must do more than find similar curves. It must make relevant historical intelligence accessible without confusing geometric resemblance, causal evidence and permission to execute a response.

This specification defines a lightweight interface for organizing collective response episodes, locating relevant historical evidence, and forwarding candidate methods for independent qualification. It connects the representations in SPEC-001 through SPEC-004 with the inheritance contract in SPEC-006.

The initial implementation may use ordinary tables and exact search. Differential trees, secondary indexes and distributed Mountain-Echo are replaceable implementations, not prerequisites for a conforming MVP.

## 2. Normative language and responsibility boundaries

MUST indicates a required contract property; SHOULD indicates a recommended default; MAY indicates an optional extension. All requirements are proposed for v0.1.0, not claims of existing implementation.

| Component | Responsibility | Not its responsibility |
|---|---|---|
| Episode store | Immutable episode versions and evidence | Selecting a response |
| Perspective archive | Organizing comparable representations | Establishing universal similarity |
| Localization engine | Retrieving and comparing candidates | Authorizing interventions |
| Secondary index | Recovering candidates missed by primary partitioning | Proving causal equivalence |
| Method registry | Returning versioned candidate methods | Executing them |
| Qualification service | Evaluating applicability and constraints | Replacing subject authorization |

A candidate MUST retain its provenance and qualification status. A retrieval score MUST NOT be interpreted as a probability of successful intervention unless independently calibrated for that purpose.

## 3. Shared identity and independent representation

The primary episode identity is `(episode_id, episode_version)`. A representation identity additionally includes `perspective_id`, `granularity_id`, `encoder_version`, and `reference_version` where applicable. Archive records MUST distinguish these identities.

One episode MAY appear in several independent differential trees: event sequence, anchor-relative geometry, residual trajectory, propagation, subject exposure or mechanism evidence. These are different views of the same episode, not independent observations. Aggregators MUST avoid counting them as independent corroboration.

Each archive declares a perspective contract: measured object, units, coordinate system, temporal support, missing-data policy, normalization, distance function, metric assumptions and version. A distance is meaningful only under that contract. Euclidean distance is a convenient initial choice for aligned numerical features; it is not a universal measure of collective behavior.

## 4. Archive record contract

The following illustrative JSON uses synthetic data and a deliberately small two-dimensional geometric representation.

```json
{
  "archive_id": "ARC-GEOM-01",
  "archive_version": 1,
  "record_id": "AR-001",
  "episode_id": "EP-TRANSPORT-01",
  "episode_version": 1,
  "perspective_id": "anchor-residual-geometry",
  "granularity_id": "daily",
  "encoder_version": "1.0",
  "reference_version": "REF-01:1",
  "metric_id": "euclidean-normalized-v1",
  "feature_names": ["peak_residual_scaled", "duration_scaled"],
  "features": [0.8, 0.6],
  "event_tokens": ["TRIGGER", "ONSET", "PEAK", "DECAY"],
  "node_id": "N-07",
  "observed_until": "2026-10-10T00:00:00Z",
  "available_at": "2026-10-11T00:00:00Z",
  "evidence_snapshot_id": "ES-001",
  "method_refs": ["METHOD-ROUTE:1"],
  "status": "active"
}
```

`available_at` denotes when this representation and its supporting evidence became usable, not merely when the episode occurred. Method evidence has its own availability time. A later outcome MUST NOT leak into an earlier localization or qualification decision.

Feature vectors MUST be finite and dimensionally compatible. Missing values MUST be explicitly represented or excluded according to the perspective contract; they MUST NOT silently become zero. Records without compatible reference versions require a qualified translation or separate comparison.

## 5. Differential tree and per-node intelligence

A differential tree partitions a representation space into progressively finer regions. Each node SHOULD retain its parent, children, partition predicate, bounds, population, representative examples, archive version and provenance. Node-local statistics MAY include common event structures, residual distributions, method candidates and known failure boundaries.

Node-local intelligence is more than a centroid. It can grow through evidence about which distinctions matter to localization and method qualification. A node split SHOULD be justified by a measurable benefit, such as reduced search cost at preserved recall or improved qualification discrimination. A split that merely increases complexity is not evidence of intelligence growth.

MVP implementations MAY use a fixed partition or a k-d tree. Later implementations MAY use variable-size blocks, multiple differential directions or learned partitioning. Any pruning based on distance bounds MUST respect the metric assumptions. Nonmetric scores require separate safe bounds or explicit approximate-search status.

## 6. Secondary structures and boundary compensation

Primary partitioning creates artificial boundaries. A query near a cell edge may be closer to an episode in an adjacent cell than to any episode in its own cell. This is a structural residual of the index, not necessarily a defect in the underlying metric.

Following SISL, an optional Offline Impacting Points Collection (OIPC) can associate a cell with external records likely to affect its queries. A bidirectional impacting index can maintain both impacted-cell-to-record and record-to-impacted-cell mappings. These mappings support incremental invalidation when records or partitions change.

For exact Euclidean radius search, a cell may be excluded only if a valid lower bound exceeds the query radius. OIPC may accelerate candidate collection but MUST NOT be treated as a completeness certificate unless its construction and maintenance guarantee coverage. Approximate OIPC configurations MUST report their recall limitations and provide an exact-search fallback for validation.

Offline construction cost, memory, update amplification and online latency SHOULD be measured separately. A secondary structure is worthwhile only when its combined economics and retrieval quality justify it.

## 7. Localization request and result contracts

A request MUST identify the query representation, decision cutoff, archive version, perspective contract and search budget. It SHOULD include the subject profile and desired method family when the purpose is response learning.

```json
{
  "query_id": "Q-001",
  "episode_id": "EP-CURRENT",
  "as_of": "2026-12-22T12:00:00Z",
  "archive_id": "ARC-GEOM-01",
  "archive_version": 1,
  "perspective_id": "anchor-residual-geometry",
  "granularity_id": "daily",
  "encoder_version": "1.0",
  "reference_version": "REF-01:1",
  "metric_id": "euclidean-normalized-v1",
  "features": [0.75, 0.65],
  "event_tokens": ["TRIGGER", "ONSET", "PEAK"],
  "subject_profile_ref": "SUB-01:1",
  "top_k": 5,
  "search_mode": "exact",
  "max_candidates": 1000
}
```

The result MUST return candidate identities, distances or scores with semantics, evidence references, search coverage status, excluded-candidate counts where available, and unresolved constraints. It MUST distinguish `complete`, `approximate`, `budget_exhausted`, `incompatible` and `unavailable`. Empty results do not prove that no useful historical method exists.

For streaming episodes, event prefixes and observed horizons MUST be compared with compatible historical prefixes. Completed historical trajectories cannot be compared to an unfinished query as though their future segments were already observed.

## 8. Progressive localization pipeline

The CORI interface supports two broad phases: candidate discovery and fine comparison. MCPMA-2027's three-stage organization is a useful specialization within this interface.

1. Qualify query representation and as-of-time snapshot.
2. Search VIP event sequences, using versioned token compatibility and optional Dynamic Filler rules.
3. Apply triggering-anchor framing and geometric filters. Half-Magnitude filtering is optional and requires recall validation; it is not assumed to be a safe bound.
4. Recover boundary candidates using neighboring cells, valid bounds or secondary structures.
5. Perform fine matching using aligned event correspondences, Adjacent-Delta, Anchor-Delta and residual trajectory descriptors.
6. Group evidence by episode identity, retain perspective-specific scores and report uncertainty.
7. Retrieve candidate response methods and forward them to independent qualification under SPEC-006.

An exact mode MUST use only completeness-preserving filters or an exhaustive fallback. A budgeted mode MAY trade recall for cost but MUST expose the tradeoff. Sequence filtering that excludes potentially relevant candidates changes the retrieval target unless its necessity is established by the query contract.

## 9. Two-Ways CCC and inheritance handoff

Localization should expose both supporting commonality and disqualifying differences. The Two-Ways CCC interface records positive compatibility evidence and negative evidence or residuals relevant to the proposed transfer. It is an interface to the SI method, not a complete implementation of CCC.

For example, similar residual geometry supports a route-change method candidate. A missing alternative supplier, a contractual prohibition or a different causal mechanism may defeat its inheritance. Unknown evidence is not equivalent to negative evidence, and absence of a known disqualifier is not proof of applicability.

The handoff MUST preserve the candidate method version, supporting episode, positive evidence, disqualifying evidence, unknown conditions, subject constraints and provenance. SPEC-006 owns the final disposition: full, partial, conditional, defer or reject. None of these dispositions alone constitutes execution authorization.

## 10. Distributed Mountain-Echo interface

A caller may not know which professional archive contains useful intelligence. Mountain-Echo supports calling, echoing, grouping and optional recalling across independent Brain Units.

A call includes the caller's purpose, episode identity, perspective semantics, evidence cutoff, budget and disclosure constraints. Digital Handshaking establishes the recipient's schema, capabilities, constraints and interface versions. Following DSMEI and BUSI, the caller is responsible for qualifying its perspective mapping into the recipient's declared representation.

An echo contains candidate references, local score semantics, evidence availability, mapping residuals, limitations and optional method references. A caller MUST NOT combine scores from different perspectives as though they share a scale. Pairwise alignment may enable specific comparisons; Unaligned AND may retain distinct predicates without forcing a common scalar score. Unknown predicates remain unknown and cannot satisfy mandatory conditions.

Grouping SHOULD preserve disagreements and deduplicate shared evidence. Recalls MAY request finer evidence within budget and authorization. Raw private records need not leave their owning unit; disclosure policy and provenance remain explicit.

## 11. Minimal executable localization kernel

This dependency-free Python example implements exact Euclidean retrieval over a single compatible perspective. It demonstrates temporal eligibility, deterministic ranking and explicit incompatibility exclusion. It does not implement trees, OIPC, event alignment, CCC or distributed calling.

```python
from math import dist, isfinite
from datetime import datetime


def instant(value):
    dt = datetime.fromisoformat(value.replace('Z', '+00:00'))
    if dt.tzinfo is None:
        raise ValueError('timezone required')
    return dt


def localize(query, records, k=2):
    if k < 1:
        raise ValueError('positive k required')
    cutoff = instant(query['as_of'])
    q = query['features']
    if not q or not all(isfinite(x) for x in q):
        raise ValueError('invalid query vector')
    keys = ('perspective_id', 'granularity_id', 'encoder_version',
            'reference_version', 'metric_id')
    hits, excluded = [], {'incompatible': 0, 'future': 0, 'invalid': 0}
    for r in records:
        if any(r[key] != query[key] for key in keys):
            excluded['incompatible'] += 1
            continue
        if instant(r['available_at']) > cutoff or instant(r['observed_until']) > cutoff:
            excluded['future'] += 1
            continue
        v = r['features']
        if len(v) != len(q) or not all(isfinite(x) for x in v):
            excluded['invalid'] += 1
            continue
        hits.append((dist(q, v), r['record_id']))
    hits.sort()
    return {'hits': hits[:k], 'excluded': excluded,
            'coverage': 'complete_eligible_input'}


contract = dict(perspective_id='geometry', granularity_id='daily',
                encoder_version='1', reference_version='R1', metric_id='L2')
query = dict(contract, features=[0.75, 0.65], as_of='2026-12-22T12:00:00Z')
base = dict(contract, available_at='2026-12-01T00:00:00Z',
            observed_until='2026-11-30T00:00:00Z')
records = [dict(base, record_id='A', features=[0.8, 0.6]),
           dict(base, record_id='B', features=[0.4, 0.3]),
           dict(base, record_id='C', features=[0.75, 0.65],
                available_at='2026-12-23T00:00:00Z'),
           dict(base, record_id='D', features=[0.75, 0.65], reference_version='R2')]
result = localize(query, records)
assert [r[1] for r in result['hits']] == ['A', 'B']
assert abs(result['hits'][0][0] - 0.0707106781) < 1e-8
assert result['excluded'] == {'incompatible': 1, 'future': 1, 'invalid': 0}
```

The coverage label applies only to the supplied eligible records, not to all possible historical episodes. Production code must additionally enforce archive snapshot membership, record lifecycle, schema validation and access control. Synthetic distances are not empirical evidence of predictive or intervention performance.

## 12. Proposed service operations

| Operation | Input | Output |
|---|---|---|
| `register_representation` | Episode version, perspective contract, features | Immutable record reference |
| `publish_archive_snapshot` | Record membership, partition and index versions | Snapshot reference |
| `localize` | Qualified request and budget | Ranked candidates and coverage |
| `compare_candidates` | Candidate references, matching contract | Fine comparison and residuals |
| `call_archive` | Handshake and mapped request | Qualified echo or refusal |
| `handoff_methods` | Candidate evidence and subject profile | SPEC-006 qualification request |
| `record_feedback` | Retrieval evaluation and outcome references | Versioned learning evidence |

These are logical operations, not a mandated HTTP protocol. Repeated registration of the same immutable identity SHOULD be idempotent; conflicting content MUST be rejected. Snapshot publication SHOULD be atomic. Errors include `INVALID_SCHEMA`, `PERSPECTIVE_MISMATCH`, `EVIDENCE_NOT_AVAILABLE`, `INDEX_STALE`, `BUDGET_EXHAUSTED`, and `ACCESS_DENIED`. A stale index MAY fall back to exact search rather than silently omit candidates.

## 13. Incremental growth and feedback

New episodes are encoded under existing contracts, then assigned to nodes and secondary indexes. Corrections create new versions rather than rewriting historical evidence. Retired records remain traceable where retention policy permits. Changes to encoders, reference models or metrics require versioned re-encoding or qualified adapters.

Feedback distinguishes retrieval failure, representation failure, method qualification failure and outcome failure. Each failure may motivate a different method-learning experiment. A missed neighbor suggests index repair; a retrieved but inapplicable method suggests a new qualification distinction; a qualified method with poor outcome suggests method or causal-model revision.

MTE (Minimal Threshold Evolution) concerns local entry and viability of candidate structures; MET (Method Evolution and Transfer) concerns method generation, execution, verification and transfer. A new archive structure may enter a local experimental niche without replacing all existing archives. Promotion requires measured benefit and rollback capability.

## 14. MVP acceptance tests

The following are proposed system-level acceptance tests, not completed results.

| ID | Test | Expected behavior |
|---|---|---|
| AT-01 | Duplicate identity | Idempotent registration or conflict rejection |
| AT-02 | Incompatible units/version | Reject or qualified translation |
| AT-03 | Future evidence | Excluded at decision cutoff |
| AT-04 | Missing or nonfinite feature | Explicit invalid status |
| AT-05 | Exact search | Same top-k as exhaustive baseline |
| AT-06 | Boundary neighbor | Recovered in exact mode |
| AT-07 | OIPC update | No stale completeness claim |
| AT-08 | Budget exhaustion | Partial coverage explicitly reported |
| AT-09 | Streaming prefix | No future trajectory leakage |
| AT-10 | Multiple views | Episode evidence deduplicated |
| AT-11 | Cross-BU mapping | Mapping residual retained |
| AT-12 | Conflicting scores | No unjustified scalar aggregation |
| AT-13 | Similar but inapplicable method | Independent qualification rejects or defers |
| AT-14 | Snapshot replay | Same inputs and versions reproduce ranking |
| AT-15 | Unauthorized evidence | Access denied without disclosure |

## 15. Evaluation and comparative baselines

Compare exact Euclidean search, KNN, DTW for compatible trajectories, event-only retrieval, primary differential trees, and trees with secondary compensation. Evaluate recall@k against exact search under the same target metric, candidate reduction, latency, memory, offline build cost, update cost and qualification precision. For downstream response learning, measure out-of-sample utility and failure rates separately from retrieval quality.

Use chronological splits, point-in-time evidence, frozen normalization and reference versions, and controlled ablations. Report results by perspective, granularity and boundary proximity. A higher geometric recall does not automatically imply higher method utility. Distributed evaluation must additionally measure communication cost, mapping error and evidence duplication.

## 16. Open research and relay directions

| ID | Priority | Open direction |
|---|---|---|
| RD-01 | P0 | Elegant event-residual representations that preserve relevant distinctions |
| RD-02 | P0 | Safe pruning and secondary boundary compensation under changing partitions |
| RD-03 | P0 | Separation of similarity and conditional method inheritance |
| RD-04 | P0 | Point-in-time localization with uncertain or endogenous references |
| RD-05 | P0 | GERML shared archive interface and domain-specific plugins |
| RD-06 | P1 | Per-node intelligence and evidence-driven partition growth |
| RD-07 | P1 | Cross-BU Mountain-Echo economics and caller-side mapping |
| RD-08 | P1 | Collective archive learning, governance and evolutionary freedom |

These directions are intended as independently testable Relay opportunities. A contributor may improve a single secondary index, representation or qualification interface without implementing the entire CORI architecture.

## 17. Related specifications and research

- [SPEC-001 — Collective Response Episode](SPEC-001-Collective-Response-Episode.md)
- [SPEC-002 — Reference Channel and Residual Encoding](SPEC-002-Reference-Channel-and-Residual-Encoding.md)
- [SPEC-003 — VIP Event and Anchor Representation](SPEC-003-VIP-Event-and-Anchor-Representation.md)
- [SPEC-004 — Subject Inertia and Harm Profile](SPEC-004-Subject-Inertia-and-Harm-Profile.md)
- [SPEC-006 — Response Method and Inheritance Contract](SPEC-006-Response-Method-and-Inheritance-Contract.md)
- [CORI-013 — Multi-Perspective Differential Archiving](../papers/CORI-013-Multi-Perspective-Differential-Archiving.md)
- [CORI-014 — Two-Phase Localization and Mountain-Echo](../papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md)
- [CORI-015 — Two-Ways CCC and Conditional Method Inheritance](../papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md)
- [CORI-016 — Generalized Event-Residual Method Learning](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md)
- [EX-005 — Event Residual Differential Archive Lab](../examples/EX-005-Event-Residual-Differential-Archive-Lab.md)

Relative links refer to the planned repository layout. The figure and subsequent specifications may not yet exist in a partial checkout.

**Design principle:** Locate relevant historical intelligence economically, preserve the differences that matter, and qualify inherited methods independently of retrieval similarity.
