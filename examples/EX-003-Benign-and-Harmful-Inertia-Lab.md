# EX-003 — Benign and Harmful Inertia Lab

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 · 2026-12-22  
**Status:** Synthetic, reproducible teaching lab; not empirical validation

## 1. A story: one wave, three workshops

A shortage announcement causes buyers to order more components than usual. Even after the announcement is clarified, outstanding orders, procurement routines and delivery queues persist. The response has inertia. Nobody in this story can instantly reset the entire supply network.

Workshop A holds sufficient inventory and benefits from predictable long-term orders. Workshop B has little inventory and depends on a congested supplier. Workshop C faces the same shortage but has an alternative supplier and permission to change its purchasing arrangement.

The collective trajectory is shared. The consequences are not. A should preserve useful continuity; B should recognize and contain exposure even when direct intervention is unavailable; C can investigate a qualified change to its supply link. None needs to defeat the collective wave itself.

This lab makes these distinctions computable. It extends [EX-001](EX-001-A-Simple-Story-of-Collective-Overreaction.md) and [EX-002](EX-002-Reference-Channel-and-Residual-Measurement-Lab.md).

## 2. Learning objectives

By the end of the lab, a reader should be able to:

- Distinguish a collective response residual from persistent inertia and subject harm.
- Represent an identical object trajectory under multiple subject profiles.
- Separate the sign of an effect from the feasibility of responding to it.
- Localize actionable harmful inertia without assuming that every harmful effect can be removed.
- Compare no action, object, link and subject responses under explicit preservation constraints.
- Recognize growing actionability as a separate learning target.

![Subject-centric inertia differentiation](../figures/Fig-007-Subject-Centric-Inertia-Differentiation.png)

## 3. The shared object trajectory

Consider a synthetic daily order-pressure index. The reference channel is [90, 110] on each day. The trigger is known at day 1. The clarification arrives at day 3; its arrival does not imply that the order queue immediately disappears.

| Day | Observed pressure | Signed residual | Event annotation |
|---:|---:|---:|---|
| 0 | 100 | 0 | Baseline |
| 1 | 130 | 20 | Trigger and onset |
| 2 | 160 | 50 | Peak |
| 3 | 150 | 40 | Clarification |
| 4 | 140 | 30 | Persistent response |
| 5 | 120 | 10 | Decay |
| 6 | 105 | 0 | Return to channel |

For observed value y and bounds L and U, the signed residual is y-U above U, y-L below L, and zero inside the channel. Using left-hold integration over [0,6), the positive area is 150 index-days. The post-clarification area over [3,6) is 80 index-days. The final sample closes the integration interval and contributes no additional duration.

For this lab only, define the post-clarification positive residual area I = 80 as an **inertia proxy**. It is not a universal measure of inertia. Persistence could reflect real scarcity, delayed information, rational commitments or other causes. A reference channel is a qualified model, not ground truth. Neither persistence nor a positive residual proves collective irrationality.

## 4. Two independent differentiation axes

The first axis concerns the effect on a specified subject and objective: beneficial, neutral, harmful or uncertain. The second concerns actionability: qualified, currently unavailable or unresolved.

| Effect | Currently unavailable response | Qualified response opportunity |
|---|---|---|
| Beneficial | Preserve or adapt to continuity | Sustain or guide beneficial continuity |
| Harmful | Monitor, contain exposure, seek alternatives | Localize and evaluate a response |
| Neutral | Usually monitor only | Usually avoid unnecessary intervention |
| Uncertain | Collect evidence | Test only within authorized bounds |

Background inertia is the portion treated as given within the current subject, time horizon and capability scope. Actionable inertia is the portion for which a qualified response opportunity exists. These are operational categories, not permanent properties of the object. Background does not mean harmless; actionable does not mean harmful.

The research conjecture that most inertia is background inertia in many real settings remains open to measurement. This lab does not estimate that proportion.

## 5. Subject profiles and preservation contracts

