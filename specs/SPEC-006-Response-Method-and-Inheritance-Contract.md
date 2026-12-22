# SPEC-006 — Response Method and Inheritance Contract

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 · **Date:** 2026-12-22  
**Status:** Proposed engineering specification; reference kernel only, not a validated production system.

## 1. Purpose and scope

A warehouse previously avoided a shortage by ordering additional inventory. A second warehouse encounters a similar demand surge. Should it inherit the same response? The first warehouse had spare storage and predictable demand; the second has perishable goods and little working capital. The historical episode is relevant, but the response is not automatically transferable.

CORI separates discovery of historical intelligence from qualification of its reuse and authorization of its execution. This specification defines the portable method object and the contract that connects those responsibilities. It supports recognition, anticipation, adaptation and intervention; a method need not intervene in the collective system to be useful.

The specification builds on [CORI-015](../papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md), [CORI-016](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md), and [CORI-017](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md). It receives localization results from [SPEC-005](SPEC-005-Differential-Archive-and-Localization-Interface.md) and subject constraints from [SPEC-004](SPEC-004-Subject-Inertia-and-Harm-Profile.md). Outcome verification belongs to [SPEC-007](SPEC-007-Intervention-and-Outcome-Verification.md).

![Growing response method learning](../figures/Fig-012-Growing-Response-Method-Learning.png)

## 2. Normative vocabulary and invariants

MUST denotes a requirement for a conforming implementation of this proposed contract; SHOULD denotes a recommended default; MAY denotes an extension. The MVP uses explicit JSON records, versioned predicates and deterministic evaluation rather than a universal method language.

- A method MUST have a stable identity and an immutable version.
- Retrieval similarity MUST NOT be interpreted as inheritance qualification.
- Missing mandatory evidence MUST NOT be treated as positive evidence.
- Qualification MUST be bound to a subject, episode, evidence snapshot, perspective and method version.
- Qualification MUST NOT itself authorize execution.
- Hard preservation, legal and safety constraints MUST NOT be compensated by a favorable aggregate score.
- Negative outcomes and failure boundaries MUST remain traceable after method revision.
- MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer. Local selection under MTE and method generation, execution and verification under MET are complementary responsibilities, not interchangeable terms.

## 3. Response method as an intelligence object

A response method is a versioned, executable or interpretable description of how a subject can respond under qualified conditions. A method can be a rule, a procedure, a model-assisted decision policy, a FIU composition or a reference to an external implementation. A description alone does not establish executable capability.

| Component | Responsibility |
|---|---|
| Identity and lineage | Stable identity, version, parent versions and derivation |
| Semantic contract | Objective, perspective, granularity, units and response class |
| Input contract | Required observations, subject profile and evidence freshness |
| Applicability contract | Positive prerequisites, exclusions and failure boundaries |
| Execution contract | Implementation reference, resources, side effects and stop conditions |
| Verification contract | Baseline, outcome metrics, horizon and uncertainty |
| Evidence contract | Provenance, availability time and claim-specific evidence |
| Governance contract | Ownership, permissions, approval and rollback policy |

The method object SHOULD separate the reusable algorithm skeleton from domain-specific parameters and adapters. A new plugin or a new parameterization that changes behavior MUST be versioned. Credentials and executable secrets MUST NOT be embedded in portable records.

## 4. Response classes and intervention targets

| Class | Meaning | Example |
|---|---|---|
| R0 | Recognition | Identify a residual trajectory |
| R1 | Anticipation | Estimate a likely continuation |
| R2 | Adaptation | Change inventory or exposure |
| R3 | Intervention | Modify an authorized process or interaction |
| R4 | Learning | Update method knowledge from verified outcomes |

R4 is a learning responsibility across the other classes, not a mandatory escalation toward intervention. Targets MAY be Object, Link, Subject or a qualified composition. For example, a supplier cannot necessarily change market demand, but it can change its replenishment link. Link-level methods are first-class methods, not merely approximations of object intervention.

