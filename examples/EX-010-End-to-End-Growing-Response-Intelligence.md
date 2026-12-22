# EX-010 — End-to-End Growing Response Intelligence

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 | **Date:** 2026-12-22  
**Status:** Proposed architecture; executable synthetic laboratory, not empirical validation.

## 1. Purpose

This final example connects observation, event-residual encoding, differential archiving, localization, subject preservation, response qualification, execution, verification and intergenerational method learning. The objective is not merely to solve a shortage episode but to leave the next intelligence generation better equipped to respond.

The laboratory uses a new synthetic supply-chain episode rather than claiming to reproduce the numerical results of earlier examples. All loss estimates, permissions, evidence and outcomes are stipulated teaching inputs. No real intervention is performed.

![Growing response method learning](../figures/Fig-012-Growing-Response-Method-Learning.png)

## 2. A story of two generations

A small manufacturer observes a sudden increase in industry orders after a shortage warning. Other buyers continue ordering even after a clarification. The manufacturer cannot establish the complete mechanism behind this collective behavior. It nevertheless needs to preserve production continuity and cash.

Its first response generation retrieves an old alternate-supplier method. The supplier's capacity is unknown, so the method cannot be inherited directly. An independently qualified production-rescheduling method is used in a simulated execution. Its outcome is worse than predicted, but better than a stipulated no-action counterfactual.

The procurement and production Brain Units then propose a smaller, confirmed reservation combined with rescheduling. This child method receives its own qualification and is evaluated on a second episode. The two generations share an intelligence lineage, not an assumption of identical environments.

## 3. The complete intelligence loop

```mermaid
flowchart TD
 A[Observe episode] --> B[Reference and event-residual encoding]
 B --> C[Differential archive and localization]
 C --> D[Subject-centric harm and actionability]
 D --> E[Retrieve and qualify methods]
 E --> F[Independent execution authorization]
 F --> G[Execute or abstain]
 G --> H[Verify outcome and uncertainty]
 H --> I[Archive residuals and evidence]
 I --> J[Generate child methods]
 J --> E
 I --> C
```

Each stage owns a distinct intelligence responsibility. A retrieval success cannot substitute for qualification; qualification cannot substitute for authorization; execution success cannot substitute for causal outcome verification. The loop is a proposed GERML (Generalized Event-Residual Method Learning) instance.

## 4. Observation and reference response channel

The order-pressure index and reference channel are fixed for this teaching run. Day 4 is the decision cutoff. Day 5 onward is unavailable at that cutoff.

| Day | Observed index | Lower | Upper | Signed residual | Event annotation |
|---:|---:|---:|---:|---:|---|
| 0 | 100 | 90 | 110 | 0 | TRIGGER |
| 1 | 130 | 90 | 110 | 20 | ONSET |
| 2 | 170 | 90 | 110 | 60 | ACCELERATION / PEAK (retrospective) |
| 3 | 150 | 90 | 110 | 40 | RE-ANCHOR / DECAY |
| 4 | 140 | 90 | 110 | 30 | DECAY |
| 5 | 115 | 90 | 110 | 5 | DECAY |
| 6 | 100 | 90 | 110 | 0 | STABILIZATION (provisional) |

For observed response y and channel [L,U], define r = y-U if y>U, y-L if y<L, and zero otherwise. The decision-time residual vector is (0,20,60,40,30). Left-hold positive residual area over [0,4) is 120 index-days. The anchor-relative observed vector, using day 0 as anchor, is (0,30,70,50,40). Adjacent deltas are (30,40,-20,-10).

The clarification at day 3 is an externally annotated event, not a causal finding. The remaining residual is a candidate inertia signal. A reference channel is a model, not an oracle of rationality. Its uncertainty, version, construction method and availability time must accompany the encoding. A peak label may only be used once its confirmation is available; the laboratory's search token PEAK is confirmed by day 3.

## 5. Multi-perspective differential archiving and localization

