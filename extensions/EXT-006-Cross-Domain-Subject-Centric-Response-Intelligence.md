# EXT-006 — Cross-Domain Subject-Centric Response Intelligence

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 | **Date:** 2026-12-22  
**Status:** Proposed research extension; synthetic executable illustration, not empirical validation.

## Abstract

Collective inertia is encountered in financial markets, supply networks, organizations, engineering systems, and societies of autonomous intelligence units. Its consequences are not intrinsic to the collective trajectory alone: they depend on the subject, its interaction links, resources, objectives, rights, and available response methods. This extension proposes Cross-Domain Subject-Centric Response Intelligence (CSRI) as a reusable organization of intelligence responsibilities built upon CORI and Generalized Event-Residual Method Learning (GERML). It distinguishes transferable computational infrastructure, transferable structural methods, and domain-specific response intelligence. A shared algorithm skeleton supports independent domain plugins, differential archives, conditional inheritance, intervention qualification, outcome verification, and controlled method growth. The proposed universality concerns the organization of these responsibilities, not the universal validity of any particular metric, causal model, or response rule.

## 1. A simple story across domains

A manufacturer encounters a persistent shortage after an initial demand shock. It cannot restore the entire supply market, but it may establish an alternative supplier link or revise its production schedule. A portfolio manager encounters persistent credit-market stress. The manager cannot restore market confidence, but may examine exposure and liquidity. A Brain Unit repeatedly calls a familiar partner while overlooking independent evidence. It may discover another qualified partner without dismantling the existing cooperation network.

These stories have different objects, units, causal mechanisms, and authorities. Yet each asks a similar structural question: what part of an external process matters to this subject, and which qualified changes can preserve its function and future options?

The commonality is a research hypothesis about intelligence organization, not proof that these problems share identical solutions. Stable supplier relationships, investment policies, and cooperation protocols may also embody beneficial accumulated intelligence. Removing inertia indiscriminately can destroy value.

## 2. Subject-centric structural representation

Define a domain-specific episode as

`E = (id, O, S, L, Y, B, R, C, U, P)`

where O is the object, S the subject, L the interaction structure, Y the observed response, B the reference channel, R the residual trajectory, C the constraints, U uncertainty, and P evidence provenance. A shared episode identity may support several independent perspectives without requiring a shared metric space.

For a scalar observation y and a reference interval [l,u], define signed residual r as y-u above u, y-l below l, and zero otherwise. Vector, categorical, and graph-valued observations require qualified domain-specific representations. Missing observations remain unknown rather than zero.

Subject harm is represented separately as `H_S(t) = h_S(O(t), L(t), S(t), context(t))`. A residual is not automatically harm, and harm is not automatically actionable. Reference channels may be uncertain or endogenous; preserve their versions and distinguish reference evolution from causal feedback (EXT-001). Harm may persist after an object residual disappears (EXT-002).

Subject preservation includes continuity of essential functions, resources, rights, reversibility, and future action capacity. It is not a guarantee of zero loss, nor permission to transfer harm to other subjects.

## 3. Shared responsibilities and domain plugins

![CORI open research and relay ecology](../figures/Fig-016-CORI-Open-Research-and-Relay-Ecology.png)

The proposed GERML skeleton separates the following nine plugin contracts. Each plugin declares its schema version, units, validity horizon, evidence requirements, failure conditions, and supported operations.

| Plugin | Responsibility | Example domain variation |
|---|---|---|
| Object Adapter | Map observations to typed episodes | Orders, prices, call graphs |
| Event Extractor | Extract qualified VIP events | Shortage, credit shock, evidence omission |
| Anchor Selector | Select triggering or comparison anchors | Announcement, regime change, protocol revision |
| Reference Builder | Construct as-of-time reference channels | Demand forecast, valuation range, service envelope |
| Residual Encoder | Encode deviations and uncertainty | Index-days, basis points, missed evidence |
| Perspective Provider | Define metric and granularity | Procurement, portfolio, partner selection |
| Response Method Provider | Retrieve or propose domain methods | Reservation, exposure adjustment, alternate call |
| Outcome Evaluator | Measure effects and counterfactual uncertainty | Continuity, risk, evidence coverage |
| Constraint Provider | Supply hard gates and authority requirements | Quality, liquidity, permissions |

A plugin must not silently reinterpret another plugin's units or evidence. Unsupported mappings return an explicit unresolved state. The skeleton orchestrates responsibilities; it does not replace domain expertise.

## 4. Three levels of intelligence transfer

**Level I — Infrastructure reuse.** Reuse identifiers, versioned archives, provenance, search orchestration, test harnesses, and lifecycle records. Even this level requires privacy and schema compatibility.

