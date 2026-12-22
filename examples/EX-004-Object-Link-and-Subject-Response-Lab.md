# EX-004 — Object–Link–Subject Response Lab

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 | **Date:** 2026-12-22  
**Status:** Synthetic, reproducible teaching lab; proposed engineering interfaces

## 1. A workshop that cannot change the market

A small workshop needs a component to keep its production line running. A shortage announcement has triggered collective purchasing, order congestion and persistent delivery delays. Even after the announcement is clarified, the backlog remains. The workshop cannot simply command the market to return to normal.

It has three different ways to respond. It can try to improve the external supply situation, change its relationship with suppliers, or reorganize its own production. These are not merely three actions in a list. They act on three different intelligence objects: Object, Link and Subject.

The purpose of this lab is to discover which response is qualified for this particular workshop, not to establish a universally superior intervention. All quantities and outcomes below are invented for teaching. No real supplier, market or intervention is evaluated.

![Object–Link–Subject Intervention](../figures/Fig-010-Object-Link-and-Subject-Intervention.png)

## 2. Learning objectives

After completing the lab, a reader should be able to:

- Separate a common external inertia trajectory from subject-specific exposure and harm.
- Identify Object, Link and Subject response methods by their immediate target of change.
- Compare candidate responses against a common no-action baseline, including cost and uncertainty.
- Reject a response that violates a hard constraint even when its modeled benefit is positive.
- Requalify composed methods rather than adding their benefits mechanically.
- Archive method conditions, failures and outcome evidence for subsequent learning.

The lab builds on [EX-003](EX-003-Benign-and-Harmful-Inertia-Lab.md) and [CORI-012](../papers/CORI-012-Object-Link-and-Subject-Intervention.md). It is a standalone synthetic episode, not a continuation of the numerical dataset in EX-003.

## 3. Three independent intelligence objects

| Object | Example representation | Immediate response target |
|---|---|---|
| Object O | External shortage and backlog trajectory | Change the external supply process |
| Link L | Supplier allocation, delivery route, contract and dependency | Change the exposure relationship |
| Subject S | Workshop inventory, schedule, capacity and resources | Change internal vulnerability or capability |

The distinction is relative to the declared system boundary. A supplier's production schedule is an Object from the workshop's perspective, but a Subject variable from the supplier's own perspective. A supplier may also participate as an autonomous Brain Unit rather than as a passive object.

An action may have secondary effects in all three spaces. Classify it by its immediate intended target, record secondary effects separately, and preserve the boundary definition in the episode record. Do not assume that changing a Link is always cheaper or safer than changing an Object.

## 4. A minimal harm model

Let I denote the integrated external shortage pressure over a fixed planning window, e the workshop's exposure coefficient, and v its internal vulnerability coefficient. In this deliberately simple model:

`H = I * e * v`

H is modeled harm in normalized loss points. I is measured in shortage-pressure index-days; the coefficients are calibrated for this toy model so that H is expressed in loss points. They are not probabilities. The model is not a causal estimate from real data.

For a response a, define total modeled loss and local comparative advantage:

`J(a) = H(a) + C(a) + R(a)`

`A(a) = J(no_action) - J(a)`

C is implementation cost and R is a separately defined risk allowance, both in loss points. Avoid double counting risk already included in H or C. In a real deployment, noncommensurable dimensions must remain separate or be evaluated through a qualified Scoring Tree with Uncertainty.

Baseline: I = 100, e = 0.8, v = 0.75. Therefore H = 60. No-action implementation cost and additional risk allowance are zero by convention, not because inaction is risk-free.

## 5. Four candidate methods and a baseline

| Method | Immediate target | I | e | v | C | R | J | A |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| N: No action | None | 100 | .8 | .75 | 0 | 0 | 60 | 0 |
| O: Joint backlog reduction | Object | 60 | .8 | .75 | 12 | 4 | 52 | 8 |
| L: Qualified alternate supplier | Link | 100 | .4 | .75 | 8 | 3 | 41 | 19 |
| S: Reschedule production | Subject | 100 | .8 | .5 | 5 | 2 | 47 | 13 |
| LS: Alternate supplier and reschedule | Link + Subject | 100 | .4 | .5 | 12 | 4 | 36 | 24 |

