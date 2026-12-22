# CORI-014 — Two-Phase Localization and Mountain-Echo

**Collective Overreaction and Response Intelligence (CORI)**  
Version: v0.1.0 | Research initiation: 2026-12-22  
Status: Proposed architecture and illustrative algorithm; experimental validation pending.

![Differential archiving and multi-phase localization](../figures/Fig-011-Differential-Archiving-and-Multi-Phase-Localization.png)

## Abstract

A growing archive of collective response episodes is useful only if a subject can economically discover the experience relevant to its current situation. This paper proposes two complementary mechanisms: Two-Phase Localization and Mountain-Echo Intelligence. The former separates inexpensive candidate localization from qualified local comparison; the latter distributes a calling intention across independently organized intelligence structures and collects typed, evidence-bearing echoes. Together they connect multi-perspective differential archives to subject-centric response and conditional method inheritance. The architecture preserves independent perspectives, explicitly distinguishes episode similarity from method applicability, and treats missing evidence and boundary distortion as research residuals. A synthetic example and an executable miniature illustrate the proposed computation, without claiming empirical superiority.

## 1. A simple story: finding the right experience

A small manufacturer observes an unusual increase in component delivery delays. Its archive contains thousands of episodes: port congestion, supplier outages, seasonal demand, speculative inventory accumulation, and ordinary scheduling variation. The manufacturer cannot afford to examine every episode in detail before deciding how to protect production.

It first asks a simple question: which historical response trajectories resemble the current trajectory? A low-cost search locates several regions of the delivery-delay differential tree. But similar curves do not necessarily imply similar causes or useful responses. A supplier substitution that worked during a local outage may fail when both suppliers depend on the same upstream facility.

The manufacturer therefore asks more specialized questions. A supply-network unit checks shared dependencies. An inventory unit evaluates available buffers. A response-method unit retrieves previously qualified methods. Each returns evidence from its own perspective, rather than pretending to solve the entire problem.

The first operation is localization; the second is a distributed calling and echoing process. Their combination makes the archive a working intelligence structure rather than a passive collection of records.

## 2. Intelligence responsibilities and boundaries

CORI-013 establishes independently organized differential archives. CORI-014 concerns how those archives are called and searched. CORI-015 will concern whether methods discovered through this process can be inherited.

These are distinct responsibilities:

| Responsibility | Input | Output |
|---|---|---|
| Candidate localization | Query and inexpensive descriptors | Candidate nodes or episodes |
| Local comparison | Candidate and detailed evidence | Qualified similarity and residuals |
| Distributed calling | Calling intention and receiver profiles | Typed echoes |
| Echo grouping | Evidence-bearing echoes | Candidate evidence groups and conflicts |
| Method qualification | Candidate method and subject conditions | Accept, reject, or defer |

No stage is authorized to infer causal validity merely from geometric similarity. No echo automatically authorizes an intervention. The intended output is a smaller, better characterized work space for subsequent intelligence operations.

## 3. The localization query

Let an episode query be represented by

`Q = (E, A, R, P, G, S, C, T, B)`

where E is the VIP event sequence, A the anchor-relative descriptors, R the directional residual trajectory, P the requested perspective, G the granularity, S the subject profile, C the contextual constraints, T the evidence cutoff time, and B the computational budget.

The query need not specify every field. Missing fields are represented explicitly, with qualification requirements attached to the intended use. A descriptive search may tolerate an unknown mechanism; a consequential response method may require evidence that the same mechanism or relevant causal conditions hold.

A query also declares its objective: recognition, anticipation, adaptation, intervention preparation, or method learning. The objective determines the necessary evidence and the acceptable cost of search. An urgent protective decision may favor a fast, conservative candidate set; an offline research task may favor exhaustive examination.

## 4. Phase I — economical candidate localization

Phase I uses inexpensive representations to identify promising differential regions. The MVP begins with Euclidean descriptors derived from CORI-006 and CORI-007, such as normalized residual peak, duration, signed area, anchor displacement, and coarse event signature.

For a declared feature scaling vector `s`, a simple distance is

`d1(q,x) = sqrt(sum_j ((q_j-x_j)/s_j)^2)`.

Scaling is fitted on historical training evidence only. Units, missing values, and feature versions must be compatible. A zero or missing scale requires explicit handling, not silent division.

A differential tree may store bounding boxes, representative descriptors, episode identifiers, and local evidence summaries. For Euclidean boxes, a lower bound on distance can support safe pruning relative to a declared radius. Heuristic representative distances, by contrast, do not guarantee safe pruning. A search budget or top-k cutoff can lose relevant candidates and must be recorded.

VIP sequence filters can provide another inexpensive route into the archive. Adjacent-Delta and Triggering-Anchor descriptors need not be collapsed into one vector. The union of several candidate routes is a reasonable recall-oriented MVP; intersections are appropriate only when the conditions are qualified as necessary.

