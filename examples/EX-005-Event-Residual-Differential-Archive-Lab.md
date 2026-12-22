# EX-005 — Event-Residual Differential Archive Lab

**Collective Overreaction and Response Intelligence (CORI)**  
Version: v0.1.0 | Date: 2026-12-22  
Status: Synthetic, reproducible teaching lab; proposed engineering architecture.

## 1. A simple story: finding relevant experience

A workshop observes a sudden increase in orders for a scarce component. The increase is followed by a peak and a gradual decline. Its manager remembers several earlier shortages, but which experience is relevant? Searching by peak order volume alone returns episodes that look similar at one instant but have different temporal structures. Searching by the entire raw curve can be expensive and can confuse changes of scale with changes of behavior.

CORI proposes organizing historical experience through multiple differential perspectives. First locate relevant event sequences, then compare anchor-relative geometry, and finally examine residual trajectories and subject-specific qualification conditions. The purpose is not merely to find a similar curve. It is to find useful historical intelligence economically, while retaining the differences that matter for response.

![Differential archiving and localization](../figures/Fig-011-Differential-Archiving-and-Multi-Phase-Localization.png)

## 2. Learning objectives

After this lab, a reader should be able to construct a small event-residual archive, distinguish adjacent and anchor-relative encoding, reproduce a three-stage localization procedure, diagnose a differential-cell boundary miss, and explain why retrieval similarity cannot authorize a response method.

The lab uses only Python's standard library. All episodes, reference channels, availability times and method conditions are invented. No financial or supply-chain performance claim is made.

## 3. A common episode identity and independent perspectives

Each episode has one stable identity, but can have several representations. A temporal BU may organize onset and decay; a residual BU may organize magnitude and duration; a subject BU may organize exposure and harm. Their archives need not share a tree topology.

| Perspective | Representation | Responsibility |
|---|---|---|
| Event | Ordered VIP labels | Structural sequence search |
| Adjacent | Differences between successive VIP points | Local changes |
| Anchor | Differences relative to trigger | Global episode geometry |
| Residual | Signed distance outside reference channel | Response deviation |
| Subject | Exposure, harm, constraints | Method qualification |

Shared identity enables joins across archives without requiring a universal feature vector. Each representation must declare its perspective, granularity, units, reference version and availability cutoff.

## 4. Synthetic dataset

All observations occur at days 0 through 4, with a trigger at day 0. The reference channel is [90, 110] orders per day at every sample. The target is Q. Historical episodes are assumed available before the query cutoff, except F. The final sample is a recovery observation, not an extra integration interval.

| ID | Observed trajectory | VIP sequence | Available day | Historical method condition |
|---|---|---|---:|---|
| Q | 100, 130, 160, 130, 100 | T,O,P,D,R | 20 | Query subject |
| A | 100, 128, 158, 129, 100 | T,O,P,D,R | 10 | Alternate supplier required |
| B | 100, 131, 161, 132, 100 | T,O,P,D,R | 11 | Inventory buffer required |
| C | 100, 130, 160, 155, 100 | T,O,P,D,R | 12 | Alternate supplier required |
| D | 100, 160, 130, 120, 100 | T,P,D,R | 13 | Different event structure |
| E | 100, 115, 120, 115, 100 | T,O,P,D,R | 14 | Low-amplitude episode |
| F | 100, 130, 160, 130, 100 | T,O,P,D,R | 21 | Future evidence; excluded |

T = TRIGGER, O = ONSET, P = PEAK, D = DECAY, R = RECOVERY. Labels are supplied by a synthetic fixture, not learned by an event detector. The query cutoff is day 20, when its complete five-sample window is assumed available. A live partial episode would require a separate prefix-matching policy.

## 5. Three complementary encodings