Use a deliberately simple exposure model. For each subject s, let b be benefit per index-day, e be adverse exposure per index-day, and I the shared inertia proxy. Define signed net harm H = I(e-b), in synthetic monetary units. Positive H is harmful, negative H beneficial. The components are retained separately because a net benefit can conceal a critical loss in another dimension.

| Subject | b | e | Benefit | Adverse exposure | Net harm |
|---|---:|---:|---:|---:|---:|
| A | 0.50 | 0.20 | 40 | 16 | -24 |
| B | 0.10 | 0.80 | 8 | 64 | 56 |
| C | 0.10 | 0.80 | 8 | 64 | 56 |

A and B have different effects despite identical object inertia. B and C have identical modeled harm but different available response methods. The distinction is essential: measuring harm does not establish the ability to reduce it.

For C, set a response budget of 20 units, a maximum modeled downside loss of 60 units, a two-day intervention window, and a requirement for permission and a rollback plan. For B, assume that no qualified exposure-changing method is currently available. Monitoring remains possible; the unavailable label refers only to the modeled harm-reducing intervention scope.

Real preservation contracts may include safety, legal obligations, liquidity, operational continuity, rights and future choices. Such hard constraints must not be traded away merely because a weighted score improves.

## 6. Localizing actionable harmful inertia

AHIL (Actionable Harmful Inertia Localization) progressively narrows the search:

1. Identify persistent object response and its evidence snapshot.
2. Locate links between that response and the subject.
3. Evaluate subject-specific harmful effects and uncertainty.
4. Identify candidate causal or exposure pathways.
5. Discover response methods and check applicability, timing and resources.
6. Retain only qualified opportunities for separate authorization and verification.

For C, the relevant link is dependence on the congested supplier. The entire collective order queue need not be changed. An alternative supplier may reduce C's exposure. For B, the same candidate fails the availability condition. For A, the net effect is beneficial in the scalar teaching model, so a harm-reduction search is not triggered unless a separate hard constraint is threatened.

Two-Ways CCC provides a proposed interface for positive evidence and exclusion evidence. In this lab, positive evidence includes a relevant exposure pathway and a compatible supplier. Exclusion evidence includes unavailable capacity, expired windows, missing permission and violated preservation constraints. The simple gates below are not a full CCC implementation.

![Actionable harmful inertia localization](../figures/Fig-009-Actionable-Harmful-Inertia-Localization.png)

## 7. Comparing response methods

For C, compare alternatives against a modeled no-action harm of 56. Define modeled loss L(a) = residual harm + response cost + risk allowance, and modeled advantage V(a) = 56 - L(a). All quantities share the same synthetic monetary unit; the risk allowance is a stipulated additive scenario penalty, not a statistical risk estimate.

| Candidate | Target | Residual harm | Cost | Risk allowance | Loss | Advantage | Qualification |
|---|---|---:|---:|---:|---:|---:|---|
| Observe | None | 56 | 0 | 0 | 56 | 0 | Baseline only |
| Change collective queue | Object | 15 | 30 | 8 | 53 | 3 | Reject: budget and authority |
| Alternative supplier | Link | 20 | 12 | 5 | 37 | 19 | Candidate |
| Reschedule production | Subject | 32 | 8 | 4 | 44 | 12 | Candidate |

The modeled downside losses are respectively 56, 70, 52 and 58. The object intervention also violates the downside limit. Both link and subject responses fit the illustrative budget and window. Link response has the highest modeled advantage among these candidates, but is not automatically authorized or proven superior in reality.

Do not add the two advantages to estimate a combined response. Their effects may overlap, interact or create new constraints. A composed method requires its own evaluation and qualification.

## 8. Growing actionability

Suppose B subsequently develops a qualified supplier relationship. A previously unavailable response becomes a candidate even though the collective inertia proxy and initial harm are unchanged. This is growth in the subject's feasible response set, not a reduction in object inertia.

At time t0, B has no qualified harm-reducing candidate in the modeled set. At t1, B may have one. The transition requires new evidence of supplier compatibility, capacity, permission, timing and preservation constraints. If that evidence expires, actionability can shrink again.

