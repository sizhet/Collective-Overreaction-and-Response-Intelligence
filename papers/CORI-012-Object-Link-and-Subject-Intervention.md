# CORI-012 — Object, Link, and Subject Intervention

**Collective Overreaction and Response Intelligence (CORI)**  
Research paper 012 · v0.1.0 · December 22, 2026  
Part III — Subject-Centric Inertia and Response Intelligence  
**Status:** Proposed research framework; illustrative engineering examples; empirical validation pending.

![Object, Link, and Subject Intervention](../figures/Fig-010-Object-Link-and-Subject-Intervention.png)

## Abstract

A subject exposed to harmful collective inertia does not necessarily need to change the collective behavior itself. It may instead change the relationship through which that behavior affects it, or change its own capacity to absorb, avoid, or adapt to the consequences. This paper proposes three complementary response-method spaces: Object Intervention, Link Intervention, and Subject Intervention. They follow the localization of actionable harmful inertia (AHIL) and provide a structural basis for generating, qualifying, executing, verifying, and growing response methods. The central proposition is that intervention should target the smallest qualified causal structure that produces sufficient subject-preservation benefit, rather than automatically targeting the most visible collective residual. The framework connects Two-Ways CCC, conditional method inheritance, Minimal Threshold Evolution (MTE), Method Evolution and Transfer (MET), and Brain Unit Society Intelligence (BUSI). Its comparative advantages are hypotheses, not established empirical results.

## 1. A simple story: the factory and the congested port

Imagine a small manufacturer whose components arrive through a congested port. A wave of precautionary orders has increased demand for shipping capacity. The factory faces delayed deliveries and a possible production interruption.

The manager might ask the port to improve its scheduling. But the factory has little authority over the port and cannot reasonably expect to change the entire shipping market.

A second possibility is to use a qualified alternative supplier or transport route. The congestion remains, but the factory's dependence on it changes.

A third possibility is to reschedule production, build an appropriate buffer, or redesign its product to tolerate interchangeable components. The factory changes its own capacity to respond.

These are not merely three different tactics. They operate on three different structural locations:

| Method space | Target | Example |
|---|---|---|
| Object | External behavior or process | Cooperative improvement of port scheduling |
| Link | Exposure or interaction relationship | Diversification of transport routes |
| Subject | Internal capability or state | Production rescheduling |

The factory may combine all three, but it should not assume that the largest external problem requires the largest external intervention. A small change in the relationship can sometimes preserve more value than an ambitious attempt to change the world.

## 2. From localization to response generation

CORI-009 distinguishes benign, harmful, background, and actionable inertia. CORI-010 establishes subject-preservation objectives. CORI-011 proposes AHIL to locate qualified harmful interactions.

CORI-012 begins where AHIL produces a candidate interaction and a response opportunity. It does not assume that AHIL has already established a complete causal model or authorized an action.

The transition is:

```text
Collective response and inertia
  -> Subject–inertia interaction
  -> Harm evidence and localization
  -> Candidate response-method spaces
  -> Method generation and qualification
  -> Authorized execution or observation
  -> Outcome verification
  -> Conditional inheritance and method growth
```

A large observed residual may be irrelevant to a particular subject. Conversely, a modest external deviation may be dangerous when the subject has concentrated exposure. Therefore, the target of intervention is the qualified harmful interaction, not the residual magnitude alone.

## 3. The Object–Link–Subject structural model

Let O denote an external object or collective process, S a subject, and L the relationship connecting them. Let C represent context and E_t the evidence available at decision time t.

A simplified dynamic representation is:

```text
O(t+1) = F_O(O(t), S(t), L(t), C(t), a_O(t), noise_O)
L(t+1) = F_L(O(t), S(t), L(t), C(t), a_L(t), noise_L)
S(t+1) = F_S(O(t), S(t), L(t), C(t), a_S(t), noise_S)
H(t)   = h(O(t), L(t), S(t), C(t))
```

H is a subject-specific harm measure or structured harm profile. The equations are conceptual interfaces, not a claim that the functions are known or identifiable. Feedback is permitted: a subject response can alter the object and the link indirectly.