**Level II — Structural method reuse.** Transfer a qualified event-sequence search, anchor-relative encoding, boundary compensation, or qualification workflow. Revalidate metric assumptions, event semantics, error bounds, and temporal alignment in the receiving domain.

**Level III — Domain method inheritance.** Transfer a specific response component only when its applicability and exclusion conditions are independently satisfied. A supplier reservation is not a portfolio trade; a portfolio hedge is not a governance intervention. Similar structural roles do not establish operational equivalence.

The levels are independent qualification targets. Infrastructure portability does not imply domain-method portability. Record the transferred component, parent version, receiving habitat, and unresolved qualification residual.

## 5. Five domain habitats

| Habitat | Object inertia | Subject preservation | Candidate response family |
|---|---|---|---|
| Financial market | Persistent repricing or liquidity stress | Solvency, liquidity, risk limits | Exposure or liquidity management |
| Supply chain | Backlogs and order amplification | Production continuity, cash, quality | Alternative sourcing and scheduling |
| Enterprise | Persistent obsolete allocation | Essential functions, staff rights, adaptability | Reversible workflow redesign |
| Engineering | Persistent operating deviation | Safety, service continuity, equipment integrity | Qualified isolation or reconfiguration |
| Brain Unit Society | Repeated calls and evidence omission | Autonomy, evidence diversity, cooperation | Alternative specialist call or local checker |

These are illustrative habitats, not prescriptions. Engineering safety controls and human rights are hard constraints, not interchangeable loss terms. Financial methods require their own risk and evidence validation. A collective response may be rational under a different perspective or information set.

## 6. Differential archiving and progressive localization

Maintain independent response, reference, subject, link, and method trees. Domain-specific perspectives can add trees without changing shared episode identity. Archive event sequences, adjacent deltas, anchor-relative geometry, context, and uncertainty. Preserve both successful and failed historical methods.

A proposed three-phase search follows MCPMA-2027:

1. Event Sequence Search: retrieve compatible VIP sequences using only evidence available at the query time. Dynamic Filler is an optional extension with explicit semantics.
2. Triggering-Anchor Framing: filter by qualified anchor-relative features. A geometric filter is valid only for its declared metric and error bounds.
3. Fine Matching: compare corresponding events, trajectories, and context using perspective-specific scores and uncertainty.

SISL secondary structures may compensate for boundary distortion. A cheap search is not necessarily complete: measure recall against exhaustive retrieval, and report any candidates lost at each phase. Mountain-Echo can distribute calls to specialist archives; a local implementation need not implement a distributed protocol to test the search skeleton.

## 7. Actionable Harmful Inertia Localization

AHIL progressively differentiates object inertia, subject-linked inertia, harmful or potentially harmful effects, causal evidence, and qualified actionability. Use separate axes for impact (beneficial, neutral, harmful, uncertain) and actionability (qualified, unavailable, unresolved).

For a candidate method m, assess its modeled net comparative advantage in a common subject-specific loss unit:

`V(m) = H_baseline - H_m - C_m - R_m`

Here H_m excludes the separately accounted cost C_m and risk allowance R_m. Do not double count costs or compare incompatible units. If losses are multidimensional, retain a Scoring Tree with Uncertainty and explicit noncompensatory gates. A positive modeled advantage cannot override rights, safety, or authorization.

Object, Link, and Subject interventions are independent method spaces. A subject may change its interaction with an object without changing the object itself. Combined methods require independent compatibility and outcome evidence. No action is a comparator, not an automatic safe option.

## 8. Conditional inheritance and temporal qualification

Two-Ways CCC is proposed to support positive applicability evidence and reverse exclusion evidence. The simplified MVP may use explicit predicates with true, false, and unknown states, but must not claim that these predicates implement the full Two-Ways CCC algorithm.

Record FULL, PARTIAL, CONDITIONAL, DEFER, or REJECT inheritance dispositions. PARTIAL requires independently qualified components; CONDITIONAL requires an explicit condition and recheck; DEFER preserves unresolved evidence; REJECT records a known exclusion. Execution authorization is separate from all five dispositions.

Intervention windows (EXT-003) include evidence validity, initiation, effect, and recovery. A method that qualifies today may fail tomorrow. Preparation methods can grow future actionability by acquiring evidence, resources, links, or cooperation. Preparation has its own costs and constraints.

## 9. Synthetic cross-domain experiment

Use three independent subjects and local loss units. Each has a no-action baseline loss of 60 local units, a budget of 12, and a two-day response window. Equal numerical baselines are a teaching convenience, not a common cross-domain scale. Candidate losses below are stipulated intervals before response cost; risk allowances are included in cost for this experiment only. Minimum conservative advantage is 2 local units.