The output is a candidate set with provenance, search cost, and an explicit indication of whether the search was exhaustive, bounded, or heuristic.

## 5. Phase II — local fine comparison

Phase II retrieves detailed evidence for the candidates. It compares event correspondence, anchor-relative geometry, residual trajectories, reference-channel versions, and contextual compatibility. A comparison can return several component distances rather than one universal score.

For example, event edit distance, normalized anchor distance, and a time-aligned residual distance can form a local scoring tree. Dynamic time warping may be used as a baseline or an optional local comparator when temporal deformation is meaningful. It must not erase an intervention deadline or align events that have incompatible meanings.

The result is a typed comparison record containing shared structure, directional differences, uncertainty, and unresolved conditions. Two-Ways CCC provides the proposed SI framework for identifying common evidence and differences in both directions. A candidate can resemble the query geometrically while containing an incompatible dependency or missing a critical prerequisite.

The two phases describe responsibilities, not a restriction to exactly two computational passes. MCPMA-2027's Event Sequence Search and Triggering-Anchor Framing can both contribute to coarse localization; Fine Matching contributes to local qualification. Their particular ordering and filters remain plugin-dependent.

## 6. Differential boundaries and secondary intelligence

Artificial partition boundaries can separate nearby episodes. A query near the edge of a cell may have its nearest relevant neighbor in an adjacent cell. Searching only the containing cell is therefore not generally reliable.

SISL offers proposed secondary structures for this problem: Impacting and Impacted Zones, Offline Impacting Points Collection (OIPC), and bidirectional impacting indexes. An offline process can associate a cell with relevant points from neighboring cells. Online localization then examines the primary cell together with qualified supplemental candidates.

For a Euclidean radius search, exact box-distance bounds provide a useful baseline against which such supplemental indexes should be tested. OIPC is not automatically complete: its radius, metric, update policy, and coverage contract must be declared. Stale entries require version checks. Index maintenance cost must be counted alongside online savings.

The general principle is that primary differentiation and boundary compensation have separate intelligence responsibilities. Their combination should be evaluated rather than assumed superior.

## 7. Mountain-Echo as distributed localization

Mountain-Echo Intelligence supplies an organizational mechanism for calling independent archives and intelligence units. The metaphor is simple: a caller sends an intention into an organized environment, relevant structures respond, and the caller groups the echoes into a useful next-stage work space.

A Calling Driver is more than a natural-language prompt. It may include an event signature, a residual vector, a subject-preservation constraint, a query budget, and an evidence contract. The receiver decides whether its local capabilities qualify it to respond.

A receiver may perform its own Two-Phase Localization. Another may return a previously computed evidence summary. A third may declare that it cannot interpret the query. These are all legitimate echoes. Silence is not negative evidence.

The basic cycle is Calling–Echoing–Grouping, followed when useful by a more focused Recalling operation. Recalling must have a termination rule: a maximum number of rounds, a cost budget, a deadline, or insufficient expected information gain.

## 8. Cross-system calling and perspective translation

Independent Brain Units may organize the same episode using different local perspectives. A delivery-delay unit may use hours, a production unit may use lost output, and a risk unit may use probabilities of violating a preservation constraint. Direct comparison of their numbers is meaningless without a qualified mapping.

Following DSMEI and BUSI, a Digital Handshaking Profile can declare schema, capabilities, local perspectives, supported operations, constraints, evidence access, and version information. The caller bears responsibility for mapping its intention into a receiver-compatible representation, with receiver assistance where needed.

A translation may be deterministic, learned offline, or supplied by a specialist unit. It must expose uncertainty and failure conditions. A mapping that is useful for descriptive localization may be inadequate for method inheritance.

Pairwise alignment is preferred where justified. Where perspectives remain unaligned, an Unaligned AND can combine typed predicates without forcing their underlying measures into a common numeric space. For instance, a trajectory match AND sufficient inventory AND verified supplier independence can be evaluated as separate conditions. Unknown conditions remain unknown.

## 9. Echo contracts and grouping

An echo should carry enough information to support subsequent verification. The following is an illustrative contract, not a finalized interoperability standard.

```yaml
echo_id: ECHO-014-001
query_id: Q-014-001
receiver_id: supply-network-unit
perspective: upstream-dependency
schema_version: '0.1.0'
status: partial
candidate_episode_ids: [EP-B]
evidence:
  - predicate: alternate_supplier_independent
    value: unknown
    reason: upstream facility not verified
as_of: '2026-12-22T10:00:00Z'
comparison:
  mapping_status: qualified_for_dependency_check
  similarity_score: null
limitations:
  - no causal intervention estimate
next_call: upstream-facility-verification
```

