# EXT-003 — Intervention Windows and Actionability Evolution

**Collective Overreaction and Response Intelligence (CORI)**  
Version: v0.1.0 | December 22, 2026  
Status: Proposed research extension; synthetic executable illustration, not empirical validation.

## Abstract

An actionable harmful inertia is not necessarily actionable at every moment. Its response opportunities depend on the evolution of the object, the subject, their interaction links, available methods, evidence, resources, and authorization. This extension introduces intervention windows as method-specific temporal qualification structures and treats the evolution of actionability as an independent intelligence object. It connects temporal localization, subject preservation, conditional method inheritance, and residual-driven method generation. A small supply-chain experiment illustrates how an early evidence request can create a later response opportunity without changing the external collective inertia. The objective is not universal intervention, but a growing, qualified, and reversible space of possible responses.

## 1. A simple story: the supplier that becomes available too late

A factory observes a collective rush to purchase a scarce component. Its existing supplier is overloaded. The factory cannot legitimately control the purchasing decisions of other firms. Its own production buffer, however, will be exhausted soon.

Three possible responses are available: reserve capacity from an alternate supplier (Link), reschedule production (Subject), or request coordinated changes in the market (Object). Each has a different preparation time, cost, evidence requirement, and effective response horizon.

The alternate supplier might have capacity, but capacity and quality have not yet been confirmed. Waiting for certainty can consume the very time needed to use the alternative. Requesting evidence early may preserve an opportunity that would otherwise disappear. Rescheduling may buy time, but may also consume resources needed for other commitments.

The intelligence problem is therefore not merely which method is best. It is which method can become qualified, when it can become effective, and what future options are preserved or destroyed by preparing it.

## 2. From static actionability to a temporal relation

Let the decision state at time t be

```text
X(t) = <O(t), S(t), L(t), E(t), R(t), C(t), M(t)>
```

O is the object state, S the subject state, L the interaction link, E the available evidence, R the resources, C the constraints, and M the method library. Each is versioned and observed with an explicit as-of timestamp.

For method m, define Q(m,t) as its qualification disposition at time t: PASS, FAIL, or UNKNOWN. PASS means the specified qualification gates are satisfied; it is not authorization. FAIL means a known disqualifying condition exists. UNKNOWN means necessary evidence is missing or stale.

Define the qualified method set A(t) = {m : Q(m,t) = PASS}. A(t) is subject-specific and perspective-specific. It need not grow monotonically. A supplier may withdraw, a budget may shrink, or a previously valid model may become unreliable.

Maintain three distinct sets: known qualified methods, unresolved candidates, and known excluded methods. A missing candidate is not evidence that no response exists. The archive and the method generator are incomplete.

## 3. Intervention windows

For a proposed initiation time s, let p(m,s) be preparation and execution latency, and e(m,s) = s + p(m,s) the first effective time. A method may have a duration, expiry, and rollback latency as well.

A simplified qualification window is

```text
W_m = {s : Q(m,s) = PASS,
           e(m,s) <= D_m(s),
           preservation constraints hold over the modeled horizon,
           conservative net advantage >= theta_m}
```

D_m is a method-specific latest effective time, not a universal event deadline. The inequality is inclusive in this example; an application must specify its boundary convention. In a dynamic system, W_m may contain several disjoint intervals. It may also be empty.

Separate four temporal structures:

- Evidence window: when evidence can be obtained and remains valid.
- Initiation window: when a qualified method can begin.
- Effect window: when the method can still materially reduce harm.
- Recovery window: when rollback or restoration remains possible.

A forecast window is a candidate structure, not a promise of future qualification. Revalidate at initiation and at material changes during execution. A window computed retrospectively using future observations is not a valid historical decision record.

## 4. Harm trajectories and conservative advantage

Following [EXT-002](EXT-002-Inertia-Harm-Trajectory-Channels.md), let h0(t) be the modeled no-action harm rate and hm(t;s) the modeled harm rate after initiating m at s. On a common horizon T, the modeled net advantage is

