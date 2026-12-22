# EXT-001 — Endogenous Reference Channels and Reflexive Evolution

**Collective Overreaction and Response Intelligence (CORI)**  
Version: v0.1.0 | December 22, 2026  
Status: Proposed research extension; synthetic demonstration, empirical validation open.

## 1. Research motivation

A market price may fall far below a defensible valuation range. If the decline subsequently impairs refinancing, customer confidence or productive capacity, the valuation range itself may fall. What initially appeared to be a response residual can become a driver of changes in the underlying object.

This is not confined to financial markets. Excess orders can exhaust supply capacity, perceived shortages can induce actual shortages, and distrust can undermine the cooperation on which a community depends. Conversely, successful coordination can improve the conditions that originally justified caution.

CORI therefore needs to distinguish the response of a collective from the evolution of its reference structure, and from the causal contribution of the former to the latter. Reflexivity is a candidate mechanism, not an explanation to be presumed whenever two curves move together.

![Reflexivity and endogenous reference evolution](../figures/Fig-014-Reflexivity-and-Endogenous-Reference-Evolution.png)

## 2. From a fixed reference to an evolving reference

Let `y_t` denote an observed collective response and `B_t = [L_t, U_t]` a reference channel in the same units and perspective. Define the signed channel residual:

```text
r(y, B) = y - U    if y > U
          y - L    if y < L
          0        otherwise
```

The channel represents a qualified reference model, not an objective declaration of rationality. Its construction must identify the perspective, information cutoff, uncertainty, model version and intended decision horizon.

Three reference regimes are useful:

| Regime | Meaning | Example |
|---|---|---|
| Fixed | Reference held constant within a declared window | A short event-search window |
| Exogenously evolving | Reference changes with external evidence | A new independently observed input cost |
| Endogenously evolving | Collective response contributes to the reference-generating state | Price pressure impairs refinancing |

A real episode can contain all three. A reference update is not automatically endogenous; a changed analyst estimate may reflect model revision rather than a change in the object.

## 3. Three independent intelligence objects

### 3.1 Observed response residual

`R_obs(t) = r(y_t, B_t)` measures departure from the current qualified reference channel. It is useful for localization, but does not by itself prove overreaction, mispricing or causal influence.

### 3.2 Reference evolution

`D_ref(t) = (L_t - L_(t-1), U_t - U_(t-1))` records movement of both boundaries. Keeping both components preserves changes in width as well as location. A widening interval may reflect uncertainty rather than a directional shift in fundamentals.

### 3.3 Endogenous reference residual

Let `B_t^0` denote a counterfactual channel under a specified alternative collective-response path, holding the relevant external scenario fixed. Define:

```text
R_endo(t) = (L_t - L_t^0, U_t - U_t^0)
```

This is a model-dependent causal estimand, not an observable difference available directly from the archive. The alternative path, intervention semantics, assumptions, horizon and uncertainty must be recorded. Without defensible identification, its status is UNKNOWN or a scenario estimate, never a verified causal result.

The observed residual and endogenous reference residual answer different questions. They must not be added as independent losses. They can share causes and evidence.

## 4. A minimal reflexive structural model

```text
External drivers X_t ──> Object state S_t ──> Reference B_t
                             ^                    |
                             |                    v
                      Feedback link F_t <── Response Y_t
                             ^                    |
                             └── subject actions ─┘
```

A discrete-time implementation may use:

```text
S_(t+1) = f(S_t, X_t, Y_t, A_t, epsilon_t)
B_(t+1) = g(S_(t+1), I_(t+1), perspective, model_version)
Y_(t+1) = h(Y_t, B_t, information_t, incentives_t, eta_t)
```

`A_t` represents authorized actions, `I_t` the available evidence, and the noise terms unobserved influences. Feedback may be delayed, nonlinear, asymmetric or regime dependent. The ordering above is a proposed modeling convention; simultaneous systems require an explicit equilibrium or identification treatment.

