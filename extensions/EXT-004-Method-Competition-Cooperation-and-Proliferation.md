# EXT-004 — Method Competition, Cooperation and Proliferation

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 · 2026-12-22  
**Status:** Proposed research extension; synthetic executable illustration; empirical validation open.

## 1. From a method library to a growing method ecology

A manufacturer facing a persistent shortage has learned to reschedule production. Another manufacturer has learned to reserve capacity with alternative suppliers. Neither method is universally superior. The first may preserve cash when demand is uncertain; the second may preserve delivery continuity when qualified capacity exists. A third method may emerge by combining a small reservation with revised scheduling.

The important intelligence is not simply the ability to select among these three methods. It is the ability to discover where each method works, preserve the evidence of its failures, inherit useful components, and create new methods without destroying valuable alternatives.

CORI therefore proposes a growing ecology of response methods. Its population consists of versioned method structures, not merely executable instructions or numerical parameters. A method has a local habitat, qualification conditions, resource requirements, evidence, failure boundaries, and lineage. The ecology is an engineering hypothesis, not a claim that biological evolution directly explains financial or organizational behavior.

See [CORI-022](../papers/CORI-022-MTE-Selection-and-Growing-Method-Ecology.md) and [CORI-017](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md).

## 2. MTE selection and MET learning

Minimal Threshold Evolution (MTE) concerns local viability: a method may survive in a particular habitat by satisfying a minimum threshold, without being globally optimal. Method Evolution and Transfer (MET) concerns the generation, execution, verification, revision and transfer of methods. These are complementary but distinct responsibilities.

Three gates must remain separate:

1. **Viability:** can a method satisfy the subject's hard constraints and minimum benefit threshold in this habitat?
2. **Comparative advantage:** how does it compare with other qualified methods under a common subject, horizon, baseline and loss definition?
3. **Execution authorization:** has the responsible subject authorized this particular action, scope and time window?

A viable method may remain dormant. A method with high predicted advantage may be disqualified. A qualified method is not automatically authorized. The survival of a method in an archive is also different from its permission to execute.

## 3. The method as a structured intelligence object

Represent a method version as

`M = <ID, V, P, G, O, L, S, C, W, E, F, R, A, Parents>`.

Here P is perspective, G granularity, O/L/S the object/link/subject intervention scope, C constraints, W intervention windows, E evidence, F failure boundaries, R outcome residual history, and A the executable action structure. Parents identifies immutable source versions and the components inherited from each.

A habitat is a qualified combination of perspective, subject class, context, granularity and time regime. A method may occupy several habitats with different qualification records. A shared method identity does not imply identical local applicability.

Separate the method's structural identity from its execution instances. Updating a qualification record need not create a new executable version; changing the action structure or a material precondition does. Record both changes with provenance and effective time.

## 4. Competition without forced global ranking

For a common evaluation contract, let the modeled loss of method m lie in [L_m, U_m], including execution cost and risk in compatible units. Let the no-action counterfactual loss lie in [L_0, U_0]. A conservative interval for net advantage is

`Adv(m) = [L_0 - U_m, U_0 - L_m]`.

The interval is a bound under the stipulated scenario model, not a statistical confidence interval. Dependence between scenarios can permit tighter paired bounds, but must be modeled explicitly.

A candidate passes the benefit gate if its lower advantage bound is at least the local threshold. Hard safety, rights, liquidity, resource and deadline constraints cannot be compensated by a high score.

Compare methods only within a qualified common contract. Interval dominance is established conservatively when one method's lower advantage bound exceeds another's upper bound. Overlap means this test cannot establish dominance, not that the methods are equivalent. Where losses cannot be expressed in common units, use a typed Scoring Tree with Uncertainty and retain unresolved comparisons.

A slow method with a long-term advantage and a fast emergency method can coexist. Different habitats should not be collapsed into one leaderboard.

## 5. Cooperation and independent composition qualification

Methods may cooperate sequentially, in parallel, conditionally or through shared evidence. Cooperation can be implemented through FIU composition: a parent flow delegates bounded responsibilities to child flows and receives typed outcomes.

