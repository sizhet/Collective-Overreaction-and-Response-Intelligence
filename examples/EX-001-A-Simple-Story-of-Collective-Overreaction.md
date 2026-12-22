# EX-001 — A Simple Story of Collective Overreaction

**Collective Overreaction and Response Intelligence (CORI)**  
Version: v0.1.0 | 2026-12-22  
Status: Illustrative example and reproducible toy lab; not empirical evidence

![CORI overview](../figures/Fig-001-CORI-Overview.png)

## 1. What this story teaches

Imagine a small manufacturer that needs a particular component every week. A message arrives suggesting that a major supplier may temporarily reduce production. Within hours, customers begin ordering more components than usual. The supplier sees the orders and warns customers about possible delays. That warning causes still more orders.

The manufacturer faces a practical question: must it join the rush to protect itself?

CORI starts with a different question: which part of the collective response matters to this particular subject, and what qualified response can preserve its ability to operate?

This example introduces reference channels, collective inertia, subject-centric harm, Object–Link–Subject response, differential archiving, conditional method inheritance and outcome verification. All people, quantities and outcomes below are fictional. The example is deliberately small enough to reproduce without a database or machine-learning framework.

## 2. Monday: a reasonable concern becomes a collective rush

North Workshop normally consumes 100 components per week. It has 160 usable components in stock and a confirmed delivery of 60 before the next production cycle. A supplier announces a possible maintenance interruption. The actual interruption is not yet known.

Each customer has a reason to protect production. Some increase orders slightly. Others order several weeks of inventory. A distributor reports that demand is rising. Customers interpret the report as further evidence of scarcity.

No individual needs to be irrational for the collective response to become excessive relative to a particular reference. Information asymmetry, heterogeneous thresholds and feedback can all contribute. These are candidate mechanisms, not established causal findings about this fictional episode.

A useful intelligence system does not need to settle every mechanism before identifying a possible local response. It does, however, need stronger evidence before claiming that an intervention changes the collective process itself.

## 3. Tuesday: measure before judging

The workshop observes a market order index. An index of 100 represents normal ordering activity. Its analyst constructs a provisional reference response channel that allows for a plausible increase in demand following the maintenance announcement.

| Day | Observed index | Reference lower | Reference upper | Signed residual |
|---:|---:|---:|---:|---:|
| 0 | 100 | 95 | 105 | 0 |
| 1 | 125 | 105 | 120 | 5 |
| 2 | 170 | 110 | 135 | 35 |
| 3 | 220 | 115 | 145 | 75 |
| 4 | 190 | 110 | 140 | 50 |
| 5 | 140 | 105 | 130 | 10 |
| 6 | 110 | 95 | 120 | 0 |

For observation y and channel [L,U], the signed residual is y-U above the channel, y-L below it, and zero inside it. The peak positive residual is 75 index points. With daily left-hold integration, the positive residual area over days 0–6 is 175 index-point-days.

This is a deviation from a proposed reference, not proof of irrationality. If reliable evidence later reveals a much larger supply interruption, the reference may need revision. The old reference and its evidence snapshot must remain available rather than being silently overwritten.

The table is a retrospective synthetic trajectory. On day 2, the workshop can use only observations through day 2 and reference information available then. It cannot use the future peak or recovery to justify its decision.

See [SPEC-002](../specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md).

## 4. Wednesday: inertia is not the enemy

Even if the original announcement is clarified, outstanding orders, procurement approval cycles and delivery queues do not disappear immediately. Some customers cannot cancel orders. Others have contractual obligations or safety-stock policies.

These structures produce collective inertia. Some inertia preserves useful commitments and operational continuity. Some creates unnecessary congestion. The workshop cannot simply command the market to return to normal.

CORI separates two questions:

- Impact: is the inertia beneficial, harmful, neutral or uncertain for this subject?
- Actionability: is there a qualified response available within the subject's authority, resources and time window?

The answers are independent. Harmful inertia can be outside the subject's control. Beneficial inertia may be worth preserving or strengthening. Unknown impact must not be classified as harmless merely because evidence is missing.

The market queue is largely background inertia for North Workshop. Its own purchasing commitments and supplier relationships may be actionable. The relative size of these categories is an empirical question, not a universal law.

![Subject-centric inertia differentiation](../figures/Fig-007-Subject-Centric-Inertia-Differentiation.png)

## 5. The same market, three different subjects

