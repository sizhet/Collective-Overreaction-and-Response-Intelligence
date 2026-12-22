# EXT-002 — Inertia–Harm Trajectory Channels

**Collective Overreaction and Response Intelligence (CORI)**  
Version: v0.1.0 | Date: 2026-12-22  
Status: Proposed research extension; synthetic executable illustration, not empirical validation.

## Abstract

Collective inertia is not itself a measure of subject harm. An identical persistent collective response may benefit one subject, leave another unaffected, and threaten the continuity of a third. Furthermore, harm may emerge after the original response has subsided. This extension introduces Inertia–Harm Trajectory Channels (IHTCs), a multi-perspective representation of the temporal relationship among collective inertia, subject–object links, subject exposure, harm, and recovery. It connects CORI with Trajectory Channel Intelligence (TCI), Residual and Directional Intelligence (RDI), Actionable Harmful Inertia Localization (AHIL), and growing response method intelligence. The central proposal is to archive not merely similar inertia curves, but qualified trajectories of interaction and their response opportunities.

**Keywords:** collective inertia, subject preservation, trajectory channel, delayed harm, differential archive, Two-Ways CCC, method learning, intervention window.

## 1. A simple story: the queue disappears, but the factory stops

A shortage announcement causes many buyers to place precautionary orders. Even after clarification, the order queue remains elevated. A factory dependent on one supplier receives fewer components than expected. Its buffer initially absorbs the disturbance, but production is interrupted several days later. By then the collective order queue has returned to normal.

A second factory has an independently qualified supplier and suffers little interruption. A third enterprise sells substitute components and benefits from the same episode. The collective inertia is shared; the interaction trajectories are not.

An intelligence system that watches only the order queue may declare recovery too early. A system that watches only the factory's loss may miss the upstream source and the opportunity for preventive action. An IHTC retains both trajectories and the evidence connecting them.

## 2. From static differentiation to trajectory intelligence

[CORI-009](../papers/CORI-009-Benign-Harmful-and-Actionable-Inertia.md) distinguishes beneficial, neutral, harmful and uncertain effects from actionability. This extension makes those classifications time-dependent.

Let O denote an object or collective system, S a subject, and L their interaction structure. At time t, define:

- I(t): an inertia descriptor, including persistence, direction and magnitude.
- X_S(t): subject state, including resources, buffers and functional capacity.
- L_OS(t): exposure, dependency, propagation delay and relevant link constraints.
- H_S(t): subject harm rate or a vector of adverse effects relative to an explicit subject baseline.
- A_S(t): the set of response methods qualified under currently available evidence and constraints.

The IHTC is a typed, time-indexed collection of these objects and their uncertainty, rather than a single scalar curve. Shared episode identity does not imply shared representation or a common metric.

A trajectory may pass from benign to harmful and then to uncertain recovery. A method may become qualified before harm appears, or lose qualification while harm is increasing. Neither classification is a permanent property of the collective object.

## 3. Residuals, persistence and propagation

For an observed collective response y(t) and a versioned reference interval [l(t), u(t)], define the signed response residual:

```
r(t) = y(t) - u(t), if y(t) > u(t)
       y(t) - l(t), if y(t) < l(t)
       0, otherwise
```

A residual is evidence of departure from a reference, not proof of irrationality or harm. Persistence after a qualifying event, such as a clarification, can serve as one operational inertia proxy. Other domains may require a state-transition model or evidence of resistance to changed conditions.

For a discrete time grid, a directional persistence measure is the sum of positive residuals multiplied by the interval duration after the clarification. Negative residuals should be retained separately rather than cancelled automatically. The reference version and the time at which clarification became available must be recorded.

One candidate propagation model is:

```
z_S(t) = sum over k=0..K of w_S(k,t) * I(t-k)
H_S(t) = max(0, z_S(t) - b_S(t))
```

Here z is an adverse load in subject-specific units, w is a nonnegative exposure kernel with appropriate unit conversion, and b is a buffer expressed in the same units. This is an illustrative model, not a universal law. Signed benefits, nonlinear thresholds, changing buffers, multiple interacting links and feedback require additional structure. A fitted kernel alone does not identify causation.

## 4. Channel geometry and cross-sections