Every side-effecting method MUST identify affected parties, authority, resource requirements, maximum exposure, stop conditions and a feasible recovery plan. Irreversible actions MUST be identified explicitly; they cannot be labeled reversible merely because a compensating action exists.

## 5. Portable method record

The following synthetic JSON illustrates a proposed MVP record. Identifiers are illustrative; referenced services and records are not deployed assets.

```json
{
  "schema_version": "0.1.0",
  "method_id": "CORI-M-DEMO-001",
  "version": "1.0.0",
  "status": "candidate",
  "parents": [],
  "perspective_id": "supply-continuity-v1",
  "granularity": "daily",
  "response_class": "R2",
  "target": "Link",
  "objective": "reduce shortage loss within preservation constraints",
  "input_contract": {
    "required": ["spare_capacity", "supplier_confirmed", "budget_ok"],
    "max_age_hours": 24
  },
  "applicability": {
    "required_true": ["spare_capacity", "supplier_confirmed", "budget_ok"],
    "excluded_true": ["perishability_conflict"],
    "predicate_set_version": "1.0.0"
  },
  "execution": {
    "adapter_id": "demo-replenishment-planner-v1",
    "mode": "simulation_only",
    "max_cost": 12,
    "cost_unit": "synthetic-loss-unit",
    "stop_conditions": ["budget_breach", "supplier_confirmation_expired"],
    "recovery": "discard simulated plan"
  },
  "verification": {
    "baseline_id": "no-change-v1",
    "metric": "total_subject_loss",
    "horizon_days": 7,
    "include_response_cost": true
  },
  "evidence": {
    "snapshot_id": "DEMO-SNAPSHOT-001",
    "kind": "synthetic",
    "available_at": "2026-12-22T10:00:00Z",
    "claims": ["structural-contract-demonstration"]
  },
  "failure_boundaries": ["unconfirmed supplier", "insufficient capacity"],
  "authorization_policy": "separate_explicit_approval"
}
```

Production implementations SHOULD validate field types, controlled vocabularies, units, reference integrity and version compatibility. Evidence records MUST distinguish observed facts from inferred predicates and retain the derivation of each predicate. An evidence identifier alone is not proof of validity.

## 6. Inheritance dispositions

| Disposition | Meaning | Permitted next step |
|---|---|---|
| FULL | All mandatory reuse conditions are satisfied for the specified scope | Request execution qualification or authorization |
| PARTIAL | An independently qualified component is reusable | Construct a new candidate with explicit component boundaries |
| CONDITIONAL | Reuse depends on explicit unresolved but potentially satisfiable conditions | Resolve conditions and requalify |
| DEFER | Evidence, mapping or capability is insufficient to decide | Obtain evidence or improve representation |
| REJECT | A known exclusion or mandatory incompatibility applies | Record boundary; do not inherit as proposed |

FULL means full inheritance within the declared scope, not universal validity. PARTIAL requires a component contract and evidence that the component is separable; deleting a failed prerequisite does not create a valid partial method. CONDITIONAL must identify a condition, responsible resolver and expiration rule. DEFER is an epistemic state rather than a negative performance judgment. REJECT applies to the proposed version and context, not necessarily all future versions.

## 7. Two-Ways CCC qualification interface

The positive direction collects evidence of reusable structure: compatible perspective, common event pattern, compatible anchor geometry, subject objectives, resource availability and verified method prerequisites. The negative direction searches for disqualifying differences: changed causal context, incompatible exposure, missing authority, excessive cost, expired evidence or known failure boundaries.

This is a proposed interface to Two-Ways CCC, not a complete implementation of its structural algorithms. A qualification engine SHOULD retain both supporting and opposing evidence rather than collapsing them into a single similarity score. Boolean combinations of predicates MAY express richer qualification conditions, provided their evaluation semantics and unknown handling are versioned.

For a candidate method m and target context q, define a directional qualification residual as the structured set of unmet prerequisites, active exclusions, unknown conditions and unresolved semantic mappings. It is not necessarily a scalar metric. Its components can become method-learning tasks: acquire evidence, improve an adapter, revise a method, or identify a new failure boundary.