The intervention label describes the primary intended target. It does not imply that all other variables remain unchanged. A method can have several targets, and the same physical action can be classified differently depending on the declared system boundary.

For example, changing suppliers is Link Intervention from the factory's perspective. From a procurement network's perspective it may also alter the object being studied. The perspective and boundary must therefore accompany the method record.

## 4. Object Intervention

Object Intervention attempts to change an external process, behavior, or state responsible for a harmful interaction. Examples include correcting a shared information error, negotiating a cooperative scheduling arrangement, or repairing a jointly managed technical system.

This space may provide broad benefits when a harmful cause is shared across many subjects. It may also require substantial authority, coordination, time, and causal evidence. A subject cannot infer permission to modify an external system merely because it has detected harm.

A qualified Object Intervention should specify the target mechanism, authorized actor, expected response, affected parties, resource requirements, intervention window, and possible unintended feedback.

Where a collective process is largely unavoidable or beneficial, intervention may be unnecessary or counterproductive. CORI does not equate collective inertia with a defect to be eliminated. The default alternative of observing and adapting remains part of the method comparison.

## 5. Link Intervention

Link Intervention changes how the object affects the subject. It may change exposure, dependency, timing, coupling, routing, contractual conditions, or information flow.

A manufacturer may diversify suppliers without attempting to change global demand. A computing service may isolate a failing dependency without repairing the external service. A research organization may use independent evidence channels without trying to eliminate disagreement in the wider community.

The central structural insight is:

> A subject need not change the object in order to change the object's impact on the subject.

Link Intervention is especially interesting for Small-Change intelligence because the relevant relationship may be much smaller than the external process. But small structural scope does not guarantee low cost or safety. Alternative suppliers may share upstream dependencies; a new communication channel may introduce privacy risks; isolation may remove valuable cooperation.

The link must therefore be treated as a first-class intelligence object with its own state, constraints, evidence, history, and method library. Its representation should preserve directionality, capacity, dependency, delay, substitutability, and uncertainty where relevant.

## 6. Subject Intervention

Subject Intervention changes the subject's internal state, resources, capabilities, policies, or response methods. It includes adaptation, resilience building, internal reorganization, and learning.

Examples include rescheduling production, maintaining an appropriate reserve, improving fault tolerance, and learning a new localization method. A subject can often exercise more direct control over its own structures than over an external collective process.

However, internal adaptation is not automatically preferable. Repeatedly absorbing avoidable external harm can exhaust resources, conceal systemic defects, or normalize unfair conditions. The subject-preservation contract must distinguish temporary adaptation from permanent acceptance of harm.

Subject Intervention is also a route to growing actionability. A new capability may turn a previously unqualified Link or Object Intervention into a qualified future method. Thus the three spaces are mutually enabling rather than mutually exclusive.

## 7. Three residual responsibilities

The three intervention spaces should be evaluated using three distinct residual responsibilities.

**Response residual:** the difference between observed collective response and its qualified reference channel, as defined in CORI-006. It is descriptive evidence and is not itself proof of irrationality or harm.

**Subject harm residual:** the difference between the subject's expected or observed state and its preservation reference or acceptable harm threshold. It depends on the interaction structure and the subject's objectives.

**Intervention residual:** the estimated difference between harm under a declared baseline and harm under a candidate action. It is a counterfactual quantity, not simply the difference between observations before and after intervention.

For a candidate method m and baseline b, a scalar illustration is:

```text
V(m,b | E_t) = E[H_b - H_m | E_t] - C_m - R_m
```

C_m is incremental implementation cost; R_m is a separately defined risk penalty. All terms must use compatible units and avoid double counting. If risks are already included in expected harm, they should not be deducted again. When quantities cannot responsibly be expressed in a common unit, a qualified Scoring Tree with Uncertainty is preferable.

The estimated V is conditional on the available evidence, horizon, subject, and causal assumptions. A positive estimate does not establish authorization or preservation qualification.

## 8. Two-Ways CCC and progressive method qualification

Two-Ways CCC supplies a proposed positive and negative evidence interface for method qualification. The positive direction searches for shared conditions supporting applicability: similar interaction structure, compatible resources, sufficient evidence, and a feasible intervention window. The negative direction searches for disqualifying differences: missing authority, changed dependencies, unacceptable risks, violated constraints, or failed inheritance prerequisites.