Composition is itself a method-generation operation. It must specify interface compatibility, resource contention, timing dependencies, shared exposures, rollback boundaries and the ownership of verification.

The advantage of A+B is not generally Adv(A)+Adv(B). Both may prevent the same loss; they may interfere with each other or create a new benefit. Evaluate the composite against its own counterfactual baseline and qualify it independently.

In BUSI, autonomous Brain Units may negotiate such a composition through progressive handshaking and caller-side mapping. The contract specifies the cooperation boundary rather than requiring identical internal representations. Pairwise alignment and Unaligned AND preserve independent constraints; an unknown constraint is not silently treated as true.

## 6. Two-Ways CCC and inheritance

Positive CCC evidence identifies common structures that support inheritance: comparable exposure, compatible time windows, equivalent quality requirements, or transferable scheduling components. Reverse or exclusion evidence identifies differences that defeat inheritance: missing authority, changed capacity, incompatible units, stale evidence or a new feedback loop.

The two directions must be recorded separately. A strong positive match does not cancel a decisive exclusion condition.

The inheritance dispositions are FULL, PARTIAL, CONDITIONAL, DEFER and REJECT. FULL means the complete method passes the defined inheritance contract, not that execution is authorized. PARTIAL requires independent qualification of the inherited component. CONDITIONAL records an explicit future condition. DEFER preserves unresolved evidence. REJECT records a known failure of the current contract, not necessarily a permanent judgment across all habitats.

A child method can inherit an action component from one parent, a qualification test from another, and a failure boundary from a third. Preserve the provenance of each component.

## 7. Residual-driven proliferation

Proliferation should be driven by an identified intelligence gap rather than indiscriminate mutation.

| Residual | Candidate growth operation |
|---|---|
| Qualification | Acquire evidence, narrow scope, change a precondition |
| Execution | Shorten a flow, replace a failing component, improve rollback |
| Prediction | Revise a reference or outcome model |
| Comparative-effect | Reconsider the baseline or response mechanism |
| Localization | Add a perspective or boundary compensation structure |
| Coverage | Create a method for an underserved habitat |

These residuals may share evidence. Do not count correlated signals as independent confirmations. A reference-model revision must not be confused with a demonstrated improvement in the response method.

Small-Change experiments isolate one structural modification where feasible. A child is a hypothesis until tested. Record the parent version, changed component, intended residual reduction, experimental contract and result. Failed children remain useful evidence.

## 8. Controlled proliferation and evolutionary freedom

A growing ecology needs finite resources. Introduce a per-generation experimental budget, maximum active candidates per habitat, duplicate detection, evidence expiry and a protected exploration allocation. These controls regulate testing, not the permanent existence of knowledge.

Use lifecycle states such as proposed, testing, qualified, dormant, superseded and retired. Retirement from active search should preserve an auditable record. Reactivation requires current qualification.

Avoid pruning solely on short-term popularity. A rare method may protect a subject under an uncommon regime. Conversely, preserving every executable variant in the active pool can cause search and maintenance costs to overwhelm useful intelligence.

Threshold debt arises when a method repeatedly passes a narrow local gate while accumulating neglected risks or dependence. Monitor concentration, switching cost, rollback capability, stale evidence and uncovered habitats. Evolutionary freedom includes the ability to abandon a once-successful method and to maintain viable alternatives.

## 9. Synthetic laboratory: two habitats, one cooperative child

Use a common modeled no-action loss interval [55,65] for each habitat in this illustration. The habitats are separately evaluated; identical numerical baselines are a teaching simplification. The short-window subject has a two-day deadline and budget 12. The patient subject has a ten-day deadline and budget 20. The minimum conservative advantage is 2.

| Method | Loss interval | Cost | Days | Evidence |
|---|---:|---:|---:|---|
| A: reschedule | [42,49] | 5 | 1 | confirmed |
| B: reserve capacity | [35,45] | 8 | 2 | confirmed |
| C: long-term redesign | [25,38] | 18 | 8 | confirmed |
| D: naive A+B | unknown | 13 | 2 | incompatible resource plan |
| E: small reservation + scheduling | [30,40] | 11 | 2 | pending, then confirmed |