Grouping joins echoes by shared episode identity, compatible context, and declared evidence relationships. It must retain disagreements and distinguish independent evidence from duplicated reports derived from the same source. A majority of echoes is not necessarily a majority of independent observations.

An echo can support, contradict, defer, or decline a requested qualification. The caller records the difference between an explicit rejection and an unavailable receiver. This distinction is essential for growing intelligence: unavailable evidence may motivate a new capability rather than an exclusion.

## 10. A synthetic numerical experiment

Consider a current episode with normalized descriptors `(peak=0.8, duration=0.6)`. Five historical episodes are available. The following numbers are invented for illustration.

| Episode | Peak | Duration | Euclidean distance | Alternate supplier independent? |
|---|---:|---:|---:|---|
| A | 0.7 | 0.6 | 0.100 | No |
| B | 0.8 | 0.8 | 0.200 | Unknown |
| C | 0.5 | 0.5 | 0.316 | Yes |
| D | 0.9 | 0.6 | 0.100 | Yes |
| E | 0.1 | 0.2 | 0.806 | Yes |

Phase I selects candidates within radius 0.35: A, B, C, and D. Phase II examines their detailed event and dependency evidence. Suppose A and D have similar event sequences, B has a plausible sequence but incomplete dependency evidence, and C has a different trigger class.

A network echo excludes A from inheritance of a method requiring independent suppliers. B is deferred for additional verification. C remains an archived experience but is not a strong candidate under the declared event criterion. D proceeds to method qualification. D is not thereby proven to be the best response: costs, authority, current capacity, and expected outcomes still need evaluation.

If a differential boundary at peak 0.85 separates D from the query's cell, a containing-cell-only search misses D. A neighboring-cell search or qualified secondary index restores it. This example illustrates why geometry, boundary coverage, and method qualification must remain distinct.

## 11. Executable miniature

The following Python example uses exhaustive coarse filtering as a transparent reference implementation. A differential index can later replace that scan while preserving the output contract.

```python
from math import hypot

query = (0.8, 0.6)
episodes = [
    ('A', (0.7, 0.6), True, False),
    ('B', (0.8, 0.8), True, None),
    ('C', (0.5, 0.5), False, True),
    ('D', (0.9, 0.6), True, True),
    ('E', (0.1, 0.2), True, True),
]

def coarse_search(query, episodes, radius):
    candidates = []
    for eid, x, event_match, independent in episodes:
        d = hypot(query[0] - x[0], query[1] - x[1])
        if d <= radius:
            candidates.append((d, eid, event_match, independent))
    return sorted(candidates)

def local_qualification(candidate):
    d, eid, event_match, independent = candidate
    if not event_match or independent is False:
        return eid, 'reject_for_this_method'
    if independent is None:
        return eid, 'defer'
    return eid, 'candidate_for_method_qualification'

results = dict(local_qualification(c)
               for c in coarse_search(query, episodes, 0.35))
assert results['A'] == 'reject_for_this_method'
assert results['B'] == 'defer'
assert results['C'] == 'reject_for_this_method'
assert results['D'] == 'candidate_for_method_qualification'
assert 'E' not in results
```

The miniature does not implement a differential tree, a distributed transport, or a causal model. Its purpose is to make the separation of responsibilities testable before optimizing the infrastructure.

## 12. Integrated algorithm skeleton

```text
LOCALIZE(query, archive_registry, budget):
    freeze evidence cutoff and query contract
    discover qualified perspectives and receiver profiles
    translate calling driver for each qualified receiver
    dispatch calls under deadline and budget
    for each responding receiver:
        locate coarse candidate regions
        add qualified boundary-compensation candidates
        retrieve detailed evidence for selected candidates
        perform local comparison and two-way evidence checks
        return typed echo with provenance and coverage
    group echoes by episode and evidence relationship
    preserve conflicts, missing evidence, and exclusions
    if critical uncertainty remains and budget permits:
        issue focused recalling requests
    return candidate episodes, evidence groups,
           search coverage, cost, and unresolved conditions
```

A separate method qualification operation consumes the result. It may reject all candidates or request a new localization perspective. This is a valid outcome, not a search failure by definition.

## 13. Growing localization intelligence

Localization itself is a method-learning object. When an important historical episode is missed, the system should distinguish causes: inadequate event language, poor descriptor scaling, differential boundary distortion, an unqualified perspective translation, or a restrictive budget.

These residuals can drive new candidate methods: adding a descriptor, adjusting a local index, creating a secondary structure, learning a caller-side mapping, or recruiting a specialized Brain Unit. Each candidate modification should be compared against a versioned baseline on held-out episodes. Improvements in recall must be weighed against latency, memory, maintenance, and false qualification costs.