| Subject | Exposure | Potential harm | Candidate response |
|---|---|---|---|
| North Workshop | Existing stock and confirmed delivery | Future production interruption | Verify delivery and qualify backup supply |
| South Workshop | Only 30 components in stock | Immediate production interruption | Expedite a qualified order |
| Distributor | Large outstanding purchase commitments | Excess stock if demand reverses | Review cancellation and delivery terms |

The collective trajectory is shared. The subject harm profiles are not. A response that is appropriate for South Workshop may be unnecessarily expensive for North Workshop.

This is why CORI does not attach a universal action to a market residual. The object, the subject and their Link must be represented separately.

## 6. Subject preservation: what must not be sacrificed?

North Workshop defines a narrow preservation contract for the coming week:

- Maintain enough usable components for the planned 100-unit production cycle.
- Keep incremental response expenditure at or below 300 monetary units.
- Use only approved suppliers and quality-qualified components.
- Preserve the ability to revise the next week's procurement plan.
- Do not misrepresent demand or transfer avoidable harm to other customers.

The contract does not promise zero loss. It defines the constraints within which a response can be considered. If the constraints cannot all be satisfied, the system must report the conflict rather than silently relaxing them.

With 160 components already available, the immediate cycle is covered even if the expected delivery fails. This does not guarantee subsequent production. The relevant intervention window concerns the next procurement cycle, not the already-covered week.

## 7. Three ways to respond

The workshop considers three intervention spaces.

**Object response:** ask the supplier to publish verified availability information. This may improve shared understanding, but the workshop has no authority to require publication or to control other customers' orders.

**Link response:** negotiate a cancellable backup reservation with an approved alternate supplier. This changes the workshop's exposure to the market without requiring the market itself to change.

**Subject response:** adjust the production schedule or use qualified existing inventory. This changes internal demand and may preserve flexibility.

No action beyond monitoring is also a legitimate candidate. A qualified response may combine Link and Subject methods, but the combination requires its own assessment of cost, constraints and interactions.

![Object, Link and Subject response](../figures/Fig-010-Object-Link-and-Subject-Intervention.png)

## 8. A small decision experiment

For illustration, suppose an analyst provides the following conditional estimates for the next procurement cycle. Loss includes modeled disruption but excludes the separate response cost. Values use the same monetary unit and horizon. These are invented estimates, not forecasts or causal measurements.

| Candidate | Expected disruption loss | Response cost | Total modeled loss | Hard constraints |
|---|---:|---:|---:|---|
| Monitor only | 500 | 0 | 500 | Pass |
| Rush purchase | 100 | 450 | 550 | Fail: budget |
| Backup reservation | 220 | 120 | 340 | Pass |
| Schedule adjustment | 300 | 80 | 380 | Pass |

Relative to monitoring, the backup reservation has modeled advantage 500 - 340 = 160. The schedule adjustment has modeled advantage 120. The rush purchase is excluded before ranking because it violates the budget.

These results are conditional on the assumed loss estimates. If the backup supplier's qualification is unknown, the reservation must be deferred. If its disruption loss rises above 380, its modeled total exceeds the monitoring baseline. An estimated advantage is not authorization to act.

A practical system would also consider uncertainty intervals, adverse scenarios, supplier capacity, cancellation terms and whether the baseline itself satisfies the preservation contract. The toy example uses point estimates only to make the calculation transparent.

## 9. Give the episode a structural language

The complete retrospective trajectory can be described with a short VIP event sequence:

`TRIGGER → THRESHOLD-CROSSING → ACCELERATION → PEAK → DECAY → RE-ANCHOR`

For this toy example, the maintenance announcement is the triggering anchor at day 0, index 100. The following landmarks are manually selected for teaching; they are not the output of a validated detector.

| Landmark | Day | Index | Adjacent delta (days, index) | Anchor delta (days, index) |
|---|---:|---:|---|---|
| TRIGGER | 0 | 100 | — | (0, 0) |
| THRESHOLD-CROSSING | 1 | 125 | (1, 25) | (1, 25) |
| ACCELERATION | 2 | 170 | (1, 45) | (2, 70) |
| PEAK | 3 | 220 | (1, 50) | (3, 120) |
| DECAY | 4 | 190 | (1, -30) | (4, 90) |
| RE-ANCHOR | 6 | 110 | (2, -80) | (6, 10) |

Here RE-ANCHOR denotes a candidate return toward the reference region, not a confirmed new equilibrium. A live detector would mark the peak only after sufficient confirmation and record when that confirmation became available.