```text
V(m,s) = integral_0^T [h0(t) - hm(t;s)] dt - cost(m,s) - risk_charge(m,s)
```

Use common units, avoid double counting risk already represented in harm, and include preparation and rollback costs where applicable. A lower bound V_low can be computed over a declared scenario set. It is not automatically a statistical confidence bound. If objectives cannot be converted into common units, retain a Scoring Tree with Uncertainty and hard preservation gates rather than forcing a scalar score.

The peak of object inertia, the peak of subject harm, and the last effective intervention time may differ. A small early Link change can be more valuable than a large late Object change. This is a hypothesis to test, not a universal timing rule.

## 5. Actionability evolution as an intelligence object

Between two decision states, archive the set differences A(t2) minus A(t1) and A(t1) minus A(t2), with reasons. Also record changes in unresolved candidates and the duration of their windows. Compare method identities and versions explicitly: a revised child method is not identical to its parent.

Five proposed growth mechanisms are:

1. Evidence growth: confirm capacity, quality, or applicability.
2. Resource growth: acquire a buffer, budget, or execution capability.
3. Link growth: establish alternative relationships and reduce dependency.
4. Method growth: generate a smaller, faster, or more reversible child method.
5. Cooperation growth: discover a qualified partner Brain Unit and establish a compatible commitment.

Growth may have costs and adverse effects. Reserving a supplier can reduce liquidity; accumulating evidence can delay action. A larger qualified set is not necessarily better if its maintenance cost or correlated exposure is excessive.

MTE (Minimal Threshold Evolution) describes local viability and selection thresholds in this proposed ecology. MET (Method Evolution and Transfer) supplies the distinct generation, execution, and verification responsibilities for producing and transferring methods. Passing a threshold is neither global optimality nor permission to act.

## 6. A synthetic timing experiment

Use discrete days 0 through 7. Harm is charged once per day. The no-action harm sequence is [0, 0, 0, 15, 10, 5, 0, 0], totaling 30 loss units. This is a new simplified timing scenario inspired by EXT-002, not a fitted supply-chain model.

A Link method reduces each day's harm by 80% from its effective day onward. It costs 6 units including preparation and has a separate risk charge of 2. Preparation takes two days. The latest effective day is 4, the budget is 10, and the minimum modeled net advantage is 2. Capacity and quality evidence is required. A Subject method reduces harm by 40%, costs 3 plus a risk charge of 1, and takes one day. Its latest effective day is 5. Both methods are assumed to satisfy the remaining modeled preservation constraints; the Object method is excluded by lack of authority.

| Link initiation | Effective day | Avoided harm | Net advantage | Timing/advantage gate |
|---:|---:|---:|---:|---|
| 0 | 2 | 24 | 16 | Pass |
| 1 | 3 | 24 | 16 | Pass |
| 2 | 4 | 12 | 4 | Pass |
| 3 | 5 | 4 | -4 | Fail |

The potential Link initiation window is days 0–2. If evidence is obtained on day 2, the actual qualified window is day 2 only. If evidence arrives on day 3, the window is lost. Early evidence collection therefore changes actionability even though the external harm trajectory is held fixed.

This comparison assumes identical harm scenarios and an evidence request with no additional charge beyond the stated method cost. In real use, account for evidence-request cost even if no method is executed, and model the probability of obtaining evidence before the deadline.

## 7. Executable MVP kernel

The following Python 3 code uses only the standard library. It demonstrates temporal gates, not causal estimation or autonomous intervention.

