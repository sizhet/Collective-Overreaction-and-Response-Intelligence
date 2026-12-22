# EX-006 — Historical Response Method Inheritance Lab

**Collective Overreaction and Response Intelligence (CORI)**  
Version: v0.1.0 | Date: 2026-12-22  
Status: Synthetic, executable teaching example; proposed research architecture.

![Growing response method learning](../figures/Fig-012-Growing-Response-Method-Learning.png)

## 1. A small workshop meets an old problem

A workshop faces another wave of panic ordering. Its suppliers are overloaded, deliveries are delayed, and customers are becoming impatient. The workshop has seen similar collective responses before. Its archive contains several episodes and the methods previously proposed or used in them.

Should it simply repeat the method associated with the most similar episode?

One historical workshop bought a large emergency inventory. Another reserved capacity with an alternative supplier. A third changed its production schedule. All three methods addressed related disturbances, but their resource requirements and exposure structures were different.

The present workshop has limited cash, a short response window, and no authority to alter the market's ordering behavior. It can negotiate its own supplier relationships and rearrange its production schedule. Its intelligence problem is therefore not merely to recognize a familiar pattern. It must discover which historical intelligence can be inherited under its own conditions.

This lab separates retrieval, inheritance, authorization, and outcome verification. It also illustrates how an unsuccessful inheritance attempt can become a seed of method learning.

## 2. Learning objectives and prerequisites

Readers need only basic arithmetic and Python 3.10 or later. No external libraries or market data are required.

After completing the lab, a reader should be able to:

- Distinguish episode similarity from method qualification.
- Represent a method together with its applicability conditions, evidence, and failure boundaries.
- Apply positive and negative qualification checks inspired by Two-Ways CCC.
- Distinguish FULL, PARTIAL, CONDITIONAL, DEFER, and REJECT dispositions.
- Preserve hard subject constraints independently of estimated comparative advantage.
- Turn a qualification residual into a candidate method revision.
- Distinguish MTE selection from MET method evolution and transfer.

The example follows [EX-005](EX-005-Event-Residual-Differential-Archive-Lab.md) conceptually. Its candidate set is a new synthetic fixture, not an assertion that the previous lab used these exact records.

## 3. Current episode and subject contract

The observed order surge has a peak anchor magnitude of 60 index units and a positive residual area of 100 index-days. The archive has already localized several broadly similar episodes. All candidate records below are assumed available at the decision cutoff; actual implementation must verify their evidence timestamps.

The workshop defines its own preservation contract before inspecting candidate outcomes.

| Field | Value |
|---|---:|
| Available response budget | 10 cost units |
| Maximum response lead time | 4 days |
| Maximum modeled loss | 65 loss units |
| Minimum conservative comparative advantage | 2 loss units |
| No-action modeled loss interval | [55, 65] |
| Object intervention permission | No |
| Link and subject planning permission | Yes |
| Alternative supplier capacity | Unknown |
| Scheduling capability | Available |

The loss measure includes direct response cost and remaining modeled operational harm in a common synthetic unit. The separate budget gate checks cash/resource availability; it does not add cost to loss a second time. Intervals are scenario bounds, not statistical confidence intervals.

The no-action baseline is a comparator, not a guarantee of safety. Planning permission is not execution authorization.

## 4. Historical method archive

| Method | Episode distance | Intervention target | Cost | Lead days | Modeled loss interval | Relevant condition |
|---|---:|---|---:|---:|---|---|
| M-A: market coordination | 1.0 | Object | 12 | 3 | [28, 40] | External authority |
| M-B: alternate supplier | 2.0 | Link | 8 | 3 | [33, 48] | Confirmed capacity |
| M-C: reschedule production | 3.0 | Subject | 5 | 2 | [42, 51] | Scheduling capability |
| M-D: supplier and schedule package | 4.0 | Link + Subject | 13 | 3 | [25, 39] | Capacity and scheduling |
| M-E: staged supplier reservation | 5.0 | Link | 6 | 3 | [37, 49] | Reservation confirmation |

Distances are dimensionless outputs of a hypothetical qualified retrieval metric. Smaller distance means greater episode similarity under that metric only. The modeled losses are synthetic target-context estimates, not measured historical returns or effects.

M-D contains an independently identified scheduling component, M-C. Its remaining component cannot be assumed portable merely because the package was historically useful. The component must be evaluated under the current context, including interactions with any other selected method.

M-E has a named reservation confirmation procedure that can be performed before the response deadline. M-B lacks reliable current capacity evidence and has no established confirmation procedure in this fixture. This distinction supports different treatment of unknown conditions.

