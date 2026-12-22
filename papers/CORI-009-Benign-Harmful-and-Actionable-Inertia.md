# CORI-009 — Benign, Harmful, and Actionable Inertia

*From Collective Persistence to Subject-Centric Differentiation and Growing Actionability*

**DBM-SI Research Series No. 119 — Collective Overreaction and Response Intelligence (CORI)**  
**Version:** 0.1.0 | **Date:** December 22, 2026  
**Status:** Research proposal and conceptual algorithm design; experimental validation pending.

## Abstract

Collective inertia is a persistent feature of markets, organizations, supply chains, and intelligent societies. A subject cannot reasonably expect to eliminate every persistent collective movement that conflicts with its immediate preferences. Nor does every departure from a reference response constitute harm. This paper proposes a subject-centric differentiation of inertia that separates observed persistence, subject-specific consequences, and qualified actionability. It preserves the motivating distinction between benign inertia, which can often be accepted or accommodated, and harmful inertia, whose consequences warrant investigation. For engineering purposes, it further separates harm from intervention feasibility and distinguishes background inertia from actionable inertia. The resulting architecture supports differential archiving, Two-Ways CCC, selective localization, and conditional response method learning. A synthetic supply-chain example illustrates why changing the link between an object and a subject may be preferable to changing the object itself. The paper treats actionability as a potentially growing intelligence asset rather than a fixed property of the environment.

**Keywords:** collective inertia, subject preservation, actionable harmful inertia, Minimal Threshold Evolution, differential trees, Two-Ways CCC, method learning, evolutionary freedom.

## 1. A story: a factory facing a persistent shortage

Imagine a small factory whose suppliers are experiencing a prolonged shortage of a component. Orders have accumulated, delivery times are increasing, and many customers are purchasing more inventory than usual. These behaviors reinforce one another. Even after the original disruption has eased, the shortage may persist because contracts, production schedules, expectations, and purchasing habits take time to change.

The factory manager cannot simply order the entire market to return to normal. The manager can, however, distinguish several questions:

- Which parts of the persistent movement are ordinary consequences of production and delivery constraints?
- Which parts actually threaten this factory's ability to fulfill its commitments?
- Which threats can be reduced by changing suppliers, redesigning a component, rescheduling work, or adjusting inventory?
- Which threats cannot currently be reduced at a reasonable cost?

These questions have different intelligence responsibilities. The first concerns the collective object; the second concerns the relationship between the object and the subject; the third and fourth concern the subject's available methods and constraints.

A successful response does not necessarily require the factory to end the shortage. It may require the factory to preserve its ability to operate while the shortage continues.

This is the motivating idea of subject-centric inertia differentiation.

## 2. Collective inertia is not identical to overreaction

Collective inertia is used here as an operational term for the persistence of a collective state, trajectory, or behavioral tendency across a specified interval. Persistence may arise from physical constraints, accumulated commitments, social reinforcement, information delays, institutional routines, or feedback.

Overreaction is a different concept: it is a qualified interpretation of a response that exceeds an appropriate reference range. The reference itself may be uncertain or incomplete.

A persistent response may remain entirely inside a reasonable reference channel. A short-lived response may exceed that channel without becoming persistent. A harmful condition may also exist without any overreaction, for example when a predictable seasonal shortage affects an unusually exposed subject.

The distinction is important because a detector of abnormal collective behavior is not automatically a detector of subject harm.

[CORI-003](CORI-003-Collective-Inertia-and-MTE-Selection.md) proposes that some inertia may accumulate through historical Minimal Threshold Evolution (MTE) selections. Repeatedly accepted arrangements may leave structural memory in contracts, habits, dependencies, and methods. This is a hypothesis about one family of persistence mechanisms, not a claim that all inertia has a single cause.

## 3. The original distinction and its engineering refinement

The motivating research proposal distinguishes two broad classes:

- **Benign inertia:** persistent movement that a subject can accept, accommodate, or benefit from, without requiring corrective intervention.
- **Harmful inertia:** persistent movement whose consequences threaten the subject and may motivate a response.