```python
from dataclasses import dataclass
from fractions import Fraction as F

HARM = (0, 0, 0, 15, 10, 5, 0, 0)
BUDGET = 10
THETA = 2

@dataclass(frozen=True)
class Method:
    name: str
    latency: int
    deadline: int
    reduction: F
    cost: int
    risk: int
    authority: bool = True
    requires_evidence: bool = False

link = Method('link', 2, 4, F(4, 5), 6, 2, True, True)
subject = Method('subject', 1, 5, F(2, 5), 3, 1)
object_method = Method('object', 1, 4, F(1, 2), 4, 1, False)

def advantage(m, start):
    effective = start + m.latency
    return sum(HARM[effective:]) * m.reduction - m.cost - m.risk

def qualify(m, start, evidence_day=None):
    if (start < 0 or start >= len(HARM) or not m.authority
        or m.cost > BUDGET or start + m.latency > m.deadline
        or advantage(m, start) < THETA):
        return 'FAIL'
    if m.requires_evidence and (evidence_day is None or evidence_day > start):
        return 'UNKNOWN'
    return 'PASS'

def window(m, evidence_day=None):
    return tuple(t for t in range(len(HARM))
                 if qualify(m, t, evidence_day) == 'PASS')

assert sum(HARM) == 30
assert [advantage(link, t) for t in range(4)] == [16, 16, 4, -4]
assert window(link, 0) == (0, 1, 2)
assert window(link, 2) == (2,)
assert window(link, 3) == ()
assert qualify(link, 1, 2) == 'UNKNOWN'
assert qualify(link, 3, None) == 'FAIL'
assert window(subject) == (0, 1, 2, 3)
assert window(object_method) == ()
assert advantage(subject, 3) == 2
print('Ten assertions passed; Link windows:', window(link, 0), window(link, 2), window(link, 3))
```

The Subject method remains a possible alternative at day 3 even after the Link opportunity closes. Its presence illustrates the value of maintaining heterogeneous response methods. The kernel assumes known future harm for synthetic scenario evaluation; operational forecasts must be frozen as of the decision time and subsequently verified.

## 8. Preparation as a method, not an implicit permission

An evidence request, a capacity reservation, and a production rescheduling operation are distinct methods. Each needs its own costs, constraints, and authorization. A preparation method can produce a new qualification state without producing an immediate reduction in harm.

A useful preparation criterion is expected future option value minus preparation cost and risk. Estimating this value requires a model of future states and evidence arrival. Do not treat a hypothetical future opportunity as a guaranteed benefit. A safe MVP can enumerate scenarios and report the range of opportunity gains instead of optimizing an unsupported probability distribution.

## 9. Temporal differential archiving and localization

Archive a shared Episode identity with separate perspectives for object inertia, subject harm, Link latency, evidence freshness, method windows, and resource trajectories. Index windows by relative time to a triggering anchor, not merely calendar time. Preserve absolute timestamps for provenance and as-of filtering.

Phase 1 searches VIP sequences such as TRIGGER, HARM-ONSET, EVIDENCE-REQUEST, EVIDENCE-CONFIRMED, WINDOW-OPEN, WINDOW-CLOSE, and RECOVERY. Phase 2 compares anchor-relative timing and coarse window geometry. Phase 3 compares harm trajectories, latency distributions, and preservation constraints. Secondary Intelligence Structures can compensate for partition boundaries when similar deadlines fall in neighboring cells.

Use Mountain-Echo to request evidence from specialized units when local records are insufficient. Two-Ways CCC must consider both positive applicability evidence and disqualifying differences, including incompatible deadlines, stale capacity, and unavailable rollback. Similar timing does not establish transferable causal efficacy.

## 10. Proposed archive record

```json
{
  "episode_id": "SYN-EXT003-001",
  "method_id": "LINK-RESERVE-v1",
  "as_of_day": 2,
  "perspective": "subject-preservation",
  "potential_start_days": [0, 1, 2],
  "qualified_start_days_as_of": [2],
  "evidence_confirmed_day": 2,
  "latency_days": 2,
  "latest_effective_day": 4,
  "modeled_net_advantage": 4,
  "qualification": "PASS",
  "execution_authorized": false,
  "evidence_status": "synthetic",
  "failure_boundaries": ["late evidence", "capacity withdrawal", "budget breach"],
  "model_version": "timing-mvp-v1"
}
```

This illustrative record is not a normative schema. In production, record evidence validity intervals, uncertainty, authorization provenance, actual initiation and effect times, and the outcome horizon. Preserve prior versions rather than rewriting past windows after new evidence arrives.

## 11. Residual-driven method learning

