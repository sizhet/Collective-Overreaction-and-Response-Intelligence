# EX-008 — Supply Chain Inertia and Subject Preservation

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 · December 22, 2026  
**Type:** Bottom-up example and reproducible laboratory  
**Evidence status:** Synthetic illustration; not an empirical supply-chain study

![Object–Link–Subject response](../figures/Fig-010-Object-Link-and-Subject-Intervention.png)

## 1. A workshop that cannot change the market

A small workshop manufactures industrial pumps. A shortage warning causes many buyers to order more components than they normally need. Distributors accumulate backlogs, delivery estimates lengthen, and buyers respond by placing still more orders. Some orders reflect real demand; others reflect precaution or duplication. Even if the original warning is corrected, outstanding commitments and production lead times remain.

The workshop cannot command the market to return to normal. It can, however, ask whether it must remain exposed to the shortage in precisely the same way. Its objective is not to defeat the market but to preserve production continuity, contractual obligations, cash reserves and future choices.

This is the CORI distinction between understanding collective inertia and learning qualified responses to its subject-specific consequences. A complete explanation of the shortage is desirable but is not a prerequisite for every useful adaptation. Direct intervention in the collective process requires stronger causal and authorization evidence.

## 2. Learning objectives

The reader will construct a reference response channel, measure directional residuals, distinguish object inertia from subject harm, compare Object–Link–Subject responses, qualify a combined method, and examine how additional capabilities expand the feasible response space. The lab also demonstrates how a financial event-residual search skeleton can be reused without transferring financial response rules into manufacturing.

## 3. Synthetic episode and evidence boundary

All numbers below are invented. Time is measured in days; order volume is a daily index. The decision occurs at the end of day 4. Later observations are reserved for evaluation. The reference channel is assumed to have been specified before the decision; its empirical calibration is outside this lab.

| Day | Observed order index | Lower reference | Upper reference | Signed residual |
|---:|---:|---:|---:|---:|
| 0 | 100 | 90 | 110 | 0 |
| 1 | 120 | 90 | 110 | 10 |
| 2 | 150 | 90 | 110 | 40 |
| 3 | 170 | 90 | 110 | 60 |
| 4 | 160 | 90 | 110 | 50 |
| 5 | 140 | 90 | 110 | 30 |
| 6 | 115 | 90 | 110 | 5 |
| 7 | 100 | 90 | 110 | 0 |

For observed value Y and channel [L,U], the residual is Y-U above U, Y-L below L, and zero inside the channel. Positive and negative residuals are retained independently. With left-hold integration on [0,4), the decision-time positive area is 110 index-days, and the observed peak through day 4 is 60. The complete retrospective area on [0,7) is 195 index-days. The latter is not a permissible decision-time feature.

An above-channel response is evidence of deviation from a proposed reference, not proof of irrationality or manipulation. The reference itself may require revision.

## 4. From collective inertia to subject harm

Three organizations encounter the same market episode:

| Subject | Relevant Link | Illustrative consequence | Initial response class |
|---|---|---|---|
| Distributor with available stock | Existing sales commitments | Additional legitimate demand | Preserve beneficial capacity |
| Single-source workshop | Unsubstitutable component | Production interruption | Harmful, currently constrained |
| Multi-source workshop | Qualified alternate supplier | Production interruption with alternatives | Potentially actionable harm |

The first subject is not necessarily a net beneficiary after replacement costs and obligations. The table illustrates possible classifications, not conclusions about actual firms. Harm must be evaluated against each subject's preservation contract.

Object inertia, exposure, harm and actionability are separate objects. Inertia can be background even when harmful if no qualified response exists. Conversely, a beneficial relationship may be actionable when a subject can preserve or strengthen it responsibly.

## 5. Subject preservation contract

The multi-source workshop is the focal subject. It defines a seven-day response horizon, a discretionary response budget of 12 cost units, a minimum modeled closing cash reserve of 20 units, and a minimum conservative net advantage of 2 loss units. All responses must respect product quality, contractual obligations, worker safety and third-party rights. The workshop cannot coordinate market-wide supply restrictions.