For event point i with time t_i and value y_i, define adjacent encoding as (t_i - t_(i-1), y_i - y_(i-1)). Anchor encoding is (t_i - t_0, y_i - y_0). They describe different relationships, although for this fixed complete sequence one can reconstruct either from the other. They are not independent statistical evidence.

For Q the adjacent value deltas are [30, 30, -30, -30]; the anchor value deltas are [0, 30, 60, 30, 0]. For the fixed reference channel, the signed residual is y-110 above the channel, y-90 below it, and zero inside it. Q has residual [0,20,50,20,0]. Its positive area is 90 order-days under left-hold integration, and its positive peak is 50. Negative residuals must remain separately represented rather than canceled by positive ones.

The MVP uses fixed units and exact sample alignment. In general, event time deltas, anchor identity, missing observations, uncertainty and scale transformations must be qualified before comparison. A reference change creates a new representation version, not a silent rewrite of historical evidence.

## 6. Three-stage progressive localization

**Stage 1 — Event Sequence Search.** Exclude unavailable records and require exact VIP sequence equality. This returns A, B, C and E. Dynamic Filler is an optional extension: permitted nonessential events may be skipped under a declared vocabulary and bounded alignment policy. No such skipping is implemented here.

**Stage 2 — Triggering-Anchor Framing.** Require the maximum absolute coordinate difference between anchor vectors to be at most 10 orders/day. This removes C and E. The threshold is a teaching parameter, not an empirically optimal cutoff. It is also not a validated Half-Magnitude rule.

**Stage 3 — Fine Matching.** Compute Euclidean distance between signed residual vectors for the remaining candidates. B has distance sqrt(6), approximately 2.449; A has distance 3. Rank B before A. This ranking is local to the chosen representation and cutoff, not a universal similarity score.

A complete brute-force residual search on the same eligible event family is a useful baseline. The staged procedure can miss relevant candidates when the anchor gate is too strict. Measure that loss rather than assuming that a filter is harmless.

## 7. Differential cells and the boundary problem

Index the peak anchor magnitude with cells of width 10. Q has magnitude 60 and belongs to cell 6, representing [60,70). A has magnitude 58 and belongs to cell 5. B has magnitude 61 and belongs to cell 6. Searching only cell 6 misses A even though A is within the anchor tolerance.

A simple boundary compensation is to visit every cell intersecting the closed query interval [50,70], then perform the exact anchor check. This includes cells 5, 6 and 7. It restores A in this example. This is a one-dimensional teaching analogue of secondary intelligence structures, not an implementation of SISL Offline Impacting Points Collection (OIPC) or a bidirectional impacting index.

For a higher-dimensional differential tree, boundary compensation should have an explicit recall contract. An offline impacting index may store neighboring candidates or node references with validity conditions. Updates must invalidate affected entries when a point, metric, partition or representation changes. Compare the cost of maintenance with the online search savings.

## 8. Reproducible Python lab

Save the following block as `lab.py` and run `python lab.py` with Python 3.9 or later.