A missed window can expose different intelligence deficits. An execution residual identifies latency or implementation deviation. A prediction residual identifies harm or timing forecast error. A comparative-effect residual identifies disagreement between predicted and estimated realized advantage. A qualification residual identifies missing evidence or failed applicability conditions. These signals can overlap; preserve their provenance rather than counting them as independent confirmations.

A late capacity confirmation may motivate a child method using prequalified suppliers or smaller staged reservations. The child must be independently qualified and verified. A faster method may have higher costs or weaker quality guarantees. Preserve mother–child lineage, rejected variants, and failure boundaries.

## 12. Collective actionability and governance

A procurement BU can request capacity evidence; a production BU can estimate the latest effective delivery; a finance BU can assess cash constraints; a verification BU can challenge the harm forecast. Through progressive handshaking and caller-side mapping, they exchange only the information needed for a qualified commitment.

Pairwise alignment translates units and time conventions where justified. Unaligned AND preserves independent constraints, such as quality approval AND cash preservation AND delivery deadline, without adding incompatible scores. No BU's positive echo overrides another BU's legitimate hard constraint. Cooperation must preserve withdrawal, audit, and rollback rights.

The organization itself can develop harmful inertia by repeatedly using a familiar partner after its response window has degraded. Archive such failures and maintain alternative cooperation paths.

## 13. Cross-domain relay through GERML

The shared skeleton is event extraction, anchor selection, reference construction, residual encoding, differential localization, method qualification, execution, verification, and growth. Domain plugins supply time units, deadlines, latency models, costs, rights, and evidence freshness. A financial liquidity window, a manufacturing delivery window, and a maintenance shutdown window can share this skeleton without sharing their response rules.

Transfer infrastructure first, structural methods second, and domain-specific methods only with separate evidence. This separation supports evolutionary freedom without treating analogy as validation.

## 14. Open research and validation roadmap

| Priority | Experiment | Baseline and measurement |
|---|---|---|
| P0 | Window localization | Exhaustive time-grid search; recall, cost, missed windows |
| P0 | Uncertain latency | Fixed-latency model; deadline violation and calibration |
| P0 | Evidence preparation | Wait-until-confirmed policy; net option value including failed requests |
| P0 | Preservation gates | Advantage-only ranking; constraint violations and missed opportunities |
| P1 | Child method growth | Frozen method library; qualified coverage, maintenance cost, held-out outcomes |
| P1 | Multi-BU cooperation | Independent BU and centralized baseline; communication cost, latency, evidence quality |
| P1 | Cross-domain transfer | Domain-specific implementation; reuse cost and held-out qualification accuracy |

Use paired synthetic disturbances before real data. For real episodes, use as-of-time snapshots, held-out regimes, realistic execution costs, and explicitly identified counterfactual assumptions. Report failures and uncertainty. The present experiment does not validate causal effects, optimal stopping, or collective learning advantages.

## 15. Research high-water mark and related texts

> Do not merely search for an intervention inside the current actionable space. Learn how to preserve, open, extend, and qualify future intervention windows without sacrificing the subject's evolutionary freedom.

The proposed contribution is a temporal extension of actionable harmful inertia localization: actionability becomes a growing, shrinking, and independently archivable intelligence object. It is a research hypothesis and engineering direction, not a claim that every window can or should be extended.

- [CORI-011 — Actionable Harmful Inertia Localization](../papers/CORI-011-Actionable-Harmful-Inertia-Localization.md)
- [CORI-017 — Growing Response Methods and Outcome Verification](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md)
- [SPEC-007 — Intervention and Outcome Verification](../specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- [EX-010 — End-to-End Growing Response Intelligence](../examples/EX-010-End-to-End-Growing-Response-Intelligence.md)
- [Fig-009 — Actionable Harmful Inertia Localization](../figures/Fig-009-Actionable-Harmful-Inertia-Localization.png)
- Next: [EXT-004 — Method Competition, Cooperation and Proliferation](EXT-004-Method-Competition-Cooperation-and-Proliferation.md)

Relative links follow the planned repository layout and require release-time verification.
