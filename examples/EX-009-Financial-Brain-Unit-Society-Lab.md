# EX-009 — Financial Brain Unit Society Lab

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 · **Date:** 2026-12-22  
**Status:** Synthetic, reproducible teaching experiment; proposed protocol, not a validated financial system.

![Financial Brain Unit Society](../figures/Fig-015-Financial-Brain-Unit-Society.png)

## 1. A story: five specialists receive the same call

A fictional institution manages a portfolio while preserving cash, liquidity and its ability to meet future obligations. A credit warning triggers a rapid market decline. Its analysts disagree. One sees a valuation opportunity, another sees a dangerous feedback loop, a third sees a changing credit regime, a fourth sees a statistical anomaly, and a fifth sees a liquidity problem.

The institution could ask everyone to vote. But a vote would conceal the different questions being answered. Instead, it asks each specialist to explain what it knows, what it does not know, and which response methods it can qualify.

The specialists are autonomous Brain Units (BUs). They need not use the same internal representation, algorithm or archive. They share an episode identity and negotiate the meaning of information exchanged across their boundaries.

This experiment asks whether such differences can become resources for cooperation and method learning rather than obstacles to agreement. It builds on [EX-007](EX-007-Five-Perspectives-on-One-Market-Event.md), [CORI-023](../papers/CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society.md) and [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md).

## 2. Learning objectives

- Distinguish shared episode identity from shared intelligence representation.
- Demonstrate progressive handshaking and caller-side perspective mapping.
- Organize bidirectional Mountain-Echo without forcing global agreement.
- Separate retrieval similarity, method qualification and execution authorization.
- Preserve disagreement through pairwise alignment and Unaligned AND.
- Learn from cooperation failures and verified outcomes, including failures of the organization itself.

## 3. The common episode and evidence boundary

Use the synthetic episode SYN-MKT-007 from EX-007. Its price index is 100, 95, 85, 75, 78, 82 on days 0–5. Day 3 is the decision cutoff. Days 4–5 are held out for later observation. A price rebound does not establish that a response was effective or that the preceding decline was irrational.

The five perspective records at day 3 are:

| BU | Observation | Reference channel | Signed residual | Responsibility |
|---|---:|---|---:|---|
| Value | 75 | [90,110] index | -15 | Business value and long-horizon uncertainty |
| Reflexivity | 1.6 | [0.8,1.2] feedback index | +0.4 | Price–funding–fundamentals feedback |
| Macro | 190 | [90,130] basis points | +60 bp | Credit regime and macro constraints |
| Statistical | -25% | [-12%,12%] return | -13 pp | Local trajectory and pattern evidence |
| Exposure | 18 | [0,12] loss units | +6 | Subject-specific liquidity and exposure |

These are stipulated teaching inputs, not estimated financial quantities. Their units and horizons differ. Summing their residuals would be meaningless. The five perspectives are inspired by public approaches associated with Buffett, Soros, Dalio, Simons and BlackRock; they neither reproduce proprietary algorithms nor represent actual decisions by those people or institutions.

## 4. Independent intelligence habitats

Each BU maintains its own Perspective Profile, differential archive, reference builder, method registry and qualification policy. The value BU may organize cases by valuation gap and business durability; the statistical BU may organize them by VIP sequence and anchor geometry. Neither must rebuild its archive to match the other.

A shared identity links these records. Every returned claim carries its perspective, units, horizon, evidence snapshot and version. Archive nodes may contain qualified methods, failed methods and unresolved residuals. The same episode may occupy several nodes across independent trees.

A coordinating role is used in this lab for readability. It is not a permanent central authority. Any BU may initiate a call, decline a task or propose a new collaboration within its permissions.

## 5. Progressive Digital Handshaking

| Stage | Exchange | Example |
|---|---|---|
| H0 Discovery | Identity and public capabilities | Find a credit specialist |
| H1 Capability | Schema, supported perspectives, limits | Ask whether spreads and horizons are supported |
| H2 Semantic | Caller-side mapping and mapping qualification | Translate a funding question into a credit-spread query |
| H3 Task | Scope, evidence cutoff, resource limit | Request historical stress analogues as of day 3 |
| H4 Commitment | Deliverable, expiry, responsibility, exit | Agree to independently check a proposed response |