Use one shared episode identity and independent event, anchor, subject-exposure and method-evidence representations. The historical archive contains four synthetic episodes, all available before the decision cutoff.

| Episode | Event signature | Peak anchor delta | Residual vector | Method |
|---|---|---:|---|---|
| H1 | T,O,P,D | 68 | 0,18,58,39,28 | M1 alternate supplier |
| H2 | T,O,P,D | 72 | 0,22,63,42,31 | M2 reschedule |
| H3 | T,O,P,D | 95 | 0,30,85,60,45 | M3 bulk purchase |
| H4 | T,O,R,D | 69 | 0,19,59,41,29 | M4 reversal response |

Here T,O,P,D,R denote trigger, onset, confirmed peak, decay and reversal. The signature is a deliberately lossy projection of the richer VIP event language.

Phase 1 exact signature matching retains H1,H2,H3. Phase 2 anchor filtering retains H1,H2 using absolute peak-anchor difference <=5. Phase 3 Euclidean residual comparison ranks H1 (sqrt(13)) before H2 (sqrt(18)). These are fixed-length, same-unit vectors; irregular or differently scaled series require a qualified correspondence and metric.

A ten-unit anchor partition places H1 in [60,70) and the query in [70,80). Same-cell retrieval would miss H1. The interval [65,75] intersects both cells; searching both and then applying the exact anchor predicate restores it. This is a simple boundary-compensation demonstration, not an implementation of the full SISL Offline Impacting Points Collection (OIPC).

The three phases inherit the MCPMA-2027 search skeleton. Dynamic Filler, full VIP correspondence, scoring trees and distributed Mountain-Echo are extension points, not implemented features. Compare against exhaustive search using the same predicates before claiming retrieval savings or recall guarantees.

## 6. Subject-centric inertia differentiation

The same external order pressure can benefit an inventory-rich distributor, harm a cash-constrained manufacturer, or be immaterial to a firm with a different input material. The manufacturer is the subject in this run.

Its harm model uses a common synthetic loss unit incorporating production interruption and response costs. The preservation contract requires a response budget of 12, minimum cash reserve of 20, completion within 5 days, a conservative net advantage of at least 2, valid quality evidence, permission and a rollback plan.

Actionable Harmful Inertia Localization (AHIL) first identifies a subject link, then harm, evidence supporting the link and a qualified response opportunity. Unknown causality or actionability is retained as unknown, not treated as false. The external collective mechanism remains incomplete; this does not prevent testing a local protective response under explicit assumptions.

## 7. Generation one: method qualification

| Method | Space | Cost | Days | Cash after | Conservative advantage | Evidence | Disposition |
|---|---|---:|---:|---:|---:|---|---|---|
| M1 | Link | 8 | 3 | 24 | 7 | capacity unknown | DEFER |
| M2 | Subject | 5 | 2 | 27 | 4 | sufficient for toy gate | FULL |
| M3 | Subject | 15 | 3 | 17 | 10 | sufficient for toy gate | REJECT |
| M4 | Object | 6 | 2 | 26 | 5 | no authority | REJECT |

M1 is the nearest retrieved method but cannot be directly inherited. M2 is the next retrieved method and passes the toy qualification gate. M3 and M4 are illustrative alternatives examined separately from the retrieval shortlist. FULL means the complete method passes the simplified inheritance contract, not that it is universally safe or authorized.

Two-Ways CCC is represented here by positive applicability evidence and explicit exclusion conditions. Full CCC structures and their algorithms remain outside this small executable kernel. PARTIAL would require an independently qualified component; CONDITIONAL would require an explicit, checkable future predicate. Neither is silently converted to FULL.

## 8. Authorization and simulated execution

A separate simulated authorization record permits only M2 for episode Q1, with a cost ceiling of 5 and an expiry at the end of day 4. The simulated executor checks method identity, episode identity, qualification and authorization before returning a stipulated outcome. In production, the authorization would also bind actor, method version, scope, resource limits and revocation state.