Costs are already included in the loss intervals and are used separately as resource gates, not deducted twice. A and B are initially qualified candidates in both habitats. C is viable only in the patient habitat. D is rejected. E is deferred until independent evidence is obtained.

After the stipulated evidence arrives, E passes the short-window gates. Its conservative advantage is 15, versus 10 for B and 6 for A. E's interval [15,35] overlaps B's [10,30]; hence it does not establish strict interval dominance. It is a promising candidate under a maximin rule, not a proven superior method. No action is authorized by this experiment.

## 10. Executable reference kernel

The following Python 3 example uses only the standard library. It is a minimal qualification and selection demonstration, not an implementation of the full CORI or Two-Ways CCC architecture.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Method:
    id: str
    loss: tuple | None
    cost: int
    days: int
    evidence: bool | None
    compatible: bool = True
    parents: tuple = ()

@dataclass(frozen=True)
class Habitat:
    budget: int
    deadline: int
    threshold: int = 2
    baseline: tuple = (55, 65)

def advantage(m, h):
    if m.loss is None:
        return None
    return (h.baseline[0] - m.loss[1], h.baseline[1] - m.loss[0])

def qualify(m, h):
    if not m.compatible or m.cost > h.budget or m.days > h.deadline:
        return 'REJECT'
    if m.evidence is False:
        return 'REJECT'
    a = advantage(m, h)
    if a is not None and a[0] < h.threshold:
        return 'REJECT'
    if m.evidence is None or a is None:
        return 'DEFER'
    return 'CANDIDATE'

def select(methods, h):
    eligible = [m for m in methods if qualify(m, h) == 'CANDIDATE']
    return max(eligible, key=lambda m: (advantage(m, h)[0], m.id), default=None)