A simple read-only query may stop before H4. A commitment does not grant permission to execute a financial action. Unknown mappings must remain unknown; a caller must not silently substitute a convenient unit or horizon.

## 6. Bidirectional Mountain-Echo

The Exposure BU calls the Value BU: can a valuation-based response fit a two-to-ten-day liquidity obligation? The Value BU returns a qualified echo: its proposed method requires a 180-day horizon and cannot establish near-term liquidity safety.

The Value BU calls back: which liquidity constraint prevents the subject from retaining the long-horizon option? The Exposure BU returns the cash floor and timing constraint. This reverse call may generate a new research question: can a smaller, reversible exposure adjustment preserve the option without claiming that the valuation method itself has become short-term?

Meanwhile the Reflexivity BU calls the Macro BU for evidence of funding deterioration. The Macro BU returns a credit-stress observation, not proof of a causal feedback loop. The Statistical BU returns a trajectory match but discloses that its current-regime validation is missing.

Calling, Echoing, Grouping and Recalling are distinct operations. A group of echoes is an evidence collection, not a consensus. Recalls should be bounded by deadlines, resource budgets and call depth. Duplicate evidence must not be counted as independent confirmation.

## 7. Pairwise alignment and Unaligned AND

The caller aligns only the dimensions needed for a particular cooperation task. For example, the Macro and Reflexivity BUs can align observation time and credit-spread units. Their causal interpretations remain distinct. The Value and Exposure BUs can align the subject's maximum holding horizon without equating valuation residual with liquidity loss.

Use an Unaligned AND as a conjunction of separately meaningful, qualified predicates, rather than a numerical sum of incomparable scores:

- Exposure BU: cash floor is preserved.
- Macro BU: stress assumptions are within the declared scenario scope.
- Method BU: conservative net comparative advantage meets its local threshold.
- Verification BU: evidence is timely and applicable.

Each predicate retains its owner, provenance and scope. False blocks qualification; unknown defers it; all true permits candidate status only. Contradictory claims about the same predicate require resolution or explicit deferral, not majority voting. This simplified three-valued gate is an illustrative interface, not a complete implementation of Two-Ways CCC or Unaligned AND.

## 8. Experiment A — independent proposals

The subject permits a maximum horizon of 10 days, response budget of 8 units, minimum cash of 20 units and conservative net advantage of 2 units. The baseline modeled loss is 40 units. Advantage intervals below are stipulated net improvements against that baseline, already accounting for modeled response costs. They are not confidence intervals estimated from data.

| Method | Owner | Horizon | Cost | Cash lower bound | Net advantage interval | Evidence |
|---|---|---:|---:|---:|---|---|
| M1 valuation | Value | 180 | 6 | 22 | [-4,20] | available |
| M2 feedback adaptation | Reflexivity | 5 | 4 | 23 | [3,9] | available |
| M3 regime response | Macro | 30 | 7 | 21 | [2,12] | available |
| M4 statistical response | Statistical | 3 | 3 | 25 | [4,11] | unknown |
| M5 exposure adjustment | Exposure | 2 | 5 | 24 | [2,7] | available |

M1 and M3 fail the horizon gate; M1 also fails the conservative advantage gate. M4 is deferred because evidence is missing. M2 and M5 are candidates. Under the declared conservative ranking rule M2 ranks first. No execution is authorized. No action remains a comparator, not a guarantee of safety.

This is a local MTE (Minimal Threshold Evolution) selection environment. A method may be viable in one habitat and not another. Survival or selection is not evidence of universal superiority. MET (Method Evolution and Transfer) concerns the generation, execution, verification and transfer of methods; it is a complementary research axis, not another expansion of MTE.

## 9. Experiment B — cooperation and composition

The Reflexivity and Exposure BUs propose a child method M6: a staged, reversible response with an explicit liquidity check. The original methods remain independently versioned. M6 is not assumed to inherit their advantages additively.