This illustrates a connection to MTE (Minimal Threshold Evolution): crossing a local feasibility threshold may create an opportunity for method development. MET (Method Evolution and Transfer) concerns generating, executing, verifying and transferring the method. Neither threshold crossing nor transfer proves a beneficial outcome.

## 9. Reproducible Python lab

Python 3, standard library only. Save the following block as `ex003.py` and run `python ex003.py`. The model uses exact daily samples and an explicitly bounded horizon. The code demonstrates local gates, not a production intervention system.

```python
from dataclasses import dataclass, replace


def residual(y, lo, hi):
    if lo > hi:
        raise ValueError('invalid reference channel')
    return y - hi if y > hi else y - lo if y < lo else 0


pressure = [100, 130, 160, 150, 140, 120, 105]
r = [residual(y, 90, 110) for y in pressure]
area = sum(max(x, 0) for x in r[:-1])
inertia = sum(max(x, 0) for x in r[3:-1])


@dataclass(frozen=True)
class Subject:
    name: str
    benefit_rate: float
    exposure_rate: float
    alternative_available: bool
    budget: float = 20
    downside_limit: float = 60
    window: int = 2

    def harm(self, i):
        return round(i * (self.exposure_rate - self.benefit_rate), 8)


@dataclass(frozen=True)
class Method:
    name: str
    target: str
    residual_harm: float
    cost: float
    risk: float
    downside: float
    days: int
    permission: bool | None
    rollback: bool | None
    requires_alternative: bool = False

    @property
    def loss(self):
        return self.residual_harm + self.cost + self.risk


def qualify(s, m, i):
    if m.target == 'none':
        return 'BASELINE'
    if (m.cost > s.budget or m.downside > s.downside_limit
            or m.days > s.window or m.permission is False
            or m.rollback is False
            or (m.requires_alternative and not s.alternative_available)):
        return 'REJECT'
    if m.permission is None or m.rollback is None:
        return 'DEFER'
    return 'CANDIDATE' if s.harm(i) - m.loss > 0 else 'REJECT'


a = Subject('A', .5, .2, False)
b = Subject('B', .1, .8, False)
c = Subject('C', .1, .8, True)
methods = [
    Method('Observe', 'none', 56, 0, 0, 56, 0, True, True),
    Method('Change queue', 'object', 15, 30, 8, 70, 2, False, False),
    Method('Alternative supplier', 'link', 20, 12, 5, 52, 1, True, True, True),
    Method('Reschedule', 'subject', 32, 8, 4, 58, 2, True, True),
]

assert r == [0, 20, 50, 40, 30, 10, 0]
assert area == 150 and inertia == 80
assert [s.harm(inertia) for s in (a, b, c)] == [-24, 56, 56]
assert [qualify(c, m, inertia) for m in methods] == [
    'BASELINE', 'REJECT', 'CANDIDATE', 'CANDIDATE']
assert [c.harm(inertia) - m.loss for m in methods] == [0, 3, 19, 12]
link = methods[2]
assert qualify(b, link, inertia) == 'REJECT'
assert qualify(replace(b, alternative_available=True), link, inertia) == 'CANDIDATE'
assert qualify(c, replace(link, permission=None), inertia) == 'DEFER'
assert qualify(c, replace(link, days=3), inertia) == 'REJECT'
print('All lab assertions passed.')
for m in methods:
    print(m.name, qualify(c, m, inertia), c.harm(inertia)-m.loss)
```

The candidate set for B is intentionally restricted to the link method in the actionability transition experiment; the rescheduling method is specified for C only. A real method contract must encode that scope explicitly rather than reuse C's estimates for B without qualification. The transition test stipulates that the remaining link-method estimates and conditions become applicable to B; this is a synthetic assumption, not an inference from supplier availability alone.

## 10. A minimal archive record

The following illustrative JSON is an adapter-level record, not a complete normative schema. Preserve the common episode identity while storing subject-specific views independently.