A local linear feedback approximation can help characterize stability, but only under its assumptions. In a scalar, time-invariant, one-step model `z_(t+1) = a*z_t`, deviations decay for `abs(a) < 1`, persist in magnitude for `abs(a) = 1`, and amplify for `abs(a) > 1`. This is not a universal threshold for real collective systems. Multivariate systems, delays and changing regimes require separate analysis.

## 5. Bottom-up synthetic market experiment

Consider a company exposed to refinancing pressure. A price index falls after a credit warning. The original reference is [90, 110]. Independent external deterioration shifts a scenario reference to [86, 106] by day 2. A stipulated feedback mechanism produces an additional downward shift in the modeled actual reference.

| Day | Observed price | Evolving reference | No-feedback scenario reference | Observed residual | Endogenous scenario shift |
|---:|---:|---|---|---:|---|
| 0 | 100 | [90,110] | [90,110] | 0 | (0,0) |
| 1 | 75 | [90,110] | [90,110] | -15 | (0,0) |
| 2 | 70 | [78,98] | [86,106] | -8 | (-8,-8) |
| 3 | 76 | [72,92] | [86,106] | 0 | (-14,-14) |

On day 3 the observed residual has disappeared, yet the modeled reference has deteriorated. A detector that monitors only the current channel residual may declare recovery prematurely. Relative to the original channel, the price still has a residual of -14. Relative to the no-feedback scenario, it has a residual of -10. These are different comparisons, not additive quantities.

The scenario deliberately stipulates the feedback contribution. No historical investor, company or actual market episode is represented. The numbers do not establish that price declines cause refinancing impairment in any particular real case.

## 6. Reference uncertainty and competing explanations

A channel's width and uncertainty about its boundaries are distinct. For example, a reference [78,98] may itself have uncertain lower and upper bounds. A robust negative residual exists only when the observation is below every admissible lower boundary. If plausible channels disagree about whether an observation is outside, retain the ambiguity.

Candidate explanations for a moving channel include external shocks, endogenous feedback, revised measurement, changed perspective, changed horizon and estimation error. Several may coexist. Preserve their provenance and dependencies rather than forcing a single explanation.

Mechanism-Incomplete Comparative Intelligence (MICI) permits useful local recognition and subject adaptation before complete causal knowledge is available. It does not license causal intervention based on correlation alone.

## 7. Event language and trajectory channels

Extend the VIP event vocabulary with typed events:

| Event | Meaning |
|---|---|
| REFERENCE-SHIFT | Qualified change in channel boundaries |
| REFERENCE-WIDENING | Increase in channel width |
| FEEDBACK-SUSPECTED | Candidate causal link, not yet verified |
| FEEDBACK-QUALIFIED | Link supported under declared identification conditions |
| RE-ANCHOR | Explicit change of reference anchor or model version |
| FEEDBACK-INTERRUPTED | Observed or modeled interruption, with evidence status |

The original trigger anchor remains available after re-anchoring. Store adjacent deltas and anchor-relative deltas for response, reference and feedback trajectories separately. A re-anchor must not erase historical residuals.

A TCI-inspired trajectory channel can organize the coupled path `(response residual, reference displacement, subject harm, feedback evidence)`. These coordinates have different units and should not be treated as Euclidean dimensions without a qualified metric or explicit normalization.

## 8. Multi-perspective differential archiving

Use a shared episode identity and independent views:

- Response tree: event sequence, peak residual, duration and decay.
- Reference tree: displacement, width, direction and model revisions.
- Feedback tree: candidate links, delays, evidence and causal uncertainty.
- Subject tree: exposure, harm, resources and actionability.
- Method tree: qualification, outcomes, failure boundaries and lineage.

Apply MCPMA-style event sequence search, anchor framing and fine matching within qualified perspectives. SISL-inspired boundary compensation may recover relevant neighboring candidates. A match in one tree does not imply a match in another.

