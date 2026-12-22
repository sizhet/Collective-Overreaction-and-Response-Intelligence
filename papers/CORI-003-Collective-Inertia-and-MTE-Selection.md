# CORI-003 — Collective Inertia and MTE Selection

**Collective Overreaction and Response Intelligence (CORI)**  
DBM-SI Research Series · No. 119 · v0.1.0  
Research paper · December 2026  
**Evidence status:** Conceptual framework, structural hypotheses and illustrative computational examples; experimental validation pending.

![MTE selection and collective inertia](../figures/Fig-003-MTE-Selection-and-Collective-Inertia.png)

## Abstract

Collective behavior has memory. Repeated decisions, established relationships, accumulated commitments, resource constraints and feedback mechanisms can sustain a collective trajectory even after its original triggering conditions have changed. This paper proposes a connection between collective inertia and Minimal Threshold Evolution (MTE): selections that repeatedly satisfy local acceptance and continuation thresholds may leave persistent structural traces, which in turn influence subsequent selections. The resulting inertia is neither necessarily irrational nor necessarily harmful. Much of it may provide the continuity on which intelligent subjects depend. CORI therefore distinguishes the measurement of collective persistence from subject-conditioned harm and intervention qualification. It proposes a computational organization of threshold histories, inertia episodes, structural residuals and response opportunities, connecting RIMTE-SI to differential archiving, trajectory channels and growing method intelligence. The central research objective is not to eliminate inertia, but to learn how to coexist with it, preserve valuable continuity, localize actionable harmful interactions and expand subject evolutionary freedom.

## 1. A simple story: a factory cannot stop the market cycle

A small manufacturer depends on a market in which demand rises and falls over several months. During an expansion, distributors increase orders, suppliers expand capacity and competitors hire workers. When demand weakens, these commitments cannot all be reversed immediately. Existing contracts, inventories, equipment and expectations continue to influence behavior.

The manufacturer cannot stop this collective movement by recognizing it. Nor would stopping all persistence be desirable: stable suppliers, trained workers and established customer relationships make production possible.

The manufacturer can, however, distinguish several questions:

- Which parts of the movement are likely to persist over its planning horizon?
- Which parts support its normal operation?
- Which parts expose it to avoidable harm?
- Can it change a purchasing relationship, inventory commitment or production schedule without changing the market itself?
- Which response methods have worked under comparable conditions, and under what qualifications?

This is the practical starting point of CORI. The intelligent subject does not need sovereignty over the collective trajectory. It needs sufficient intelligence to recognize its own relationship with that trajectory and to learn feasible responses.

Market cycles are an illustrative domain, not a claim that all cycles are predictable, unavoidable or profitably exploitable.

## 2. Collective inertia as structural persistence

Collective inertia is the tendency of a collective state, trajectory, relationship or operating method to persist despite changes in some of its supporting conditions.

This definition is intentionally broader than a physical analogy. Social and economic systems have no universal conservation law equivalent to mechanical inertia. Their persistence can result from information, incentives, resources, commitments, learned methods and institutional structures.

Three distinctions are essential:

| Concept | Primary question |
|---|---|
| Collective response | How does a group react to an event or changing condition? |
| Collective overreaction | Does the response depart excessively from a qualified reference? |
| Collective inertia | Which aspects of the response or collective structure persist, and why? |

A persistent response can be appropriate. An excessive response can be brief. Inertia may amplify overreaction, delay recovery, stabilize a useful adaptation or suppress a new response. These relationships are empirical questions rather than definitional identities.

Inertia is also perspective- and horizon-dependent. A stable monthly purchasing pattern may contain rapid daily fluctuations. A long-lived institutional rule may coexist with frequent changes in its implementation. A single persistence score cannot represent all these structures.

## 3. The connection to RIMTE-SI