## 5. Positive and negative qualification

Two-Ways CCC motivates examining both what supports inheritance and what excludes it. The following predicates are an illustrative adapter, not a complete implementation of the SI CCC algorithm.

Positive evidence includes compatible perspective, shared event structure, matching exposure type, relevant capability, and admissible evidence. Negative evidence includes violated budget, prohibited intervention target, expired response window, incompatible semantics, known failure conditions, or insufficient conservative advantage.

Unknown evidence is neither positive evidence nor proof of incompatibility. In particular, absence of a known prohibition is not proof of authorization.

For baseline interval [B_low, B_high] and candidate interval [L_low, L_high], define the conservative comparative advantage as:

```text
A_lower = B_low - L_high
A_upper = B_high - L_low
```

This is interval subtraction without a dependence model. It may be conservative and does not identify a causal effect. If paired scenario outcomes are available, compare losses within the same scenarios instead.

For M-C, the advantage interval is [55 - 51, 65 - 42] = [4, 23]. The lower bound exceeds the threshold of 2. M-A has an attractive modeled advantage but violates both budget and authority. No score may compensate for these hard failures.

## 6. Five inheritance dispositions

| Disposition | Meaning in this lab | Execution implication |
|---|---|---|
| FULL | Whole method qualifies within the declared scope | Separate authorization required |
| PARTIAL | An explicitly identified component independently qualifies | Only that component may proceed to authorization |
| CONDITIONAL | A named, feasible prerequisite remains unresolved | Recheck after prerequisite is satisfied |
| DEFER | Necessary evidence is unknown without a qualified resolution plan | Do not execute |
| REJECT | A known hard failure or inadequate modeled advantage exists | Do not execute under current contract |

The expected dispositions are M-A REJECT, M-B DEFER, M-C FULL, M-D PARTIAL (M-C only), and M-E CONDITIONAL. These are teaching-level qualification results, not production decisions.

PARTIAL does not mean that the original package passed. It means that a separately represented component passed its own checks. CONDITIONAL does not mean permission to execute while a prerequisite is unknown.

## 7. Reproducible Python experiment

Save the following block as `inheritance_lab.py` and run `python inheritance_lab.py`. It uses only the standard library. The records deliberately use explicit three-valued conditions: True, False, and None.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Method:
    id: str
    distance: float
    targets: tuple[str, ...]
    cost: int
    days: int
    loss: tuple[int, int]
    conditions: tuple[str, ...]
    resolution_plan: tuple[str, ...] = ()
    components: tuple[str, ...] = ()

methods = {
    'M-A': Method('M-A', 1, ('object',), 12, 3, (28,40), ()),
    'M-B': Method('M-B', 2, ('link',), 8, 3, (33,48), ('capacity',)),
    'M-C': Method('M-C', 3, ('subject',), 5, 2, (42,51), ('schedule',)),
    'M-D': Method('M-D', 4, ('link','subject'), 13, 3, (25,39),
                  ('capacity','schedule'), components=('M-C',)),
    'M-E': Method('M-E', 5, ('link',), 6, 3, (37,49),
                  ('reservation',), resolution_plan=('reservation',)),
}
subject = {
    'budget': 10, 'days': 4, 'max_loss': 65, 'min_adv': 2,
    'baseline': (55,65),
    'permission': {'object': False, 'link': True, 'subject': True},
    'conditions': {'capacity': None, 'schedule': True, 'reservation': None},
}

def qualify(m, s, archive, visited=frozenset()):
    if m.id in visited:
        raise ValueError('cyclic component lineage')
    if m.loss[0] > m.loss[1] or s['baseline'][0] > s['baseline'][1]:
        raise ValueError('invalid interval')
    adv = (s['baseline'][0]-m.loss[1], s['baseline'][1]-m.loss[0])
    failed, unknown = [], []
    if m.cost > s['budget']: failed.append('budget')
    if m.days > s['days']: failed.append('deadline')
    if m.loss[1] > s['max_loss']: failed.append('loss_limit')
    if adv[0] < s['min_adv']: failed.append('advantage_floor')
    for target in m.targets:
        permission = s['permission'].get(target)
        if permission is False: failed.append('permission:'+target)
        elif permission is not True: unknown.append('permission:'+target)
    for condition in m.conditions:
        value = s['conditions'].get(condition)
        if value is False: failed.append(condition)
        elif value is not True: unknown.append(condition)
    result = {'method': m.id, 'advantage': adv, 'failed': failed,
              'unknown': unknown, 'inherited': [], 'authorized': False}
    if not failed and not unknown:
        result.update(status='FULL', inherited=[m.id])
    elif failed or unknown:
        for component in m.components:
            child = qualify(archive[component], s, archive, visited | {m.id})
            if child['status'] == 'FULL':
                result['inherited'].append(component)
        if result['inherited']:
            result['status'] = 'PARTIAL'
        elif failed:
            result['status'] = 'REJECT'
        elif set(unknown) <= set(m.resolution_plan):
            result['status'] = 'CONDITIONAL'
        else:
            result['status'] = 'DEFER'
    return result

