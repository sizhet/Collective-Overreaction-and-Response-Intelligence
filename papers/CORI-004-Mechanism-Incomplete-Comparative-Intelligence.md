# CORI-004 — Mechanism-Incomplete Comparative Intelligence

**DBM-SI Research Series No. 119 — Collective Overreaction and Response Intelligence (CORI)**  
**Version:** v0.1.0 | **Date:** December 22, 2026  
**Status:** Research proposal; illustrative computations and unvalidated hypotheses

## Abstract

Must an intelligent subject fully understand why a collective response occurs before it can learn how to respond effectively? This paper proposes that complete mechanistic understanding is not a necessary prerequisite for obtaining bounded, evidence-qualified comparative advantages. An intelligent subject may recognize recurring event-residual structures, localize relevant historical experience, inherit qualified response methods, and improve those methods through verification while important causal questions remain unresolved. We call this research direction **Mechanism-Incomplete Comparative Intelligence (MICI)**. MICI separates mechanism discovery, structural recognition, prediction, subject preservation, intervention qualification, and method learning. It does not license causal conclusions from correlations or unrestricted intervention. Instead, it provides a framework for making useful progress under incomplete knowledge, preserving uncertainty and failure boundaries as first-class intelligence assets. The proposed architecture connects Reference Response Channels, differential archiving, Two-Ways CCC, conditional method inheritance, and Generalized Event-Residual Method Learning (GERML). Its long-term objective is a growing ecology in which empirical response intelligence and mechanistic intelligence reinforce each other without requiring either to be complete before the other can develop.

**Keywords:** incomplete mechanisms, comparative advantage, collective overreaction, residual intelligence, conditional inheritance, subject preservation, method learning, causal qualification.

## 1. A Small Story: Acting Before Everything Is Explained

Imagine a small manufacturer whose suppliers suddenly receive unusually large orders. Delivery estimates become unreliable. Some buyers may be responding to genuine shortages; others may be reacting to rumors, copying competitors, or building precautionary inventories. Several mechanisms may operate simultaneously.

The manufacturer cannot immediately establish which explanation is correct. Nevertheless, it can observe that promised delivery times have widened, that its own inventory covers only a limited production period, and that a previously qualified alternative supplier remains available.

It may compare a modest inventory adjustment, a flexible delivery agreement, and continued observation. It does not need a complete theory of the purchasing crowd to evaluate these alternatives against its own production requirements.

This is not a claim that understanding causes is unnecessary. If the manufacturer intends to alter the purchasing behavior of other firms, its evidentiary and governance obligations become substantially stronger. But preserving its own production capability may be possible through a local response whose consequences can be tested directly.

The distinction is central to CORI: understanding the entire collective system and learning a useful response to a localized part of that system are related but separable intelligence responsibilities.

## 2. The Research Proposition

**P-004:** Under some identifiable conditions, an intelligent subject can obtain a reproducible comparative advantage over a declared baseline without possessing a complete causal model of the collective process to which it responds.

The proposition is existential and conditional, not universal. It does not assert that every process admits useful model-light responses, that observed regularities persist indefinitely, or that mechanism-free methods outperform mechanism-aware methods.

Three qualifications are essential:

- The advantage is relative to a subject, objective, context, horizon, and baseline.
- Evidence must be appropriate to the response being considered.
- Unknown mechanisms and failure conditions must remain visible rather than being silently treated as resolved.

A mechanism-incomplete method can still contain partial causal knowledge, physical constraints, domain expertise, and empirical regularities. MICI is not a synonym for ignorance or purely statistical learning.

![Mechanism-incomplete comparative intelligence](../figures/Fig-004-Mechanism-Incomplete-Comparative-Intelligence.png)

*Figure 4. Proposed separation and mutual reinforcement of mechanism intelligence and evidence-qualified response intelligence. Conceptual architecture, not an experimentally validated system.*

## 3. Six Separable Intelligence Responsibilities

| Responsibility | Question | Typical output |
|---|---|---|
| Mechanism discovery | Why might the collective process occur? | Competing causal hypotheses and evidence |
| Structural recognition | What observable pattern is present? | Event-residual episode and uncertainty |
| Prediction | What may happen next? | Conditional forecast and calibration |
| Subject assessment | How does this affect the subject? | Exposure, harm, and preservation profile |
| Response qualification | Which action is admissible and potentially useful? | Qualified candidate method or abstention |
| Method learning | What should be retained, revised, or rejected? | Versioned method and outcome evidence |

