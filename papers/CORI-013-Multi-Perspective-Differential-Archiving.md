# CORI-013 — Multi-Perspective Differential Archiving

**Collective Overreaction and Response Intelligence (CORI)**  
Part IV — Differential Archiving, Localization, and Growing Method Intelligence  
Version: v0.1.0 | December 22, 2026  
Research status: Proposed architecture and illustrative engineering design; empirical validation pending.

## Abstract

A collective response episode may resemble one historical episode in its event sequence, another in its residual geometry, and a third in its consequences for a particular subject. A single archive organized by one global distance can obscure these differences. This paper proposes Multi-Perspective Differential Archiving (MPDA), an architecture in which independently qualified perspectives organize shared episode identities through their own differential trees, representations, granularity levels, and comparison methods. Euclidean differentiation provides a practical starting point where coordinates are qualified; event-based, metric, and relational structures extend the archive where appropriate. Cross-tree links, local alignment, Two-Ways CCC, and secondary structures support localization without requiring a universal embedding. The archive distinguishes similarity of episodes from qualification of response methods and preserves negative evidence, uncertainty, provenance, and historical information availability. Its longer-term purpose is not merely efficient retrieval but the growth of reusable response intelligence and cooperation among professional Brain Units. The proposed advantages remain testable hypotheses rather than established performance results.

![Differential archiving and multi-phase localization](../figures/Fig-011-Differential-Archiving-and-Multi-Phase-Localization.png)

## 1. A simple story: three different neighbors

Consider a manufacturer observing a sudden shortage of an important component. Orders accelerate, delivery times increase, and customers begin requesting larger inventories. The manufacturer wants to know whether it has encountered a similar situation before and which responses might protect its operations.

Its historical archive contains three episodes:

- Episode A has almost the same sequence of acceleration, peak, and recovery events.
- Episode B has a similar magnitude and duration of delivery delays.
- Episode C has a different market trajectory but the same dependency on a single upstream supplier.

A is a useful neighbor for trajectory recognition. B may help estimate the scale of operational disruption. C may contain the most relevant response method, because the subject's exposure is structurally similar.

Which episode is the nearest neighbor? The question is incomplete until we specify the perspective and the intended operation. An archive that forces all three relationships into one distance may discard precisely the distinction needed for method learning.

CORI therefore proposes that the archive retain multiple qualified organizations of the same historical experience. A historical episode is not copied into multiple independent truths. Its identity is shared, while its representations and relationships remain perspective-specific.

## 2. From storing observations to organizing intelligence

A conventional observation record answers what happened. A response intelligence archive must additionally answer what was known, how the episode was represented, what was compared, which methods were considered, what conditions qualified them, and what subsequently happened.

The architecture separates five responsibilities:

| Responsibility | Stored or computed object |
|---|---|
| Evidence | Observations, timestamps, source and uncertainty |
| Representation | Reference channels, VIP events, anchor-relative residuals |
| Organization | Perspective-specific differential nodes and membership |
| Response | Subject exposure, method candidates and qualification conditions |
| Learning | Outcomes, failures, revisions and inheritance relationships |

This separation permits a representation to change without rewriting the original evidence. It also permits a response method to be rejected without deleting the historical episode that suggested it.

Differential archiving is thus an organization of reusable distinctions, not simply a collection of compressed records.

## 3. The episode as a shared identity

Let an episode E have a stable identifier and a versioned evidence snapshot. A perspective P at granularity G produces a representation:

`X(E, P, G, t) = encode(EvidenceAvailable(E, t), P, G)`

Here t is the information cutoff, not necessarily the time at which the archive is queried. A completed historical episode may contain information unavailable at an earlier decision point. Its completed representation must not be silently substituted for its historical prefix.

An episode can have multiple reference channels, event interpretations, and subject profiles. The archive stores these as qualified views with explicit provenance rather than overwriting one view with another.

A minimum identity layer includes episode ID, event-time interval, observation-time interval, evidence version, source references, and access constraints. Derived representations reference this identity layer. Subject-sensitive records may require separate access permissions and retention rules.

