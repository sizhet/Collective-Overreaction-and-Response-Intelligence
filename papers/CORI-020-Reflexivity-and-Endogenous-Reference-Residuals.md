# CORI-020 — Reflexivity and Endogenous Reference Residuals

**Collective Overreaction and Response Intelligence (CORI)**  
Part V — Multi-Perspective Financial Intelligence and Growing Method Ecology  
Version: v0.1.0 | Research initiation: 2026-12-22  
Status: Research proposal and illustrative computational specification; empirical validation pending.

## Abstract

Collective responses do not always occur against an independently evolving reference. A response may change resource availability, financing conditions, expectations, institutional constraints, and consequently the conditions from which a rational reference response is constructed. This paper introduces Endogenous Reference Residuals as a proposed structural representation of that interaction. Inspired by the broad idea of reflexivity associated with George Soros, it extends CORI's dual response spaces into a coupled, time-dependent system. The central engineering distinction is between deviation from a reference, evolution of the reference, and the portion of reference evolution attributable to collective response. These quantities require different evidence and must not be conflated. The paper develops event-relative encoding, conditional causal attribution, multi-perspective differential archiving, subject-preserving response qualification, and a growing method-learning loop. A synthetic example demonstrates how a shrinking observed residual can conceal worsening underlying conditions. Open research directions connect CORI with RIMTE-SI, TCI, MCPMA-2027, NCII, MET, EFI, and BUSI.

## 1. A simple story: when the response changes the problem

Imagine a manufacturer hearing a rumor of a shortage. Buyers increase orders. Initially, the factory has enough productive capacity to satisfy ordinary demand, and the surge appears excessive relative to a reasonable reference channel.

However, repeated precautionary orders consume available inventory, lengthen delivery queues, and induce suppliers to demand advance payments. A shortage that was initially uncertain becomes a real operational constraint. A reference constructed after these changes may rationally allow a larger order volume or longer lead time than the original reference.

The observed response can therefore approach the updated reference even while the underlying situation deteriorates. The original gap has not necessarily been resolved by learning or recovery. Part of it may have been absorbed into the evolving reference.

This is the practical motivation for retaining reference history rather than measuring only the latest distance to a moving benchmark. The story is illustrative: it does not establish that any actual shortage was caused by precautionary orders.

## 2. Reflexivity as a structural research seed

Reflexivity, in the broad financial sense associated with Soros, concerns the interaction between participants' understanding and the situation in which they participate. Expectations influence actions; actions can influence the conditions that future expectations attempt to understand.

CORI adopts this idea as a research seed, not as a reconstruction of Soros's investment methods. The proposed computational structure is intended to make particular feedback pathways inspectable, comparable, and learnable.

Three responsibilities should remain distinct:

- **Cognitive response:** participants update beliefs or expectations.
- **Behavioral response:** participants act, abstain, or change their commitments.
- **Structural consequence:** actions change the state or constraints of the object, the links, or the subjects involved.

Feedback can amplify, dampen, delay, or reverse a response. Its presence does not establish instability, irrationality, or harm. A useful collective response may also improve the underlying conditions.

## 3. Coupled rational and observed response spaces

![Reflexivity and endogenous reference evolution](../figures/Fig-014-Reflexivity-and-Endogenous-Reference-Evolution.png)

Let `X_t` denote the object state, `B_t` the collective belief state, `A_t` collective actions, `Y_t` the observed response, and `Z_t` external disturbances. For a declared perspective `P`, a candidate dynamic model is:

```text
B_(t+1) = F_B(B_t, X_t, Y_t, information_t)
A_t     = F_A(B_t, X_t, constraints_t)
X_(t+1) = F_X(X_t, A_t, Z_t)
Y_t     = F_Y(X_t, A_t, measurement_t)
R_t^P   = F_R^P(X_t, evidence_t, reference_policy_t)
```