These responsibilities need not be implemented in a single model. A mechanism specialist can provide hypotheses while a trajectory specialist provides structural localization. A subject specialist can assess exposure without resolving the entire collective mechanism. A verification specialist can challenge a proposed response independently.

Separation is not isolation: discoveries in any responsibility may revise the others. For example, a newly identified supply constraint can invalidate an apparently recurring demand pattern; repeated method failure can trigger a new mechanism investigation.

## 4. A Formal View of Local Comparative Advantage

Let S denote a subject, P a perspective, G a granularity, T a decision horizon, and C a context. Let E_t contain only evidence available at decision time t. A candidate method m maps the qualified evidence and subject profile into an admissible response a, including the possibility of no action.

Define a proposed comparative measure:

$$
\Delta V(m,b\mid S,P,G,T,C,E_t)=\mathbb{E}[L(b)-L(m)\mid E_t],
$$

where b is a declared baseline and L is a loss function incorporating relevant harm, response costs, and risk penalties. Components must have compatible units; otherwise, use a qualified multi-criteria scoring structure rather than an arbitrary sum.

An estimated positive value is not itself proof of advantage. Qualification requires uncertainty assessment, appropriate validation, feasibility, and compliance with subject and third-party constraints. A conservative decision rule might require a lower confidence bound on comparative value to exceed a declared minimum threshold, provided the bound is statistically justified.

For actions that change an external process, the loss comparison concerns counterfactual outcomes. Observational similarity alone cannot identify that comparison. For prediction-only tasks, an appropriate held-out forecasting loss can instead be used.

This expression deliberately does not require a complete mechanism model as an input. It does require sufficient evidence for the particular claim being made.

## 5. Mechanism Completeness Is Not a Binary Variable

A useful mechanism profile records what is known, suspected, contradicted, and unknown. For a collective episode, it might contain the following entries:

| Mechanism family | Evidence status | Operational implication |
|---|---|---|
| Information asymmetry | Candidate | Seek independent observations |
| Threshold heterogeneity | Partially supported | Allow heterogeneous response timing |
| Structural constraint | Directly observed | Respect capacity limits |
| Strategic manipulation | Unknown | Do not attribute intent |
| Endogenous feedback | Candidate | Monitor reference and regime changes |

The families are drawn from the open classification in [CORI-002](CORI-002-Mechanisms-of-Collective-Overreaction.md). They can coexist and interact. An unknown mechanism is not evidence of its absence.

Rather than assign an unjustified universal completeness score, MICI proposes a **Mechanism Evidence Profile** scoped to the method, perspective, and decision. A method may require evidence about one mechanism but remain insensitive to another. Learning which unknowns matter is itself a research problem.

## 6. Structural Evidence as an Independent Entry Point

A collective response can be represented through a reference channel B(t) = [L(t), U(t)] and observed trajectory Y(t). The signed residual is

$$
r(t)=\begin{cases}Y(t)-U(t),&Y(t)>U(t),\\0,&L(t)\le Y(t)\le U(t),\\Y(t)-L(t),&Y(t)<L(t).\end{cases}
$$

The reference channel is an uncertain, perspective-dependent model of expected or justified response, not an unquestionable rational truth. Its construction must be versioned and restricted to information available at the relevant time.

A residual episode can encode triggering events, VIP event sequences, adjacent differences, anchor-relative measures, duration, geometry, context, and uncertainty. These structures provide a searchable representation even when the causal account is incomplete.

A residual is not automatically evidence of overreaction. A reference error, genuine regime change, measurement failure, or newly available information may explain the deviation. Recognition therefore produces a candidate episode, not a final causal diagnosis.

See [CORI-006](CORI-006-Reference-Response-Channels-and-Residuals.md) and [CORI-007](CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md) for the proposed representation.

## 7. Differential Archiving and Conditional Inheritance

Historical episodes can be organized in multiple differential trees according to event sequence, residual geometry, subject exposure, horizon, and mechanism evidence. A low-cost first phase retrieves candidate neighborhoods; a finer phase compares structural details and qualification conditions.