The sequence supports inexpensive structural retrieval. Adjacent deltas describe local changes; anchor deltas describe cumulative geometry. The residual trajectory adds reference-relative information. None of these alone establishes mechanism or method compatibility.

See [SPEC-003](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md).

## 10. Search for historical intelligence

Suppose the workshop has archived three earlier fictional episodes:

| Episode | Structural resemblance | Important difference | Archived method |
|---|---|---|---|
| A | Similar early ordering surge | Approved alternate supplier available | Cancellable reservation |
| B | Similar early ordering surge | Alternate component incompatible | Production rescheduling |
| C | Smaller surge | Long-term physical capacity loss | Supplier diversification |

A first search uses the event prefix and simple Euclidean features available at decision time. A second comparison examines anchor geometry, residuals and subject constraints. A differential archive may organize these cases under several independent perspectives, such as order dynamics, supply capacity and subject exposure.

Episode A is a useful candidate for retrieving the reservation method. Episode B supplies negative evidence about compatibility. Episode C may be less similar geometrically but useful for a different time horizon.

A production archive should preserve episode identity, reference version, feature availability time and method evidence. The three-row table is a conceptual archive, not an implemented differential tree.

## 11. Inherit a method, not an instruction

The archived reservation method carries conditions: approved supplier, compatible component, cancellable contract, available budget and adequate delivery window. It also carries failure boundaries, including unverified capacity and non-refundable commitments.

A Two-Ways CCC-inspired qualification interface examines supporting conditions and disqualifying differences separately. It can return FULL, PARTIAL, CONDITIONAL, DEFER or REJECT, following [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md).

For the current episode, assume approval, compatibility and budget are confirmed, but delivery capacity remains unknown. The correct disposition is DEFER for the proposed reservation until that information is available. The subject can still inherit the information-gathering procedure if it is independently qualified.

After confirmation, a new qualification record can be created. A human or authorized service must separately approve any actual purchase. The toy lab performs no external action.

## 12. Friday: what did the response achieve?

Imagine that a backup reservation is eventually authorized. The original supplier delivers on time, the backup is cancelled under its contract, and the workshop pays 120 units. Production continues.

Was the reservation successful? Operationally, it was executed as planned and production was preserved. But the original supplier delivered anyway. The observed outcome does not establish that the reservation prevented a disruption. It may have purchased useful protection against an uncertain scenario; its realized cost is still real.

The verification record separates:

- Execution residual: did the reservation and cancellation follow the plan?
- Prediction residual: how did actual delivery differ from the forecast?
- Comparative-effect residual: what evidence supports an advantage over monitoring?
- Qualification residual: did any previously assumed condition prove wrong?

Without a credible counterfactual, the causal comparative effect remains unknown. The registry can retain execution evidence and update cost estimates without promoting the method to causally validated status.

See [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md).

## 13. Reproducible miniature lab

Save the following Python 3 code as `ex001.py` and run `python ex001.py`. It requires no external packages. It reproduces the residual calculations and the simple qualification/ranking example; it does not implement CCC, causal inference or a differential archive.

```python
from math import isfinite

rows = [(0,100,95,105), (1,125,105,120),
        (2,170,110,135), (3,220,115,145),
        (4,190,110,140), (5,140,105,130),
        (6,110,95,120)]

def residual(y, lo, hi):
    if not all(isfinite(v) for v in (y, lo, hi)) or lo > hi:
        raise ValueError('invalid observation or channel')
    return y-hi if y > hi else y-lo if y < lo else 0

r = [residual(y, lo, hi) for _, y, lo, hi in rows]
area = sum(max(0, r[i]) * (rows[i+1][0]-rows[i][0])
           for i in range(len(rows)-1))
assert r == [0,5,35,75,50,10,0]
assert max(r) == 75 and area == 175
assert residual(80, 90, 110) == -10

# name, disruption loss, cost, required conditions
methods = [
    ('monitor', 500, 0, [True]),
    ('rush', 100, 450, [True]),
    ('reserve', 220, 120, [True, True, True]),
    ('schedule', 300, 80, [True]),
]

def qualify(cost, conditions, budget=300):
    if cost > budget or any(c is False for c in conditions):
        return 'REJECT'
    if any(c is not True for c in conditions):
        return 'DEFER'
    return 'CANDIDATE'

eligible = [(loss+cost, name) for name, loss, cost, gates in methods
            if qualify(cost, gates) == 'CANDIDATE']
assert min(eligible) == (340, 'reserve')
assert qualify(120, [True, None]) == 'DEFER'
assert qualify(450, [True]) == 'REJECT'
assert qualify(120, [False, None]) == 'REJECT'
print('Residuals:', r, 'positive area:', area)
print('Lowest modeled loss among candidates:', min(eligible))
print('No execution authorization is implied.')
```