A channel can contain a central trajectory, lower and upper scenario bounds, typed events, and validity conditions. Its cross-section at t exposes the current state of the object, link and subject. The bounds may represent scenarios, measurement error or statistical uncertainty; their meaning must be declared and must not be silently interchanged.

Useful geometric descriptors include onset delay, peak delay, persistence duration, cumulative harm, maximum harm rate, recovery duration, direction changes and buffer exhaustion. For harm rate measured in loss units per day, its time integral is cumulative loss in loss units. Stocks, rates and monetary values must not be added without a qualified conversion.

A multi-perspective channel may retain several time axes: event time, observation time, decision time and outcome time. Alignment must preserve these distinctions to prevent future information from entering historical decisions.

## 5. A synthetic delayed-harm experiment

Consider eight one-day intervals following a shortage announcement. The reference channel is [90,110]. A clarification is available at the beginning of day 3. For teaching purposes, the positive residual is used as an adverse-load driver. Subject A has a one-day propagation delay, exposure coefficient 0.5 loss units per index unit per day, and a constant buffer of 10 loss units per day. Subject B has coefficient 0.2 and buffer 12. These are stipulated parameters, not estimates.

| Day | Observed orders | Positive residual | A harm rate | B harm rate |
|---:|---:|---:|---:|---:|
| 0 | 100 | 0 | 0 | 0 |
| 1 | 130 | 20 | 0 | 0 |
| 2 | 160 | 50 | 0 | 0 |
| 3 | 150 | 40 | 15 | 0 |
| 4 | 140 | 30 | 10 | 0 |
| 5 | 120 | 10 | 5 | 0 |
| 6 | 105 | 0 | 0 | 0 |
| 7 | 100 | 0 | 0 | 0 |

Each row represents a left-held rate over [day, day+1). The post-clarification positive residual area is 80 index-days. A's cumulative harm is 30 loss units; B's is zero under this particular model. A's peak harm occurs one day after the collective residual peak. A longer delay or a depleted buffer could produce harm even after the observed residual returns to zero.

The zero harm of B is not evidence that the episode is universally benign. A third subject's benefit should be represented independently, not inferred from B's zero adverse load.

## 6. Event language and anchor-relative representation

Reuse CORI's VIP event vocabulary where semantics agree. Add candidate subject-link event types:

| Event | Qualification condition |
|---|---|
| EXPOSURE-CHANGE | A material change in a typed dependency or exposure |
| BUFFER-EXHAUSTION | A measured or modeled buffer crosses its declared threshold |
| HARM-ONSET | Harm exceeds a declared measurement threshold |
| HARM-ACCELERATION | Harm-rate change exceeds a declared threshold |
| ACTIONABILITY-OPEN | A previously unavailable method becomes qualified |
| ACTIONABILITY-CLOSE | A previously qualified method loses qualification |
| SUBJECT-RECOVERY | Subject function meets a declared recovery condition |

Keep separate anchors for the collective trigger, clarification, harm onset and decision time. Anchor-relative delays and magnitudes permit comparison across episodes without erasing the original chronology. Missing events are unknown unless absence is established; they must not be encoded as zero delay.

## 7. Multi-perspective differential archiving

An IHTC archive can contain five independent but linked differential structures:

| Perspective | Example node discriminators |
|---|---|
| Object inertia | direction, persistence, residual geometry |
| Interaction link | dependency type, exposure, propagation delay |
| Subject harm | buffer state, functional loss, cumulative harm |
| Actionability | evidence, resource constraints, time remaining |
| Response method | intervention type, qualification, verified outcome |

Use a stable episode identifier and separate perspective versions. A historical object-inertia neighbor is not necessarily a harm neighbor. A harm neighbor is not necessarily a method-inheritance neighbor.

A first MVP can use a quantized feature index, followed by Euclidean comparison of compatible normalized features. Boundary compensation from SISL may recover candidates in adjacent cells. The guarantee depends on the metric and coverage of the secondary index; it is not implied by using a differential tree.

## 8. Progressive localization and Two-Ways CCC

Adapt the MCPMA-2027 search skeleton:

1. Search compatible event sequences, including subject-link events and as-of-time restrictions.
2. Frame candidates by trigger-relative and harm-relative delays, exposure and geometry.
3. Compare corresponding trajectory cross-sections, uncertainty and subject constraints.
4. Independently qualify candidate response methods.