The reference `R_t^P` may be a channel `[L_t, U_t]`, not a unique rational point. All functions are placeholders for domain-specific models; the equations do not assert identification from observations alone.

RIMTE-SI's rational and selection spaces are extended here into time-dependent spaces. Pairwise alignment is required before comparing their quantities. A change in beliefs, an action, and a change in reference are not automatically measured in the same units.

A reference is a versioned judgment conditioned on evidence and assumptions. The physical state and the model used to represent it must remain distinguishable.

## 4. Three reference-related residual responsibilities

For a scalar response, define the signed channel residual:

```text
r(y, [L,U]) = y-U   if y > U
             y-L   if y < L
             0     otherwise
```

### 4.1 Observed response residual

`r_obs(t) = r(Y_t, R_t)` measures departure from the current qualified reference. It answers a descriptive question: how far outside the channel is the observed response?

### 4.2 Reference evolution residual

For aligned channel versions, `D_ref(t) = (L_t-L_0, U_t-U_0)` records the movement of the bounds relative to an anchor. Width and center changes can be recorded separately. This is a descriptive measure, not causal attribution.

### 4.3 Endogenous reference residual (ERR)

Define a declared comparison policy `pi0` for collective actions after the anchor. Let `R_t(pi0)` denote the estimated reference under that policy, with the reference construction rule and external scenario held comparable. Then:

```text
ERR_t = (L_t(actual)-L_t(pi0), U_t(actual)-U_t(pi0))
```

ERR is a candidate causal contrast. It is conditional on the policy, model, assumptions, and identification strategy. Without sufficient evidence, its status must be unknown or scenario-based rather than observed fact.

A frozen historical channel is not automatically a valid counterfactual. External disturbances, ordinary learning, and changes in measurement may also explain reference movement.

## 5. Reference movement and the disappearing residual

Consider an illustrative demand index with the following channels:

| Time | Observed demand | Current channel | Frozen anchor channel | Current residual | Anchor residual |
|---|---:|---|---|---:|---:|
| 0 | 100 | [95,105] | [95,105] | 0 | 0 |
| 1 | 145 | [95,105] | [95,105] | 40 | 40 |
| 2 | 150 | [110,130] | [95,105] | 20 | 45 |
| 3 | 148 | [130,150] | [95,105] | 0 | 43 |

At time 3, the current residual is zero, yet the anchor residual is 43. Neither statistic alone establishes harm. Together they show that the interpretation depends on reference evolution.

Suppose a hypothetical structural model estimates a comparison-policy channel of `[115,125]` at time 3. The ERR is then `(15,25)`. This contrast is synthetic and conditional, not an estimate from real evidence.

The center of the current channel has moved from 100 to 140. Under the hypothetical comparison policy it would have moved to 120. Thus 20 index units of center movement are attributed by the model to the policy contrast, while the remaining 20 are not attributed to that contrast. Channel clipping is nonlinear, so signed residual differences should not generally be treated as additive causal decompositions.

## 6. Reference evolution is not always endogenous

A practical archive should distinguish at least four candidate sources of reference movement:

| Source | Example | Required treatment |
|---|---|---|
| External state change | Weather reduces capacity | Record external evidence |
| Response-induced state change | Orders consume inventory | Qualify feedback pathway |
| Epistemic revision | New evidence corrects an estimate | Version reference model |
| Policy or measurement change | Different service target or units | Requalify alignment |

Multiple sources can interact. A decomposition may depend on ordering or modeling assumptions; unexplained portions should remain explicitly unresolved. A reference update must never silently overwrite the as-of-time reference used in an earlier decision.

This distinction extends the two directions of Residual Intelligence in CORI-005 and CORI-006: a residual may reveal inadequate collective response, inadequate reference intelligence, or a changing object. These are different learning opportunities.

## 7. Event and anchor-relative feedback encoding

CORI-007's VIP event language can be extended with candidate event types:

- REFERENCE-SHIFT-ONSET: a qualified change in reference bounds begins.
- FEEDBACK-CANDIDATE: evidence suggests a response-to-state pathway.
- FEEDBACK-AMPLIFICATION or FEEDBACK-DAMPENING: a model-qualified directional effect.
- REFERENCE-REVISION: a model or evidence update changes the reference.
- RE-ANCHOR: a new comparison anchor is adopted with explicit justification.
- FEEDBACK-BREAK: a previously qualified pathway no longer meets its conditions.

The event record must distinguish occurrence time, detection time, and evidence availability time. A feedback candidate is not a confirmed causal event. Adjacent-Delta Encoding records local changes; Triggering-Anchor Relative Encoding preserves cumulative movement. Multiple anchors may be useful when a second shock or policy change occurs.

TCI provides a research connection: observed response, reference bounds, exposure, and harm can be represented as related trajectory channels. Their alignment is local and qualified, rather than assumed globally.

## 8. Feedback stability and conditional amplification

A minimal local linearization illustrates why feedback strength matters. Suppose deviations in an action variable `a` and object state `x` satisfy:

```text
x_(t+1) = alpha*x_t + beta*a_t + z_t
a_t = gamma*x_t
x_(t+1) = (alpha + beta*gamma)*x_t + z_t
```

In this scalar, time-invariant, unconstrained approximation, local decay occurs when `abs(alpha + beta*gamma) < 1`. Amplification or oscillation may occur outside that region. This condition does not generalize directly to nonlinear, delayed, saturated, or multi-agent systems.

The parameters are not assumed known. Estimating them from correlated actions and states may be biased by simultaneous decisions and omitted disturbances. A useful research direction is to archive qualified local feedback regimes rather than claim a universal feedback coefficient.

MTE (Minimal Threshold Evolution) suggests a complementary hypothesis: repeated threshold-qualified actions can accumulate structural changes that alter later selection conditions. This is a proposed connection, not a proof that MTE causes reflexivity.

## 9. Multi-perspective differential archiving

A single episode can be archived in separate differential trees for response geometry, reference evolution, feedback mechanism, subject exposure, and method outcome. The common episode identity links the records without forcing their spaces to align.

An MVP can begin with Euclidean descriptors within each qualified perspective: peak residual, duration, anchor-relative bound displacement, channel width change, and lag between response and state events. Missing causal descriptors must remain missing, not zero.

Two-phase localization retrieves inexpensive candidates first and then checks event order, anchor correspondence, reference version, and evidence conditions. Mountain-Echo can call professional Brain Units for reference reconstruction or feedback evidence. SISL boundary compensation can be evaluated where hard partitions omit relevant neighboring episodes.

Two-Ways CCC supports positive inheritance evidence and negative exclusion evidence. Similar response geometry alone does not qualify inheritance of a feedback model or intervention method.

## 10. Subject preservation and response qualification

A moving reference may normalize conditions that are damaging to a particular subject. Subject-Preservation Intelligence therefore requires a separate harm profile, including resource capacity, continuity, obligations, and feasible future choices.

For a manufacturer, rising delivery times may become normal for the market but still threaten production. The subject may respond through the object (authorized capacity improvement), the link (alternative sourcing or contractual changes), or the subject itself (rescheduling or inventory policy).

The choice should compare feasible alternatives against a declared baseline using expected harm, cost, uncertainty, and preservation constraints. Causal qualification, authority, and effects on other parties remain independent gates. No action or delayed action may be appropriate. The framework does not justify manipulating collective expectations or transferring harm to others.

The intervention residual is a separate counterfactual contrast in subject harm, not the ERR itself. A method that reduces harm need not reduce the collective response residual.

## 11. Illustrative Python computation

The following dependency-free example computes descriptive residuals and a hypothetical ERR. It does not estimate causal effects.