## 8. Qualification request and response

A request MUST bind `request_id`, `method_id`, `method_version`, `episode_id`, `episode_version`, `subject_profile_id`, `subject_profile_version`, `perspective_id`, `snapshot_id`, `as_of`, and `requested_scope`. A response MUST echo these bindings and return the disposition, supporting evidence references, blocking conditions, unknown conditions, qualification expiry and policy version. A response MAY include proposed adaptations and a comparative score with uncertainty.

Example response fragment:

```json
{
  "request_id": "Q-DEMO-001",
  "method_id": "CORI-M-DEMO-001",
  "method_version": "1.0.0",
  "disposition": "CONDITIONAL",
  "supporting_conditions": ["spare_capacity", "budget_ok"],
  "blocking_conditions": [],
  "unknown_conditions": ["supplier_confirmed"],
  "resolution_tasks": ["obtain current supplier confirmation"],
  "execution_authorized": false,
  "policy_version": "1.0.0"
}
```

This fragment omits the repeated request bindings for readability. A conforming stored response includes them. Qualification expires at the earliest relevant evidence, policy or intervention-window expiration. Changed inputs invalidate cached decisions unless equivalence is explicitly established.

## 9. Comparative advantage and preservation gates

Let L(b,q) and L(m,q) denote total subject loss under a qualified baseline and candidate method, measured on a compatible horizon and scale. A proposed local advantage is E[L(b,q) - L(m,q)]. Response costs and foreseeable side effects must be included consistently; they must not be counted twice. Where dimensions cannot be meaningfully combined, retain a vector and use a declared Scoring Tree with Uncertainty rather than inventing conversion weights.

A positive estimated advantage is insufficient for inheritance or execution. Hard constraints, evidence sufficiency and downside limits are independent gates. The no-action baseline must also be examined for harm and feasibility. If no method qualifies, the system should return the unresolved risk and escalate to an authorized decision maker, not silently declare inaction safe.

Illustrative losses in synthetic units:

| Method | Expected total loss | Upper modeled loss | Mandatory conditions |
|---|---:|---:|---|
| No change | 100 | 120 | Baseline only |
| Increase orders | 75 | 140 | Capacity unavailable |
| Change supplier link | 84 | 98 | All known conditions satisfied |
| Reduce exposure | 90 | 105 | Confirmation missing |

With a subject upper-loss limit of 100, the link method is the only candidate passing the illustrated gates. Its estimated advantage is 16 units. This is arithmetic on synthetic assumptions, not causal evidence or execution authorization. The example also shows why the largest estimated benefit is not necessarily the best qualified response.

## 10. Minimal deterministic qualification kernel

The following Python reference kernel implements only three-valued predicate checks and a simple modeled-loss gate. It assumes upstream validation of evidence freshness, units, semantic mappings and subject authority. It does not implement Two-Ways CCC, partial decomposition or execution.

```python
from math import isfinite

def qualify(required, excluded, facts, upper_loss, loss_limit):
    for value in facts.values():
        if value is not None and type(value) is not bool:
            raise ValueError("predicates must be true, false, or unknown")
    blockers = [p for p in required if facts.get(p) is False]
    blockers += [p for p in excluded if facts.get(p) is True]
    unknown = sorted({p for p in required + excluded
                      if facts.get(p) is None})
    if not isfinite(loss_limit) or loss_limit < 0:
        raise ValueError("invalid loss limit")
    if upper_loss is None:
        unknown.append("upper_loss")
    elif not isfinite(upper_loss) or upper_loss < 0:
        raise ValueError("invalid modeled loss")
    elif upper_loss > loss_limit:
        blockers.append("loss_limit")
    disposition = ("REJECT" if blockers else
                   "DEFER" if unknown else "FULL")
    return {"disposition": disposition,
            "blockers": sorted(set(blockers)),
            "unknown": unknown,
            "execution_authorized": False}

r = ["capacity", "confirmed"]
e = ["conflict"]
f = {"capacity": True, "confirmed": True, "conflict": False}
assert qualify(r, e, f, 98, 100)["disposition"] == "FULL"
assert qualify(r, e, f, 101, 100)["disposition"] == "REJECT"
assert qualify(r, e, {**f, "confirmed": None}, 98, 100)["disposition"] == "DEFER"
assert qualify(r, e, {**f, "conflict": True}, 98, 100)["disposition"] == "REJECT"
assert qualify(r, e, f, None, 100)["disposition"] == "DEFER"
assert not qualify(r, e, f, 98, 100)["execution_authorized"]
```