O requires a coordinated agreement with external suppliers. L changes the workshop's dependency on the congested channel. S changes the workshop's vulnerability without changing its suppliers. LS is a separately specified composition with its own costs and assumptions.

Notice that I remains 100 for L, S and LS. The workshop can reduce its modeled harm without reducing external inertia. This is the central demonstration of Link and Subject intelligence.

## 6. Preservation gates and uncertainty

The workshop has a maximum implementation budget of 10 loss points, a maximum risk allowance of 4, and a required minimum conservative comparative advantage of 2. External coordination authority is absent. Supplier qualification is available for L, and internal scheduling authority is available for S. These are synthetic decision-time assumptions.

Use the following illustrative bounds on total loss. They are scenario bounds, not statistical confidence intervals. The baseline interval is [56, 64]. A conservative advantage bound is baseline lower minus candidate upper; it is valid as a worst-case bound if both intervals cover the same evaluation scope. Joint scenarios may produce tighter bounds.

| Method | Total loss bounds | Conservative advantage | Hard gate | Disposition |
|---|---|---:|---|---|
| O | [45, 59] | -3 | Budget and authority fail | REJECT |
| L | [36, 48] | 8 | Pass | QUALIFIED_CANDIDATE |
| S | [42, 53] | 3 | Pass | QUALIFIED_CANDIDATE |
| LS | [30, 45] | 11 | Budget fails | REJECT |

L is the preferred candidate under the declared conservative scoring rule. This is not execution authorization. The workshop must still confirm supplier quality, delivery commitments, contractual permission and current availability. If no method qualifies, report the unresolved harm and escalate or adapt; do not automatically label no action safe.

## 7. Reproduce the experiment

Save the following Python block as `ex004.py` and run `python ex004.py` with Python 3.10 or later. No external packages are required.

```python
from dataclasses import dataclass, replace
from math import isfinite

@dataclass(frozen=True)
class Method:
    name: str
    target: str
    inertia: float
    exposure: float
    vulnerability: float
    cost: float
    risk: float
    bounds: tuple[float, float]
    authority: bool | None = True
    evidence: bool | None = True

    @property
    def harm(self):
        return self.inertia * self.exposure * self.vulnerability

    @property
    def loss(self):
        return self.harm + self.cost + self.risk

baseline = Method('N', 'none', 100, .8, .75, 0, 0, (56, 64))
methods = [
    Method('O', 'object', 60, .8, .75, 12, 4, (45, 59), False),
    Method('L', 'link', 100, .4, .75, 8, 3, (36, 48)),
    Method('S', 'subject', 100, .8, .5, 5, 2, (42, 53)),
    Method('LS', 'link+subject', 100, .4, .5, 12, 4, (30, 45)),
]

def qualify(m, budget=10, risk_cap=4, minimum=2):
    values = (m.inertia, m.exposure, m.vulnerability, m.cost,
              m.risk, *m.bounds, budget, risk_cap, minimum)
    if not all(isfinite(x) and x >= 0 for x in values):
        raise ValueError('Invalid nonnegative finite input')
    lo, hi = m.bounds
    if not lo <= m.loss <= hi:
        raise ValueError('Bounds must contain modeled loss')
    lower_advantage = baseline.bounds[0] - hi
    reasons = []
    if m.cost > budget:
        reasons.append('budget')
    if m.risk > risk_cap:
        reasons.append('risk')
    if m.authority is False:
        reasons.append('authority')
    if m.evidence is False:
        reasons.append('evidence_disqualified')
    if reasons:
        return 'REJECT', lower_advantage, reasons
    if m.authority is None or m.evidence is None:
        return 'DEFER', lower_advantage, ['missing_qualification']
    if lower_advantage < minimum:
        return 'DEFER', lower_advantage, ['insufficient_robust_advantage']
    return 'QUALIFIED_CANDIDATE', lower_advantage, []

for m in methods:
    status, bound, reasons = qualify(m)
    print(m.name, m.loss, baseline.loss - m.loss, bound, status, reasons)

O, L, S, LS = methods
assert baseline.loss == 60
assert [m.loss for m in methods] == [52, 41, 47, 36]
assert [qualify(m)[0] for m in methods] == [
    'REJECT', 'QUALIFIED_CANDIDATE', 'QUALIFIED_CANDIDATE', 'REJECT']
assert L.inertia == S.inertia == LS.inertia == baseline.inertia
assert qualify(replace(L, evidence=None))[0] == 'DEFER'
assert qualify(LS, budget=13)[0] == 'QUALIFIED_CANDIDATE'
assert baseline.loss - LS.loss != (baseline.loss - L.loss) + (baseline.loss - S.loss)
qualified = [m for m in methods if qualify(m)[0] == 'QUALIFIED_CANDIDATE']
assert max(qualified, key=lambda m: qualify(m)[1]).name == 'L'
print('Eight assertions passed.')
```