short = Habitat(12, 2)
patient = Habitat(20, 10)
a = Method('A', (42, 49), 5, 1, True)
b = Method('B', (35, 45), 8, 2, True)
c = Method('C', (25, 38), 18, 8, True)
d = Method('D', None, 13, 2, None, False, ('A', 'B'))
e = Method('E', (30, 40), 11, 2, None, True, ('A', 'B'))
pool = [a, b, c, d, e]
assert advantage(a, short) == (6, 23)
assert advantage(b, short) == (10, 30)
assert qualify(c, short) == 'REJECT'
assert qualify(c, patient) == 'CANDIDATE'
assert qualify(d, patient) == 'REJECT'
assert qualify(e, short) == 'DEFER'
assert select(pool, short).id == 'B'
assert select(pool, patient).id == 'C'
e_confirmed = replace(e, evidence=True)
assert qualify(e_confirmed, short) == 'CANDIDATE'
assert advantage(e_confirmed, short) == (15, 35)
assert select([a, b, c, d, e_confirmed], short).id == 'E'
assert advantage(e_confirmed, short)[0] <= advantage(b, short)[1]
print('12 assertions passed; no execution authorized.')
```

The final assertion explicitly checks the lack of strict interval dominance over B. The confirmation flag represents stipulated evidence, not evidence acquired by this code. The kernel omits rights and safety checks; a production contract must include them as independent hard gates.

## 11. Differential archiving and method lineage

Maintain independent indexes for habitat, action structure, qualification residual, outcome evidence and lineage. A shared version ID connects these indexes. Retrieve economically using event sequence and anchor-relative localization, then qualify the method in the target habitat. Apply secondary boundary compensation where partitioning can omit useful neighbors.

A minimal archive entry follows. The evidence update does not change the executable structure, so it is a qualification revision rather than a new method version.

```json
{
  "method_id": "E",
  "version": 1,
  "parents": ["A@1", "B@1"],
  "inherited_components": ["A@1:scheduling", "B@1:reservation"],
  "change": "reduce reservation scope and coordinate timing",
  "habitat": "short-window-manufacturer",
  "qualification_revision": 2,
  "qualification": "CANDIDATE",
  "modeled_advantage_interval": [15, 35],
  "evidence": {"type": "synthetic-stipulation", "status": "confirmed-in-lab"},
  "failure_boundaries": ["budget below 11", "deadline below 2 days", "capacity evidence expires"],
  "execution_authorized": false,
  "empirical_validation": "not-performed"
}
```

The lineage is a directed acyclic graph of immutable versions. Qualification revisions and execution outcomes attach to versions without overwriting their history. A method with multiple parents should not be forced into a single-parent tree.

## 12. Collective method learning and governance

A procurement BU can propose reservation variants, a production BU can propose scheduling variants, and a verification BU can challenge the claimed compatibility. Each retains its own evidence and may decline a cooperation contract. The subject's responsible authority controls actual execution.

A practical loop is: call for a missing capability; exchange profiles; map local perspectives; negotiate a bounded composition; test independently; archive positive and negative evidence; update local method habitats. The cooperation protocol may itself become a method subject to residual-driven revision.

Collective learning must not become collective conformity. Preserve dissent, source provenance and correlated evidence identifiers. Avoid rewarding BUs solely for producing more variants or securing more executions. Evaluate their contribution to verified coverage, preservation, resource economy and reliable cooperation.

## 13. Experimental roadmap

| Priority | Experiment | Measurement and baseline |
|---|---|---|
| P0 | Habitat-specific selection | Qualified coverage and loss versus global ranking |
| P0 | Independent composition | Paired scenario loss versus best parent and naive composition |
| P0 | Residual-guided generation | Validated children per test budget versus random mutation |
| P0 | Exclusion-aware inheritance | Unsafe or invalid transfers versus similarity-only retrieval |
| P1 | Controlled proliferation | Coverage, search cost and duplicate rate versus unbounded growth |
| P1 | Rare habitat preservation | Regime-shift recovery versus popularity-based pruning |
| P1 | Collective learning | Held-out performance and cooperation cost versus isolated BUs |

Use identical disturbance scenarios for paired comparisons, as-of-time evidence, separate training and evaluation episodes, and explicit costs. Report negative outcomes and uncertainty. No synthetic example establishes empirical superiority. A method ecology should be rejected or revised if its added complexity fails to improve qualified coverage or verified outcomes at comparable resource cost.

## 14. GERML transfer and open residuals

The shared skeleton is method identity, event-residual localization, qualification, composition, execution, verification and lineage. Domain plugins define the object, reference, constraints, outcome and valid intervention scope. Transfer the skeleton rather than the domain-specific response rule.

Open questions include how to measure meaningful method diversity, how to allocate exploration resources under uncertainty, how to detect semantic duplicates across perspectives, how to qualify emergent multi-method feedback, and how to preserve evolutionary freedom when resources are scarce. These are research relay opportunities rather than solved problems.

## 15. Research high-water mark and navigation

**Do not merely select the best available response method. Grow an ecology in which locally viable methods can coexist, cooperate, inherit qualified intelligence, and generate new methods under controlled experimental budgets.**

- Previous: [EXT-003 — Intervention Windows](EXT-003-Intervention-Windows-and-Actionability-Evolution.md).
- Next: [EXT-005 — Collective Inertia in Brain Unit Societies](EXT-005-Collective-Inertia-in-Brain-Unit-Societies.md).
- Contracts: [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md), [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md), [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md).
- Laboratories: [EX-006](../examples/EX-006-Historical-Response-Method-Inheritance-Lab.md), [EX-009](../examples/EX-009-Financial-Brain-Unit-Society-Lab.md), [EX-010](../examples/EX-010-End-to-End-Growing-Response-Intelligence.md).
- Figures: [Growing Response Method Learning](../figures/Fig-012-Growing-Response-Method-Learning.png), [Open Research and Relay Ecology](../figures/Fig-016-CORI-Open-Research-and-Relay-Ecology.png).

Relative links follow the proposed repository manifest and require release-time verification.