The original intuition is that much collective inertia should be respected rather than resisted. This is a useful design prior for resource-constrained intelligence, but the proportion of benign or unavoidable inertia is an empirical question, not a universal constant.

Two independent dimensions are necessary to turn the intuition into an algorithm:

1. **Consequence:** does the inertia materially harm the specified subject under the specified conditions?
2. **Actionability:** is there a qualified, feasible response that improves the subject's outcome relative to an appropriate baseline?

Harmful inertia may be unavoidable at present. Benign inertia may be worth supporting or guiding. The two dimensions therefore cannot be collapsed into a single binary label.

![Subject-centric inertia differentiation](../figures/Fig-007-Subject-Centric-Inertia-Differentiation.png)

*Figure 7. Proposed differentiation of inertia by subject-specific consequence and qualified actionability. The figure is conceptual, not an empirical classification of a population.*

| Consequence | Qualified actionability absent | Qualified actionability present |
|---|---|---|
| Benign or beneficial | Accept, observe, accommodate | Preserve, support, or guide where useful |
| Harmful | Monitor, seek alternatives, record unresolved exposure | Localize, qualify, respond, verify, and learn |
| Uncertain | Collect evidence or maintain a conservative fallback | Investigate candidate responses; do not infer authorization |

An unknown classification is not a benign classification. Likewise, failure to discover a response does not establish that no response exists.

## 4. Background inertia and actionable inertia

For computational organization, CORI proposes a second, operational partition.

**Background inertia** is the portion of the observed environment that does not presently justify targeted response work under the subject's goals, evidence, resources, and horizon. It may still require observation, forecasting, routine adaptation, or escalation if conditions change.

**Actionable inertia** is the portion for which a qualified response opportunity has been identified. This includes preserving beneficial arrangements as well as mitigating harmful consequences.

**Actionable Harmful Inertia (AHI)** is the narrower intersection of material harm and qualified actionability. Its localization is developed in [CORI-011](CORI-011-Actionable-Harmful-Inertia-Localization.md).

These are working classifications, not permanent properties of objects. An expensive intervention may become affordable after a method improves. A previously harmless dependency may become dangerous after the subject's resources decline. A change in law or authority may remove a previously available response.

Background classification must therefore carry a review condition. It is a decision about present allocation of intelligence resources, not a declaration that the underlying phenomenon is irrelevant forever.

## 5. Two separable structural objects

### 5.1 Object Inertia Structure

An Object Inertia Structure describes persistence without presupposing a particular subject's utility. A proposed record contains:

- object identity and population scope;
- observation window, sampling granularity, and as-of time;
- observed state or trajectory and reference channel version;
- persistence descriptors, VIP events, and triggering anchors;
- candidate mechanisms and evidence provenance;
- uncertainty, missing observations, and regime conditions.

Persistence descriptors can include duration, directional continuity, recurrence, autocorrelation, or delayed recovery. No single descriptor is sufficient across all domains. For example, autocorrelation may be useful in a time series but insufficient for a contractual dependency that persists without frequent measurements.

### 5.2 Subject–Inertia Interaction Structure

The second object describes how that inertia reaches a particular subject. It records exposure links, subject goals, resources, obligations, vulnerabilities, protective capabilities, and candidate responses.

A single shortage may benefit a supplier with spare capacity, harm a factory dependent on one component, and have little effect on a firm using a substitute. The Object Inertia Structure can be shared; the Subject–Inertia Interaction Structures should remain distinct.

This separation supports reuse without transferring an inappropriate judgment of harm from one subject to another.

## 6. Three residual responsibilities

The response channel developed in [CORI-006](CORI-006-Reference-Response-Channels-and-Residuals.md) supplies one possible measurement of deviation. For an observed scalar response $y(t)$ and reference interval $[L(t),U(t)]$, define:

$$
r(t)=\begin{cases}y(t)-U(t),&y(t)>U(t)\\0,&L(t)\le y(t)\le U(t)\\y(t)-L(t),&y(t)<L(t).\end{cases}
$$