## 4. An open family of archive perspectives

The following perspectives are proposed starting points, not an exhaustive taxonomy.

| Perspective | Example differentiation attributes | Primary use |
|---|---|---|
| Event sequence | VIP types, ordering, missing events | Structural pattern retrieval |
| Residual geometry | Signed peak, area, slope, recovery | Response shape comparison |
| Temporal | Duration, latency, persistence | Intervention-window discovery |
| Distribution | Dispersion, subgroup response, concentration | Heterogeneous group analysis |
| Propagation | Dependency paths, cascade structure | Transmission localization |
| Mechanism | Qualified causal hypotheses and context | Mechanism-aware comparison |
| Subject interaction | Exposure, vulnerability, preservation constraints | AHIL and response qualification |
| Method outcome | Preconditions, costs, outcomes, failures | Conditional method inheritance |

The last perspective is not merely another measurement of the object. It organizes experience about methods. Its records may connect several episodes, and a single episode may support several competing methods.

Different perspectives can use different structures. A Euclidean tree is appropriate for qualified numeric coordinates. A sequence index, graph index, or typed predicate structure may be preferable for other representations. CORI does not require all objects to be forced into Euclidean space.

## 5. Euclidean differentiation as a practical starting point

For an MVP, begin with a small numeric perspective whose units and scaling are declared. For example, residual geometry may contain peak magnitude, duration, and recovery slope. A standardized representation can use training-period scale parameters:

`z_j = (x_j - center_j) / scale_j`

A weighted Euclidean distance is then:

`d_P(x,y) = sqrt(sum_j w_j * (z_xj - z_yj)^2)`

Weights must be nonnegative; zero weights remove dimensions from this comparison. A positive weight for every retained dimension gives a metric on the transformed coordinates. Missing values require an explicit policy; treating them as zero can introduce false neighbors. Pair-dependent omission may destroy metric properties and must not be used with pruning rules that assume a metric without verification.

A differential tree recursively partitions records using selected distinctions. Each node declares its partition rule, scope, summary, evidence coverage, and child relationships. A leaf can retain a small set of episodes for direct comparison.

Possible MVP implementations include a k-d tree, a ball tree, or a simple recursive axis-aligned partition. The research question is not whether these existing data structures are novel. It is whether their perspective-specific organization, cross-perspective cooperation, and method-learning interfaces provide useful comparative advantages for CORI.

## 6. Differential nodes as growing intelligence carriers

A node can begin as a geometric partition and gradually acquire qualified local intelligence:

- Representative episodes and boundary cases.
- Local reference and residual statistics.
- Applicable event interpretations and contextual conditions.
- Candidate response methods and their evidence.
- Negative examples, failed transfers, and unresolved residuals.
- Child-generation and maintenance policies.

These additions must not turn an index partition into an unsupported causal category. A node's statistical summary is evidence about its members, not proof that every member shares a mechanism.

Per-Node Intelligence means that local methods can be proposed, tested, retained, revised, or retired at the node where their evidence is relevant. Parent-to-child inheritance is conditional. A method qualified at a parent may fail in a child because of a newly discovered constraint; a successful child method need not generalize to its siblings.

The archive should preserve these distinctions as explicit contracts rather than implicit assumptions.

## 7. Multi-granularity organization

A five-minute market response, a daily response, and a multi-month cycle are not interchangeable observations. Likewise, an individual, a subgroup, and an entire population may display different behavior.

Granularity is therefore part of the archive key. An aggregation operator A maps a finer representation to a coarser one only when its semantics are declared. For example, integrated signed residuals may be additive over disjoint time intervals under a consistent reference, while peak residuals aggregate by maximum rather than summation. Event order and subgroup dispersion may be lost entirely.

A coarse node can provide low-cost candidate generation. Fine-grained evidence can then verify the candidate. The reverse direction is also useful: local exceptions can reveal that a coarse classification is inadequate.

Granularity relay is a qualified transformation, not an assumption of lossless compression. Each transformation should record information lost, retained, and required for downstream verification.