A method can be classified as qualified, rejected, or deferred. Unknown critical conditions must not be treated as favorable evidence.

The following gates are proposed for the initial MVP:

1. Relevance: does the method address the localized harmful interaction?
2. Feasibility: are capability, time, resources, and authority available?
3. Evidence: is the causal or operational basis sufficient for the action's risk?
4. Preservation: are hard subject and affected-party constraints respected?
5. Comparative advantage: does the method outperform a declared feasible baseline under uncertainty?
6. Verification readiness: can outcomes, adverse effects, and rollback conditions be observed?

Cheap disqualifying tests can precede expensive estimation. Gate order may be learned, provided hard constraints cannot be bypassed. The benefit of this ordering must be measured against false exclusions and missed opportunities.

## 9. Small-Change intervention and method composition

A useful research objective is the smallest qualified structural change that achieves sufficient preservation benefit. Smallness can refer to cost, scope, coordination burden, irreversibility, or disruption. These dimensions are not necessarily aligned.

For a composition M of methods, define a candidate optimization problem:

```text
minimize structural_change_cost(M)
subject to:
    preservation_constraints(M) satisfied
    expected_benefit(M) >= required_benefit
    uncertainty and adverse_effects within accepted bounds
    authority and execution prerequisites satisfied
```

This is a proposed engineering formulation, not a universal optimization rule. A larger action may be preferable if a smaller one leaves dangerous dependencies unresolved.

Composition requires explicit interaction checks. Two methods that independently reduce harm may compete for the same resources, duplicate benefits, or interfere with one another. The combined effect must not be calculated by simply adding their individual scores.

FIU-style flow organization can represent a composite response as a sequence of qualified operations with intermediate verification and stop conditions. Method composition can itself become an object of learning.

## 10. Illustrative numerical laboratory

Consider the factory story over a fixed two-week horizon. All amounts below are synthetic, in thousands of monetary units. The baseline expected disruption loss is 100. The risk penalty is an illustrative additional allowance for uncertainty not included in expected loss.

| Candidate | Target | Expected remaining loss | Cost | Risk penalty | Net benefit vs baseline |
|---|---|---:|---:|---:|---:|
| No additional action | Baseline | 100 | 0 | 0 | 0 |
| Cooperative port scheduling | Object | 60 | 30 | 15 | -5 |
| Qualified alternate route | Link | 45 | 20 | 10 | 25 |
| Internal rescheduling | Subject | 72 | 8 | 5 | 15 |
| Alternate route + rescheduling | Link + Subject | 35 | 27 | 12 | 26 |

Suppose the factory's incremental implementation budget is 25. The composite method exceeds the budget and is not qualified despite its higher estimated benefit. The alternate route is the highest-scoring feasible candidate under these illustrative assumptions, provided its independence and other hard conditions are verified.

If the alternate route shares a critical upstream dependency, its expected remaining loss may rise to 95. Its net benefit becomes -25. Internal rescheduling may then become the preferred qualified candidate.

The example illustrates why a method must inherit its qualification conditions, not merely its historical score. It does not demonstrate empirical superiority of Link Intervention.

```python
baseline = 100
budget = 25
methods = [
    ('observe', 100, 0, 0, True),
    ('object', 60, 30, 15, True),
    ('link', 45, 20, 10, True),
    ('subject', 72, 8, 5, True),
    ('link+subject', 35, 27, 12, True),
]

def qualified_candidates(records):
    return sorted(
        [(name, baseline-loss-cost-risk)
         for name, loss, cost, risk, prerequisites in records
         if prerequisites and cost <= budget],
        key=lambda x: x[1], reverse=True)

assert qualified_candidates(methods)[0] == ('link', 25)
# Unknown or failed critical prerequisites exclude the link candidate.
methods[2] = ('link', 95, 20, 10, False)
assert qualified_candidates(methods)[0] == ('subject', 15)
```

This minimal code illustrates budget and prerequisite filtering only. It does not implement causal inference, Two-Ways CCC, uncertainty propagation, or real-world execution.