NCII provides a conceptual route for conditional inheritance of useful local methods. FIU offers a possible organization of reusable calling and localization workflows. MET concerns method evolution and transfer, while MTE means Minimal Threshold Evolution and concerns threshold-based selection. These are complementary research responsibilities, not interchangeable terms.

## 14. Computational economics and operational safeguards

A full scan of N episodes with a detailed comparison cost c2 has approximate comparison cost N*c2. A two-phase design has cost C_index + k*c2 + C_boundary + C_call, where k is the number of detailed comparisons and the other terms represent index lookup, boundary compensation, and distributed calling. Offline construction and maintenance must also be amortized over actual usage.

The architecture is beneficial only when its total cost and quality trade-off improve on the declared baseline. Small archives may favor a direct scan. Highly overlapping partitions or expensive translation may eliminate the expected savings. Distributed calling may increase latency when receivers are slow or unavailable.

Practical safeguards include evidence cutoffs, versioned mappings, receiver authentication, access control, bounded fan-out, deduplication, timeouts, and explicit abstention. Subject-preservation constraints remain hard gates where required. Search and response authority are separate: a receiver authorized to retrieve evidence is not automatically authorized to execute an intervention.

## 15. Testable hypotheses and MVP validation

| ID | Proposed hypothesis | Evaluation |
|---|---|---|
| LOC-H01 | Two-phase search can reduce detailed comparisons at comparable recall | Recall@k, latency, total cost versus exhaustive search |
| LOC-H02 | Boundary compensation can recover relevant cross-cell candidates | Boundary-stratified recall and maintenance cost |
| LOC-H03 | Multiple qualified perspectives improve relevant candidate coverage | Single versus multi-perspective ablation |
| LOC-H04 | Typed echoes reduce unsupported method qualification | False acceptance and defer rates versus untyped retrieval |
| LOC-H05 | Focused recalling improves evidence completeness under a budget | Information gain, latency, cost, unresolved prerequisites |
| LOC-H06 | Residual-driven localization updates improve future retrieval | Chronological held-out evaluation and rollback comparison |

Start with synthetic episodes and known nearest neighbors. Compare exhaustive Euclidean search, a standard spatial index, and the proposed differential organization. Add event matching and boundary cases before introducing distributed units. Evaluate method qualification separately from retrieval recall. Finally use historical point-in-time episodes with chronological splits and realistic operational costs. No hypothesis is validated by the miniature above.

## 16. Open residuals and research relay

| Direction | Priority | Open question |
|---|---|---|
| RD-014-01 | P0 | Which descriptors preserve response-relevant neighborhoods across domains? |
| RD-014-02 | P0 | Which pruning conditions guarantee coverage, and which are only heuristics? |
| RD-014-03 | P0 | When does OIPC outperform ordinary neighboring-cell search after maintenance costs? |
| RD-014-04 | P0 | How should caller-side mappings expose uncertainty and qualification boundaries? |
| RD-014-05 | P0 | How can echoes distinguish duplicated evidence from independent corroboration? |
| RD-014-06 | P1 | How should calling paths and budgets evolve through method learning? |
| RD-014-07 | P1 | How can asynchronous Brain Units preserve useful disagreement and avoid recursive call storms? |
| RD-014-08 | P1 | Which localization interfaces transfer unchanged from MCPMA to CORI and other GERML plugins? |

Relevant research baselines include spatial indexing, approximate nearest-neighbor retrieval, case-based reasoning, distributed information retrieval, and federated query planning. These are comparison families, not claims of novelty over their existing implementations. A systematic related-work and benchmark study remains open.

## 17. Conclusion

Two-Phase Localization and Mountain-Echo address complementary dimensions of intelligence: economical search within organized structures and qualified calling across independent structures. Their integration can turn a multi-perspective archive into a distributed, growing resource for response intelligence.

The important distinction is that finding a similar episode, obtaining a relevant echo, qualifying a response method, and verifying its outcome are separate operations. Preserving these boundaries allows the system to learn from both successful retrieval and unresolved residuals.

The next research step is to develop Two-Ways CCC and conditional method inheritance as the bridge from localized experience to reusable response intelligence.

### Repository navigation

- Previous: [CORI-013 — Multi-Perspective Differential Archiving](CORI-013-Multi-Perspective-Differential-Archiving.md)
- Next: [CORI-015 — Two-Ways CCC and Conditional Method Inheritance](CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md)
- [Differential Archive and Localization Interface](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md)
- [Event-Residual Differential Archive Lab](../examples/EX-005-Event-Residual-Differential-Archive-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

Related research relays: MES-SI, DSMEI, BUSI, SISL, MCPMA-2027, NCII, FIU, MET, and GERML. Relative links target the planned CORI repository layout and may require later release-time verification.
