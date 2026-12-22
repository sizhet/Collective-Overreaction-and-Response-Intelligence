# CORI-002 — Mechanisms of Collective Overreaction

**Collective Overreaction and Response Intelligence (CORI)**  
DBM-SI Research Series · No. 119 · v0.1.0  
Research paper · December 2026  
**Evidence status:** Conceptual synthesis and proposed computational framework; experimental validation pending.

![Mechanisms of collective overreaction](../figures/Fig-002-Mechanisms-of-Collective-Overreaction.png)

## Abstract

Collective overreaction is not necessarily the result of individually irrational decisions. It may emerge from locally reasonable actions, heterogeneous acceptance thresholds, incomplete information, strategic incentives, structural constraints, and feedback between collective behavior and the environment. This paper proposes eight open mechanism families as a research-oriented organization of these possibilities. Rather than requiring complete causal explanation before useful intelligence can be developed, CORI separates mechanism discovery, observable response measurement, subject-conditioned harm assessment, and qualified response method learning. A subject may gain local comparative advantage from recurring observable structures while remaining uncertain about their causes. However, successful recognition or prediction does not establish the effectiveness or legitimacy of an intervention. The proposed framework connects mechanism hypotheses to event-residual encoding, differential archives, conditional method inheritance, and open collective learning.

## 1. A simple story: when prudent decisions become a collective problem

Imagine a town in which a rumor suggests that a delivery of essential goods may be delayed. A household purchases a little more than usual. Its decision is understandable: a small precaution may prevent a costly shortage. Other households see the longer queues and interpret them as evidence of scarcity. Retailers observe unusually rapid sales and adjust orders. Suppliers receive several urgent orders at once, although the original disruption may have been modest.

A real shortage can now emerge from the response to a possible shortage. The initial information, individual precautions, visible collective behavior, and physical supply constraints have become coupled.

Several questions arise:

- Was the original information accurate?
- Did households respond disproportionately to their own circumstances?
- Did individually reasonable precautions create an undesirable collective outcome?
- Did the collective response change the underlying situation itself?
- Could a particular household or retailer protect its interests without trying to change the behavior of the entire town?

These are different questions. CORI does not require one universal answer before computational work can begin.

## 2. What constitutes collective overreaction?

A large response is not necessarily an overreaction. A rapid evacuation in the presence of credible danger may be entirely appropriate. A small response may also be excessive relative to a minor event or harmful to a particular subject.

CORI therefore treats collective overreaction as a **qualified, reference-dependent hypothesis**, rather than a label attached automatically to unusual behavior.

Let `Y(t)` denote an observed collective response and `B(t) = [L(t), U(t)]` a proposed reference response channel, constructed using information available at time `t` under a declared perspective. Define a signed residual:

```text
r(t) = Y(t) - U(t), if Y(t) > U(t)
       0,           if L(t) <= Y(t) <= U(t)
       Y(t) - L(t), if Y(t) < L(t)
```

This residual describes departure from a reference channel. It does not by itself establish irrationality, causation, harm, or intervention eligibility. A negative residual may represent underreaction in a particular encoding; direction and interpretation must be specified separately.

The reference itself may be incomplete, biased, or changed by the collective response. Multiple reference perspectives should therefore remain available rather than being prematurely collapsed into one supposedly objective rational trajectory.

The measurement framework is developed in [CORI-005](CORI-005-Rational-and-Observed-Response-Spaces.md) and [CORI-006](CORI-006-Reference-Response-Channels-and-Residuals.md).

## 3. Eight open mechanism families

The following taxonomy is a proposed research organization, not a claim that eight mutually exclusive mechanisms exhaust collective behavior. An episode may involve several families, and different families may produce nearly identical observed trajectories.

| ID | Mechanism family | Illustrative process | Candidate observable evidence |
|---|---|---|---|
| MF-01 | Cognitive Distortion | Salient recent experiences dominate judgment | Survey changes, asymmetric reactions, forecast revisions |
| MF-02 | Information Asymmetry | Participants possess different information or confidence | Disclosure timing, disagreement, information-access differences |
| MF-03 | Threshold Heterogeneity | Different participants act at different acceptance thresholds | Sequential adoption, threshold-crossing events |
| MF-04 | Social Reinforcement | Observed actions influence subsequent actions | Network exposure, propagation, correlated timing |
| MF-05 | Incentive Misalignment | Locally rewarded actions impose costs elsewhere | Contract terms, reward structures, externalities |
| MF-06 | Strategic Manipulation | Interested actors intentionally distort signals or expectations | Independently corroborated communications, incentives, documented conduct |
| MF-07 | Structural Constraints | Capacity, liquidity, rules, or deadlines force correlated actions | Capacity limits, margin requirements, inventory constraints |
| MF-08 | Endogenous Feedback | Collective action changes the conditions motivating further action | Coupled changes in behavior and environmental state |