results = {k: qualify(m, subject, methods) for k,m in methods.items()}
for k,r in results.items():
    print(k, r['status'], r['advantage'], r['failed'], r['unknown'])
assert [r['status'] for r in results.values()] == [
    'REJECT','DEFER','FULL','PARTIAL','CONDITIONAL']
assert results['M-C']['advantage'] == (4,23)
assert results['M-D']['inherited'] == ['M-C']
assert all(not r['authorized'] for r in results.values())
assert 'permission:object' in results['M-A']['failed']
assert results['M-B']['unknown'] == ['capacity']
confirmed = {**subject, 'conditions': {**subject['conditions'], 'reservation': True}}
assert qualify(methods['M-E'], confirmed, methods)['status'] == 'FULL'
blocked = {**subject, 'conditions': {**subject['conditions'], 'reservation': False}}
assert qualify(methods['M-E'], blocked, methods)['status'] == 'REJECT'
expanded = {**subject, 'budget': 15}
assert qualify(methods['M-A'], expanded, methods)['status'] == 'REJECT'
print('All nine assertions passed.')
```

Expected output:

```text
M-A REJECT (15, 37) ['budget', 'permission:object'] []
M-B DEFER (7, 32) [] ['capacity']
M-C FULL (4, 23) [] []
M-D PARTIAL (16, 40) ['budget'] ['capacity']
M-E CONDITIONAL (6, 28) [] ['reservation']
All nine assertions passed.
```

The implementation does not infer the validity of a resolution plan. The fixture assumes the named reservation procedure is feasible within the deadline. A production implementation must validate that assumption. Likewise, the advantage interval for a PARTIAL result describes the original package; the inherited component must use its own interval. Multiple qualified components must not be treated as a qualified composition without additional checks.

## 8. Qualification residual as a learning object

For M-A, the budget residual is 12 - 10 = 2 cost units. Its permission residual is categorical: object intervention is prohibited. Increasing budget alone does not remove that prohibition.

For M-B, the residual is epistemic: current supplier capacity is unknown. The appropriate next operation may be evidence acquisition rather than method execution.

For M-D, the package exceeds the budget by 3 units and has an unresolved capacity condition. Its scheduling component remains independently useful. This is a simple example of preserving local intelligence while rejecting an unqualified whole.

For M-E, the qualification residual can potentially be resolved through a named reservation confirmation. Once confirmation is obtained, the method must be requalified using fresh cost, timing, and loss estimates. The code holds those other fields constant for teaching purposes only.

A qualification residual should preserve its type, direction, affected constraint, evidence, and potential resolution. It should not be collapsed into a single numerical penalty that obscures hard failures.

## 9. From inherited method to candidate child method

Suppose the workshop learns a new way to reserve a smaller supplier allocation. It proposes M-B-v2, a child of M-B, with cost 6, lead time 2 days, and a hypothetical loss interval [39,50]. It replaces the unverified capacity assumption with a confirmed reservation requirement.

This is a candidate modification, not an inherited success claim. Its conservative modeled advantage is 5. It may qualify after reservation confirmation, but the changed loss model and supplier contract require independent validation. The parent record must remain intact.

The method genealogy is:

```text
M-B v1 — alternate supplier, capacity unknown
  └── M-B v2 — smaller confirmed reservation, candidate revision
M-D v1 — combined package, unqualified as a whole
  └── independently qualified component reference: M-C v1