The purpose is not to find a historical event that looks identical. It is to discover which parts of prior experience are reusable and which differences matter.

Two-Ways CCC supports a proposed two-sided qualification process:

- Positive evidence identifies shared structures and relevant method prerequisites.
- Negative evidence identifies exclusions, incompatible contexts, missing critical prerequisites, and failure boundaries.

Unknown prerequisites remain unknown. Failure to detect a contradiction does not establish eligibility.

A method learned during a temporary delivery disruption may be reusable when an alternative supplier has verified capacity. It may fail when every supplier depends on the same constrained upstream facility. The trajectory can look similar in both cases while the response method has different qualification status.

This distinction between **episode similarity** and **method inheritance qualification** is fundamental. See [CORI-013](CORI-013-Multi-Perspective-Differential-Archiving.md) and [CORI-015](CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md).

## 8. Subject Preservation and the Object–Link–Subject Response Spaces

The collective object may be too large, costly, or inappropriate for a subject to change. MICI therefore distinguishes three response spaces.

| Space | Illustrative response | Evidence concern |
|---|---|---|
| Object | Change a shared ordering process with authorized partners | External effects, causal qualification, consent |
| Link | Renegotiate delivery flexibility or diversify a supplier relationship | Dependency and contractual feasibility |
| Subject | Adjust internal scheduling or reserve capacity | Internal costs, operational constraints |

The subject can sometimes change its exposure without changing the collective process itself. This creates a practical route to comparative advantage under incomplete mechanism knowledge.

However, link and subject actions are not inherently safe or causally trivial. They can create externalities, introduce new dependencies, or shift harm to other parties. Each response must be qualified on its own consequences.

Subject preservation means maintaining resources, functions, rights, and future action capacity within legitimate constraints. It does not promise zero loss or justify transferring losses to others without regard for their rights.

## 9. An Evidence Ladder for Response Intelligence

| Level | Intelligence responsibility | Minimum type of qualification |
|---|---|---|
| R0 | Recognition | Reliable observation, reference quality, classification checks |
| R1 | Anticipation | Prospective or time-respecting held-out forecast evaluation |
| R2 | Adaptation | Subject exposure assessment, feasibility, cost and outcome evidence |
| R3 | Intervention | Action-specific causal evidence, authority, constraints and monitoring |
| R4 | Learning | Versioned feedback, failure analysis and independent requalification |

R4 is a feedback responsibility across the other levels, not permission to intervene. A system can develop valuable R0–R2 capabilities without ever acquiring R3 authority.

Causal evidence need not imply complete causal understanding. A well-designed controlled experiment, credible quasi-experiment, or sufficiently justified local causal model may support a bounded intervention claim. Where such evidence is unavailable, the system should narrow the claim, choose a lower-risk alternative, or abstain.

## 10. Illustrative Numerical Laboratory

Consider a synthetic disruption with three possible response methods. All values below are invented expected cost units for teaching, not observed financial or operational results.

| Method | Expected disruption loss | Response cost | Risk penalty | Total loss |
|---|---:|---:|---:|---:|
| Baseline: continue current plan | 100 | 0 | 0 | 100 |
| A: internal rescheduling | 72 | 8 | 5 | 85 |
| B: qualified alternate supplier | 45 | 20 | 10 | 75 |
| C: large speculative inventory | 30 | 55 | 25 | 110 |

The point estimates imply comparative values of +15, +25, and -10 respectively. Yet suppose the alternate supplier's independence from the original supply chain is unknown. Under a shared upstream failure, method B's disruption loss could rise to 95, producing total loss 125. Method A may remain admissible if its capacity and scheduling constraints are verified.

This example illustrates why the best point estimate need not be the best qualified response. A conservative system can retain B as a candidate, request evidence about upstream dependence, and consider A or abstention while the critical prerequisite is unresolved.

A future experiment should estimate these quantities using independently observed or experimentally generated outcomes, quantify uncertainty, and test sensitivity to the loss definition. The table itself establishes no empirical advantage.

## 11. A Minimal Method-Learning Contract

The following illustrative YAML record separates structural evidence from mechanism and action qualification. It is not a normative schema; the formal contract belongs in SPEC-006 and SPEC-007.