```json
{
  "episode_id": "CORI-DEMO-INERTIA-003",
  "version": 1,
  "evidence_status": "synthetic",
  "reference_channel": {"lower": 90, "upper": 110},
  "inertia_proxy": {"value": 80, "unit": "index-day", "interval": [3, 6]},
  "subject_views": [
    {"subject_id": "A", "net_harm": -24, "effect": "beneficial", "scope": "scalar-model"},
    {"subject_id": "B", "net_harm": 56, "effect": "harmful", "actionability": "unavailable-in-scope"},
    {"subject_id": "C", "net_harm": 56, "effect": "harmful", "actionability": "candidate-qualified"}
  ],
  "method_candidates": [
    {"subject_id": "C", "target": "link", "modeled_advantage": 19, "authorization": "not-granted"}
  ]
}
```

An object archive may index the shared residual trajectory. A subject archive may index exposure, harm and preservation constraints. A method archive may index qualified response opportunities and failure boundaries. Shared identity connects the records without requiring one universal distance metric. Keep evidence availability timestamps and reference versions in a production record; the synthetic lab assumes all inputs are available at the stipulated evaluation time and does not perform a prospective backtest.

## 11. Outcome verification and method learning

If a separately authorized response is executed, record actual execution, observed harm, cost, adverse effects and reference evolution. Compare with a predeclared baseline or a qualified counterfactual design. A declining order queue alone is not evidence that the supplier change caused the improvement.

Separate execution residual, prediction residual, comparative-effect residual and qualification residual. For example, a late delivery may reveal an execution failure; a previously unknown supplier dependency may reveal a qualification failure. Archive negative outcomes as well as successes. Update the method version, not the historical evidence. Preserve rollback and exit options.

## 12. Reader experiments and open relay

| Experiment | Change | Research question | Priority |
|---|---|---|---|
| E1 | Raise reference upper bound | Is the inertia proxy robust to reference uncertainty? | P0 |
| E2 | Vary exposure and benefit rates | Where do subject effect classifications change? | P0 |
| E3 | Add a non-compensable safety constraint | Can a net-beneficial profile still require protection? | P0 |
| E4 | Remove permission or expire the window | Does the system defer or reject correctly? | P0 |
| E5 | Compose link and subject methods | How should overlapping effects be estimated? | P0 |
| E6 | Introduce interval-valued harm and cost | When should uncertain classifications remain unresolved? | P1 |
| E7 | Add independent supplier and risk BUs | Can distributed evidence improve qualification without forced consensus? | P1 |

A useful baseline is a policy that responds whenever object residual exceeds a fixed threshold. Compare it with subject-centric differentiation under equal information, budget and safety constraints. Measure unnecessary responses, missed harmful episodes, preservation violations, decision cost and out-of-sample outcomes. The proposed advantage is falsifiable: if the added subject structure does not improve these measures sufficiently to justify its cost, the representation or method should be revised.

## 13. Reading and engineering relay

- [CORI-009 — Benign, Harmful and Actionable Inertia](../papers/CORI-009-Benign-Harmful-and-Actionable-Inertia.md)
- [CORI-010 — Subject Preservation and Evolutionary Freedom](../papers/CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md)
- [CORI-011 — Actionable Harmful Inertia Localization](../papers/CORI-011-Actionable-Harmful-Inertia-Localization.md)
- [SPEC-004 — Subject Inertia and Harm Profile](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md)
- [SPEC-007 — Intervention and Outcome Verification](../specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- Next lab: [EX-004 — Object, Link and Subject Response](EX-004-Object-Link-and-Subject-Response-Lab.md)

The figures and forward links follow the planned repository layout. This lab does not establish causal efficacy, a universal inertia metric or an empirical distribution of benign and harmful inertia. Its contribution is a small executable demonstration of the separation of object inertia, subject harm and qualified response opportunity.

**Recognize shared inertia, differentiate its subject-specific consequences, localize actionable harm, and grow the subject's freedom to respond.**