```python
from math import sqrt, floor, isclose

seq = ('T', 'O', 'P', 'D', 'R')
q = (100, 130, 160, 130, 100)
rows = [
    ('A', (100,128,158,129,100), seq, 10, 'alternate_supplier'),
    ('B', (100,131,161,132,100), seq, 11, 'inventory_buffer'),
    ('C', (100,130,160,155,100), seq, 12, 'alternate_supplier'),
    ('D', (100,160,130,120,100), ('T','P','D','R'), 13, 'other'),
    ('E', (100,115,120,115,100), seq, 14, 'other'),
    ('F', q, seq, 21, 'alternate_supplier'),
]

def adjacent(y):
    return tuple(b-a for a,b in zip(y,y[1:]))

def anchor(y):
    return tuple(v-y[0] for v in y)

def residual(y, lo=90, hi=110):
    if lo > hi:
        raise ValueError('invalid channel')
    return tuple(v-hi if v>hi else v-lo if v<lo else 0 for v in y)

def distance(a,b):
    if len(a)!=len(b) or not a:
        raise ValueError('unaligned vectors')
    return sqrt(sum((x-y)**2 for x,y in zip(a,b)))

def anchor_gap(a,b):
    if len(a)!=len(b) or not a:
        raise ValueError('unaligned vectors')
    return max(abs(x-y) for x,y in zip(anchor(a),anchor(b)))

def cell(y):
    return floor(max(anchor(y))/10)

def rank(records):
    return sorted((distance(residual(q),residual(r[1])),r[0])
                  for r in records)

eligible = [r for r in rows if r[3]<=20 and r[2]==seq]
framed = [r for r in eligible if anchor_gap(q,r[1])<=10]
ranked = rank(framed)
naive = [r for r in eligible if cell(r[1])==cell(q)
         and anchor_gap(q,r[1])<=10]
peak = max(anchor(q))
cells = range(floor((peak-10)/10),floor((peak+10)/10)+1)
compensated = [r for r in eligible if cell(r[1]) in cells
               and anchor_gap(q,r[1])<=10]

# A separate, deliberately small qualification interface.
subject = {'alternate_supplier': True, 'inventory_buffer': False}
def qualify(requirement):
    value = subject.get(requirement)
    return 'CANDIDATE' if value is True else (
        'REJECT' if value is False else 'DEFER')

assert adjacent(q)==(30,30,-30,-30)
assert residual(q)==(0,20,50,20,0)
assert sum(max(0,v) for v in residual(q)[:-1])==90
assert [r[0] for r in eligible]==['A','B','C','E']
assert [r[0] for r in framed]==['A','B']
assert ranked[0][1]=='B' and isclose(ranked[0][0],sqrt(6))
assert ranked[1]==(3.0,'A')
assert [r[0] for r in naive]==['B']
assert rank(compensated)==ranked
assert qualify('inventory_buffer')=='REJECT'
assert qualify('alternate_supplier')=='CANDIDATE'
assert qualify('unknown')=='DEFER'
print('Exact event candidates:', [r[0] for r in eligible])
print('Fine ranking:', ranked)
print('Same-cell candidates:', [r[0] for r in naive])
print('Compensated candidates:', [r[0] for r in compensated])
print('Method qualification:', [(r[0],qualify(r[4])) for r in framed])
```

Expected fine ranking: B (2.44949), A (3.0). Same-cell search returns B only; compensated search returns A and B. The closest historical episode B fails the toy subject gate, whereas A becomes a candidate. Neither candidate is authorized to execute.

## 9. A portable archive record

```json
{
  "episode_id": "A",
  "representation_version": "1.0",
  "evidence_status": "synthetic",
  "available_day": 10,
  "perspective_id": "order-response-daily",
  "unit": "orders/day",
  "reference_version": "fixed-channel-v1",
  "reference_bounds": [90, 110],
  "vip_sequence": ["T", "O", "P", "D", "R"],
  "anchor_event": "T",
  "anchor_deltas": [0, 28, 58, 29, 0],
  "adjacent_deltas": [28, 30, -29, -29],
  "signed_residual": [0, 18, 48, 19, 0],
  "differential_cell": 5,
  "method_ref": "DEMO-ALTERNATE-SUPPLIER-v1",
  "method_requirements": ["alternate_supplier"],
  "execution_authorized": false
}
```

The record is illustrative, not a replacement for the full SPEC-001 through SPEC-006 contracts. A production record should include source provenance, event timestamps, availability timestamps, missingness, subject-independent representation identifiers, method evidence and versioned qualification contracts.

## 10. From localization to method learning

B and A are close in the response space but different in the subject-method space. The query subject has an alternate supplier but no inventory buffer. B's historical method therefore fails one required condition. A's method passes the single toy condition, but its cost, reliability, authority, outcome evidence and third-party effects remain untested.