Positive CCC evidence may include comparable dependency structure, propagation delay and buffer regime. Reverse or exclusion evidence may include incompatible quality constraints, expired action windows, different causal mechanisms or unacceptable downside. Boolean combinations of CCC conditions are an open research direction; the MVP can use explicit typed predicates.

Do not force all perspectives into a single weighted distance. Pairwise alignment may support local comparison, while Unaligned AND combines independently meaningful predicates without claiming a common metric. Unknown predicates remain unresolved.

## 9. Object–Link–Subject response and intervention windows

An object response seeks to change the collective process itself. A link response changes the propagation path or exposure. A subject response changes buffers, schedules or internal capacity. Their combinations require independent qualification because effects may overlap or interfere.

In the synthetic experiment, an exposure reduction from 0.5 to 0.3 effective at day 3 reduces modeled cumulative harm from 30 to 7 loss units. If the same change becomes effective at day 5, modeled harm is 25. These are model-dependent counterfactuals, not observed treatment effects. Costs, downside and permission must be assessed separately.

The intervention window is method-specific: the time during which a response can still produce sufficient net benefit while respecting subject constraints. It is not simply the period during which the object residual is nonzero. A late intervention may remain useful for recovery even if it no longer prevents initial harm.

## 10. Executable reference kernel

The following standard-library Python example reproduces the synthetic experiment. It uses a fixed one-day lag and left-held daily rates. It intentionally omits estimation, causal identification and execution authorization.

```python
from math import isclose

orders = [100, 130, 160, 150, 140, 120, 105, 100]

def residual(y, lo=90, hi=110):
    if lo > hi:
        raise ValueError('invalid channel')
    return y-hi if y > hi else y-lo if y < lo else 0

r = [max(0, residual(y)) for y in orders]

def harm(exposure, buffer, delay=1, change_day=None, new_exposure=None):
    if delay < 0 or exposure < 0 or buffer < 0:
        raise ValueError('invalid propagation parameters')
    out = []
    for t in range(len(r)):
        e = new_exposure if change_day is not None and t >= change_day else exposure
        driver = r[t-delay] if t >= delay else 0
        out.append(max(0, e*driver-buffer))
    return out

a = harm(.5, 10)
b = harm(.2, 12)
early = harm(.5, 10, change_day=3, new_exposure=.3)
late = harm(.5, 10, change_day=5, new_exposure=.3)
assert r == [0,20,50,40,30,10,0,0]
assert sum(r[3:]) == 80
assert a == [0,0,0,15,10,5,0,0]
assert sum(a) == 30
assert sum(b) == 0
assert a.index(max(a))-r.index(max(r)) == 1
assert isclose(sum(early), 7)
assert isclose(sum(late), 25)
assert sum(early) < sum(late) < sum(a)
print('IHTC synthetic checks passed')
```

The early and late scenarios use the same exogenous driver. They do not establish that a real supplier intervention leaves collective behavior unchanged. A real evaluation must examine feedback, selection effects and counterfactual uncertainty.

## 11. Archive record and evidence contract

```json
{
  "episode_id": "SYN-IHTC-002",
  "subject_id": "factory-A",
  "perspective_version": "ihtc-demo-v1",
  "reference": {"lower": 90, "upper": 110, "unit": "order-index"},
  "clarification_day": 3,
  "decision_day": 3,
  "observation_cutoff_day": 3,
  "link_model": {"delay_days": 1, "exposure": 0.5, "buffer_rate": 10},
  "harm_unit": "loss-units/day",
  "outcome_available_day": 8,
  "retrospective_outcome": {"cumulative_harm": 30, "peak_day": 3},
  "counterfactual_scenarios": {"early_harm": 7, "late_harm": 25},
  "evidence_status": "synthetic-model-only",
  "execution_authorized": false
}
```

The retrospective outcome and counterfactual fields must be excluded from the decision-time retrieval view. The link model is stipulated; its parameters are not observationally validated. In production, each field needs provenance, availability time, uncertainty semantics and applicable schema version.

## 12. Growing trajectory and method intelligence

A prediction failure can reveal a missing propagation link, a wrong delay, an exhausted buffer or an inappropriate reference channel. A retrieval failure can reveal a deficient event vocabulary or differential boundary. A qualification failure can reveal an unavailable resource or missing evidence. An execution failure can reveal a timing or coordination defect.