```yaml
method_id: MICI-DEMO-001
version: 0.1.0
status: candidate
subject_scope: small_manufacturer
perspective: production_continuity
horizon: 14_days
baseline: current_schedule
observation_requirements:
  - delivery_delay_episode
  - verified_inventory_and_capacity
mechanism_profile:
  structural_constraint: partially_supported
  strategic_manipulation: unknown
response_space: subject
candidate_response: bounded_internal_rescheduling
required_conditions:
  - verified_schedule_feasibility
  - no_violation_of_safety_or_contractual_constraints
exclusions:
  - critical_capacity_unavailable
  - stale_inventory_observation
unknowns:
  - full_cause_of_collective_order_surge
outcome_metrics:
  - disruption_loss
  - response_cost
  - service_continuity
validation_status: illustrative_only
rollback: restore_prior_schedule_if_feasible
```

The record should grow through evidence-bearing revisions rather than overwrite its history. A method that succeeds in one context gains evidence for that context, not automatic universal eligibility.

## 12. Proposed Algorithmic Skeleton

```text
INPUT: as-of-time evidence, subject profile, reference model,
       differential archive, method registry, constraints
OUTPUT: qualified response proposal or abstention, evidence trace

1. Validate observation provenance and reference version.
2. Encode candidate event-residual episode with uncertainty.
3. Localize subject-relevant exposure and potential harm.
4. Retrieve historical episodes using multi-phase localization.
5. Retrieve candidate methods and their mechanism prerequisites.
6. For each candidate:
     compare positive shared evidence and negative exclusions;
     identify unresolved critical prerequisites;
     reject or defer if qualification is insufficient;
     assess feasibility, authority, cost and comparative value.
7. Return an admissible proposal, including no action as a baseline.
8. If separately authorized, execute within the qualified scope.
9. Observe outcomes and verify against the appropriate baseline.
10. Archive success, failure, uncertainty and method-version changes.
11. Relay unresolved mechanism questions to specialist intelligence.
```

Generation, execution, and verification remain separate responsibilities, consistent with Method Evolution and Transfer (MET). Minimal Threshold Evolution (MTE) is a distinct concept: it may help explain how methods survive local selection thresholds, but does not establish their causal validity.

The skeleton is intended for transfer through GERML, with domain-specific plugins for observation, reference construction, harm assessment, constraints, and outcome evaluation. It is not yet an executable or validated implementation.

## 13. Mutual Growth of Mechanism and Response Intelligence

MICI should not become a permanent excuse to avoid mechanism research. Instead, two learning loops can reinforce each other.

**Response loop:** observe → localize → qualify → respond → verify → revise method.

**Mechanism loop:** collect anomalies → formulate competing explanations → design discriminating tests → update mechanism evidence → revise qualification conditions.

A response failure can expose a previously unnoticed dependency. A mechanism discovery can reduce the search space or extend a method's valid scope. A robust empirical response may reveal a useful regularity that motivates deeper causal investigation.

In a Brain Unit Society, these loops can be distributed among independent specialists. A statistical BU may provide calibrated forecasts; a mechanism BU may challenge causal assumptions; a subject BU may assess harm; a verification BU may independently test outcomes. Digital handshaking and cross-system perspective mapping should communicate uncertainty and evidence requirements, not merely exchange scores.

The research objective is a growing ecology of complementary intelligence, not a compulsory consensus or a single all-knowing model.

## 14. Testable Hypotheses and Validation Design

| ID | Hypothesis | Proposed test |
|---|---|---|
| MICI-H01 | Some bounded tasks admit comparative advantage with incomplete mechanism knowledge. | Compare qualified model-light responses against no-action and simple-rule baselines on held-out episodes. |
| MICI-H02 | Separating episode similarity from inheritance qualification reduces invalid reuse. | Ablate prerequisite and exclusion checks under context shifts. |
| MICI-H03 | Mechanism evidence profiles improve abstention decisions. | Compare explicit unknown tracking against systems that collapse unknown into false. |
| MICI-H04 | Link or subject responses can preserve capability at lower cost than object intervention in some settings. | Compare feasible alternatives in controlled simulations with common outcome measures. |
| MICI-H05 | Failure-driven mechanism investigation improves subsequent method qualification. | Compare iterative dual-loop learning with response-only learning under matched budgets. |
| MICI-H06 | Domain plugins can reuse the MICI skeleton without erasing domain-specific causal requirements. | Transfer from synthetic market episodes to supply-chain episodes and measure reuse, adaptation cost and errors. |