## 11. Candidate response-method record

A response method should carry its structural responsibility and qualification history into the differential archive. The following YAML is illustrative and is not a normative schema.

```yaml
method_id: CORI-DEMO-012-L01
version: 0.1.0
status: candidate
perspective: factory-production-continuity
subject_id: synthetic-factory-A
interaction_id: port-dependency-A
primary_target: link
secondary_targets: []
operation: switch-to-qualified-alternate-route
baseline: no-additional-action
horizon_days: 14
units: thousand-monetary-units
estimates:
  baseline_harm: 100
  remaining_harm: 45
  incremental_cost: 20
  additional_risk_penalty: 10
  net_benefit: 25
qualification:
  budget_limit: 25
  independent_upstream_dependency: unknown
  authority: unknown
  preservation_constraints: pending
execution_status: deferred
verification:
  outcomes: [delivery-delay, production-loss, incremental-cost]
  stop_condition: preservation-constraint-violation
  rollback: restore-qualified-routing-if-feasible
provenance: synthetic-teaching-example
validation_status: unvalidated
```

The record deliberately leaves critical prerequisites unknown. A numerical estimate is not sufficient to convert this candidate into an executable method.

## 12. Algorithm skeleton and interfaces

```text
INPUT: AHIL candidate, subject preservation contract, evidence snapshot
1. Identify object, link, subject, perspective and interaction boundary.
2. Establish feasible no-action or existing-policy baseline.
3. Retrieve candidate methods from each of the three method spaces.
4. Generate local variants and qualified compositions where needed.
5. Apply Two-Ways CCC evidence and exclusion tests.
6. Defer unknown critical conditions; reject failed hard constraints.
7. Estimate intervention residuals, costs and uncertainty.
8. Compare qualified candidates using declared subject objectives.
9. Obtain required authorization; execute or observe within limits.
10. Verify outcomes against the baseline and monitor adverse effects.
11. Archive successes, failures, unresolved evidence and method versions.
12. Update inheritance conditions and propose capability growth.
OUTPUT: response decision, evidence record, method-learning residuals
```

The method generator, executor, and verifier are distinct responsibilities. They may be implemented by separate components or Brain Units. Verification should not merely reproduce the assumptions used to propose the method. Where possible, independent evidence or controlled comparisons should be used.

The proposed interfaces connect to SPEC-006 (method and inheritance contract), SPEC-007 (intervention and verification), and SPEC-008 (multi-BU protocol).

## 13. Growing actionability, MTE, and MET

A failed qualification can reveal a specific capability gap. For example, the factory may lack evidence that its alternate supplier is independent. A supplier-mapping method can reduce this uncertainty. Alternatively, it may lack the contractual ability to switch routes, motivating a new cooperation arrangement.

The initial failure is not evidence that a future action will succeed. It is a localized learning opportunity.

MTE — Minimal Threshold Evolution — provides a research lens for how methods enter and remain in a feasible selection space by crossing necessary thresholds. MET — Method Evolution and Transfer — concerns the generation, evolution, and transfer of methods. They are distinct concepts.

A growing method archive can preserve qualified local improvements, conditional inheritance rules, and failed alternatives. NCII provides a related research direction for partial and conditional inheritance. EFI provides the broader objective of preserving and expanding future evolutionary freedom.

An important distinction is between growing the number of candidate actions and growing the number of genuinely qualified actions. The latter requires evidence, resources, authority, and preservation compatibility. More options are not automatically better when their maintenance cost or risks undermine the subject.

## 14. Collective intervention intelligence

In a Brain Unit Society, professional units can independently specialize in object analysis, link analysis, subject preservation, method generation, and outcome verification. A caller can use Mountain-Echo interactions to discover relevant capabilities, then exchange digital handshaking profiles and map the localized problem into a partner's perspective.

The collaboration should preserve independent evidence and disagreement. A link specialist may identify an attractive route while a risk specialist discovers a shared dependency. Pairwise alignment can reconcile compatible measurements; Unaligned AND can retain separate hard constraints without forcing them into one numerical score.