## 8. Cross-tree alignment without forced unification

Independent trees share episode IDs and may establish additional typed links. Examples include same-episode links, overlapping membership, qualified feature mappings, and conditional method-transfer links.

A mapping from P to Q must declare source and destination versions, applicable context, expected distortion, evidence, and unsupported cases. Pairwise alignment may be possible for only a subset of dimensions. Unaligned perspectives can still cooperate through explicit logical conditions.

For instance, a response method may require both a sufficiently similar event pattern and a qualified subject dependency. These predicates can be evaluated independently:

`eligible = event_match AND subject_dependency_match AND preservation_pass`

This is an example of Unaligned AND: it does not require event edit distance and subject vulnerability to share a numerical scale. Unknown critical conditions produce a deferred decision rather than an automatic pass.

A Scoring Tree with Uncertainty may rank qualified candidates when a meaningful comparison contract exists. Hard constraints remain gates, not compensable low scores.

## 9. Two-Ways CCC and archive localization

The positive direction of Two-Ways CCC seeks relevant common structure and supporting evidence. The complementary direction seeks distinctions that exclude candidates or limit inheritance.

In an archive query, positive evidence might include matching VIP sequences, compatible anchor-relative geometry, and similar subject exposure. Negative evidence might include a different upstream dependency, incompatible time horizon, a missing authorization, or a failed historical response under comparable conditions.

The two directions are not simply opposite signs of a scalar distance. They have different computational responsibilities. Positive evidence expands or prioritizes candidate sets; negative evidence can prune, disqualify, or identify a residual requiring investigation.

Exclusion rules must be qualified. A cheap geometric filter that discards valid neighbors is not automatically an intelligence advantage. The MVP should measure candidate recall, false exclusions, cost, and the effect on downstream method qualification.

## 10. Boundary distortion and secondary intelligence structures

Artificial partition boundaries can separate genuinely close episodes. A query near a cell boundary may have its closest neighbor in an adjacent cell. Cross-tree mappings can introduce additional boundary distortion.

The SISL research program suggests secondary structures to compensate for such limitations. An MVP can compare exact search, neighboring-cell expansion, and a proposed Offline Impacting Points Collection (OIPC). For a declared search radius, offline preprocessing can identify records in neighboring cells whose distance to a target cell is within that radius. A query can consult these lists in addition to its primary cell.

For variable-size blocks, a bidirectional impacting index can record which blocks affect a target block and which target blocks are affected by a source block. This supports incremental maintenance when episodes are inserted, removed, or re-encoded.

Correctness depends on valid geometric bounds, complete relevant neighbor coverage, and current index versions. For nonmetric or learned distances, geometric guarantees may not apply. Exact search remains a useful audit baseline. Offline preprocessing is an economic tradeoff: its storage and maintenance costs must be compared with online savings.

## 11. An illustrative multi-perspective experiment

The following synthetic records use already scaled coordinates. They are not market data. Event mismatch is a simple illustrative dissimilarity, not a validated VIP matching algorithm.

| Episode | Event mismatch to query | Peak | Duration | Subject dependency |
|---|---:|---:|---:|---|
| Query | 0 | 2.0 | 3.0 | single-source |
| A | 0 | 4.0 | 5.0 | diversified |
| B | 2 | 2.1 | 3.2 | diversified |
| C | 3 | 3.0 | 4.0 | single-source |

The event perspective selects A. Euclidean residual geometry selects B, with distance approximately 0.224; C has distance 1.414 and A has distance 2.828. The subject-dependency perspective selects C as the only exact dependency match.

Suppose the historical method associated with C is to qualify an alternate supplier. This method is a candidate, not a recommendation: the new subject must still verify that the alternate supplier is independent, available, authorized, and economically feasible.

A simple reproducible calculation:

```python
from math import dist

query = {"geometry": (2.0, 3.0), "dependency": "single-source"}
records = {
    "A": (0, (4.0, 5.0), "diversified"),
    "B": (2, (2.1, 3.2), "diversified"),
    "C": (3, (3.0, 4.0), "single-source"),
}
by_event = sorted(records, key=lambda k: records[k][0])
by_geometry = sorted(records, key=lambda k: dist(query["geometry"], records[k][1]))
by_dependency = [k for k, v in records.items() if v[2] == query["dependency"]]
assert by_event[0] == "A"
assert by_geometry[0] == "B"
assert by_dependency == ["C"]
```

The example demonstrates why separate retrieval objectives can yield different neighbors. It does not establish that multiple trees outperform a well-designed single index. That requires a controlled comparison.

## 12. A proposed archive record

```yaml
episode_id: CORI-DEMO-013-C
record_version: 1
status: illustrative
snapshot:
  information_cutoff: '2026-01-03T12:00:00Z'
  evidence_version: synthetic-v1
  provenance: generated-teaching-example
views:
  - perspective: residual-geometry
    granularity: daily
    encoder_version: demo-v1
    coordinates: [3.0, 4.0]
    units: standardized
    node_id: geometry-node-07
  - perspective: subject-interaction
    granularity: supplier-dependency
    dependency: single-source
    node_id: dependency-node-02
method_links:
  - method_id: DEMO-ALTERNATE-SUPPLIER
    status: candidate
    required_conditions:
      - independent-upstream-source
      - available-capacity
      - preservation-constraints-pass
    failure_boundaries:
      - shared-upstream-bottleneck
    outcome_evidence: null
```

Node IDs in this record are illustrative. Production records should also carry reference-channel version, uncertainty, missingness, access policy, and lineage. A null outcome is unknown, not evidence of success or failure.

## 13. Archive construction and query algorithm

```text
INGEST(episode, cutoff):
    validate identity, provenance, permissions and cutoff
    preserve immutable evidence snapshot
    for each qualified perspective and granularity:
        encode snapshot using declared reference and encoder
        validate units, uncertainty and missingness
        insert view into its differential structure
        update node summaries and secondary indices
        register typed links to other qualified views
    attach method evidence without asserting transferability

LOCALIZE(query, subject, objective, cutoff):
    select perspectives required by objective and subject
    construct as-of-time query views
    retrieve candidates independently in each selected index
    compensate qualified boundary effects
    apply positive and exclusion evidence
    align only compatible views; preserve unresolved differences
    retrieve candidate methods through typed links
    qualify methods against subject and preservation constraints
    return candidates, evidence, uncertainty and deferred conditions

LEARN(outcome):
    preserve action, baseline, costs and observation evidence
    evaluate outcome with an appropriate causal or predictive design
    record success, failure or inconclusive result
    propose local representation, node or method revisions
    validate revisions against held-out evidence
    version accepted changes; retain rollback lineage
```

This skeleton separates archive retrieval from response authorization. CORI-014 develops localization in greater detail; CORI-015 develops conditional method inheritance. No archive query alone authorizes intervention.

## 14. Growing archives and Brain Unit cooperation

A professional Brain Unit may maintain its own perspective, vocabulary, index, and methods. A calling unit can request relevant evidence through a digital handshaking profile that declares schemas, capabilities, constraints, and mapping responsibilities. Following DSMEI and BUSI, the caller is responsible for qualifying its mapping to the receiving system rather than assuming identical semantics.

An event BU may return a set of candidate episodes; a subject BU may exclude some because of exposure differences; a method BU may propose an adaptation; a verification BU may challenge the supporting evidence. Their cooperation can use Mountain-Echo calling and grouping without centralizing every representation.

A failed query can generate an archive-growth proposal. Perhaps an important perspective is absent, a node is too coarse, a reference channel is stale, or a mapping loses critical information. Such failures should be recorded as structured residuals and evaluated before new structures proliferate.

MTE (Minimal Threshold Evolution) offers a research lens for incremental retention of locally useful structures. MET (Method Evolution and Transfer) concerns the evolution and transfer of methods. The two concepts remain distinct: passing a local retention threshold does not establish general method validity.

## 15. Testable hypotheses and validation design