| Method | Cost | Horizon | Cash lower bound | Net advantage interval | Evidence |
|---|---:|---:|---:|---|---|
| M2 + M5 naive combination | 9 | 5 | 18 | unknown | unknown |
| M6 redesigned composition | 7 | 5 | 22 | [5,10] | unknown initially |

The naive combination fails budget and cash constraints. M6 satisfies the numerical gates but is deferred until the joint method has its own evidence. A synthetic second snapshot supplies a successful compatibility check. In that snapshot M6 becomes a candidate with a conservative advantage of 5, compared with 3 for M2. This is a demonstration of the qualification mechanism, not evidence that cooperation actually improves financial outcomes.

The additional candidate emerges from a change in the method and its evidence, not from suppressing disagreement or relaxing the subject's preservation contract. This illustrates growing actionability.

## 10. Reproducible Python lab

Save the following block as `fbus_lab.py` and run `python fbus_lab.py` with Python 3.10 or later. No third-party packages are required.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Method:
    id: str
    horizon: int
    cost: int
    cash: int
    lower: int | None
    evidence: bool | None
    available_day: int = 3

methods = [
    Method('M1', 180, 6, 22, -4, True),
    Method('M2', 5, 4, 23, 3, True),
    Method('M3', 30, 7, 21, 2, True),
    Method('M4', 3, 3, 25, 4, None),
    Method('M5', 2, 5, 24, 2, True),
]

def qualify(m, cutoff=3, horizon=10, budget=8, cash_floor=20):
    if m.available_day > cutoff:
        return 'DEFER'
    if (m.horizon > horizon or m.cost > budget or m.cash < cash_floor
            or (m.lower is not None and m.lower < 2)
            or m.evidence is False):
        return 'REJECT'
    if m.lower is None or m.evidence is None:
        return 'DEFER'
    return 'CANDIDATE'

def candidates(ms, cutoff=3):
    return sorted((m for m in ms if qualify(m, cutoff) == 'CANDIDATE'),
                  key=lambda m: (-m.lower, m.id))

def unaligned_and(values):
    if any(v is False for v in values):
        return False
    if any(v is None for v in values):
        return None
    return True

naive = Method('M2+M5', 5, 9, 18, None, None)
child = Method('M6', 5, 7, 22, 5, None)
confirmed = replace(child, evidence=True, available_day=4)
assert [qualify(m) for m in methods] == [
    'REJECT', 'CANDIDATE', 'REJECT', 'DEFER', 'CANDIDATE']