| Outcome field | Planned / predicted | Simulated observed |
|---|---:|---:|
| Execution cost | 5 | 5 |
| Completion days | 2 | 3 |
| Total loss | 44 | 49 |
| No-action loss | 60 | not observable |

The no-action counterfactual is stipulated as [55,65] loss units. The comparative advantage interval is therefore [6,16], not an observed causal effect. Predicted advantage against the midpoint was 16; midpoint estimated realized advantage is 11. The observed total loss includes execution cost, so it must not be added again.

## 9. Four residuals and their learning responsibilities

| Residual | Definition in this run | Value | Learning destination |
|---|---|---|---|
| Execution | actual minus planned duration | +1 day | execution procedure |
| Prediction | actual minus predicted total loss | +5 units | outcome model |
| Comparative-effect | midpoint estimated advantage minus predicted advantage | -5 units | counterfactual and effect model |
| Qualification | required but missing capacity evidence for M1 | unknown capacity | evidence acquisition / method generation |

The first three numerical residuals are not independent evidence: prediction and comparative-effect residuals share the same outcome and midpoint counterfactual. Do not double-count them in a scoring tree. The fourth is a structured evidence gap, not a scalar distance.

A production BU discovers that rescheduling alone cannot eliminate a missing-input bottleneck. A procurement BU requests a smaller reservation with confirmed capacity. The evidence request and revised response are distinct actions. This is the transition from solving a problem to learning a method.

## 10. Generation two: a cooperative child method

M5 combines a smaller confirmed reservation (Link) and revised scheduling (Subject). Its lineage references M1 and M2. It does not inherit their scores or permissions. The proposed joint plan has cost 10, duration 3, cash after 22 and conservative modeled advantage 8. Compatibility and capacity are initially unknown, so M5 is deferred. When the synthetic evidence fixture confirms both, it becomes a FULL candidate under the toy gate.

A second episode Q2 has a comparable event signature and independently qualified subject profile. It receives a new simulated authorization for M5. Its stipulated observed loss is 43 against a separate no-action interval [55,65], giving advantage [12,22]. This is not proof that M5 improves on M2: episodes differ, and their intervals overlap. A paired replay or randomized simulator with matched disturbances is needed for a comparative method claim.

MTE (Minimal Threshold Evolution) describes the proposed local selection pressure: a method must cross viability thresholds before it can participate in the ecology. MET (Method Evolution and Transfer) organizes generation, execution and verification of revised methods. Neither term implies automatic global optimization. Retain viable alternatives, failure boundaries and rollback paths to avoid threshold debt and lock-in.

## 11. Executable laboratory (Python 3, standard library)

Save the following block as `lab.py` and run `python3 lab.py`. The program tests deterministic arithmetic, retrieval, boundary compensation, qualification, authorization and lineage. It does not implement real market or supply-chain operations.