The numerical model uses a common illustrative loss unit for interruption and response cost. Cash reserve is a separate hard constraint, not another term to add to loss. In a real system, incomparable dimensions should remain separate or enter a qualified Scoring Tree with Uncertainty. No weighted score may override a hard constraint.

Preservation is not a promise of zero loss. It is a disciplined attempt to maintain essential functions and future feasible choices under uncertainty.

## 6. Object–Link–Subject response experiment

The baseline modeled interruption loss is 80, with scenario interval [75,85]. The following intervals are assumed scenario bounds, not statistically calibrated confidence intervals. Costs are included once in total loss. Closing cash is an independently supplied conservative scenario estimate.

| Method | Intervention target | Interruption loss interval | Cost | Closing cash | Authority / evidence |
|---|---|---:|---:|---:|---|
| M0 | No new action | [75,85] | 0 | 35 | Baseline |
| M1 | Object: market-wide coordination | [45,65] | 15 | 18 | Authority absent |
| M2 | Link: reserve alternate supply | [40,55] | 8 | 27 | Confirmed capacity |
| M3 | Subject: resequence production | [50,65] | 5 | 30 | Confirmed feasibility |
| M4 | Link + Subject | [30,45] | 13 | 22 | Composition checked |
| M5 | Link: unverified new supplier | [35,50] | 6 | 29 | Quality evidence unknown |

Define conservative modeled advantage as baseline lower loss minus candidate upper total loss. This interval arithmetic is conservative under the stated bounds; it is not a causal effect estimate.

| Method | Total loss interval | Conservative advantage | Disposition at budget 12 |
|---|---:|---:|---|
| M1 | [60,80] | -5 | REJECT |
| M2 | [48,63] | 12 | CANDIDATE |
| M3 | [55,70] | 5 | CANDIDATE |
| M4 | [43,58] | 17 | REJECT: budget |
| M5 | [41,56] | 19 | DEFER: quality evidence |

M2 is the highest conservative-advantage candidate under this contract. M4 has a stronger modeled advantage but is currently outside the budget. M5 has the highest numerical advantage but missing quality evidence. Neither is eligible for execution merely because of its score. M0 remains a comparison baseline, not an assertion that inaction is safe.

The Link method changes the workshop's supply relationship without claiming to reduce the market's collective inertia. The Subject method changes internal production sequencing. The combined method must be evaluated independently: its interruption interval is a separate assumption, not the sum of individual benefits.

## 7. Growing actionability without changing the object

Suppose a later, independently approved capability investment increases the discretionary response budget from 12 to 14 while maintaining the cash floor. The same external trajectory and the same method assumptions are retained. M4 now passes the simplified qualification gates and has conservative advantage 17. M1 remains rejected and M5 remains deferred.

This is a controlled illustration of growing actionability: a change in the subject's capability expands its feasible method set without a change in the external object. The investment itself would require a separate cost-benefit and preservation assessment. Increasing a budget alone does not establish that real-world actionability has grown.

A second growth path is evidence acquisition. If M5 receives valid quality and capacity evidence, it may be requalified. The original deferred record must remain in the archive. New evidence creates a new qualification record, not a retroactive alteration of what was known earlier.

## 8. Reproduce the experiment

Save the following Python 3 code as `lab.py` and run `python lab.py`. No external packages are required.