```

MTE (Minimal Threshold Evolution) concerns the local conditions under which these methods can enter and survive in a method ecology. MET (Method Evolution and Transfer) concerns the generation, execution, verification, and transfer of methods. They are complementary research axes, not interchangeable terms.

## 10. Example archive record

The following JSON is a compact teaching record, not a normative schema. It can be adapted to the contracts in SPEC-006 and SPEC-007.

```json
{
  "record_id": "EX006-INHERIT-001",
  "episode_id": "EX006-CURRENT",
  "perspective_id": "supply-continuity-v1",
  "subject_contract_version": "1",
  "evidence_status": "synthetic",
  "retrieved_method_id": "M-D",
  "disposition": "PARTIAL",
  "inherited_components": ["M-C"],
  "qualification_residuals": [
    {"type": "resource", "field": "budget", "excess": 3},
    {"type": "epistemic", "field": "capacity", "state": "unknown"}
  ],
  "package_advantage_interval": [16, 40],
  "component_advantage_interval": [4, 23],
  "execution_authorized": false,
  "outcome_verified": false,
  "learning_candidate": "Investigate smaller confirmed reservation",
  "lineage_policy": "preserve-parent-and-version-child"
}
```

In a real archive, include immutable evidence references, availability timestamps, method versions, evaluator versions, provenance, and scope of authorization. Historical outcomes must not be inserted into the evidence available before their observation.

## 11. Closing the response learning loop

The workshop selects M-C for further review, not automatic execution. A responsible actor may authorize it after checking current operational constraints. If executed, record the actual schedule, costs, deviations, and observed losses.

Suppose the observed loss is 49. This is inside the predicted interval [42,51]. It is consistent with the prediction but does not establish that rescheduling caused an improvement. The counterfactual no-action loss was not observed in the same world.

Separate four learning channels:

| Residual | Example learning responsibility |
|---|---|
| Execution | Did the workshop actually follow the authorized schedule? |
| Prediction | Did the loss model cover the observed result? |
| Comparative effect | What evidence supports the effect relative to no action? |
| Qualification | Did a previously unknown condition invalidate the method? |

Use matched scenarios, controlled simulations, or appropriate causal designs where feasible. Preserve uncertainty and adverse outcomes. A favorable outcome must not erase an earlier constraint violation.

## 12. Reader experiments and open relay directions

| ID | Experiment | Expected learning question | Priority |
|---|---|---|---|
| R1 | Rank candidates only by distance | How often does similarity select an unqualified method? | P0 |
| R2 | Change budget from 5 to 15 | Which methods become feasible without changing external inertia? | P0 |
| R3 | Change capacity from unknown to false and true | Can the system distinguish missing evidence from contradiction? | P0 |
| R4 | Add correlated loss scenarios | Does paired comparison improve qualification without hiding risk? | P0 |
| R5 | Add a second qualified component | Which interaction constraints prevent naive composition? | P0 |
| R6 | Replay episodes in chronological order | Does versioned inheritance improve out-of-sample outcomes relative to retrieval-only baselines? | P1 |
| R7 | Split retrieval, qualification and verification among BUs | Can distributed learning improve evidence coverage at acceptable coordination cost? | P1 |

For R6, compare retrieval-only, hard-gate qualification, and residual-driven revision under the same information cutoff, budget, and evaluation horizon. Record false qualification, false rejection, coverage, response loss, constraint violations, and computational cost. Include failed and deferred methods, not just survivors. Report uncertainty and avoid tuning on the held-out evaluation set.

## 13. Engineering boundaries and related research

This lab demonstrates logical separation and reproducible arithmetic. It does not establish empirical superiority, causal effects, or a complete Two-Ways CCC implementation. All records and estimates are synthetic. The interval model is scalar, the permission model is simplified, and the component graph is small. Production systems require richer semantics, evidence verification, explicit execution authorization, security controls, and independent outcome evaluation.

The next research step is to learn which qualification predicates transfer across domains through GERML, and which must remain domain-specific plugins. A financial method, a supply-chain method, and a governance method may share an inheritance skeleton without sharing their evidence requirements or authorization rules.

Related CORI assets (planned repository-relative links):

- [CORI-015 — Two-Ways CCC and Conditional Method Inheritance](../papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md)
- [CORI-016 — Generalized Event-Residual Method Learning](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md)
- [CORI-017 — Growing Response Methods and Outcome Verification](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md)
- [SPEC-006 — Response Method and Inheritance Contract](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md)
- [SPEC-007 — Intervention and Outcome Verification](../specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- [EX-007 — Five Perspectives on One Market Event](EX-007-Five-Perspectives-on-One-Market-Event.md)

## 14. Takeaway

Historical intelligence is not a collection of instructions to repeat. It is a growing collection of methods, evidence, applicability conditions, failure boundaries, and opportunities for revision.

**Locate the relevant past. Inherit only what qualifies. Preserve what fails as learning evidence. Authorize separately. Verify outcomes and grow the method ecology.**