Candidate observables are not diagnostic signatures. Correlated timing, for example, can arise from shared information rather than social reinforcement. Strategic manipulation must not be inferred merely from an unusual price or an unfavorable outcome.

### 3.1 Cognitive distortion

Individuals have limited attention, memory, and processing resources. Recent or vivid events may receive disproportionate weight. In financial markets, a sequence of favorable or unfavorable outcomes may alter expectations more strongly than the underlying evidence warrants.

Yet a researcher should not classify a decision as biased simply because it later fails. Evaluation requires the information available when the decision was made, the subject's objectives, and plausible alternative methods.

### 3.2 Information asymmetry

Participants differ in what they know, when they know it, and how they assess source reliability. Observing another person's action may be useful when direct evidence is expensive. It may also lead to repeated reliance on the same underlying signal, mistakenly treated as independent confirmation.

CORI should distinguish original evidence, copied evidence, inferred evidence, and unresolved provenance. A large number of agreeing reports need not constitute a large number of independent observations.

### 3.3 Threshold heterogeneity

Consider five participants with different minimum conditions for taking action. One acts after receiving a weak signal; another requires confirmation; a third acts only after several peers have acted. Collective response can accelerate when the action of one participant helps another cross a threshold.

This connects naturally to [RIMTE-SI](https://github.com/sizhet/Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies) and Minimal Threshold Evolution (MTE). CORI investigates whether repeated threshold-qualified selections contribute to the formation of persistent collective inertia. This is a research hypothesis, not an established general law. Granovetter's threshold model provides a relevant external comparison, but it is not identical to SI's MTE research framework.

### 3.4 Social reinforcement

Participants may learn from, imitate, trust, or coordinate with others. Such reinforcement can be beneficial: shared knowledge, conventions, and coordinated emergency responses often depend on it. It can also amplify errors when the underlying evidence is weak or repeatedly counted.

The engineering problem is not to suppress social influence generally. It is to identify the local conditions under which reinforcement changes the quality of a response.

### 3.5 Incentive misalignment

A manager rewarded for short-term delivery reliability may order excess inventory. A supplier rewarded for sales volume may welcome the extra orders. Each decision may satisfy its local objective while creating unnecessary system-wide costs.

CORI must preserve the distinction between individual rationality, collective outcomes, and the interests of a particular subject. A minority position is not inherently correct, and a majority position is not inherently irrational.

### 3.6 Strategic manipulation

Some actors may deliberately create misleading signals for private advantage. This possibility deserves a distinct mechanism family because it introduces questions of evidence integrity, authority, and accountability.

However, intentional deception is a stronger claim than abnormal collective behavior. It requires corroboration appropriate to the context. CORI should retain alternative explanations and avoid assigning intent from trajectory similarity alone.

### 3.7 Structural constraints

Some collective movements arise not from belief changes but from constraints. A deadline, physical bottleneck, contractual requirement, or liquidity shortage may force many participants to act in similar ways.

In such cases, changing opinions may be less useful than changing the subject's exposure, contractual links, or available resources. This distinction motivates the Object–Link–Subject response spaces developed in [CORI-012](CORI-012-Object-Link-and-Subject-Intervention.md).

### 3.8 Endogenous feedback

Collective behavior may change the environment that participants are attempting to understand. Purchases reduce inventory; price changes affect financing conditions; organizational decisions alter available capabilities. The reference response may consequently evolve with the observed response.

This family connects CORI to reflexivity and endogenous reference channels. It requires special care: a fixed historical reference can become inappropriate even when it was initially reasonable. See [CORI-020](CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md).

## 4. From individual decisions to collective trajectories

A minimal illustrative model separates private evidence, social influence, incentives, constraints, and environmental feedback.

For participant `i` at discrete time `t`:

```text
score_i(t) = f_i(private_evidence_i(t),
                 social_observation_i(t),
                 incentives_i(t),
                 environment(t))

action_i(t) = feasible_i(t) AND [score_i(t) >= threshold_i(t)]

Y(t) = aggregate(action_1(t), ..., action_n(t))

environment(t+1) = F(environment(t), Y(t), external_events(t))
```

This binary-action model is a teaching abstraction. Real systems may require continuous actions, multiple alternatives, delays, adaptive thresholds, network topology, and resource accounting. The functions are placeholders to be estimated or specified, not validated behavioral laws.

### 4.1 A small threshold experiment

Suppose five participants have thresholds `[0.20, 0.35, 0.50, 0.65, 0.80]`. Each inactive participant receives the same initial signal of `0.25` plus `0.75` times the fraction already active. Actions are irreversible within this toy episode; updates occur synchronously.

| Round | Active before update | Effective signal | Active after update |
|---|---:|---:|---:|
| 1 | 0/5 | 0.25 | 1/5 |
| 2 | 1/5 | 0.40 | 2/5 |
| 3 | 2/5 | 0.55 | 3/5 |
| 4 | 3/5 | 0.70 | 4/5 |
| 5 | 4/5 | 0.85 | 5/5 |

Without the reinforcement term, only the first participant acts. With reinforcement, all five eventually act. The example demonstrates a possible amplification mechanism under stipulated assumptions. It does not demonstrate that the final collective response is excessive: that requires a qualified reference and outcome assessment.

An initial MVP can vary the thresholds, reinforcement coefficient, reversibility, network structure, and external signal to examine which trajectory features remain stable and which are mechanism-sensitive.

## 5. Mechanism interaction and observational ambiguity

The eight families can interact in many ways. Information asymmetry can increase reliance on social observations. Incentive misalignment can encourage behavior that exhausts capacity. Structural constraints can turn a gradual adjustment into a rapid cascade. Endogenous feedback can then sustain the resulting trajectory.

A useful representation is a typed, directed hypothesis graph:

```text
External event
  -> information update
  -> threshold crossing
  -> collective action
  -> environmental change
  -> revised information and constraints
```

Each edge should carry a status such as `proposed`, `observationally_supported`, `causally_supported`, `contradicted`, or `unresolved`, together with evidence provenance and applicability conditions. A graph is not a causal model merely because its arrows are directed.

Different mechanisms may yield similar event sequences. Conversely, the same mechanism may produce different trajectories under different conditions. CORI therefore preserves competing hypotheses rather than forcing every episode into a single mechanism class.

## 6. Collective inertia: the persistence of response structures

An overreaction episode and collective inertia are related but distinct. Overreaction concerns a qualified departure from a reference. Inertia concerns persistence, resistance to change, or continuation of an established response structure.

Inertia can be generated by habits, coordination benefits, contracts, resource commitments, accumulated knowledge, or feedback. Much of it may be valuable or unavoidable in a particular setting. Whether most inertia is background inertia is an empirical question, dependent on the domain and subject.

CORI distinguishes:

- **Object inertia:** persistence of the collective structure itself.
- **Subject-conditioned impact:** the consequences of that persistence for a particular subject.
- **Actionability:** whether a qualified, feasible response exists within the subject's authority, resources, and time horizon.

A harmful inertia may be presently uncontrollable; a benign inertia may be actively supported. These dimensions must not be conflated. The detailed differentiation is developed in [CORI-009](CORI-009-Benign-Harmful-and-Actionable-Inertia.md).

## 7. Mechanism-incomplete comparative intelligence

A central CORI proposition is that complete mechanism identification is not a prerequisite for all useful intelligence.

A retailer may recognize recurring combinations of delayed deliveries, abnormal order acceleration, and inventory depletion. It may improve forecasting or diversify supply relationships without fully explaining the psychology of every customer.

Three levels of evidence should remain distinct:

| Intelligence task | Minimum relevant qualification |
|---|---|
| Recognition | Reproducible observable structure and reference definition |
| Anticipation | Out-of-sample predictive performance and uncertainty assessment |
| Intervention | Appropriate causal evidence, feasibility, authority, constraints, and outcome verification |

A method may qualify for one level but not another. A predictive association may support monitoring while being unsuitable for changing the underlying system.

This separation allows incremental intelligence growth while avoiding the false choice between complete causal knowledge and blind action. See [CORI-004](CORI-004-Mechanism-Incomplete-Comparative-Intelligence.md).

## 8. From mechanism hypotheses to differential archives

Mechanism hypotheses are useful perspectives for organizing experience, but they should not be the only archive keys. An episode with unresolved mechanisms can still be represented by observable event sequences, anchor-relative measures, residual geometry, duration, and subject exposure.

A proposed archive record contains:

```yaml
episode_id: illustrative-001
as_of_time: null
observed_events: [TRIGGER, ONSET, ACCELERATION, PEAK]
reference_channel_id: null
residual_encoding_id: null
mechanism_hypotheses:
  - family: MF-03
    status: proposed
    evidence_refs: []
  - family: MF-04
    status: proposed
    evidence_refs: []
subject_profile_id: null
response_method_refs: []
validation_status: illustrative
```

Null fields deliberately indicate missing information. They must not be interpreted as zero residual, absent harm, or verified evidence.

A multi-perspective differential archive may organize the same episode by temporal shape, triggering event, propagation structure, resource constraint, or subject impact. Euclidean localization can serve as a low-cost first stage, followed by finer structural qualification and optional Mountain-Echo discovery across independent archives.

Two-Ways CCC can help organize supporting and disqualifying evidence for candidate method inheritance. A similar trajectory is a retrieval opportunity, not an automatic authorization to reuse its historical response method.

## 9. A proposed processing skeleton

```text
INPUT: episode observations, as-of-time evidence, subject profile

1. Encode observable events and candidate reference channels.
2. Compute reference-dependent residuals and uncertainty.
3. Retrieve candidate mechanism hypotheses from multiple perspectives.
4. Record supporting, contradicting, and missing evidence.
5. Localize comparable historical episodes in differential archives.
6. Retrieve candidate response methods and their failure boundaries.
7. Qualify each method for recognition, anticipation, or intervention.
8. Execute only within applicable authority and constraints;
   otherwise observe, simulate, or abstain.
9. Verify outcomes and update evidence, hypotheses, and method versions.

OUTPUT: qualified hypotheses, response candidates, unresolved residuals,
        and evidence-bearing learning records.
```

The mechanism layer is modular. A domain-specific plugin may implement a threshold model, network diffusion model, economic model, or statistical predictor. The shared skeleton does not require every domain to use the same mechanism model. This is an interface proposal for the GERML research direction, not an implemented engine.

## 10. Cross-domain illustrations

| Domain | Possible mechanism combination | Subject-centric response research |
|---|---|---|
| Financial markets | Expectations, liquidity constraints, reflexivity | Exposure assessment, qualified risk adaptation |
| Supply chains | Incentives, information delays, capacity limits | Inventory and supplier-link adaptation |
| Organizations | Local incentives, trust, coordination inertia | Evidence review, interface and process redesign |
| Brain Unit societies | Shared evidence, repeated calls, method inheritance | Provenance tracking, independent challenge, qualified method revision |

The examples are research illustrations rather than empirical case studies. Cross-domain transfer requires explicit qualification of the relevant object, reference, causal assumptions, and response constraints.

## 11. External research foundations and comparative position

CORI draws on established research traditions rather than claiming that collective amplification or heterogeneous thresholds are new discoveries.

- Granovetter's threshold models describe how heterogeneous individual thresholds can generate collective outcomes.
- Bikhchandani, Hirshleifer, and Welch examine informational cascades and the consequences of observing others' actions.
- De Bondt and Thaler investigate stock-market overreaction empirically; their findings motivate further testing rather than a universal trading rule.
- Hong and Stein model underreaction, momentum, and overreaction through heterogeneous market participants.
- Sterman's work on system dynamics and behavioral decision-making provides a foundation for studying feedback and delayed responses.

The proposed CORI contribution is an integrated research architecture connecting mechanism hypotheses with reference-dependent measurement, differential archiving, subject-centric response qualification, and growing method intelligence. Its comparative advantage over existing combinations of case-based reasoning, adaptive control, causal inference, and continual learning remains to be tested.

## 12. Validation roadmap

The first experiments should use synthetic systems with known generating mechanisms before moving to historical or live observations.

| Experiment | Research question | Evaluation |
|---|---|---|
| E1: Threshold sweep | Can event encoding distinguish amplification regimes? | Event detection error, sensitivity to parameters |
| E2: Mechanism ambiguity | Can different generators produce similar trajectories? | Confusion matrix, hypothesis coverage, calibration |
| E3: Incomplete knowledge | Can observable features support useful anticipation without mechanism labels? | Held-out prediction error, calibration, cost |
| E4: Reference uncertainty | How sensitive are overreaction labels to plausible reference channels? | Classification stability, false positives |
| E5: Conditional inheritance | Does mechanism-aware qualification improve method transfer? | Transfer failure rate, coverage, net outcome |
| E6: Feedback intervention | Can response effects be distinguished from spontaneous recovery? | Controlled simulation or credible causal design |

Baselines should include simple threshold rules, time-series predictors, nearest-neighbor retrieval, and mechanism-aware models where appropriate. Compare performance under matched information and resource budgets. Use ablation to isolate the contribution of event encoding, mechanism hypotheses, and qualification gates.

Historical evaluation must preserve as-of-time evidence, prevent future information leakage, and include unsuccessful episodes. Report uncertainty and negative results. No experiment above has been completed as part of this paper.

## 13. Open residuals and research relay

The mechanism taxonomy is deliberately open. Important research directions include:

1. **Mechanism identifiability:** determine when observable trajectories can distinguish competing mechanism families and when ambiguity is irreducible.
2. **Minimal sufficient evidence:** discover the smallest evidence structures that qualify a useful local method without requiring a complete causal model.
3. **Mechanism interaction learning:** learn conditional combinations and transitions among mechanism families rather than only static labels.
4. **Threshold evolution:** investigate the relationship between repeated MTE-qualified selections and the formation, persistence, and dissolution of collective inertia.
5. **Endogenous reference evolution:** construct reference channels that adapt to genuine environmental changes without absorbing every abnormal response into the reference.
6. **Actionability growth:** investigate how new resources, methods, and cooperative links transform previously uncontrollable harmful inertia into qualified response opportunities.
7. **Collective mechanism discovery:** enable independent Brain Units to contribute competing explanations, exchange evidence, and retain unresolved disagreement.

These directions are suitable for independent research relay. Contributors need not adopt every CORI hypothesis to evaluate or improve a particular module.

## 14. Conclusion

Collective overreaction may arise from the interaction of individual cognition, heterogeneous thresholds, social influence, incentives, structural constraints, and environmental feedback. It cannot reliably be reduced to the irrationality of a crowd or the superior judgment of a minority.

CORI proposes to organize these mechanisms as open, evidence-bearing research perspectives. Its practical starting point is not complete explanation, but the disciplined localization of useful observable structures and the qualification of response methods.

The long-term objective is to grow intelligence that can recognize collective movement, respect necessary inertia, identify subject-relevant harmful residuals, and improve response capabilities without confusing prediction with causal control.

## References

1. Granovetter, M. (1978). Threshold Models of Collective Behavior. *American Journal of Sociology*, 83(6), 1420–1443. https://doi.org/10.1086/226707
2. Bikhchandani, S., Hirshleifer, D., & Welch, I. (1992). A Theory of Fads, Fashion, Custom, and Cultural Change as Informational Cascades. *Journal of Political Economy*, 100(5), 992–1026. https://doi.org/10.1086/261849
3. De Bondt, W. F. M., & Thaler, R. (1985). Does the Stock Market Overreact? *Journal of Finance*, 40(3), 793–805. https://doi.org/10.1111/j.1540-6261.1985.tb05004.x
4. Hong, H., & Stein, J. C. (1999). A Unified Theory of Underreaction, Momentum Trading, and Overreaction in Asset Markets. *Journal of Finance*, 54(6), 2143–2184. https://www.nber.org/papers/w6324 (working-paper version).
5. Sterman, J. D. (2000). *Business Dynamics: Systems Thinking and Modeling for a Complex World*. McGraw-Hill.

## Internal research navigation

- Previous: [CORI-001 — Collective Overreaction and Response Intelligence](CORI-001-Collective-Overreaction-and-Response-Intelligence.md)
- Next: [CORI-003 — Collective Inertia and MTE Selection](CORI-003-Collective-Inertia-and-MTE-Selection.md)
- Related specification: [SPEC-001 — Collective Response Episode](../specs/SPEC-001-Collective-Response-Episode.md)
- Related example: [EX-001 — A Simple Story of Collective Overreaction](../examples/EX-001-A-Simple-Story-of-Collective-Overreaction.md)
- Research foundations: [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) · [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

---

*Terminology: MTE = Minimal Threshold Evolution; MET = Method Evolution and Transfer. These are distinct SI research concepts. Forward references follow the planned CORI v0.1.0 repository structure and become active as the corresponding assets are added.*