The qualification function demonstrates a small deterministic gate, not a complete implementation of Two-Ways CCC, causal inference or authorization. Missing evidence is not equivalent to negative evidence. A deferred candidate may become qualified after additional evidence is obtained.

## 8. Composition and growing actionability

The individual advantages of L and S are 19 and 13. Their sum is 32, whereas the separately modeled LS advantage is only 24. Both methods reduce overlapping harm; their costs and risks also interact. Composition must therefore be treated as a new method object with independent qualification.

Suppose the workshop later obtains a budget of 13 without violating its cash reserve requirement. The same LS method now passes the illustrative budget gate and has a conservative advantage of 11, compared with 8 for L. The external inertia is unchanged. The subject's feasible response set has expanded.

This is an example of **Growing Actionability**. A change in resources, permissions, knowledge, timing or partner capabilities can alter what the subject can do. It is not necessarily evidence that the subject has learned a better intervention. Record the source of the change explicitly. A budget increase that compromises another preservation constraint must not be treated as progress.

## 9. From localization to method inheritance

Imagine a historical episode in which an alternate supplier reduced delivery delays. A differential archive locates that episode because its VIP event sequence and anchor-relative residual resemble the current shortage. The historical method is a candidate, not an instruction.

A Two-Ways CCC qualification interface should collect supporting common conditions (component compatibility, available capacity, similar time window) and disqualifying differences (certification mismatch, contractual restriction, incompatible lead time). Missing conditions are retained as qualification residuals. A portable method may be fully, partially or conditionally inherited, deferred or rejected according to [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md).

For example, the historical supplier-selection procedure may be reusable while its supplier identity is not. The reusable procedure and the nonportable parameter must be represented separately. A new method version can inherit the procedure and learn a qualified local supplier mapping. MET (Method Evolution and Transfer) describes this generation, execution and verification process; MTE (Minimal Threshold Evolution) concerns the local conditions under which the resulting method gains an opportunity to survive and grow.

## 10. Archive the decision, not just the winner

The following JSON is an illustrative lab record, not a complete normative schema. The method and evidence identifiers are local synthetic identifiers.

```json
{
  "episode_id": "EX004-E01",
  "version": 1,
  "evidence_status": "synthetic",
  "perspective": "workshop-production-continuity",
  "as_of": "2026-12-22T00:00:00Z",
  "object_inertia": 100,
  "subject_id": "workshop-demo",
  "baseline_loss": 60,
  "baseline_bounds": [56, 64],
  "constraints": {"budget": 10, "risk_cap": 4, "minimum_advantage": 2},
  "candidate_methods": [
    {"id": "O", "target": "object", "status": "REJECT", "reasons": ["budget", "authority"]},
    {"id": "L", "target": "link", "status": "QUALIFIED_CANDIDATE", "conservative_advantage": 8},
    {"id": "S", "target": "subject", "status": "QUALIFIED_CANDIDATE", "conservative_advantage": 3},
    {"id": "LS", "target": "link+subject", "status": "REJECT", "reasons": ["budget"]}
  ],
  "preferred_candidate": "L",
  "execution_authorized": false,
  "outcome_evidence": null,
  "open_residuals": ["supplier-quality-confirmation", "causal-effect-estimation", "composition-interaction"]
}
```