This signed response residual describes departure from a specified reference. It does not by itself measure persistence or harm. In particular, a zero residual can coexist with substantial subject exposure.

For a subject $s$, inertia episode $i$, exposure link $\ell$, horizon $T$, and context $c$, let $H_0(s,i,\ell,T,c)$ denote expected harm under a declared baseline response. Harm can be expressed in a domain-specific unit, such as expected missed production, or in a vector of consequences. A materiality threshold $\tau_s$ defines the subject harm residual in the scalar case:

$$h_s=H_0-\tau_s.$$

Positive $h_s$ is a candidate signal of material harm. Uncertainty and threshold provenance must accompany the result.

For a candidate method $a$, define the gross intervention residual:

$$\Delta H_a=H_0-H_a,$$

where $H_a$ is expected harm under the candidate response. The quantities refer to alternative outcomes over comparable horizons, not simply observations before and after an action.

If harm, incremental cost $C_a$, and additional risk allowance $R_a$ can be expressed in consistent units without double counting, define:

$$V_a=\Delta H_a-C_a-R_a.$$

A positive estimated value is necessary for qualification under this particular scalar objective, but it is not sufficient. Authority, feasibility, safety, evidence quality, and hard constraints remain separate gates.

When consequences cannot be meaningfully converted to common units, use a multi-perspective Scoring Tree with Uncertainty and explicit constraints rather than inventing a universal scalar score.

## 7. Perspective, granularity, and time

An inertia label is indexed by subject, perspective, granularity, horizon, and context:

$$D=D(s,i,p,g,T,c).$$

The same market movement may be material to a short-horizon liquidity manager and immaterial to a long-horizon owner with adequate reserves. Neither judgment is automatically superior. Each must be evaluated against its own responsibilities and evidence.

Similarly, a stable aggregate can hide harmful local persistence. A supply network may recover on average while a particular region remains constrained. A fine-grained view may reveal this residual, while an aggregate view remains useful for capacity planning.

[CORI-008](CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md) provides the supporting multi-perspective framework. Cross-perspective comparison requires qualified mapping. Where mapping is unavailable, Unaligned AND can retain independent constraints without forcing an artificial common scale.

## 8. A synthetic numerical laboratory

Consider a factory with a ten-day planning horizon. All numbers below are invented and expressed in thousands of dollars of expected loss or incremental expense. They are not measured market data.

The factory's ordinary delivery disruption is expected to cause a loss of 12 under its current plan. Its materiality threshold is 5. Thus the subject harm residual is 7. Three response candidates are considered:

| Method | Expected remaining harm | Incremental cost | Additional risk allowance | Net value |
|---|---:|---:|---:|---:|
| Baseline: continue current plan | 12 | 0 | 0 | 0 |
| Request market-wide supply expansion (object) | 9 | 5 | 1 | -3 |
| Qualify an alternative supplier (link) | 4 | 3 | 1 | 4 |
| Reschedule production (subject) | 7 | 1 | 1 | 3 |

The object-level response is not economically attractive under these assumptions. The link-level and subject-level responses are candidates for qualification. The link response has a higher point estimate, but it may require safety certification and sufficient supplier capacity. The subject response may be faster or more robust under uncertainty.

Suppose the estimated remaining harm for the link response ranges from 3 to 9. Holding the other illustrative inputs fixed, its net value ranges from -1 to 5. A conservative decision rule requiring a positive lower bound would not yet qualify it. The next intelligence task may be to reduce uncertainty about supplier reliability rather than immediately execute the response.

For a second factory with adequate inventory, baseline harm might be only 2. With the same materiality threshold of 5, the episode is not materially harmful over this horizon. The market's inertia has not changed; the subject's exposure has.

The following code reproduces the point estimates:

```python
baseline = 12.0
threshold = 5.0
methods = {
    "object": (9.0, 5.0, 1.0),
    "link": (4.0, 3.0, 1.0),
    "subject": (7.0, 1.0, 1.0),
}
print("harm residual", baseline - threshold)
for name, (remaining, cost, risk) in methods.items():
    print(name, baseline - remaining - cost - risk)
# harm residual 7.0
# object -3.0
# link 4.0
# subject 3.0
```

