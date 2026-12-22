# CORI-011 — Actionable Harmful Inertia Localization

**Collective Overreaction and Response Intelligence (CORI)**  
Research paper 011 · Part III — Subject-Centric Inertia and Response Intelligence  
Version 0.1.0 · December 22, 2026  
Status: Proposed structural framework and algorithm; experimental validation pending.

![Actionable Harmful Inertia Localization](../figures/Fig-009-Actionable-Harmful-Inertia-Localization.png)

## Abstract

Collective inertia is neither universally harmful nor universally controllable. A subject operating within a market, supply network, organization, or intelligent society needs to distinguish the inertia it should accommodate from the local structures through which it can reduce harm. This paper proposes Actionable Harmful Inertia Localization (AHIL), a subject-centric computational process that progressively identifies relevant inertia, potential harm, supported interaction pathways, feasible response methods, and qualified opportunities for action. AHIL combines multi-perspective differentiation, Two-Ways CCC, progressive localization, conditional method inheritance, and subject-preservation constraints. It distinguishes locating a harmful interaction from establishing the effectiveness of an intervention. The resulting structure supports both immediate response and growing method intelligence, including the possibility that currently inaccessible response opportunities become actionable through learning. The framework is a research proposal, not an empirically established universal algorithm.

**Keywords:** collective inertia, subject preservation, localization, Two-Ways CCC, differential trees, actionability, method learning, evolutionary freedom.

## 1. A small story: the factory that cannot stop a shortage

A small manufacturer depends on a component supplied through a congested distribution network. News of a shortage encourages buyers to order earlier and in larger quantities. Suppliers respond by extending delivery estimates. The resulting collective behavior persists even after the original disruption begins to subside.

The manufacturer cannot simply instruct the market to return to normal. Nor should it assume that every buyer's precaution is irrational. Some of the observed inertia reflects reasonable commitments, transport delays, and inventory policies.

Yet the manufacturer faces a concrete problem: a particular production line may stop before its next shipment arrives.

Instead of attempting to solve the entire shortage, the manufacturer asks which components are critical, which delivery relationships expose it to the shortage, which alternative sources are genuinely independent, and which production sequences can be changed. It may discover that rescheduling one product family preserves operations without changing collective purchasing behavior at all.

This is the motivating distinction of AHIL: the object of localization is not necessarily the largest collective disturbance. It is the local interaction through which a particular subject suffers harm and has a qualified opportunity to respond.

## 2. From collective inertia to an actionable local structure

CORI-009 differentiates benign, harmful, background, and actionable inertia. CORI-010 introduces subject preservation as a responsibility extending beyond immediate loss reduction to the maintenance of future feasible choices.

AHIL turns these distinctions into a search process. Its basic research proposition is that a subject can often obtain local comparative advantage without controlling the entire collective system or possessing a complete explanation of its dynamics.

The proposition is conditional. Some systems are so tightly coupled that no useful local response exists. Other systems contain hidden dependencies that make an apparently local response ineffective. AHIL must be able to return an empty qualified action set rather than manufacture a recommendation.

The search funnel is:

```text
Collective inertia candidates
  -> subject-relevant interactions
  -> potentially harmful interactions
  -> evidence-supported harm pathways
  -> feasible response opportunities
  -> preservation-qualified methods
  -> verified outcomes and growing method intelligence
```

Each transition has its own evidence and qualification responsibility. A candidate rejected at one stage is not necessarily permanently irrelevant. It may be deferred, monitored, or reconsidered when the subject or environment changes.

## 3. The localization object: inertia, link, and subject

Represent a localization candidate as the tuple `q = (I, L, S, P, G, T, C, E_t)`:

| Field | Meaning |
|---|---|
| I | Inertia structure or episode |
| L | Interaction link or pathway |
| S | Subject and preservation profile |
| P | Perspective |
| G | Structural or temporal granularity |
| T | Evaluation horizon |
| C | Context and constraints |
| E_t | Evidence available at decision time t |

The same inertia episode can produce different candidates through different links. A transport delay may affect one factory through a critical component and another through a noncritical inventory item. A common episode identifier must not erase this distinction.

The localization unit can be a node, a link, a path, a group of nodes, or an event-relative interval. Its granularity should follow the response responsibility rather than an arbitrary fixed partition.

## 4. Three residual responsibilities

AHIL inherits the separation of residuals established in earlier CORI papers.

**Response residual:** the directional departure of an observed trajectory from a qualified reference channel. For scalar observation y and channel [l,u], the signed residual is y-u above u, y-l below l, and zero within the channel.

**Subject harm residual:** the estimated deterioration in a declared subject outcome relative to a qualified reference or baseline. It can exist even when the collective response remains within its reference channel. Conversely, a large response residual may produce no material subject harm.