Collective intervention also raises questions of rights and externalities. A method that preserves one subject by imposing disproportionate harm on others is not automatically qualified. Cooperative protocols should specify authority, consent where required, responsibility, monitoring, and conflict resolution.

The society itself has inertia. Stable cooperation and inherited methods may be beneficial, while rigid commitments or obsolete dependencies may become harmful. The Object–Link–Subject distinction can be recursively applied to the society's own organization, subject to its governance rules.

## 15. Testable hypotheses and validation roadmap

| ID | Hypothesis | Proposed test |
|---|---|---|
| OLS-H01 | Explicit target separation improves candidate coverage. | Compare three-space generation with an undifferentiated generator under equal budgets. |
| OLS-H02 | Link methods offer lower-cost qualified responses in some dependency structures. | Vary dependency concentration, substitution costs, and authority in simulations. |
| OLS-H03 | Two-Ways CCC reduces costly qualification work without unacceptable recall loss. | Compare gate ordering and measure false exclusions, latency, and cost. |
| OLS-H04 | Conditional inheritance reduces failures under changed dependencies. | Test historical methods on held-out interaction regimes. |
| OLS-H05 | Explicit composition checks reduce interference-related failures. | Compare naive additive scoring with interaction-aware evaluation. |
| OLS-H06 | Learning from failed prerequisites expands qualified future options. | Track validated actionability growth against a fixed-method baseline. |

Start with synthetic networks with known causal dependencies, then use controlled operational simulations and authorized low-risk pilots. Record as-of-time evidence, intervention costs, adverse outcomes, and uncertainty. Compare no-action, existing policy, object-only, link-only, subject-only, and mixed methods. Use chronological or regime-based held-out evaluation where appropriate.

A failed hypothesis should remain in the research archive. The purpose is to discover conditional comparative advantages, not to prove that one target space is universally superior.

## 16. Open residuals and research relay

- **P0 — Structural target identification:** develop typed boundaries and distinguish primary targets from indirect effects.
- **P0 — Causal interaction qualification:** determine the evidence necessary for different intervention risks, including when mechanism-incomplete intelligence is sufficient for adaptation but not external intervention.
- **P0 — Link intelligence library:** develop reusable representations for dependency, exposure, substitution, delay, and coupling.
- **P0 — Small-Change qualification:** compare structural scope, cost, reversibility, and preservation benefit without assuming a single universal metric.
- **P1 — Composite method learning:** discover compatible sequences, interference conditions, and reusable FIU compositions.
- **P1 — Growing actionability:** measure capability growth net of maintenance burden and threshold debt.
- **P1 — Collective response protocols:** investigate cross-BU authority, independent verification, and externality-aware cooperation.
- **P1 — Cross-domain transfer:** test the shared GERML skeleton using domain-specific intervention plugins and conditional inheritance.

These directions are invitations for open research. The framework does not require all of them to be solved before a limited MVP can be implemented.

## 17. Conclusion

Collective inertia is not an instruction to intervene everywhere. The subject must first locate harmful interactions, then discover which structural location offers a qualified response. Object Intervention changes the external process; Link Intervention changes the relationship; Subject Intervention changes the subject's own capacity. Their differences create a rich space for comparative intelligence and method learning.

The central research opportunity is to transform response from a collection of isolated tactics into a growing ecology of qualified methods. By preserving evidence, failure boundaries, and conditional inheritance, CORI aims to make future responses more capable without sacrificing the subject's evolutionary freedom.

**Research high-water mark:** the object may remain unchanged while the subject's relationship to it, capacity to respond, and future actionability evolve.

---

### Repository navigation

- Previous: [CORI-011 — Actionable Harmful Inertia Localization](CORI-011-Actionable-Harmful-Inertia-Localization.md)
- Next: [CORI-013 — Multi-Perspective Differential Archiving](CORI-013-Multi-Perspective-Differential-Archiving.md)
- Foundations: [CORI-009](CORI-009-Benign-Harmful-and-Actionable-Inertia.md), [CORI-010](CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md)
- Engineering: [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md), [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md), [EX-004](../examples/EX-004-Object-Link-and-Subject-Response-Lab.md)
- Research: [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

Repository links refer to the planned v0.1.0 structure; companion assets may not yet exist.