The laboratory illustrates the separation of harm and actionability. It does not demonstrate that link interventions are generally superior, or that the expected losses can be estimated accurately in practice.

## 9. Object–Link–Subject response spaces

A subject can search three response spaces independently or jointly:

- **Object response:** modify the collective process where the subject has legitimate influence and sufficient causal evidence.
- **Link response:** modify the exposure, dependency, contract, route, or interface connecting the subject to the object.
- **Subject response:** modify the subject's internal state, resources, schedule, or capability.

The central insight is that a subject need not change the object to change the object's impact on itself.

Link and subject responses are not automatically safe or effective. Changing a supplier may create a new dependency; changing a schedule may violate commitments; transferring exposure may impose unacceptable harm on others. Every response remains subject to qualification and verification.

The three spaces may also interact. Combining an alternative supplier with rescheduling could reduce harm further, but their benefits cannot simply be added because both may address the same lost production. [CORI-012](CORI-012-Object-Link-and-Subject-Intervention.md) develops the corresponding composition problem.

## 10. Differential archiving and Two-Ways CCC

A practical archive should preserve the object episode separately from subject-specific interaction records. Multiple differential trees may organize the same episode by persistence, event sequence, exposure type, harm severity, or response qualification.

An initial Euclidean index may support economical candidate retrieval where features and units are appropriately normalized. More detailed structural comparison can then inspect VIP events, anchors, causal evidence, and exposure links.

Two-Ways CCC is proposed as a qualification mechanism:

- Positive comparison identifies shared structural evidence supporting reuse of a harm assessment or response method.
- Reverse comparison identifies relevant differences and counterevidence, such as incompatible constraints, changed exposure, insufficient authority, or a failed historical method.

Missing evidence must remain distinct from negative evidence. A candidate should not be excluded merely because a field has not yet been observed, unless the missing field is itself a mandatory qualification requirement.

The archive should retain rejected candidates and rejection reasons. These records are valuable learning assets: they help distinguish a poor method from a good method applied outside its valid domain.

## 11. Proposed interaction record

The following YAML is an illustrative record, not a finalized schema. Its interface will be refined in [SPEC-004](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md).

```yaml
interaction_id: SII-EX-001
object_episode_id: SHORTAGE-SYNTH-001
subject_id: FACTORY-A
perspective: production_continuity
horizon_days: 10
as_of: synthetic_t0
exposure_link: single_source_component
harm:
  unit: thousand_USD
  baseline_expected: 12
  materiality_threshold: 5
  residual: 7
  evidence_status: synthetic
classification:
  consequence: harmful_candidate
  actionability: candidate_not_qualified
  operational_partition: pending_review
response_candidates:
  - method_id: ALT-SUPPLIER
    target: link
    estimated_net_value: 4
    net_value_range: [-1, 5]
    mandatory_gates: [quality_certification, capacity, authority]
    qualification_status: pending
review_triggers:
  - supplier_capacity_update
  - inventory_threshold_crossing
  - horizon_expiration
provenance: illustrative_synthetic_example
```

Separating candidate status from qualified status prevents a numerical estimate from being mistaken for authorization. Versioning and as-of timestamps are necessary to avoid retrospectively changing the evidence available at the original decision point.

## 12. A resource-conscious differentiation algorithm

```text
INPUT: object episode, subject profile, horizon, evidence snapshot,
       materiality policy, response method registry, resource budget

1. Validate object and subject identities, scope, and evidence time.
2. Measure persistence and reference deviation independently.
3. Localize exposure links relevant to the subject's goals.
4. Estimate harm and uncertainty under the declared baseline.
5. Classify consequence: benign, harmful, or uncertain.
6. Retrieve candidate methods for relevant object/link/subject nodes.
7. Apply Two-Ways CCC and mandatory qualification gates.
8. Estimate comparative benefit, cost, risk, and uncertainty.
9. Classify actionability: qualified, unqualified, or unresolved.
10. Allocate response work within budget and authority.
11. Record classification, reasons, evidence, and review triggers.
12. After authorized execution or observation, verify outcomes;
    update method and exposure records without overwriting history.

OUTPUT: subject-inertia interaction record, candidate/qualified methods,
        unresolved residuals, and review plan
```