Keep these residuals separate and assign them to the appropriate learning responsibility. MET (Method Evolution and Transfer) separates method generation, execution and verification. MTE (Minimal Threshold Evolution) describes local viability and selection pressures; passing a viability threshold is not proof of comparative superiority or permission to act.

A mother method may yield a child method with a shorter lead time, a smaller exposure change or a new evidence requirement. NCII-style conditional inheritance preserves qualified components while requiring independent verification of the revised method. Growing actionability is itself a learning objective, but should not be achieved by weakening safety or evidence gates.

## 13. Brain Unit cooperation and cross-domain transfer

An Object BU observes collective trajectories; a Link BU estimates dependency and propagation; a Subject BU maintains resource and harm profiles; a Method BU proposes qualified responses; a Verification BU evaluates outcomes. These are responsibilities, not a mandatory topology. Autonomous BUs may combine or specialize them.

Through DSMEI-style Calling–Echoing–Grouping and BUSI progressive handshaking, the caller maps local perspectives into a partner's declared interface. Each response retains provenance, units, uncertainty and validity conditions. Disagreement is preserved when alignment is incomplete.

GERML can reuse the event-residual archive and qualification skeleton across supply chains, financial exposure, service congestion and organizational coordination. The propagation model, subject baseline, constraints and response methods remain domain plugins. Transfer of a skeleton does not establish transferability of a particular response rule.

## 14. Testable hypotheses and open research relay

| ID | Priority | Proposed experiment |
|---|---|---|
| IHTC-H1 | P0 | Compare object-only retrieval with joint object-link-subject retrieval on held-out synthetic episodes; measure harm-neighbor recall and query cost. |
| IHTC-H2 | P0 | Vary lag and buffer uncertainty; measure onset and cumulative-harm prediction error against a no-lag baseline. |
| IHTC-H3 | P0 | Compare same-cell search, boundary compensation and exhaustive search; report recall and latency. |
| IHTC-H4 | P0 | Compare object-only, link-only and subject-only responses under identical simulated disturbances, including costs and downside. |
| IHTC-H5 | P1 | Test whether event-relative windows improve net benefit over fixed-time policies without violating preservation gates. |
| IHTC-H6 | P1 | Compare frozen and residual-driven method libraries on chronological held-out episodes, including failed revisions. |
| IHTC-H7 | P1 | Compare independent and cooperating BUs with matched information and compute budgets; measure benefit, disagreement and coordination cost. |

All hypotheses remain unvalidated. Real-world studies require as-of-time data, explicit counterfactual assumptions, appropriate causal designs, and independent authorization for interventions. Report negative results and uncertainty, not merely successful examples.

## 15. Research high-water mark and navigation

> The disappearance of collective inertia is not necessarily the disappearance of subject harm. Preserve the trajectory of their interaction, localize the actionable link, and learn methods that protect the subject across time.

This extension proposes a bridge from static subject-centric differentiation to temporal, multi-perspective response intelligence. Its next research step is to formalize method-specific intervention windows and the evolution of actionability.

- [CORI-011 — Actionable Harmful Inertia Localization](../papers/CORI-011-Actionable-Harmful-Inertia-Localization.md)
- [CORI-012 — Object, Link and Subject Intervention](../papers/CORI-012-Object-Link-and-Subject-Intervention.md)
- [SPEC-004 — Subject Inertia and Harm Profile](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md)
- [SPEC-007 — Intervention and Outcome Verification](../specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- [EX-008 — Supply Chain Inertia and Subject Preservation](../examples/EX-008-Supply-Chain-Inertia-and-Subject-Preservation.md)
- [EXT-001 — Endogenous Reference Channels](EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution.md)
- [EXT-003 — Intervention Windows and Actionability Evolution](EXT-003-Intervention-Windows-and-Actionability-Evolution.md)
- [Fig-009 — AHIL](../figures/Fig-009-Actionable-Harmful-Inertia-Localization.png)
- [Fig-010 — Object–Link–Subject Intervention](../figures/Fig-010-Object-Link-and-Subject-Intervention.png)

Relative links are planned repository paths and should be checked during release assembly.