Use pairwise mappings only where their semantics are defensible. Preserve non-aligned constraints through Unaligned AND rather than forcing a universal numerical score. For example, a valuation similarity, a refinancing deadline and a legal permission predicate can jointly qualify a candidate without sharing a metric.

## 9. Two-Ways CCC and method inheritance

A positive qualification path may identify common event order, feedback topology, subject exposure and intervention window. A reverse or exclusion path should seek incompatible funding structures, different feedback delays, stale reference models, missing authority and unacceptable downside.

The MVP can implement explicit predicates with TRUE, FALSE and UNKNOWN. This is a limited proxy for the broader Two-Ways CCC research program. It is not a complete implementation.

Return FULL, PARTIAL, CONDITIONAL, DEFER or REJECT with a structured qualification residual. A partially inherited method must have independently qualified components; a conditional method requires an explicit verifiable condition. Unknown critical evidence generally requires deferral. Execution authorization is separate from every inheritance disposition.

## 10. Subject preservation and intervention intelligence

A subject may be harmed by the response itself, by the evolving reference-generating state, or by both. Distinguish object, link and subject interventions:

| Space | Illustrative candidate | Qualification question |
|---|---|---|
| Object | Restore productive capacity | Is the causal mechanism supported and action authorized? |
| Link | Diversify refinancing relationships | Can exposure be reduced without changing collective behavior? |
| Subject | Preserve liquidity and reschedule obligations | Can the subject remain viable through the feedback window? |

Compare each candidate against a specified no-action or existing-policy counterfactual over the same horizon. Use common loss units where defensible; otherwise retain a multi-criteria scoring tree with uncertainty. Include costs, downside, rights, reversibility and future action capacity. Avoid counting the same feedback harm twice.

The intervention that best reduces the observed residual need not best preserve the subject. The subject may rationally tolerate external inertia while altering its own exposure. An intervention can also generate new feedback, including harmful displacement of costs to others; such effects require explicit assessment.

## 11. Growing reference and method intelligence

Separate learning responsibilities:

1. Reference-model learning: improve calibration and boundary estimates.
2. Feedback-method learning: refine causal hypotheses, delays and identification designs.
3. Localization learning: recover relevant historical episodes and diagnose missed candidates.
4. Response-method learning: generate, qualify, execute and verify new methods.

MET (Method Evolution and Transfer) organizes generation, execution and verification. MTE (Minimal Threshold Evolution) describes a proposed local selection mechanism: methods may survive because they meet viability thresholds, not because they are globally optimal. A successful short-term response can create threshold debt or lock-in. Preserve competing reference models, rollback paths and alternative methods.

A mother method may be revised after a qualification residual exposes an unverified refinancing link. The child method might use a smaller reversible exposure adjustment rather than a direct object intervention. It must be independently qualified; lineage does not confer validity.

## 12. Minimal executable demonstration

The following standard-library Python example computes the three distinct residual objects and tests the disappearance of the observed residual despite reference deterioration.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Channel:
    lo: float
    hi: float

    def __post_init__(self):
        if self.lo > self.hi:
            raise ValueError("invalid channel")

def residual(y, b):
    return y - b.hi if y > b.hi else y - b.lo if y < b.lo else 0

def delta(a, b):
    return (a.lo - b.lo, a.hi - b.hi)

prices = [100, 75, 70, 76]
actual = [Channel(90,110), Channel(90,110),
          Channel(78,98), Channel(72,92)]
scenario = [Channel(90,110), Channel(90,110),
            Channel(86,106), Channel(86,106)]