| ID | Proposed hypothesis | Evaluation |
|---|---|---|
| MPDA-H01 | Independent perspective indices improve task-specific candidate coverage | Compare recall at matched candidate budgets |
| MPDA-H02 | Coarse-to-fine retrieval reduces cost without unacceptable recall loss | Latency, comparisons, recall and memory |
| MPDA-H03 | Qualified exclusion improves method-candidate precision | False exclusion and qualification precision |
| MPDA-H04 | Secondary boundary structures recover missed neighbors economically | Exact-neighbor recall, preprocessing and update costs |
| MPDA-H05 | Subject-interaction views improve response-method qualification | Held-out method applicability and failure rates |
| MPDA-H06 | Residual-driven node growth improves future retrieval or qualification | Chronological evaluation with fixed resource budgets |

Use synthetic episodes with known ground truth first, then historical datasets with documented availability times. Compare against exhaustive search, single-perspective Euclidean retrieval, a standardized joint-vector baseline, DTW where appropriate, and conventional multi-index retrieval. Include ablations for cross-tree links, exclusion rules, boundary compensation, and node-level method evidence.

Report build time, storage, update cost, query latency, recall, precision, uncertainty calibration, and downstream method qualification separately. For response outcomes, use suitable counterfactual or experimental designs; retrieval accuracy is not evidence of intervention effectiveness. Use chronological splits and fit all normalization parameters only on the training period. Retain failed episodes to limit survivorship bias.

## 16. Open residuals and research relay

| Priority | Open direction |
|---|---|
| P0 | Define minimal interoperable episode and perspective contracts. |
| P0 | Identify when independent trees outperform joint representations. |
| P0 | Qualify cross-perspective mappings and uncertainty propagation. |
| P0 | Establish safe pruning and boundary-compensation conditions. |
| P1 | Learn node-specific differentiation and split policies. |
| P1 | Maintain incremental archives under reference-channel evolution. |
| P1 | Develop resource-aware collective localization among Brain Units. |
| P1 | Connect failed method inheritance to archive restructuring without uncontrolled proliferation. |

The first implementation should be small: three perspectives, a shared identity registry, a Euclidean tree, a simple event index, a subject predicate index, and a direct-search baseline. More elaborate structures should enter only when a measured residual justifies them.

Related research areas include multidimensional indexing, metric search, case-based reasoning, multi-view learning, and temporal databases. A formal comparative literature review and empirical novelty assessment remain open tasks. The proposed contribution is their CORI-oriented organization around perspective-specific residuals, subject preservation, and growing response methods, not a claim to have invented these underlying techniques.

## 17. Conclusion

Multi-Perspective Differential Archiving transforms historical collective responses into an organized resource for future intelligence. Its essential principle is that different kinds of similarity should remain distinguishable until a particular operation justifies their alignment.

A shared episode identity enables cooperation; independent differential structures preserve professional distinctions; qualified cross-tree links enable localization; negative evidence protects against inappropriate inheritance; and outcome verification drives controlled growth.

The archive is therefore not a static warehouse of historical responses. It is a proposed growing organization of evidence, distinctions, and reusable methods. Its comparative advantage must be established through explicit validation.

**Research high-water mark:** The same experience may belong to many intelligence structures, and the growth of those structures need not erase their differences.

---

### Research navigation

- Previous: [CORI-012 — Object, Link, and Subject Intervention](CORI-012-Object-Link-and-Subject-Intervention.md)
- Next: [CORI-014 — Two-Phase Localization and Mountain-Echo](CORI-014-Two-Phase-Localization-and-Mountain-Echo.md)
- Foundations: [CORI-007 — Event Sequence and Anchor-Relative Encoding](CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md), [CORI-008 — Multi-Perspective and Multi-Granularity Response Measures](CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md), [CORI-011 — Actionable Harmful Inertia Localization](CORI-011-Actionable-Harmful-Inertia-Localization.md)
- Engineering: [SPEC-005 — Differential Archive and Localization Interface](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md), [EX-005 — Event-Residual Differential Archive Lab](../examples/EX-005-Event-Residual-Differential-Archive-Lab.md)
- Validation: [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