| Domain | Candidate | Cost | Days | Residual loss interval | Evidence | Lower advantage | Disposition |
|---|---|---:|---:|---|---|---:|---|
| Supply | Alternative supplier | 8 | 2 | [30,40] | true | 12 | CANDIDATE |
| Supply | Production reschedule | 5 | 1 | [42,50] | true | 5 | CANDIDATE |
| Finance | Exposure adjustment | 6 | 1 | [35,48] | true | 6 | CANDIDATE |
| Finance | Unverified model response | 4 | 1 | [25,40] | unknown | 16 | DEFER |
| BU society | Alternative specialist | 6 | 1 | [32,44] | unknown | 10 | DEFER |
| BU society | Local evidence checker | 4 | 1 | [40,48] | true | 8 | CANDIDATE |
| BU society | Global rerouting | 15 | 3 | [25,35] | true | 10 | REJECT |

All listed candidates are assumed to pass other applicable gates except where specified. The experiment does not establish that any real intervention is safe or effective. CANDIDATE is a screening result, not FULL inheritance or execution authorization.

## 10. Executable MVP kernel

The following Python 3 example demonstrates one shared qualification function across three typed habitats. It deliberately excludes execution and causal inference.

```python
from dataclasses import dataclass, replace
from typing import Optional

@dataclass(frozen=True)
class Habitat:
    domain: str
    unit: str
    baseline: float = 60
    budget: float = 12
    window: int = 2
    minimum: float = 2

@dataclass(frozen=True)
class Method:
    id: str
    domain: str
    unit: str
    cost: float
    days: int
    loss: tuple
    evidence: Optional[bool]
    hard_gate: Optional[bool] = True


def qualify(h, m):
    if (h.domain, h.unit) != (m.domain, m.unit):
        return 'REJECT', None
    lo, hi = m.loss
    if not (0 <= lo <= hi and m.cost >= 0 and m.days >= 0):
        raise ValueError('Invalid method estimate')
    advantage = h.baseline - hi - m.cost
    if (m.cost > h.budget or m.days > h.window
            or advantage < h.minimum or m.hard_gate is False
            or m.evidence is False):
        return 'REJECT', advantage
    if m.evidence is None or m.hard_gate is None:
        return 'DEFER', advantage
    return 'CANDIDATE', advantage

s = Habitat('supply', 'supply-loss')
f = Habitat('finance', 'finance-loss')
b = Habitat('bu', 'evidence-loss')
a = Method('S1', s.domain, s.unit, 8, 2, (30,40), True)
r = Method('S2', s.domain, s.unit, 5, 1, (42,50), True)
x = Method('F1', f.domain, f.unit, 6, 1, (35,48), True)
y = Method('F2', f.domain, f.unit, 4, 1, (25,40), None)
p = Method('B1', b.domain, b.unit, 6, 1, (32,44), None)
c = Method('B2', b.domain, b.unit, 4, 1, (40,48), True)
g = Method('B3', b.domain, b.unit, 15, 3, (25,35), True)
assert qualify(s,a) == ('CANDIDATE',12)
assert qualify(s,r) == ('CANDIDATE',5)
assert qualify(f,x) == ('CANDIDATE',6)
assert qualify(f,y) == ('DEFER',16)
assert qualify(b,p) == ('DEFER',10)
assert qualify(b,c) == ('CANDIDATE',8)
assert qualify(b,g) == ('REJECT',10)
assert qualify(f,a) == ('REJECT',None)
assert qualify(b,replace(p,evidence=True)) == ('CANDIDATE',10)
assert qualify(s,replace(a,hard_gate=False))[0] == 'REJECT'
assert qualify(s,replace(a,hard_gate=None))[0] == 'DEFER'
assert qualify(replace(s,window=1),a)[0] == 'REJECT'
print('12 assertions passed')
```

The same function handles the three habitats, while the domain and unit guards prevent unauthorized semantic transfer. Evidence growth changes B1 from DEFER to CANDIDATE without changing the external episode. In practice the evidence must be versioned, independently checked, and valid at decision time; a Boolean is only a teaching abstraction.

## 11. Transfer and lineage record

```json
{
  "transfer_id": "CSRI-SYN-001",
  "source": "supply-qualification-v1",
  "target": "bu-qualification-v1",
  "transfer_level": "structural-method",
  "inherited_component": "three-valued-qualification-workflow",
  "excluded_components": ["supplier-response-rule", "supply-loss-unit"],
  "qualification_residuals": ["mapping-evidence", "local-rights-check"],
  "evidence_status": "synthetic-illustration",
  "execution_authorized": false,
  "parent_versions": ["supply-qualification-v1"],
  "validation_status": "candidate"
}
```