**Intervention residual:** the expected difference in subject outcomes between a candidate response and a specified baseline response, including no action where appropriate. This is a counterfactual quantity; a before-and-after difference alone does not establish it.

These residuals answer different questions: what changed, why it matters to the subject, and what a response might improve. They must not be treated as interchangeable scores.

## 5. Progressive qualification gates

A practical MVP may implement six gates. The order is a proposed default, not a mandatory universal sequence.

| Gate | Responsibility | Typical output |
|---|---|---|
| G1 | Subject relevance | Relevant, irrelevant, unknown |
| G2 | Potential harm | Material, immaterial, unknown |
| G3 | Interaction evidence | Supported, contradicted, unresolved |
| G4 | Response feasibility | Feasible, infeasible, unknown |
| G5 | Preservation and authority | Qualified, prohibited, deferred |
| G6 | Comparative advantage | Candidate action, baseline preferred, uncertain |

Cheap tests may precede expensive tests when their exclusion conditions are sound. For example, a component that is not used by the subject can often be excluded without a detailed forecast. But a component with uncertain indirect dependencies should not be excluded merely because its direct relationship is absent.

Unknown is a first-class state. Missing evidence is not negative evidence, and a high aggregate score cannot override a hard preservation constraint.

## 6. Two-Ways CCC as a localization engine

AHIL proposes a domain adapter for the existing SI Two-Ways CCC framework. The two directions have complementary responsibilities.

The positive direction collects evidence of subject relevance, material exposure, plausible harm pathways, available response resources, and qualified historical methods. The negative direction searches for contradictions, irrelevant branches, harmless exposures, expired windows, infeasible methods, shared dependencies, and prohibited actions.

For a candidate q, let `C_plus(q)` and `C_minus(q)` denote sets of supporting and excluding evidence, rather than two necessarily commensurable scalar scores. Each evidence item carries provenance, time, scope, and qualification status. Hard exclusions are evaluated separately from soft comparative evidence.

A useful research direction is to organize both directions as differential trees, allowing common evidence to be reused and branch-specific differences to be localized. A negative finding can prune a subtree only if its scope covers the subtree and the relevant assumptions remain valid. Otherwise it is a local finding or a reason to request additional evidence.

The proposed AHIL adapter does not redefine the underlying CCC framework. Its contribution is the allocation of subject-centric search and exclusion responsibilities to that framework.

## 7. Multi-perspective differential localization

One archive may organize episodes by response geometry, another by supply dependency, another by subject exposure, and another by available response methods. Their nodes need not have identical boundaries.

A query can begin with a low-cost Euclidean representation of comparable residual descriptors, then refine candidates using event sequences, anchor-relative geometry, dependency structure, and qualified evidence. Euclidean distance is appropriate only for compatible, scaled features. Missing features require explicit treatment.

The first phase prioritizes candidate recall; the second phase evaluates detailed compatibility. A Mountain-Echo calling process may distribute specialized queries to independent archives or Brain Units. Each respondent returns evidence and qualification boundaries rather than an unexplained global score.

SISL-inspired boundary compensation, such as offline impacting-point collections, can be investigated when a relevant candidate lies across a differential partition. This is an optional secondary structure, not a prerequisite for the first MVP.

Pairwise perspective alignment supports comparisons where a qualified mapping exists. Unaligned AND can preserve necessary conditions across independent perspectives without forcing their numerical alignment. Under three-valued logic, a false required condition excludes a candidate, while an unresolved required condition defers qualification unless a separately approved safe fallback applies.

## 8. Localizing response opportunities

AHIL must distinguish the harmful interaction from the available method. A harm pathway can be well supported while every proposed response is infeasible.

Three response spaces are available for investigation:

- **Object:** change a qualified local part of the external process, such as coordinating a delivery schedule with a willing supplier.
- **Link:** change the relationship through which the subject is exposed, such as qualifying an independent supplier or changing a contractual arrangement.
- **Subject:** change the subject's internal configuration, such as rescheduling production or reallocating existing inventory.

These spaces can be combined, but their costs, authority, causal assumptions, and failure boundaries must remain visible. A link response may be cheaper than changing the object, but that is a hypothesis to test, not a universal rule.

## 9. Comparative advantage and preservation constraints

For an admissible action a and baseline b, define an illustrative net advantage in common loss units:

```text
V(a | q) = E[H(b) - H(a) | E_t] - C(a) - R(a)
```

Here H denotes harm excluding separately counted response costs and risk adjustments; C is incremental response cost; R is a declared incremental risk penalty not already included in H. Double counting must be avoided. When outcomes cannot be defensibly converted to common units, use a multi-criteria scoring tree with uncertainty and explicit hard constraints instead.

A conservative decision policy may require the lower bound of an estimated advantage interval to exceed a declared threshold. This is a policy choice, not an intrinsic definition of actionability. The interval must have a documented construction and interpretation.