```python
from dataclasses import dataclass, replace

Y = [100, 120, 150, 170, 160, 140, 115, 100]

def residual(y, lo=90, hi=110):
    if lo > hi:
        raise ValueError('invalid reference channel')
    return y-hi if y > hi else y-lo if y < lo else 0

r = [residual(y) for y in Y]
assert r == [0, 10, 40, 60, 50, 30, 5, 0]
assert sum(max(0, x) for x in r[:4]) == 110
assert sum(max(0, x) for x in r[:-1]) == 195
assert max(r[:5]) == 60

@dataclass(frozen=True)
class Method:
    id: str
    lo: int
    hi: int
    cost: int
    cash: int
    authority: bool
    evidence: bool | None
    horizon: int = 7

methods = [
    Method('M1',45,65,15,18,False,True),
    Method('M2',40,55,8,27,True,True),
    Method('M3',50,65,5,30,True,True),
    Method('M4',30,45,13,22,True,True),
    Method('M5',35,50,6,29,True,None),
]

def qualify(m, budget=12, floor=20, horizon=7, threshold=2):
    advantage = 75 - (m.hi + m.cost)
    failures = []
    if m.cost > budget: failures.append('budget')
    if m.cash < floor: failures.append('cash_floor')
    if m.horizon > horizon: failures.append('horizon')
    if not m.authority: failures.append('authority')
    if m.evidence is False: failures.append('evidence_failed')
    if advantage < threshold: failures.append('advantage')
    if failures: return 'REJECT', advantage, failures
    if m.evidence is None: return 'DEFER', advantage, ['evidence_unknown']
    return 'CANDIDATE', advantage, []

def best(budget):
    eligible = [(qualify(m,budget)[1], m.id) for m in methods
                if qualify(m,budget)[0] == 'CANDIDATE']
    return max(eligible)[1] if eligible else None

assert [qualify(m)[0] for m in methods] == [
    'REJECT','CANDIDATE','CANDIDATE','REJECT','DEFER']
assert [qualify(m)[1] for m in methods] == [-5,12,5,17,19]
assert best(12) == 'M2'
assert best(14) == 'M4'
assert qualify(replace(methods[4], evidence=True))[0] == 'CANDIDATE'
assert qualify(methods[1], floor=28)[0] == 'REJECT'
for m in methods:
    print(m.id, qualify(m))
print('Preferred candidates:', best(12), best(14))
```

The code implements a small deterministic qualification model, not a full Two-Ways CCC algorithm, causal estimator or execution service. The `bool | None` annotation requires Python 3.10 or later.

## 9. Differential archiving and conditional inheritance

Archive the episode under a shared identity, with independent order-response, lead-time, inventory, cash and production-continuity perspectives. An illustrative event sequence is TRIGGER → ACCELERATION → PEAK → DECAY. At day 4 the decay label can only be provisional; stabilization is not yet observed. Event extraction and anchor selection must use only available evidence.

Use adjacent event differences and triggering-anchor differences for progressive localization. Search first by compatible event sequence, then by anchor geometry, then by fine residual comparison. A historical shortage with nearly identical order geometry may concern a certified interchangeable component, whereas the current shortage may concern a safety-critical part. The historical Link method must not be inherited without checking this difference.

Positive qualification evidence includes compatible component specification, confirmed capacity and contractual permission. Negative evidence includes certification mismatch, expired reservation, insufficient cash and incompatible lead time. Unknown evidence produces a qualification residual rather than automatic acceptance. These are simplified interfaces to Two-Ways CCC and NCII conditional inheritance.

## 10. GERML: transfer the skeleton, not the domain rule

| Shared intelligence responsibility | Market plugin | Supply-chain plugin |
|---|---|---|
| Object adapter | Price and exposure episode | Orders and production episode |
| Event extractor | Price or credit VIP events | Shortage and backlog VIP events |
| Reference builder | Valuation or statistical channel | Demand or delivery channel |
| Residual encoder | Price or exposure deviation | Order or lead-time deviation |
| Archive and localization | Historical market patterns | Historical shortage patterns |
| Method qualification | Portfolio constraints | Quality, cash and capacity constraints |
| Outcome evaluator | Risk-adjusted loss | Continuity and total loss |

The transferable asset is the structural computation and method-learning interface. A financial trading rule is not a manufacturing response method. Each plugin owns its units, causal assumptions, evidence requirements and constraints. This distinction is central to Generalized Event-Residual Method Learning (GERML).

## 11. A small Brain Unit Society

A demand BU observes order residuals; a procurement BU evaluates supplier alternatives; a production BU examines scheduling; a finance BU checks cash preservation; and a verification BU reviews evidence and outcomes. Each retains its own archive and methods. The caller maps its question into the receiving BU's declared perspective through progressive handshaking. A shared episode identity does not force shared metrics.