A receiving Brain Unit retains its own archive, method vocabulary, and constraints. A successful structural transfer is recorded separately from any eventual outcome of a domain intervention.

## 12. Growing response intelligence and collective cooperation

MET (Method Evolution and Transfer) separates generation, execution, and verification. MTE (Minimal Threshold Evolution) describes local viability and selection, not a guarantee of global optimality. NCII supports conditional inheritance; EFI motivates open-ended growth; FIU supports composable process intelligence. Together they suggest a method ecology in which locally useful methods can coexist rather than being forced into a universal ranking.

DSMEI and BUSI provide a proposed cooperation architecture: progressive handshaking, caller-side perspective mapping, Calling–Echoing–Grouping–Recalling, and independent evidence. Pairwise alignment may establish a shared predicate without collapsing all perspectives into one metric. Unaligned AND may combine independently qualified predicates, while unknown conditions remain unresolved. Structural contracts specify responsibilities, permitted data, authorization, and withdrawal conditions.

After a permitted execution, preserve execution, prediction, comparative-effect, and qualification residuals separately. Also record localization and coverage gaps. Correlated residuals must not be counted twice as independent evidence. Generate a child method against an explicit gap, allocate a bounded experimental budget, verify independently, and retain rollback and parent lineage. Failed experiments are evidence, not disposable records.

## 13. Validation design and baselines

Compare domain-specific implementations against a shared skeleton with plugins under matched tasks, data, compute budgets, and safety gates. Include a simple threshold detector, exhaustive retrieval, nearest-neighbor retrieval, and independent domain qualification as baselines. Use ablations for anchor encoding, boundary compensation, negative qualification evidence, and lineage reuse.

Measure retrieval recall, candidate reduction, false qualification rate, missed harmful episodes, abstention quality, implementation effort, adaptation effort, and subject-specific outcomes. Compare outcomes only within compatible units and matched horizons. Report uncertainty and failures, including cases where a domain-specific system is simpler or better. Use chronological splits and as-of-time evidence; counterfactual claims require separate identification assumptions or controlled experiments.

## 14. Open residuals and research relay

| ID | Priority | Research question |
|---|---|---|
| CSRI-R1 | P0 | Which plugin contracts remain stable across genuinely different domains? |
| CSRI-R2 | P0 | How can uncertain reference channels and subject harm be qualified without false causal attribution? |
| CSRI-R3 | P0 | Can negative qualification evidence reduce unsafe transfer without excessive abstention? |
| CSRI-R4 | P0 | What are the recall and cost tradeoffs of multi-phase localization under heterogeneous metrics? |
| CSRI-R5 | P1 | Does structural transfer reduce adaptation effort relative to independent implementation? |
| CSRI-R6 | P1 | Can bounded proliferation improve habitat coverage without threshold debt or lock-in? |
| CSRI-R7 | P1 | Does autonomous BU cooperation improve evidence coverage and method learning under matched budgets? |

The first MVP should implement two domain plugins and one shared skeleton before expanding the ecology. A GERML companion relay in MCPMA-2027 is a proposed research destination, not an assertion that the companion has already been released. Keep domain-specific causal and authorization responsibilities outside the generic kernel.

## 15. Conclusion and related assets

**Transfer the intelligence skeleton, qualify the local method, preserve the subject, and grow the space of future responses.**

The proposed contribution is an architecture for cross-domain learning of response intelligence, not a universal response algorithm. Its comparative advantage remains an open empirical question. The executable example checks only deterministic screening logic under stipulated synthetic conditions; it does not validate the full CORI architecture, Two-Ways CCC, distributed Mountain-Echo, or real-world response effects.

Related repository assets (relative paths to be checked during release integration):

- [CORI-016 — Generalized Event-Residual Method Learning](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md)
- [CORI-024 — Comparative Advantages and Research Relay](../papers/CORI-024-Comparative-Advantages-Open-Residuals-and-Research-Relay.md)
- [SPEC-006 — Response Method and Inheritance Contract](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md)
- [SPEC-007 — Intervention and Outcome Verification](../specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- [EX-008 — Supply Chain Inertia](../examples/EX-008-Supply-Chain-Inertia-and-Subject-Preservation.md)
- [EX-010 — End-to-End Growing Response Intelligence](../examples/EX-010-End-to-End-Growing-Response-Intelligence.md)
- [EXT-005 — Collective Inertia in Brain Unit Societies](EXT-005-Collective-Inertia-in-Brain-Unit-Societies.md)