Preservation qualification includes minimum resource reserves, operational continuity, authority, safety, rights, and future feasible choices. Subject preservation does not authorize shifting unacceptable harm onto others.

## 10. An illustrative supply-chain experiment

Consider a synthetic manufacturer with a baseline expected disruption loss of 100 cost units. Three candidate pathways are identified: critical component shortage, delayed noncritical packaging, and a rumor about an unrelated commodity. Only the first has supported material exposure; the second is monitored and the third excluded for this subject under the declared dependency map.

For the critical component, compare three responses. All numbers below are invented for teaching and do not establish causal effects.

| Method | Remaining harm | Cost | Risk penalty | Total | Advantage vs baseline |
|---|---:|---:|---:|---:|---:|
| Baseline | 100 | 0 | 0 | 100 | 0 |
| Object: coordinated delivery | 55 | 20 | 10 | 85 | 15 |
| Link: alternate supplier | 40 | 25 | 10 | 75 | 25 |
| Subject: rescheduling | 65 | 8 | 5 | 78 | 22 |

The link response appears strongest on the point estimates. A negative-direction query then discovers that the alternate supplier uses the same upstream facility. If this invalidates the independence prerequisite, the method is deferred rather than automatically selected. Rescheduling becomes the best remaining point-estimate candidate, subject to uncertainty and preservation checks.

This example illustrates why method qualification must follow localization and why negative evidence can change the decision without changing the observed market trajectory.

```python
baseline = 100
methods = [
    dict(name='object', harm=55, cost=20, risk=10, qualified=True),
    dict(name='link', harm=40, cost=25, risk=10, qualified=False),
    dict(name='subject', harm=65, cost=8, risk=5, qualified=True),
]
for m in methods:
    m['advantage'] = baseline - m['harm'] - m['cost'] - m['risk']
eligible = [m for m in methods if m['qualified'] and m['advantage'] > 0]
print(max(eligible, key=lambda m: m['advantage'])['name'] if eligible else 'baseline')
# subject
```

The code demonstrates only the final selection arithmetic. It does not implement causal estimation, uncertainty calibration, or the full AHIL gates.

## 11. A candidate localization record

The following YAML is an illustrative interface, not a finalized schema.

```yaml
candidate_id: AHIL-DEMO-001
status: deferred
subject_id: factory-A
inertia_episode_id: shortage-001
perspective: critical-component-continuity
granularity: component-supplier-link
horizon: next-14-days
evidence_snapshot: synthetic-t0
response_residual_ref: residual-001
harm_pathway:
  link: component-X-delivery
  materiality: material
  evidence_status: supported-in-synthetic-scenario
method_candidate:
  method_id: alternate-supplier-v1
  response_space: link
  expected_advantage: 25
  unit: synthetic-cost-unit
  prerequisites:
    independent_upstream_source: contradicted
  preservation_status: unresolved
negative_evidence:
  - shared-upstream-facility
next_action: request-independent-source-evidence
revisit_trigger: dependency-map-update
validation_status: illustrative-only
```

An operational record should also retain source identifiers, availability timestamps, uncertainty, policy versions, exclusion scope, outcome evidence, and the history of qualification changes.

## 12. Algorithm skeleton

```text
AHIL(subject, episode, evidence_snapshot, policy):
    validate subject profile and evidence availability
    retrieve multi-perspective inertia candidates
    for each candidate:
        evaluate cheap, scope-qualified exclusions
        localize subject interaction pathways
        estimate potential harm and uncertainty
        if critical evidence is unknown: defer or monitor
        if materially irrelevant: archive scoped exclusion
        otherwise:
            retrieve or generate response method candidates
            evaluate positive and negative qualification evidence
            enforce authority and preservation constraints
            compare qualified methods against baseline
            retain qualified, deferred, and rejected records
    return response opportunities, exclusions, and open residuals
```

Execution is a separate responsibility. A qualified opportunity is not an authorization to act. After approved execution, outcome verification should compare against a defensible baseline and update the archive without overwriting the original evidence snapshot.

## 13. Growing actionability and conditional inheritance

Actionability changes as the subject learns. A factory that cannot qualify a second supplier today may develop inspection capability, contractual relationships, and better dependency information tomorrow. Its feasible response set grows even if collective inertia remains unchanged.

NCII-inspired conditional inheritance can reuse the common structure of a previous response method while localizing differences in resources, timing, context, and prerequisites. Similar residual trajectories do not guarantee method transferability.

Failed qualification is itself a learning signal. It can identify missing information, missing capabilities, overly restrictive interfaces, or obsolete methods. MET concerns the evolution and transfer of methods; MTE means Minimal Threshold Evolution and concerns the local thresholds through which viable structures persist. These concepts are complementary but distinct.