```python
def residual(y, channel):
    lo, hi = channel
    if lo > hi:
        raise ValueError('invalid channel')
    return y - hi if y > hi else y - lo if y < lo else 0


def bound_delta(actual, comparison):
    if actual[0] > actual[1] or comparison[0] > comparison[1]:
        raise ValueError('invalid channel')
    return tuple(a - b for a, b in zip(actual, comparison))


anchor = (95, 105)
rows = [(100, (95, 105)), (145, (95, 105)),
        (150, (110, 130)), (148, (130, 150))]
current = [residual(y, c) for y, c in rows]
frozen = [residual(y, anchor) for y, c in rows]
scenario_err = bound_delta(rows[-1][1], (115, 125))
assert current == [0, 40, 20, 0]
assert frozen == [0, 40, 45, 43]
assert scenario_err == (15, 25)
assert residual(90, anchor) == -5
```

A production implementation needs time alignment, units, provenance, missing-data handling, uncertainty intervals, and independent causal validation.

## 12. Proposed reference evolution record

```yaml
episode_id: CORI-SYN-020
perspective: demand-index
anchor_id: trigger-0
as_of_step: 3
units: index-points
reference_model_version: demo-v1
anchor_channel: [95, 105]
current_channel: [130, 150]
observed_response: 148
observed_residual: 0
anchor_residual: 43
reference_bound_delta: [35, 45]
comparison_policy: illustrative-lower-order-surge
comparison_channel: [115, 125]
endogenous_reference_residual: [15, 25]
attribution_status: synthetic-scenario-only
causal_uncertainty: not-estimated
subject_harm: separately-required
provenance: constructed-teaching-example
validation_status: illustrative
```

The record is a proposed interface, not a finalized schema. An unavailable comparison channel should produce a null ERR with an explanation. Retrospective revisions should be appended with their availability times and linked to the original record.

## 13. Growing reference and response method intelligence

The GERML skeleton can support two coupled learning loops. The reference loop proposes and validates improved reference construction methods. The response loop proposes and validates subject-preserving actions. MET's Generation–Execution–Verification separation applies to both.

A candidate workflow is:

1. Freeze the evidence snapshot and qualify the perspective.
2. Construct or retrieve the current and anchor reference channels.
3. Compute descriptive residuals and reference movement.
4. Detect candidate feedback events and retrieve comparable episodes.
5. Request mechanism evidence through qualified cross-system calls.
6. Construct comparison scenarios; mark unidentified effects as unknown.
7. Localize actionable harmful inertia and qualify response alternatives.
8. Execute only authorized methods within preservation constraints.
9. Verify outcomes, reference revisions, and counterfactual assumptions separately.
10. Archive success, failure, and unresolved residuals; branch or retire methods conditionally.

Reference methods and response methods should have independent version histories. A response method must not receive credit merely because a reference was revised to fit its outcome. Independent verification and frozen baselines reduce this circularity.

## 14. Collective reflexivity in Brain Unit societies

A BUSI ecology may distribute reference construction, event detection, causal assessment, exposure analysis, response generation, and verification among independent Brain Units. DSMEI-style caller-side mapping and Digital Handshaking can qualify exchanges of evidence and methods.

The society itself may exhibit reflexivity: shared forecasts can influence shared decisions, which alter the conditions the forecasts describe. Agreement may be useful, but common data, shared models, or correlated incentives can produce apparent independent confirmation.

Preserving disagreement, recording evidence lineage, maintaining alternative reference models, and limiting unqualified feedback are therefore research responsibilities. Unaligned AND can combine mandatory conditions without pretending that every professional judgment shares one metric. Unknown critical conditions should defer authorization rather than be silently treated as satisfied.

## 15. Testable hypotheses and validation roadmap