```python
from dataclasses import dataclass, replace
from math import dist, isclose, sqrt

observed = [100, 130, 170, 150, 140, 115, 100]
cutoff = 4

def residual(y, lo=90, hi=110):
    return y-hi if y > hi else y-lo if y < lo else 0

q = [residual(y) for y in observed[:cutoff+1]]
anchor = [y-observed[0] for y in observed[:cutoff+1]]
area = sum(max(0, r) for r in q[:-1])
archive = [
    ('H1', 'TOPD', 68, [0,18,58,39,28], 'M1'),
    ('H2', 'TOPD', 72, [0,22,63,42,31], 'M2'),
    ('H3', 'TOPD', 95, [0,30,85,60,45], 'M3'),
    ('H4', 'TORD', 69, [0,19,59,41,29], 'M4'),
]
p1 = [e for e in archive if e[1] == 'TOPD']
peak = max(anchor)
p2 = [e for e in p1 if abs(e[2]-peak) <= 5]
ranked = sorted(p2, key=lambda e: (dist(q,e[3]), e[0]))
same_cell = [e for e in p1 if e[2]//10 == peak//10]
cells = range((peak-5)//10, (peak+5)//10+1)
compensated = [e for e in p1 if e[2]//10 in cells
               and abs(e[2]-peak) <= 5]

@dataclass(frozen=True)
class Method:
    id: str
    cost: int
    days: int
    cash: int
    advantage: int
    evidence: bool | None
    permission: bool = True
    rollback: bool = True
    parents: tuple = ()

def qualify(m):
    if (m.cost > 12 or m.days > 5 or m.cash < 20
        or m.advantage < 2 or not m.permission
        or not m.rollback or m.evidence is False):
        return 'REJECT'
    return 'DEFER' if m.evidence is None else 'FULL'

m1 = Method('M1',8,3,24,7,None)
m2 = Method('M2',5,2,27,4,True)
m3 = Method('M3',15,3,17,10,True)
m4 = Method('M4',6,2,26,5,True,False)
m5 = Method('M5',10,3,22,8,None,parents=('M1','M2'))
confirmed = replace(m5,evidence=True)

def simulate(m, episode, day, authorization, fixture):
    if (qualify(m) != 'FULL' or authorization is None
        or authorization['method'] != m.id
        or authorization['episode'] != episode
        or day > authorization['expiry']
        or m.cost > authorization['ceiling']):
        return None
    return dict(fixture)

a1 = dict(method='M2',episode='Q1',expiry=4,ceiling=5)
a2 = dict(method='M5',episode='Q2',expiry=4,ceiling=10)
f1 = dict(loss=49,cost=5,days=3)
f2 = dict(loss=43,cost=10,days=3)
o1 = simulate(m2,'Q1',4,a1,f1)
o2 = simulate(confirmed,'Q2',4,a2,f2)

def advantage_interval(loss, counterfactual=(55,65)):
    return tuple(x-loss for x in counterfactual)

assert q == [0,20,60,40,30] and area == 120
assert anchor == [0,30,70,50,40]
assert [e[0] for e in p1] == ['H1','H2','H3']
assert [e[0] for e in ranked] == ['H1','H2']
assert isclose(dist(q,ranked[0][3]),sqrt(13))
assert isclose(dist(q,ranked[1][3]),sqrt(18))
assert [e[0] for e in same_cell] == ['H2']
assert compensated == p2
assert [qualify(m) for m in (m1,m2,m3,m4)] == ['DEFER','FULL','REJECT','REJECT']
assert qualify(m5) == 'DEFER' and qualify(confirmed) == 'FULL'
assert simulate(m2,'Q1',4,None,f1) is None
assert simulate(m2,'Q2',4,a1,f1) is None
assert simulate(m2,'Q1',5,a1,f1) is None
assert simulate(m5,'Q2',4,a2,f2) is None
assert o1['days']-m2.days == 1 and o1['loss']-44 == 5
assert advantage_interval(o1['loss']) == (6,16)
assert advantage_interval(o2['loss']) == (12,22)
assert confirmed.parents == ('M1','M2')
print('18 assertions passed; synthetic laboratory only.')
```

## 12. Archive record and intergenerational inheritance

The following illustrative JSON is a compact record, not a replacement for the normative specifications. Historical versions remain immutable; new evidence produces a new qualification record.

```json
{
  "episode_id": "Q2",
  "decision_cutoff_day": 4,
  "reference_version": "synthetic-channel-v1",
  "method_id": "M5",
  "method_version": 1,
  "parents": ["M1", "M2"],
  "spaces": ["LINK", "SUBJECT"],
  "qualification_history": ["DEFER", "FULL"],
  "evidence": {"capacity": "stipulated-confirmed", "compatibility": "stipulated-confirmed"},
  "authorization": {"scope": "simulation-only", "episode": "Q2", "expiry_day": 4},
  "outcome": {"loss": 43, "counterfactual_interval": [55, 65], "advantage_interval": [12, 22]},
  "validation_status": "synthetic-fixture-only",
  "failure_boundaries": ["capacity withdrawal", "quality failure", "cash reserve breach"],
  "open_residuals": ["causal effect identification", "cross-episode comparability"]
}
```