The kernel deliberately defers unknowns rather than assuming they are resolvable. A richer engine can issue CONDITIONAL when a resolution contract exists. PARTIAL requires separate component-level qualification.

## 11. Method lifecycle and lineage

Proposed lifecycle: candidate → evaluated → qualified-for-scope → active-for-scope → suspended or retired. These are registry states, not execution permissions. A method may be qualified in one context and rejected in another. The registry MUST preserve scope-specific decisions instead of assigning a global validated label.

A child method records its parent versions, inherited components, changed predicates, changed execution behavior and evidence obligations. Multi-parent composition MAY be represented as a directed acyclic lineage graph. Composition requires checks for incompatible units, ordering, shared resources, correlated failures and side effects. Individual component qualification does not imply composition qualification.

Method growth can be triggered by a qualification residual, outcome residual, new perspective, resource improvement or a verified failure boundary. MTE supplies local selection opportunities; MET supplies generation, execution and verification of candidate changes. Controlled proliferation SHOULD compare a child against its parent and a suitable baseline, retain negative evidence, and retire redundant variants without erasing their history.

## 12. Progressive inheritance workflow

1. Receive a localized episode and candidate method references from SPEC-005.
2. Resolve exact method versions and evidence available as of the decision time.
3. Map caller perspective and subject profile to the method input contract.
4. Collect positive structural evidence and negative qualification evidence.
5. Evaluate preservation, applicability and modeled downside gates.
6. Return a scoped inheritance disposition and qualification residual.
7. If partial or conditional, construct a candidate or resolve conditions and repeat qualification.
8. Compare qualified candidates against appropriate baselines; retain uncertainty and disagreements.
9. Request separate execution authorization under SPEC-007, or remain in simulation.
10. Record verified outcomes, failure boundaries and proposed child methods in the registry.

The workflow is incremental. A low-cost exclusion can stop an expensive evaluation, provided the exclusion is sound for the declared scope. Approximate exclusions require recall testing and a fallback path. A failed gate is potentially valuable learning evidence, not permission to relax the gate.

## 13. Proposed service interfaces

| Operation | Input | Output |
|---|---|---|
| register_method | Versioned method record | Immutable reference or validation error |
| get_method | Identity and exact version | Record and lineage references |
| qualify_inheritance | Bound qualification request | Scoped disposition and evidence |
| propose_adaptation | Parent reference and residual | Candidate child and evidence obligations |
| qualify_composition | Component versions and composition plan | Composition-specific disposition |
| request_execution | Qualification reference and action scope | Authorization request, not automatic approval |
| record_outcome | Execution and verification references | Outcome record and learning tasks |

These are logical operations, not deployed HTTP endpoints. Implementations SHOULD use idempotency keys for mutations, optimistic concurrency for registry updates, and immutable audit records. Suggested errors include INVALID_SCHEMA, VERSION_CONFLICT, UNKNOWN_REFERENCE, STALE_EVIDENCE, MAPPING_UNRESOLVED, POLICY_DENIED and AUTHORIZATION_REQUIRED. A transport failure MUST NOT be represented as a successful qualification. Repeated execution requests MUST NOT duplicate side effects.

## 14. GERML and multi-BU integration

GERML separates reusable event-residual learning infrastructure from object plugins and domain methods. The method contract is the boundary between those layers. Plugins declare supported object types, event vocabulary, reference semantics, input units, method capabilities and verification metrics. A shared interface does not imply transferable causal knowledge.