The growth loop is: localize, qualify, respond where authorized, verify, archive, identify capability residuals, learn, and revisit. EFI provides a complementary research perspective on whether this loop expands the subject's future feasible choices rather than merely optimizing its immediate response.

## 14. Collective localization in Brain Unit societies

A subject need not perform every localization responsibility itself. Independent Brain Units may specialize in event recognition, reference construction, dependency mapping, harm assessment, method generation, and outcome verification.

DSMEI-inspired caller-side mapping and BUSI-inspired digital handshaking can communicate perspective definitions, evidence requirements, interfaces, and constraints. A responding unit should identify the scope of its evidence and distinguish absence of evidence from evidence of absence.

The same AHIL framework can be applied recursively to the society itself. Stable protocols and trusted cooperation may constitute beneficial inertia; obsolete commitments or unchallenged assumptions may produce harmful inertia. Localization should preserve useful coordination while identifying specific repairable interactions. Dissent is not itself evidence of harm.

## 15. Testable hypotheses and validation roadmap

| ID | Hypothesis | Proposed test |
|---|---|---|
| AHIL-H01 | Progressive qualification reduces expensive evaluations at comparable recall. | Compare with exhaustive search on labeled synthetic dependency graphs. |
| AHIL-H02 | Subject-centric localization improves relevance over response magnitude alone. | Compare precision and missed material exposures across heterogeneous subjects. |
| AHIL-H03 | Two-Ways CCC improves method qualification. | Ablate negative evidence processing; measure false acceptance and false exclusion. |
| AHIL-H04 | Link responses sometimes offer greater net advantage than object responses. | Controlled simulation with matched constraints and response costs. |
| AHIL-H05 | Conditional inheritance reduces repeated qualification work without excessive errors. | Chronological transfer tests against retrieval without qualification. |
| AHIL-H06 | Capability learning expands qualified response opportunities. | Track feasible method sets, preservation outcomes, and learning costs over repeated episodes. |

Begin with synthetic graphs and known harm pathways. Add noisy evidence, missing dependencies, boundary cases, and changing action windows. Compare against exhaustive evaluation, magnitude ranking, simple rule filters, and nearest-neighbor retrieval. Report recall of material harm, false exclusions, false qualifications, evaluation cost, uncertainty calibration, net outcome, and preservation violations.

Real-world tests require point-in-time evidence, chronological evaluation, realistic costs, and defensible counterfactual designs. Observational associations should not be reported as verified intervention effects. No experimental results are claimed here.

## 16. Open residuals and research relay

| Priority | Direction | Open research question |
|---|---|---|
| P0 | Harm-pathway localization | How can direct and indirect exposure be represented without excessive graph expansion? |
| P0 | Safe negative pruning | Which exclusion certificates permit subtree pruning with controlled false-negative risk? |
| P0 | Intervention qualification | How can causal evidence and uncertainty be matched to response stakes? |
| P0 | Dynamic action windows | How can a changing feasible response set be maintained incrementally? |
| P1 | Secondary structures | Can SISL-style boundary compensation improve localization recall economically? |
| P1 | Method inheritance | Which common structures and differences govern safe response transfer? |
| P1 | Growing actionability | How can capability investment be evaluated against future response opportunities? |
| P1 | Collective localization | How can independent Brain Units challenge, combine, and learn from localization evidence? |

These directions are deliberately open to alternative algorithms, domain plugins, and negative experimental findings. The proposed funnel is a research interface rather than a closed taxonomy.

## 17. Conclusion

The practical intelligence of a subject does not require resistance to every collective inertia. It requires discrimination: preserve useful stability, accommodate unavoidable dynamics, reduce harmful exposure, and invest in local opportunities where qualified responses can make a difference.

AHIL proposes a bridge from this principle to structural computation. Its central object is the subject–inertia interaction, its search process combines supporting and excluding evidence, and its output is a qualified or deferred response opportunity rather than an unconditional intervention command.

The longer-term research ambition is not merely to find today's actionable structures, but to learn methods and capabilities that make tomorrow's previously inaccessible structures actionable while preserving the subject's evolutionary freedom.

## Repository navigation

- Previous: [CORI-010 — Subject Preservation and Evolutionary Freedom](CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md)
- Next: [CORI-012 — Object, Link, and Subject Intervention](CORI-012-Object-Link-and-Subject-Intervention.md)
- Related: [CORI-009 — Benign, Harmful, and Actionable Inertia](CORI-009-Benign-Harmful-and-Actionable-Inertia.md)
- Engineering: [SPEC-004 — Subject Inertia and Harm Profile](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md), [SPEC-005 — Differential Archive and Localization Interface](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md), [SPEC-007 — Intervention and Outcome Verification](../specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- Research: [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

Repository links refer to the planned v0.1.0 structure; some targets may not yet exist during development.