A lightweight MVP can begin with manually specified exposure links, scalar harm estimates, and a small method registry. Automated causal discovery and multi-BU orchestration are later research stages, not prerequisites for the first implementation.

The algorithm should support an abstain or defer outcome. It should never be required to generate an intervention simply because it has detected a large residual.

## 13. Growing actionability and evolutionary freedom

Actionability is not merely a property of the object. It depends on what a subject knows, what methods it possesses, what resources it can mobilize, and what relationships it can legitimately establish.

Let $\mathcal{A}_s(t)$ be the set of methods qualified for a subject at time $t$ under specified conditions. Method learning may expand this set by reducing cost, improving evidence, discovering an alternative link, or developing a new capability. It may also shrink the set when methods fail, conditions change, or authority expires.

Growth is therefore not measured simply by the number of available actions. A more meaningful research objective is the expansion of reliable, legitimate response opportunities while preserving resources and avoiding unacceptable consequences.

The factory that learns to qualify substitute components may gain response options for future shortages. The method is not merely a one-time solution; it becomes a conditional intelligence asset. Its inheritance requires evidence that the new component, supplier, and constraints satisfy the method's qualification contract.

This links CORI to Evolutionary Freedom of Intelligence (EFI), Node CCC Intelligence Inheritance (NCII), and Method Evolution and Transfer (MET). MTE, by contrast, denotes Minimal Threshold Evolution and concerns the selection framework discussed in CORI-003.

## 14. Collective inertia inside intelligent societies

The same architecture can be applied recursively to a Brain Unit Society. Stable protocols, trusted interfaces, shared terminology, and accumulated cooperation may be valuable inertia. Repeatedly successful coordination should not be disrupted merely to maximize novelty.

Yet persistent coordination can also become harmful: a stale routing rule may exclude useful expertise, an inherited method may survive after its validity expires, or a dominant reference model may suppress competing evidence.

A society of Brain Units can maintain independent perspectives on these conditions. A challenge unit may identify counterevidence; a method unit may propose a localized replacement; a verification unit may test whether the change improves the relevant outcome without damaging useful coordination.

This is a proposed application of BUSI and DSMEI, not a demonstrated governance mechanism. Authority, accountability, dissent, and reversible change must be explicit. The objective is selective improvement of harmful structures while preserving valuable collective memory.

## 15. Testable hypotheses and validation design

| ID | Hypothesis | Proposed comparison and observable outcome |
|---|---|---|
| H009-01 | Subject-specific exposure improves harm classification | Compare object-only and subject-linked models on held-out labeled episodes; measure calibration and classification error. |
| H009-02 | Separating harm from actionability reduces unnecessary responses | Compare a residual-trigger policy with a two-axis policy at matched safety constraints; measure cost, missed harm, and unnecessary actions. |
| H009-03 | Link-level methods offer comparative advantage in identifiable contexts | Compare object, link, subject, and no-new-action baselines under comparable resources and horizons. |
| H009-04 | Differential archiving improves qualified method retrieval | Compare Euclidean/KNN retrieval with staged structural qualification; measure recall, latency, and false inheritance. |
| H009-05 | Review triggers improve classification under regime change | Compare static labels with versioned, event-triggered review; measure stale decisions and review overhead. |
| H009-06 | Method learning can expand qualified actionability | Track newly qualified methods, invalidated methods, costs, and verified outcome improvements over successive episodes. |

Start with synthetic scenarios where exposure and counterfactual outcomes are controlled. Follow with retrospective as-of-time evaluation, then prospective observation or ethically authorized experiments where feasible. Split by episode and time to prevent leakage. Record failures, abstentions, and missing evidence as well as successes.