assert candidates(methods)[0].id == 'M2'
assert qualify(naive) == 'REJECT'
assert qualify(child) == 'DEFER'
assert qualify(confirmed, cutoff=3) == 'DEFER'
assert qualify(confirmed, cutoff=4) == 'CANDIDATE'
assert candidates(methods + [confirmed], cutoff=4)[0].id == 'M6'
assert unaligned_and([True, None]) is None
assert unaligned_and([True, None, False]) is False
assert unaligned_and([True, True]) is True
print('10 assertions passed')
print('Day 3:', [m.id for m in candidates(methods)])
print('Day 4:', [m.id for m in candidates(methods + [confirmed], 4)])
```

The day-4 comparison deliberately holds the original numerical assumptions fixed to isolate the evidence gate. A real deployment must requalify all inputs, reference versions, prices, costs and constraints at the new decision time. It must not reuse stale day-3 estimates automatically.

## 11. Example cooperation record

```json
{
  "episode_id": "SYN-MKT-007",
  "record_id": "FBUS-DEMO-009",
  "schema_version": "0.1.0",
  "as_of_day": 3,
  "caller": "BU-Exposure",
  "callee": "BU-Reflexivity",
  "handshake_stage": "H4",
  "mapping": {
    "scope": "subject liquidity and funding stress",
    "status": "qualified_for_demo",
    "unmapped": ["intrinsic_value", "causal_feedback_strength"]
  },
  "parent_methods": ["M2", "M5"],
  "child_method": "M6",
  "qualification": "DEFER",
  "qualification_residual": "joint compatibility evidence missing",
  "evidence_ids": ["SYN-D3-EXPOSURE", "SYN-D3-FEEDBACK"],
  "evidence_class": "synthetic",
  "execution_authorized": false,
  "expires_after_day": 4
}
```

This teaching record illustrates the proposed interfaces rather than claiming strict conformance to a deployed schema. A production record should include signatures, permission scope, mapping versions, evidence availability timestamps, revocation and audit references. FIMER may retain the method lineage and evidence links without duplicating sensitive raw records.

## 12. Experiment C — learning after observation

At day 5 the price index is 82. This alone says nothing about M6's causal effect. Suppose a separate synthetic replay yields baseline loss 40 and M6 loss 34, including cost. The modeled improvement is 6, within its stipulated [5,10] range. If the baseline is only a scenario rather than an observed or credibly estimated counterfactual, label the result scenario evidence.

Four residuals route learning to different responsibilities:

| Residual | Example | Learning owner |
|---|---|---|
| Execution | Staged action misses its timing window | Execution BU |
| Prediction | Funding stress differs from forecast | Reference or Macro BU |
| Comparative effect | Realized benefit falls below expected benefit | Method and Verification BUs |
| Qualification | Previously assumed liquidity is unavailable | Exposure and qualification BUs |

Do not infer comparative effect from a simple before/after price change. A prospective evaluation requires a frozen baseline, cost model, outcome horizon and uncertainty treatment. Any real action additionally requires independent authorization, monitoring and rollback conditions.

## 13. The society itself becomes a learning object

A useful collaboration creates organizational memory: which partners answer which calls, which mappings are reliable, which method compositions fail and which evidence sources are duplicated. These records may form secondary differential archives of cooperation episodes.

Some organizational inertia is beneficial: stable schemas, reliable partner relationships and reusable contracts. Other inertia may be harmful: automatic deference to a prestigious BU, stale mappings, exclusion of minority evidence or repeated calls that consume resources without improving decisions.

Apply CORI recursively. Localize actionable organizational harm, qualify a governance change, and evaluate its outcome. For example, replace repeated unrestricted recalls with a bounded recall policy, but preserve an escalation path for novel evidence. Do not equate fewer calls with better intelligence if relevant evidence is lost.

A failed cooperation can produce a reusable mapping correction, a narrower task contract or a new method component. The objective is growing collective method intelligence, not compulsory agreement or uncontrolled proliferation.

## 14. Validation plan and open research relay

Compare independent BUs, simple voting, a centralized feature model, and the proposed cooperation protocol under identical information, resource and authorization constraints. Use chronological splits, point-in-time evidence and matched scenario sets. Report qualification errors, missed candidates, cost-adjusted outcome distributions, call counts, latency, duplicate evidence rates and method growth costs. Include failed cases and uncertainty; avoid survivorship bias.

| Direction | Priority | Test or deliverable |
|---|---|---|
| Caller-side mapping | P0 | Inject unit and horizon mismatches; measure false qualification |
| Evidence independence | P0 | Duplicate source records; verify no artificial confidence gain |
| Unaligned AND | P0 | Test unknown and contradictory predicates without forced aggregation |
| Composition qualification | P0 | Compare independently tested combinations against naive unions |
| Collective learning | P1 | Measure out-of-sample improvement versus isolated method learning |
| Organizational inertia | P1 | Test stale partner preferences and bounded recall policies |
| Cross-domain relay | P1 | Transfer protocol to supply-chain BUs using GERML plugins |

A negative result is useful: if cooperation costs exceed benefits, preserve the failure boundary and learn when independent response is preferable. The lab does not establish that heterogeneous BUs outperform centralized systems.

## 15. Conclusion and next steps

**Standardize the cooperation boundary, not the intelligence within it.**

A Financial Brain Unit Society is a proposed environment in which professional intelligence can remain independent while discovering and learning from its differences. Shared identity, progressive handshaking, local alignment, conditional inheritance and independent verification provide the engineering starting points. Subject preservation remains a hard responsibility rather than a score that can be traded away by collective enthusiasm.

Continue with [EX-010 — End-to-End Growing Response Intelligence](EX-010-End-to-End-Growing-Response-Intelligence.md). Related reading: [CORI-022](../papers/CORI-022-MTE-Selection-and-Growing-Method-Ecology.md), [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md), [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md), and [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md). Relative links refer to planned repository assets and should be checked at release.