Use chronological splits, point-in-time evidence snapshots, explicit baselines, and separate development and evaluation episodes. Report uncertainty, abstention coverage, false qualification, costs, and failure cases. Compare mechanism-aware models where feasible; do not design the benchmark to favor MICI by construction.

For intervention experiments, use controlled simulations or appropriately authorized study designs. Predictive backtests cannot establish real-world intervention effects. A negative result is a useful research outcome and should be retained in the archive.

## 15. Related Research and Comparative Boundaries

MICI is situated alongside established work on bounded rationality, robust decision-making, case-based reasoning, adaptive control, and causal inference. These fields already offer important ways to act under incomplete knowledge. The proposed CORI contribution is their structural integration with event-residual encoding, differential localization, subject-centric response qualification, conditional inheritance, and open method growth. Novelty and comparative performance require further literature review and experiments.

Starting references for that review:

- Simon, H. A. (1955). A Behavioral Model of Rational Choice. *Quarterly Journal of Economics*, 69(1), 99–118. https://doi.org/10.2307/1884852
- Aamodt, A., & Plaza, E. (1994). Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches. *AI Communications*, 7(1), 39–59.
- Granovetter, M. (1978). Threshold Models of Collective Behavior. *American Journal of Sociology*, 83(6), 1420–1443. https://doi.org/10.1086/226707
- Pearl, J. (2009). *Causality: Models, Reasoning, and Inference*, second edition. Cambridge University Press.

These are orientation references, not evidence that the proposed CORI architecture has been validated. A systematic related-work comparison remains open.

## 16. Open Residuals and Research Relay

1. **Decision-specific mechanism sufficiency (P0):** identify the smallest evidence set required for a particular response, without confusing missing evidence with irrelevant evidence.
2. **Reference uncertainty (P0):** distinguish genuine collective residuals from errors in the reference channel and endogenous reference evolution.
3. **Conditional inheritance (P0):** learn which structural differences invalidate a response method and which permit controlled adaptation.
4. **Actionability growth (P0):** discover how new links, capabilities, or evidence can turn previously unmanageable harm into qualified response opportunities.
5. **Causal escalation (P0):** develop explicit gates for moving from recognition and prediction to consequential intervention.
6. **Mechanism-response co-evolution (P1):** allocate research effort between direct response improvement and deeper mechanism investigation.
7. **Cross-domain transfer (P1):** test GERML plugins while preserving domain-specific uncertainty, authority, and validation requirements.
8. **Collective learning (P1):** investigate whether heterogeneous BUs improve method qualification and discovery without suppressing legitimate disagreement.

The P0/P1 labels are proposed research priorities, not evidence grades. Researchers may relay any of these questions independently through a small reproducible laboratory, a specification refinement, or a documented counterexample.

## 17. Conclusion

Complete understanding of a complex collective system is an important aspiration, but it need not be the entry ticket to every useful form of intelligence. A subject may begin with a localized observable structure, a bounded objective, an admissible response, and a disciplined verification process.

The essential distinction is between acting under acknowledged uncertainty and acting as though uncertainty has disappeared. CORI proposes to preserve this distinction structurally: encode residuals, localize relevant experience, qualify inheritance, respect intervention boundaries, and learn from outcomes.

**Mechanism intelligence and response intelligence can grow together. Neither needs to pretend that the other is already complete.**

## Repository Navigation

- Previous: [CORI-003 — Collective Inertia and MTE Selection](CORI-003-Collective-Inertia-and-MTE-Selection.md)
- Next: [CORI-005 — Rational and Observed Response Spaces](CORI-005-Rational-and-Observed-Response-Spaces.md)
- Engineering: [Response Method and Inheritance Contract](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md), [Intervention and Outcome Verification](../specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- Research: [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)
- Repository: [README](../README.md)

*Forward references follow the planned CORI v0.1.0 repository structure and become active as companion assets are created.*