| ID | Hypothesis | Proposed test |
|---|---|---|
| ERR-H01 | Joint reference-history and response descriptors detect moving-reference cases missed by current residual alone. | Synthetic regime benchmark; compare recall and false alarms. |
| ERR-H02 | Event-anchor descriptors improve retrieval of feedback episodes. | Compare against Euclidean raw curves and DTW under equal budgets. |
| ERR-H03 | Separating model revision from state evolution improves attribution reliability. | Controlled simulations with known external and endogenous changes. |
| ERR-H04 | Qualified feedback descriptors improve conditional method inheritance. | Chronological held-out episodes; measure unsafe or invalid transfers. |
| ERR-H05 | Subject-harm-aware response qualification avoids unnecessary intervention. | Compare no-action and feasible alternatives with cost and constraint metrics. |
| ERR-H06 | Independent reference and verification BUs reduce circular validation errors. | Ablate evidence independence and shared-model correlation. |

Start with synthetic data where causal pathways are known, then move to documented supply-chain or market episodes with point-in-time evidence. Compare static and adaptive reference models, state-space models, feedback simulations, and conventional causal estimation where identification is defensible. Report uncertainty, computational cost, false attribution, and failure cases. No hypothesis is established by the teaching example.

## 16. Open residuals and research relay

| Priority | Direction | Open question |
|---|---|---|
| P0 | Reference identifiability | When can response-induced change be separated from external change? |
| P0 | Dynamic channel qualification | How should uncertainty, model revision, and structural change be distinguished? |
| P0 | Feedback event language | Which VIP events are stable across domains and granularities? |
| P0 | Intervention verification | How can subject harm effects be identified without circular reference updates? |
| P1 | Multi-anchor TCI | How can interacting feedback trajectories be aligned efficiently? |
| P1 | GERML plugins | Which feedback methods transfer structurally, and which remain domain-specific? |
| P1 | MTE and EFI | How do accumulated feedback changes alter thresholds and future feasible choices? |
| P1 | BUSI governance | How can independent BUs detect and correct their own collective feedback failures? |

These directions are deliberately open. A complete mechanism model is not required for every descriptive or predictive task, but stronger causal claims and consequential interventions require stronger qualification. The objective is not to explain every collective response with reflexivity.

## 17. Conclusion

A collective response can change the conditions against which it is evaluated. CORI should therefore preserve the history of reference channels, distinguish descriptive movement from causal attribution, and independently evaluate subject harm and intervention effects.

**A disappearing response residual does not necessarily mean that the underlying problem has disappeared; the reference itself may have evolved.**

The proposed Endogenous Reference Residual makes this possibility an explicit research object. Its value will depend on qualified reference construction, defensible counterfactuals, local method inheritance, and independent outcome verification. The longer-term goal is growing intelligence about both collective response and the evolving structures in which that response occurs.

### Research navigation

- [CORI-005 — Rational and Observed Response Spaces](CORI-005-Rational-and-Observed-Response-Spaces.md)
- [CORI-006 — Reference Response Channels and Residuals](CORI-006-Reference-Response-Channels-and-Residuals.md)
- [CORI-007 — Event Sequence and Anchor Relative Encoding](CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md)
- [CORI-017 — Growing Response Methods and Outcome Verification](CORI-017-Growing-Response-Methods-and-Outcome-Verification.md)
- [CORI-019 — Perspective-Specific Comparative Advantages](CORI-019-Perspective-Specific-Comparative-Advantages.md)
- [CORI-021 — Financial Method and Evidence Registry](CORI-021-Financial-Method-and-Evidence-Registry.md)
- [EXT-001 — Endogenous Reference Channels and Reflexive Evolution](../extensions/EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution.md)
- [Research validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

The links refer to the planned CORI repository layout; their targets are not verified in this standalone file. Related-work orientation: George Soros, *Fallibility, Reflexivity, and the Human Uncertainty Principle* (2014); causal inference, dynamic systems, and adaptive control are relevant comparison areas. This paper does not claim a comprehensive literature review or verified novelty.