Preserve rejected methods and their failure boundaries. The rejected composition may become useful later; the rejected Object intervention may be appropriate for a larger subject with coordination authority. Do not overwrite the historical decision when constraints change. Create a new version with a new evidence snapshot.

## 11. Verify the outcome independently

Suppose an authorized future execution of L produces observed total loss of 45 rather than the modeled 41. The prediction residual is +4. If an independently qualified counterfactual estimates no-action loss at 58, the estimated comparative effect is 13, not the original predicted 19. The difference is -6. These additional numbers are hypothetical and are not results of the Python experiment.

Separate four learning responsibilities:

| Residual | Question for the next learning cycle |
|---|---|
| Execution | Was the planned supplier switch actually completed? |
| Prediction | Why did observed loss differ from the predicted loss? |
| Comparative effect | How much improvement can be attributed to the response rather than external recovery? |
| Qualification | Did an overlooked condition invalidate the method's assumed scope? |

A simple before/after comparison cannot establish causal contribution. Freeze the decision-time reference and baseline, document concurrent changes, and use a qualified evaluation design where feasible. If causal evidence is unavailable, retain the outcome as observational evidence with its limitations. See [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md).

## 12. A lightweight Brain Unit Society extension

A procurement BU evaluates Link alternatives, a production BU evaluates Subject alternatives, a supplier-network BU evaluates Object alternatives, and an independent verification BU challenges evidence and scoring assumptions. These are responsibility types, not mandatory agents or a fixed hierarchy.

Each BU may maintain its own differential archive and method representation. Shared episode identity enables association without requiring a common internal representation. The caller maps the question into the receiving BU's perspective through progressive handshaking. Bidirectional Mountain-Echo allows clarification and additional evidence requests. Pairwise alignment qualifies comparable quantities; Unaligned AND preserves separately expressed constraints rather than forcing all evidence into a single score.

A commitment to cooperate is not authorization to execute. The subject's designated authority remains responsible for the final action. See [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md).

## 13. Reader experiments and open research relay

| ID | Experiment | Expected learning question | Priority |
|---|---|---|---|
| E1 | Vary exposure while holding inertia fixed | When does Link intervention dominate adaptation? | P0 |
| E2 | Vary budget and authority separately | Which gates explain changes in actionability? | P0 |
| E3 | Add supplier switching delay and a closing intervention window | When does a qualified method expire? | P0 |
| E4 | Replace scalar loss with cost, safety and continuity dimensions | Can a qualified scoring tree preserve hard constraints? | P0 |
| E5 | Introduce correlated supplier failures | How does composition change under shared dependencies? | P1 |
| E6 | Compare historical retrieval with and without independent inheritance gates | Does qualification reduce invalid transfers? | P1 |
| E7 | Add independent BU evidence and contradictory estimates | Can collective learning improve decisions without forced consensus? | P1 |

For E1–E5, freeze the evaluation horizon and report the no-action baseline alongside every candidate. For E6–E7, use held-out episodes, decision-time evidence and equal information budgets where feasible. Record failures, costs and uncertainty as well as favorable outcomes. A negative result is a useful research relay if its conditions and evidence are preserved.

## 14. Conclusion and related reading

The workshop's problem is not necessarily to eliminate the collective inertia of the market. It is to preserve its own operation and future choices while learning qualified responses. Object, Link and Subject provide distinct intervention spaces, each with its own opportunities and failure boundaries. Their composition is a new learning problem rather than an automatic sum of advantages.

**A subject need not change an object to change the object's impact on itself.**

The broader research hypothesis is that explicitly differentiating these response spaces can improve localization, qualification and method learning relative to undifferentiated response search. This lab demonstrates the distinction and its arithmetic consequences only; it does not establish empirical superiority.

Related specifications: [SPEC-004](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md), [SPEC-005](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md), [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md), [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md). Next lab: [EX-005 — Event-Residual Differential Archive Lab](EX-005-Event-Residual-Differential-Archive-Lab.md).

Figure and cross-document links follow the planned CORI repository layout and should be checked at release.