The archive must preserve failed and deferred methods as well as successful ones. A failed method may contain useful components, but component inheritance requires independent qualification. An evidence update must not retroactively change what was known at an earlier decision cutoff.

## 13. Brain Unit cooperation and GERML transfer

The observation BU owns episode encoding; the archive BU owns localization; the procurement BU owns supplier evidence; the production BU owns scheduling; the finance BU owns cash constraints; the verification BU owns outcome assessment. These are responsibilities rather than a mandatory topology.

A progressive handshake moves from discovery to capability exchange, semantic alignment, task negotiation and commitment. The calling BU translates its request into the receiving BU's perspective. A supplier-capacity assertion and a cash-reserve assertion remain independently typed; their logical conjunction does not require adding their values. Unknown or stale evidence prevents a positive qualification decision. Dissent and provenance remain attached to the response.

For cross-domain transfer, preserve the GERML loop and replace the object adapter, event extractor, anchor selector, reference builder, residual encoder, perspective provider, response method provider, outcome evaluator and constraint provider. A financial episode may share the search skeleton but cannot inherit supplier reservation rules. This is a proposed interface-level transfer, not demonstrated cross-domain efficacy.

## 14. Reader experiments and evaluation roadmap

| Priority | Experiment | Measurement / falsification condition |
|---|---|---|
| P0 | Change reference bounds and anchor | sensitivity of retrieval and harm qualification |
| P0 | Compare exhaustive, same-cell and compensated search | recall, distance computations, latency; report missed candidates |
| P0 | Remove capacity evidence or revoke authorization | no execution of deferred or unauthorized method |
| P0 | Evaluate M2 and M5 on matched simulated disturbances | paired loss difference with uncertainty and resource cost |
| P0 | Introduce correlated residuals and overlapping method effects | no double-counting of evidence or benefit |
| P1 | Replace supply-chain plugins with market plugins | interface changes, transfer failures, independent qualification |
| P1 | Compare independent BUs with cooperative BUs | net benefit after communication cost, diversity and failure recovery |

Use chronological train/test partitions, as-of-time evidence, negative cases and versioned reference channels. Compare against no action, fixed policy, exhaustive nearest-neighbor retrieval, static method selection and non-cooperative BUs. Report preservation violations separately from average loss. No-action is a comparator, not necessarily a safe policy.

## 15. Research high-water mark and relay

**A response is not the end of intelligence production. Its verified outcomes, failures and qualification residuals can become the seeds of the next generation of response methods.**

This laboratory demonstrates a deterministic structural loop with stipulated evidence and outcomes. It does not establish causal intervention efficacy, economic superiority, full Two-Ways CCC, autonomous method generation or distributed collective learning. These remain research hypotheses and implementation tasks.

Related texts:

- [CORI-015 — Two-Ways CCC and Conditional Method Inheritance](../papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md)
- [CORI-016 — Generalized Event-Residual Method Learning](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md)
- [CORI-017 — Growing Response Methods and Outcome Verification](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md)
- [SPEC-006 — Response Method and Inheritance Contract](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md)
- [SPEC-007 — Intervention and Outcome Verification](../specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- [SPEC-008 — Multi-BU Response and Learning Protocol](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md)
- [EX-005 — Event-Residual Differential Archive Lab](EX-005-Event-Residual-Differential-Archive-Lab.md)
- [EX-006 — Historical Response Method Inheritance Lab](EX-006-Historical-Response-Method-Inheritance-Lab.md)
- [EX-009 — Financial Brain Unit Society Lab](EX-009-Financial-Brain-Unit-Society-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

The next research step is to turn this small loop into a controlled experimental platform where competing methods, reference models and cooperation structures can grow without sacrificing subject preservation or evolutionary freedom.