Observational before-and-after changes alone do not establish causal intervention benefit. Appropriate controls, identification assumptions, or experimental designs are required. None of the hypotheses above is claimed as experimentally validated in this release.

## 16. Open residuals and research relay

| ID | Open direction | Research question |
|---|---|---|
| OR-009-01 | Persistence language | Which event and trajectory descriptors transfer across physical, social, and financial inertia? |
| OR-009-02 | Subject harm mapping | How can exposure links be discovered and validated when dependencies are incomplete? |
| OR-009-03 | Dynamic materiality | How should thresholds change with resources, obligations, and horizon without introducing arbitrary relabeling? |
| OR-009-04 | Actionability uncertainty | How can a system distinguish genuinely unavailable methods from insufficient search or evidence? |
| OR-009-05 | Intervention composition | How can overlapping benefits, side effects, and conflicting constraints be represented across response spaces? |
| OR-009-06 | Growing actionability | Which learning processes most economically expand the set of qualified responses? |
| OR-009-07 | Collective governance | How can intelligent societies preserve beneficial inertia while allowing local challenges and correction? |
| OR-009-08 | Computational economy | Under what conditions does early exclusion of background inertia save resources without missing important emerging harm? |

The most immediate engineering relay is to implement subject-linked harm records and a small qualification pipeline, then test whether they outperform indiscriminate anomaly-driven response. The deeper research relay is to make actionability itself a learnable structural object.

## 17. Conclusion

Collective inertia is neither an enemy to be eliminated nor a guarantee of stability. Its consequences depend on the subject, the exposure link, the perspective, and the horizon. A useful intelligence system must distinguish persistence from deviation, deviation from harm, and harm from qualified response opportunity.

The proposed differentiation allows a subject to respect background inertia, preserve beneficial structures, localize harmful exposure, and concentrate learning resources on responses that can improve outcomes. Its purpose is not to guarantee that a subject never suffers a loss. It is to improve the subject's ability to preserve its legitimate functions, resources, and future options under uncertainty.

The research direction can be summarized as follows:

> Recognize inertia. Respect inertia. Differentiate inertia. Localize actionable harmful inertia. Learn qualified response methods. Preserve and grow the subject's evolutionary freedom.

## Research connections

- [CORI-003 — Collective Inertia and MTE Selection](CORI-003-Collective-Inertia-and-MTE-Selection.md)
- [CORI-004 — Mechanism-Incomplete Comparative Intelligence](CORI-004-Mechanism-Incomplete-Comparative-Intelligence.md)
- [CORI-008 — Multi-Perspective and Multi-Granularity Response Measures](CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md)
- [CORI-010 — Subject Preservation and Evolutionary Freedom](CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md)
- [CORI-011 — Actionable Harmful Inertia Localization](CORI-011-Actionable-Harmful-Inertia-Localization.md)
- [CORI-012 — Object, Link, and Subject Intervention](CORI-012-Object-Link-and-Subject-Intervention.md)
- [EX-003 — Benign and Harmful Inertia Lab](../examples/EX-003-Benign-and-Harmful-Inertia-Lab.md)
- [EXT-003 — Intervention Windows and Actionability Evolution](../extensions/EXT-003-Intervention-Windows-and-Actionability-Evolution.md)

### Related SI research repositories

- [Rational Irrationality and MTE Selection in Intelligent Societies](https://github.com/sizhet/Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies)
- [Evolutionary Freedom of Intelligence](https://github.com/sizhet/Evolutionary-Freedom-of-Intelligence)
- [Node CCC Intelligence Inheritance](https://github.com/sizhet/Node-CCC-Intelligence-Inheritance)
- [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer)
- [Brain Unit Society Intelligence](https://github.com/sizhet/Brain-Unit-Society-Intelligence)
- [Dual-System Mountain-Echo Intelligence](https://github.com/sizhet/Dual-System-Mountain-Echo-Intelligence)

*Repository links identify related research programs, not independent empirical validation. Relative links to planned CORI assets become active when those assets are added to the repository.*