The CANDIDATE label is a local lab screening result, not one of the five formal inheritance dispositions. It means only that the simplified gates passed.

## 14. A minimal episode record

```json
{
  "episode_id": "CORI-DEMO-001",
  "version": 1,
  "evidence_status": "synthetic",
  "perspective_id": "order-index-daily",
  "decision_as_of_day": 2,
  "reference_version": "demo-reference-v1",
  "observed_prefix": [100, 125, 170],
  "residual_prefix": [0, 5, 35],
  "subject_id": "north-workshop-demo",
  "candidate_method": "cancellable-backup-reservation",
  "inheritance_disposition": "DEFER",
  "unresolved_condition": "backup-delivery-capacity",
  "execution_authorized": false
}
```

This is an abbreviated teaching record, not a complete SPEC-001 conformance fixture. The later trajectory and outcome belong in a subsequent evidence snapshot, not in the day-2 decision input.

## 15. From one episode to growing intelligence

The story becomes a learning loop when the workshop retains both successful and unsuccessful qualifications. A new episode may reveal that a reservation works only with particular cancellation terms. Another may reveal that a schedule adjustment is cheaper when inventory is high. These differences can refine the method contract and the archive's perspectives.

MTE (Minimal Threshold Evolution) concerns the local conditions under which a method can enter and survive in a method ecology. MET (Method Evolution and Transfer) concerns the generation, execution, verification and transfer of methods. Neither local survival nor frequent reuse proves global optimality.

A future Brain Unit Society could distribute observation, supplier qualification, subject preservation and outcome verification among autonomous professional units. Shared episode identity would permit cooperation without requiring identical internal representations. Caller-Side Mapping and progressive handshaking would qualify exchanges; disagreement and missing evidence would remain visible.

The present example demonstrates the conceptual loop only. Collective learning advantages require separate experiments.

## 16. Exercises and open relay

1. Increase the day-3 reference upper bound to 200. Recompute the residual and explain why the reference revision needs evidence and versioning.
2. Reduce North Workshop's stock to 30. Redesign its preservation contract without assuming that the earlier response remains suitable.
3. Mark backup capacity unknown. Verify that the lab defers the method instead of treating uncertainty as approval.
4. Construct a second episode with identical early geometry but different supply capacity. Explain why retrieval similarity and inheritance qualification differ.
5. Add uncertainty intervals to disruption losses. Test whether the modeled advantage is robust to plausible adverse scenarios.
6. Design a prospective comparison of monitoring and reservation policies, including costs and confounding factors. Do not interpret a single successful delivery as causal evidence.
7. Assign the observation, qualification and verification tasks to independent Brain Units. Specify the evidence each must exchange and how conflicting findings are retained.

Open research directions include dynamic reference construction, causal qualification under incomplete mechanisms, boundary-aware differential archiving, growing actionability, and GERML transfer to other domains. The examples that follow isolate these responsibilities for more focused experiments.

## 17. Takeaway and next steps

The workshop does not need to defeat collective inertia. It needs to recognize it, differentiate its consequences, localize actionable harm, qualify responses and learn from verified outcomes while preserving future choices.

The most important lesson is that a collective deviation, a subject's harm and a qualified intervention are three different intelligence objects.

Continue with:

- [EX-002 — Reference Channel and Residual Measurement Lab](EX-002-Reference-Channel-and-Residual-Measurement-Lab.md)
- [EX-003 — Benign and Harmful Inertia Lab](EX-003-Benign-and-Harmful-Inertia-Lab.md)
- [EX-004 — Object-Link-and-Subject Response Lab](EX-004-Object-Link-and-Subject-Response-Lab.md)
- [CORI-001 — Collective Overreaction and Response Intelligence](../papers/CORI-001-Collective-Overreaction-and-Response-Intelligence.md)
- [SPEC-001 — Collective Response Episode](../specs/SPEC-001-Collective-Response-Episode.md)

Relative links refer to the planned CORI repository layout. This example is an educational research artifact, not operational procurement or investment advice.