In a Brain Unit Society, each professional BU may maintain its own method registry and differential archive. Digital Handshaking exposes capabilities and contract versions; caller-side mapping translates the request. Mountain-Echo returns qualified method references and evidence rather than forcing a shared internal representation. Pairwise alignment and Unaligned AND preserve relevant differences. An unknown mapping remains unknown, even when several BUs agree on a recommendation.

Cross-BU method inheritance MUST respect disclosure permissions and execution authority. Duplicate evidence from multiple BUs SHOULD be deduplicated by provenance. A receiving BU remains responsible for local qualification. FIMER provides a domain-specific evidence registry example; it does not establish that proprietary financial methods are available or validated.

## 15. MVP acceptance criteria

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Duplicate identity/version with changed content | Reject mutation |
| T02 | Missing required field | Schema error |
| T03 | All predicates satisfied and downside within limit | FULL in scope |
| T04 | High similarity but known exclusion | REJECT |
| T05 | Missing mandatory evidence | DEFER or explicit CONDITIONAL |
| T06 | Stale evidence | Requalification required |
| T07 | Loss limit exceeded | REJECT regardless of expected advantage |
| T08 | FULL without execution authorization | No side effect |
| T09 | Partial component with no separability evidence | No PARTIAL qualification |
| T10 | Individually qualified components with resource conflict | Composition not qualified |
| T11 | Changed subject or method version | Cached qualification invalidated |
| T12 | Evidence available only after as-of time | Excluded from historical decision |
| T13 | Failed outcome after method revision | Original evidence retained |
| T14 | Repeated execution request | No duplicate side effect |
| T15 | Cross-BU incompatible units or unknown mapping | Defer or reject with reason |

Only the small deterministic kernel is exercised by the embedded assertions. Full acceptance tests require a registry, evidence service, adapters, policy engine and execution sandbox. Evaluation SHOULD compare similarity-only retrieval with independent qualification, measuring false inheritance, missed valid reuse, qualification cost, outcome loss and abstention coverage on held-out episodes.

## 16. Open research and relay directions

| ID | Direction | Priority |
|---|---|---|
| RD-01 | Learn compact, interpretable qualification predicates from positive and negative evidence | P0 |
| RD-02 | Two-Ways CCC over multi-condition structural expressions and uncertain evidence | P0 |
| RD-03 | Component separability and partial inheritance under changed subject constraints | P0 |
| RD-04 | Qualification residual as a driver of method generation and repair | P0 |
| RD-05 | GERML plugin transfer with explicit semantic and causal boundaries | P0 |
| RD-06 | MTE selection, threshold debt and controlled method proliferation | P1 |
| RD-07 | Multi-BU method negotiation, provenance and composition qualification | P1 |
| RD-08 | Growing actionability, intervention windows and preservation of future choices | P1 |

These directions are research proposals, not demonstrated advantages. Useful contributions include counterexamples, alternative contract designs, failed transfer cases, reproducible tests and evidence that a simpler baseline performs equally well. The contract should grow when a new distinction demonstrably improves qualification, reuse or verification.

## 17. Conclusion and related specifications

The response method is a growing intelligence object, not merely a callable function. Its intelligence includes knowledge of when it can be inherited, when it should be withheld, and how its boundaries can be improved. A portable contract allows local professional intelligence to remain autonomous while making qualified cooperation possible.

**Inherit the method together with its evidence, conditions and failure boundaries; authorize action separately; learn from the verified outcome.**

Continue with [SPEC-007 — Intervention and Outcome Verification](SPEC-007-Intervention-and-Outcome-Verification.md) and [SPEC-008 — Multi-BU Response and Learning Protocol](SPEC-008-Multi-BU-Response-and-Learning-Protocol.md). See also [CORI-021](../papers/CORI-021-Financial-Method-and-Evidence-Registry.md) and [CORI-022](../papers/CORI-022-MTE-Selection-and-Growing-Method-Ecology.md). Relative links refer to the planned repository layout and may not resolve until assembly.