Two-Ways CCC provides a proposed interface for organizing positive transferable evidence and negative exclusions. The toy Boolean gate illustrates only one small responsibility of that interface. It does not implement the full CCC algorithm. Unknown evidence should produce DEFER, not a fabricated positive match. Partial or conditional inheritance may become appropriate if independently qualified components can be isolated.

A failed qualification can drive method learning: identify the missing resource, search for a substitute Link, or generate a modified response method and verify it independently. Do not remove a failed gate merely to increase the acceptance rate.

## 11. Multi-perspective and distributed extension

A caller may ask a temporal BU for similar VIP sequences and a residual BU for similar signed trajectories. A subject BU evaluates the resulting methods against its own preservation contract. Each BU returns episode identity, representation version, comparison conditions, evidence and exclusions. Caller-Side Perspective Mapping translates the request into the recipient's declared schema. Mountain-Echo may organize the discovery and return of qualified local evidence.

Pairwise alignment should precede numerical comparison. Where alignment is unavailable, preserve the separate conditions using an Unaligned AND rather than inventing a shared scalar. The caller can require both a temporal qualification and a subject qualification without asserting that their scores share units.

## 12. Validation plan and baselines

| Experiment | Baseline or comparison | Metric |
|---|---|---|
| Event filtering | Exhaustive eligible search | Recall of qualified targets; candidates retained |
| Anchor framing | No anchor gate | Recall@k, candidate reduction |
| Cell compensation | Same-cell search | Boundary recall, additional comparisons |
| Fine matching | Raw Euclidean, DTW, KNN | Retrieval quality under declared ground truth |
| Qualification | Similarity-only selection | False inheritance and deferral rates |
| Incremental maintenance | Full rebuild | Update cost, stale entries, query latency |

For larger datasets, separate tuning and test episodes chronologically; freeze the reference version and feature parameters at query time. Report recall and latency distributions, not just averages. Measure index construction and maintenance costs separately from query cost. DTW requires a declared warping policy; it is not implemented here. The tiny dataset demonstrates correctness of specific operations, not scalability or superiority over baselines.

## 13. Open research and Relay exercises

1. **P0 — Representation growth:** add duration and signed negative residual features; test whether they improve retrieval of qualified methods rather than merely curve similarity.
2. **P0 — Boundary compensation:** generate points around multiple cell boundaries and compare exhaustive retrieval with neighbor search. Extend toward SISL OIPC only after specifying an exact or approximate recall contract.
3. **P0 — Dynamic Filler:** insert nonessential VIP events and test bounded sequence alignment against exact matching. Record false matches and missed important events.
4. **P0 — Anchor qualification:** compare trigger-relative and peak-relative encodings, including uncertain trigger identity and multiple anchors. Do not use a future peak in a live query.
5. **P0 — Conditional inheritance:** introduce unknown supplier reliability and incompatible method constraints. Compare similarity-only ranking with independently qualified methods.
6. **P1 — Distributed localization:** give two BUs independent archives and measure the benefit and cost of Caller-Side Mapping and qualified echoes.
7. **P1 — GERML transfer:** replace order volume with a market or service-demand response adapter while preserving the shared localization interface. Requalify units, reference channels, event semantics and domain methods independently.

## 14. Conclusion and reading path

The archive is not simply a store of curves. It is an evolving organization of historical intelligence. Differential localization should reduce unnecessary comparison, secondary structures should compensate for partition-induced distortions, and method qualification should preserve the conditions under which experience can be inherited.

**Locate economically. Preserve meaningful differences. Qualify independently. Learn from the residuals of localization and inheritance.**

Read [CORI-013](../papers/CORI-013-Multi-Perspective-Differential-Archiving.md), [CORI-014](../papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md), [SPEC-005](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md), and [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md). Continue with [EX-006](EX-006-Historical-Response-Method-Inheritance-Lab.md). Figure and cross-document links follow the planned repository layout and require release-time verification.