obs = [residual(y,b) for y,b in zip(prices,actual)]
ref = [delta(actual[i],actual[i-1]) for i in range(1,4)]
endo = [delta(a,b) for a,b in zip(actual,scenario)]
assert obs == [0,-15,-8,0]
assert ref == [(0,0),(-12,-12),(-6,-6)]
assert endo == [(0,0),(0,0),(-8,-8),(-14,-14)]
assert residual(prices[-1], actual[0]) == -14
assert residual(prices[-1], scenario[-1]) == -10
assert residual(120, actual[0]) == 10
assert residual(90, actual[0]) == 0
assert residual(110, actual[0]) == 0
print(obs, ref, endo)
```

The code performs arithmetic, not causal identification. Its scenario inputs are stipulated. A production implementation must validate units, timestamps, missing data, channel versions and evidence availability.

## 13. Illustrative archive record

```json
{
  "episode_id": "SYN-REFLEX-001",
  "as_of_day": 3,
  "perspective": "synthetic-enterprise-value",
  "reference_model_version": "demo-v1",
  "original_anchor_day": 0,
  "observed_response": 76,
  "reference_channel": [72, 92],
  "observed_residual": 0,
  "reference_delta": [-6, -6],
  "counterfactual_channel": [86, 106],
  "endogenous_reference_residual": [-14, -14],
  "counterfactual_status": "stipulated-synthetic-scenario",
  "causal_validation_status": "not-validated",
  "execution_authorized": false
}
```

In a real archive, attach evidence identifiers, timestamps, mapping versions, uncertainty bounds, subject profiles and method lineage. Keep as-of-time snapshots immutable; later revisions must not leak into historical decisions.

## 14. Validation roadmap and open residuals

| Priority | Experiment | Baseline / criterion |
|---|---|---|
| P0 | Detect hidden reference deterioration | Fixed-channel and moving-channel-only detectors; false recovery rate |
| P0 | Separate external and feedback shifts | Known synthetic causal generator; estimation error and coverage |
| P0 | Test reference uncertainty | Point reference versus uncertain channel; calibration and abstention |
| P0 | Qualify response methods | Similarity-only retrieval versus independent gates; unsafe acceptance rate |
| P1 | Compare trajectory localization | Exhaustive search, Euclidean and DTW baselines; recall, latency, cost |
| P1 | Test feedback interruption | Paired simulations with identical disturbances; subject loss and external effects |
| P1 | Test collective method learning | Independent BUs versus cooperative BUs; held-out benefit net of communication cost |

Start with synthetic generators in which the true feedback link is known. Vary delays, confounding, feedback sign, channel width and missing observations. Then evaluate observational data using explicit causal assumptions, sensitivity analysis and time-respecting splits. Where feasible and ethical, use controlled or quasi-experimental designs. Report negative results and identification failures.

Open questions include how to distinguish genuine state evolution from model revision, how to construct qualified cross-perspective feedback mappings, how to preserve uncertainty through recursive method composition, and how to prevent a successful response from inducing harmful new collective inertia.

## 15. Research relay and high-water mark

This extension connects [CORI-020](../papers/CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md), [CORI-006](../papers/CORI-006-Reference-Response-Channels-and-Residuals.md), [CORI-012](../papers/CORI-012-Object-Link-and-Subject-Intervention.md), [SPEC-002](../specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md), [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md) and [EX-007](../examples/EX-007-Five-Perspectives-on-One-Market-Event.md). It provides a research bridge to RIMTE-SI, RDI, TCI, NCII, MCPMA-2027, GERML and BUSI. The next extension, [EXT-002](EXT-002-Inertia-Harm-Trajectory-Channels.md), develops the coupled inertia and subject-harm trajectory.

Conceptual background includes George Soros, *The Alchemy of Finance* (1987), for reflexivity; Judea Pearl, *Causality*, second edition (2009), for causal modeling; and John Sterman, *Business Dynamics* (2000), for feedback and system dynamics. These are background reading suggestions, not empirical validation of CORI.

**A disappearing response residual does not necessarily mean that the underlying object has recovered. Preserve the history of the reference, qualify the feedback link, and learn response methods that protect the subject under evolving conditions.**

The proposed contribution is a structural separation of response, reference evolution and endogenous reference residuals, together with their integration into differential archiving and growing method intelligence. Its empirical comparative advantages remain open to testing.