The preceding research program, [Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)](https://github.com/sizhet/Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies), distinguishes rational evaluation spaces from the spaces in which choices actually become acceptable and executable.

A choice may be attractive under one rational perspective but fail a resource, authority, compatibility or acceptance threshold. Another choice may be less attractive under that perspective but become executable because it satisfies the relevant thresholds.

MTE stands for **Minimal Threshold Evolution**. It is distinct from MET, **Method Evolution and Transfer**.

For this paper, an illustrative operationalization of threshold qualification is:

```text
Eligible_i(a,t) = AND over required j of Pass(g_ij(a,t), theta_ij(t))
```

Here `i` identifies a subject, `a` a candidate action, `g_ij` an evaluation under criterion `j`, and `theta_ij` its contextual threshold. `Pass` must respect the direction, units and meaning of each criterion. Unknown qualification is retained as unknown, not silently treated as a pass.

This expression is a proposed local implementation, not a complete formal definition of MTE. Eligibility is not selection: several actions may qualify, none may qualify, and an eligible action may still not be chosen. Actual selection requires an additional decision or interaction process.

In heterogeneous societies, the criteria need not share a common numerical space. Pairwise perspective mapping and Unaligned AND can preserve distinct qualification conditions without forcing them into an artificial universal utility function.

## 4. From threshold-qualified selections to structural memory

The central hypothesis of this paper is that collective inertia may arise partly from the cumulative structural consequences of repeated MTE selections.

Consider a supplier relationship. Initially, a manufacturer chooses a supplier because price, delivery time and quality satisfy minimum requirements. Repeated transactions generate familiarity, operational routines, technical compatibility and mutual commitments. Later, a competing supplier offers a lower price. Yet switching may require new qualification tests, training and contractual changes.

The original selection has altered the conditions of subsequent selection. The relationship is no longer merely a remembered choice; it has become part of the operating structure.

A proposed feedback loop is:

```text
Context and candidate actions
    -> Local threshold qualification
    -> Actual selection and execution
    -> Accumulated structural traces
    -> Changed capabilities, constraints and expectations
    -> New threshold qualification conditions
    -> Subsequent selection
```

This is a candidate mechanism of path-dependent inertia. Repetition alone is insufficient: a repeated action that leaves no durable trace may generate little structural persistence. Conversely, a single major commitment may create substantial inertia.

Let `Z(t)` represent a structural memory state and `A(t)` the executed collective actions. A general state-transition skeleton is:

```text
Z(t+1) = F(Z(t), A(t), C(t), E(t))
Theta(t+1) = G(Z(t+1), C(t+1))
```

`C` represents context, `E` external events, and `Theta` the collection of relevant thresholds. `F` and `G` are domain-specific proposed mappings, not known universal laws. They may include decay, learning, irreversible commitments, discontinuities and structural replacement.

The hypothesis is falsifiable: if measured structural traces and threshold histories do not improve explanation or prediction of persistence beyond suitable baselines, the proposed connection must be narrowed or rejected.

## 5. An open classification of inertia structures

The following families are candidate perspectives for organizing evidence. They overlap and are not an exhaustive taxonomy.

| Family | Persistent structure | Example evidence |
|---|---|---|
| Cognitive | Beliefs, expectations, learned interpretations | Revision delays, repeated judgments |
| Informational | Communication channels and information access | Reporting delays, repeated sources |
| Behavioral | Habits and repeated action sequences | Transition frequencies, routine duration |
| Incentive | Rewards, penalties and interest relationships | Contract terms, payoff changes |
| Resource | Capital, inventory, skills and physical capacity | Adjustment times, sunk commitments |
| Organizational | Roles, protocols, authority and dependencies | Approval paths, switching requirements |
| Feedback | Self-reinforcing or stabilizing interaction loops | Lagged responses, network propagation |
| Selection-history | Accumulated traces of threshold-qualified choices | Decision histories, eligibility changes |

Selection-history inertia is a cross-cutting explanatory perspective. It may contribute to any of the other families; it should not be counted as an independent additive cause without evidence.

The classification supports differential archiving. A historical episode may be indexed under several perspectives, with separate evidence and uncertainty attached to each. This preserves the possibility of alternative explanations and later structural refinement.

## 6. Measuring persistence without confusing it with harm

A CORI inertia episode should identify an object, a perspective, a temporal horizon, an observed trajectory and the conditions under which persistence is assessed.

Possible measures include:

- **Duration:** elapsed time during which a declared state or trajectory condition holds.
- **Adjustment delay:** time between a qualified contextual change and a measurable response transition.
- **Persistence probability:** estimated probability of remaining in a declared state over a future horizon, conditional on available evidence.
- **Structural retention:** proportion of relevant relationships, commitments or methods retained across a transition, using a declared comparison rule.
- **Switching resistance:** estimated resources, time or coordination required to change a structure.

These measures have different units and meanings. They should remain separate unless a justified scoring structure specifies their aggregation.

For a simple scalar state `x(t)` with a contextual reference `q(t)`, a candidate adjustment model is:

```text
x(t+1) = rho * x(t) + (1-rho) * q(t)
0 <= rho < 1
```

A larger `rho` represents slower adjustment in this particular model. It does not prove that a particular social mechanism is responsible. The model is unsuitable for many nonlinear, discontinuous or strategically adaptive systems.

A residual from a reference response channel, as developed in [CORI-006](CORI-006-Reference-Response-Channels-and-Residuals.md), measures deviation. Persistence measures describe how structures or deviations continue. Neither establishes subject harm by itself.

## 7. Illustrative experiment: identical triggers, different histories

Suppose a normalized demand reference falls from 100 to 60 at time zero. Two synthetic organizations begin with the same observed state of 100 but have different adjustment parameters.

| Period | Reference | Organization A (`rho=0.25`) | Organization B (`rho=0.80`) |
|---:|---:|---:|---:|
| 0 | 60 | 100.00 | 100.00 |
| 1 | 60 | 70.00 | 92.00 |
| 2 | 60 | 62.50 | 85.60 |
| 3 | 60 | 60.63 | 80.48 |
| 4 | 60 | 60.16 | 76.38 |
| 5 | 60 | 60.04 | 73.11 |

The first organization enters a reference channel of `[55,65]` after two periods; the second remains outside it after five periods. The numbers follow the illustrative recurrence in Section 6 and are not empirical observations.

A slower adjustment may be harmful if it sustains unwanted inventory. It may be beneficial if it preserves service capacity during a temporary disruption. The appropriate evaluation depends on the subject, the actual duration of the demand change, and the costs of adjusting and reversing the adjustment.

A follow-up experiment should replace the fixed `rho` with a state-dependent function of commitments, switching costs and observed threshold histories. It should compare predictive performance with the fixed-parameter model on held-out episodes. This would begin to test the MTE–inertia hypothesis rather than merely demonstrate persistence.

## 8. Benign, harmful and actionable inertia

The original CORI research proposal emphasizes that much collective inertia must be respected rather than resisted. The practical distinction is between continuity that a subject can accept or use and harmful interactions for which a qualified response is available.

To avoid confusing harm with controllability, CORI separates two axes:

| Subject-conditioned impact | No qualified direct intervention | Qualified response available |
|---|---|---|
| Benign or beneficial | Accept and adapt | Preserve, guide or cooperate |
| Harmful | Reduce exposure where feasible; monitor | Localize, qualify and respond |

Unknown impact and unknown actionability remain explicit states outside this simplified matrix.

The engineering distinction between **Background Inertia** and **Actionable Inertia** is relative to a declared subject, objective, horizon, resource budget and authority. It is not a permanent property of the collective object.

The proposition that background or benign inertia constitutes the majority of relevant inertia is an important research intuition, not an established universal proportion. A future study must define its denominator, domain and sampling procedure before evaluating that proposition.

The detailed differentiation is developed in [CORI-009](CORI-009-Benign-Harmful-and-Actionable-Inertia.md).

## 9. Subject preservation and the three response spaces

A subject can respond to collective inertia without attempting to alter the entire collective trajectory.

Let `O` denote the collective object, `S` the subject, and `L` the interaction linking them. Subject harm is represented conceptually as `H(S,O,L,t)`, with a declared evaluation perspective and uncertainty.

Three response spaces follow:

- **Object:** change the external process where legitimate authority and causal evidence permit it.
- **Link:** change the subject's exposure, dependency or interaction with the process.
- **Subject:** change internal capacity, scheduling, reserves or operating methods.

For the manufacturer, changing aggregate demand is generally outside its authority. Renegotiating a purchasing commitment changes a link. Improving production flexibility changes the subject. These methods may be combined, but each requires its own qualification.

A candidate response should be compared with a no-action baseline, including costs, uncertainty, side effects and constraints. Subject preservation is not a promise of zero loss and does not authorize transferring avoidable harm to others.

The long-term objective is to preserve the subject's ability to function, choose and evolve. See [CORI-010](CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md) and [CORI-012](CORI-012-Object-Link-and-Subject-Intervention.md).

## 10. Differential archiving of inertia episodes

A useful archive should retain not only what happened but also what persisted, what changed, which thresholds were relevant and what the subject could actually do.

A minimal proposed episode record is:

```yaml
inertia_episode_id: IE-001
object: synthetic-manufacturer-demand-adjustment
perspective: resource-commitment
observation_horizon: five-periods
trigger: demand-reference-decrease
reference_channel: [55, 65]
observed_trajectory: [100, 92, 85.6, 80.48, 76.384, 73.1072]
threshold_history: unknown
structural_trace_hypotheses: [inventory-commitment]
subject_profile: unspecified
harm_status: unknown
actionability_status: unknown
evidence_status: synthetic-illustration
```

The unknown fields are deliberate. A trajectory alone cannot identify the actual threshold history, subject harm or response eligibility.

A differential archive can organize episodes by event sequence, anchor-relative measures, persistence profile, structural trace family and subject interaction. The first localization stage may use inexpensive numerical or categorical filters; a second stage may examine qualified structural correspondences, missing evidence and failure boundaries.

Two-Ways CCC can be investigated as a means of identifying both supporting common structures and disqualifying differences. A historical method should not be inherited merely because two trajectories have similar shapes.

The archive interfaces are developed in [CORI-013](CORI-013-Multi-Perspective-Differential-Archiving.md) and [CORI-015](CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md).

## 11. From persistence recognition to growing response intelligence

A proposed processing skeleton is:

```text
observe event and context using an as-of-time evidence snapshot
construct qualified reference and observed trajectory
encode event, residual and persistence features
retrieve comparable historical episodes
retain supporting and conflicting structural evidence
assess subject impact and response authority
retrieve or generate candidate response methods
qualify candidates against costs, risks and constraints
execute only authorized and qualified actions, or abstain
observe outcomes and evaluate against a declared baseline
update episode archive and versioned method evidence
```

The skeleton separates recognition from causal intervention. A predictive association may support monitoring or a reversible adaptation without establishing that changing the associated variable will improve outcomes.

Method learning should preserve negative evidence, failed responses and conditions under which a previously useful method ceases to qualify. MET provides the related method evolution and transfer research direction; MTE addresses threshold-based selection and continuation. The two concepts can interact without being conflated.

Actionability can itself evolve. A new supplier relationship, improved forecasting capability or cooperative agreement may make a previously infeasible response possible. Conversely, resource loss or changed regulation may remove an existing response opportunity.

This motivates an open research direction: learning not only response methods, but also methods for growing the space of qualified responses.

## 12. Collective inertia within Brain Unit societies

The same problem may arise recursively in an intelligent organization. Stable protocols, trusted partners and inherited methods provide valuable continuity. However, obsolete methods, rigid coordination paths and self-reinforcing evaluation errors may persist after their original justification has weakened.

[Brain Unit Society Intelligence (BUSI)](https://github.com/sizhet/Brain-Unit-Society-Intelligence) provides a proposed organizational setting in which independent units can contribute different perspectives on these structures.

A monitoring unit might identify persistent failure residuals. A method unit might propose a replacement. A governance unit might assess authority and compatibility. A verification unit might compare outcomes and preserve dissenting evidence. These are illustrative responsibilities, not a mandatory fixed topology.

The goal is not perpetual organizational change. It is to preserve valuable inherited intelligence while making harmful lock-in discoverable and, where qualified, reversible. Stable cooperation and evolutionary freedom should be treated as complementary design objectives whose trade-offs require explicit evaluation.

## 13. Testable hypotheses and validation roadmap

The following local hypotheses are proposed for later mapping to the repository-wide hypothesis registry. They are not experimental results.

| Local ID | Hypothesis | Suggested test and failure condition |
|---|---|---|
| CI-H1 | Selection histories improve persistence estimation in some domains. | Compare held-out predictions with lag-only and context-only models; reject incremental value if improvement is absent or unstable. |
| CI-H2 | Durable structural traces mediate some selection-history effects. | Use controlled simulations and, where available, longitudinal evidence; retain alternative explanations if mediation is not identified. |
| CI-H3 | Subject-conditioned differentiation improves response allocation. | Compare with object-only anomaly policies using harm, cost and missed-opportunity measures. |
| CI-H4 | Link responses can outperform direct object responses under specified constraints. | Compare feasible actions with no-action and subject-response baselines; report domains where the advantage disappears. |
| CI-H5 | Conditional inheritance improves reuse of inertia response methods. | Compare with nearest-neighbor reuse under temporal holdout and report false qualification and abstention rates. |
| CI-H6 | New capabilities can expand qualified actionability. | Introduce controlled resource or method changes and measure newly feasible responses, including their acquisition costs. |

A first MVP should use synthetic episodes with known transition rules, then historical data with point-in-time context and documented commitments. It should distinguish predictive accuracy from causal identification and evaluate uncertainty calibration, regime changes, leakage, selection bias and response costs.

For financial applications, momentum, reversal, transaction costs, liquidity and changing market regimes are relevant baseline considerations. No profitability claim follows from the synthetic model or the conceptual framework.

## 14. Open residuals and research relay

1. **MTE-to-inertia transition laws:** identify which kinds of threshold-qualified choices create durable structural traces and which do not.
2. **Multi-granularity persistence:** develop compatible descriptions of inertia across event, trajectory, relationship and organizational scales.
3. **Elegant inertia encoding:** integrate persistence descriptors with VIP event sequences and anchor-relative residual measures without losing essential temporal information.
4. **Endogenous reference evolution:** distinguish genuine environmental adaptation from a reference model that merely follows persistent deviations.
5. **Subject-conditioned harm and actionability:** develop qualified causal and operational representations without assuming universal harm metrics.
6. **Growing actionability:** investigate how new methods, resources and cooperation change the boundary between background and actionable inertia.
7. **Collective method ecology:** study how independent Brain Units can preserve useful organizational inertia while challenging harmful lock-in.

These residuals are intentionally open. A contributor may improve a particular measure, dataset, algorithm or interface without adopting the complete CORI framework.

## 15. Conclusion

Collective inertia is a fundamental research object because intelligent subjects operate within structures they did not individually choose and cannot freely change. Such structures can support continuity, create harmful exposure or provide opportunities for qualified adaptation.

CORI proposes that repeated threshold-qualified selections may contribute to inertia by leaving structural traces that influence later choices. This connection between MTE and persistence is a research hypothesis, not a universal explanation.

The practical progression is to recognize collective inertia, respect useful continuity, differentiate subject-conditioned harm, localize actionable interactions, qualify response methods and learn from outcomes. Intelligence grows not simply by increasing control over the environment, but by improving the ability to identify and act on worthwhile response opportunities while preserving evolutionary freedom.

## Related research and references

The following established works provide background perspectives, not validation of the proposed MTE–inertia framework.

1. Granovetter, M. (1978). Threshold Models of Collective Behavior. *American Journal of Sociology*, 83(6), 1420–1443. https://doi.org/10.1086/226707
2. Arthur, W. B. (1989). Competing Technologies, Increasing Returns, and Lock-In by Historical Events. *The Economic Journal*, 99(394), 116–131.
3. Hannan, M. T., & Freeman, J. (1984). Structural Inertia and Organizational Change. *American Sociological Review*, 49(2), 149–164.
4. Sterman, J. D. (2000). *Business Dynamics: Systems Thinking and Modeling for a Complex World*. McGraw-Hill.

## Internal research navigation

- Previous: [CORI-002 — Mechanisms of Collective Overreaction](CORI-002-Mechanisms-of-Collective-Overreaction.md)
- Next: [CORI-004 — Mechanism-Incomplete Comparative Intelligence](CORI-004-Mechanism-Incomplete-Comparative-Intelligence.md)
- Related specification: [SPEC-004 — Subject Inertia and Harm Profile](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md)
- Related example: [EX-003 — Benign and Harmful Inertia Lab](../examples/EX-003-Benign-and-Harmful-Inertia-Lab.md)
- Related extension: [EXT-005 — Collective Inertia in Brain Unit Societies](../extensions/EXT-005-Collective-Inertia-in-Brain-Unit-Societies.md)
- Research foundations: [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) · [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

---

*Terminology: MTE = Minimal Threshold Evolution; MET = Method Evolution and Transfer. Forward references follow the planned CORI v0.1.0 repository structure and become active as the corresponding assets are added.*