A procurement echo claiming available capacity is not equivalent to quality approval. The production and quality constraints must both hold, even if their representations are not aligned into one scalar space. This is an illustrative Unaligned AND. Unresolved disagreement is retained; a missing hard-gate result blocks action. Commitments and execution authorization are separate from advisory echoes.

## 12. Verification and learning after the decision

Assume M2 is independently authorized in a simulation and produces an interruption loss of 50 with cost 8. Total observed loss is 58. If the plan predicted interruption loss 47, prediction residual is +3. If planned and actual cost both equal 8, the cost execution residual is zero. Comparing 58 with the modeled baseline midpoint 80 gives an illustrative difference of 22, not an identified causal benefit: the actual no-action outcome is unobserved.

A prospective evaluation could compare eligible workshops under a predeclared design, account for shared suppliers and interference, and monitor external demand changes. Where causal identification is not credible, retain descriptive evidence and uncertainty. Do not upgrade a method's causal evidence status merely because the market later recovers.

Four learning channels remain distinct: execution residual, prediction residual, comparative-effect residual (unknown without qualified counterfactual evidence), and qualification residual. A revised method receives a new version and lineage record. MTE (Minimal Threshold Evolution) describes local selection opportunities; MET (Method Evolution and Transfer) describes method generation, execution, verification and transfer. Neither guarantees global optimality.

## 13. Example archive record

```json
{
  "episode_id": "SYN-SC-008",
  "evidence_status": "synthetic",
  "decision_day": 4,
  "perspective": "daily-order-index",
  "reference_version": "REF-1",
  "residual_peak": 60,
  "positive_area_index_days": 110,
  "subject_id": "WORKSHOP-C",
  "preservation": {"budget": 12, "cash_floor": 20, "horizon_days": 7},
  "method_id": "M2",
  "qualification": "CANDIDATE",
  "conservative_advantage": 12,
  "execution_authorized": false,
  "causal_effect": null
}
```

This compact record is illustrative, not a normative replacement for SPEC-001 through SPEC-008. Production records need evidence identifiers, timestamps, versioned mappings, authorization and audit information.

## 14. Open experiments and research relay

| ID | Priority | Experiment and falsification criterion |
|---|---|---|
| SC-01 | P0 | Compare channel calibration against a single reference on held-out shortages; reject improvement claims if false alerts or missed disruptions worsen at matched coverage. |
| SC-02 | P0 | Compare subject-aware retrieval with geometry-only retrieval; measure qualified-method recall and cost. |
| SC-03 | P0 | Test Link responses against subject-only and no-action baselines under equivalent constraints; retain cases where Link loses. |
| SC-04 | P0 | Transfer GERML interfaces across domains; measure adapter effort, semantic errors and performance against separate implementations. |
| SC-05 | P1 | Track actionability growth net of capability investment and maintenance costs. |
| SC-06 | P1 | Compare independent BU cooperation with a centralized baseline at matched evidence and resource budgets. |
| SC-07 | P1 | Test endogenous reference updates and supplier-network feedback without leaking future evidence. |

These experiments are proposed, not completed. Useful negative results include excessive search cost, unstable reference channels, harmful supplier substitution and cooperation overhead that exceeds its benefits.

## 15. Conclusion and reading path

A workshop does not need to defeat collective inertia to preserve itself. It can differentiate its exposure, locate actionable harm, qualify alternative Links and internal methods, and learn from verified outcomes. The same structural skeleton can serve market and supply-chain intelligence while respecting their distinct semantics.

**Preserve the subject, respect external inertia, and grow the qualified space of possible responses.**

Related planned repository assets:

- [CORI-010 — Subject Preservation](../papers/CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md)
- [CORI-012 — Object–Link–Subject Intervention](../papers/CORI-012-Object-Link-and-Subject-Intervention.md)
- [CORI-016 — GERML](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md)
- [SPEC-004 — Subject Inertia and Harm](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md)
- [SPEC-007 — Intervention and Outcome Verification](../specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- [SPEC-008 — Multi-BU Protocol](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md)
- [EX-009 — Financial Brain Unit Society Lab](EX-009-Financial-Brain-Unit-Society-Lab.md)

Relative links and figure references are intended for the assembled v0.1.0 repository and should be checked during release preparation.
