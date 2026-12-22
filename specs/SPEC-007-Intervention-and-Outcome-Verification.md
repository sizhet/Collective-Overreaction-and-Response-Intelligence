# SPEC-007 — Intervention and Outcome Verification

**Collective Overreaction and Response Intelligence (CORI)**  
Version: v0.1.0 | Date: 2026-12-22 | Status: Proposed engineering specification

## 1. Purpose and scope

CORI separates the discovery of a response method from its qualification, authorization, execution, and verification. This specification defines the contracts connecting these responsibilities. It applies to financial, supply-chain, organizational and other collective-response episodes without assuming that their causal mechanisms or intervention methods are identical.

A response may consist of observation, adaptation, changing an exposure relationship, or changing an object directly. No action is also a legitimate candidate. A method that predicts a collective response accurately does not thereby qualify to change that response.

The initial MVP is an offline, scalar-loss evaluation laboratory. Live execution, causal identification, distributed authorization and domain-specific safety controls require additional implementations. The examples are synthetic, not empirical evidence of CORI's comparative advantage.

## 2. A simple motivating story

A manufacturer anticipates a shortage. A historical episode suggests increasing inventory, but the current manufacturer has a different cash reserve, supplier network and delivery schedule. Rather than trying to change the entire market, it may change a supplier relationship or reschedule its own production.

Suppose its disruption loss falls after changing suppliers. Did the change help? Perhaps the shortage would have ended anyway. Perhaps another supplier restored capacity. Perhaps the intervention reduced delivery loss while increasing financing risk. The observed improvement alone cannot answer these questions.

CORI therefore preserves the pre-action evidence, records the alternatives, verifies execution, measures outcomes, and distinguishes descriptive improvement from causal evidence. The resulting knowledge becomes a qualified input to subsequent method learning.

## 3. Normative vocabulary and responsibility boundaries

MUST denotes a required property of a conforming implementation; SHOULD denotes a recommended property with documented exceptions; MAY denotes an optional extension.

| Responsibility | Input | Output |
|---|---|---|
| Recognition | Episode and reference channel | Directional residual and uncertainty |
| Localization | Episode and subject profile | Candidate historical methods |
| Qualification | Method contract and current evidence | Inheritance disposition and qualification residual |
| Authorization | Qualified plan and subject constraints | Scoped execution permission or denial |
| Execution | Authorized plan | Actual action trace |
| Verification | Frozen evaluation plan and outcome evidence | Outcome report and evidence status |
| Learning | Verified report and method lineage | Candidate method revision or failure boundary |

No component MUST interpret retrieval similarity, FULL inheritance, a favorable predicted score, or a successful execution receipt as permission to act. The authorization authority is domain-specific and independent of method retrieval.

Related contracts: [Episode](SPEC-001-Collective-Response-Episode.md), [Reference Channel](SPEC-002-Reference-Channel-and-Residual-Encoding.md), [Subject Profile](SPEC-004-Subject-Inertia-and-Harm-Profile.md), [Method Contract](SPEC-006-Response-Method-and-Inheritance-Contract.md).

## 4. Intervention classes and subject preservation

| Class | Target | Illustrative operation |
|---|---|---|
| OBSERVE | Evidence | Increase observation frequency |
| OBJECT | External object | Repair a controllable production bottleneck |
| LINK | Subject–object relationship | Change supplier or exposure allocation |
| SUBJECT | Subject's own configuration | Reschedule production |
| COMPOSITE | Qualified combination | Reschedule and change supplier |
| NO_ACTION | Existing policy | Continue current policy under observation |

A composite action MUST receive qualification as a whole; individually qualified components can interact adversely. Observation can itself alter a system and must be treated accordingly when material.

The preservation contract MUST identify protected resources, functions, rights, risk limits and minimum future feasible choices. Hard constraints cannot be traded away by a high aggregate score. Unknown hard constraints cause deferral, not implicit acceptance. Subject preservation is not a guarantee of zero loss and does not authorize shifting unacceptable harm to others.

An intervention window includes earliest start, latest permissible start, expiry, expected effect delay and observation horizon. Actionability is time-dependent: a previously qualified method can become infeasible before execution.

## 5. Intervention plan contract

Each plan MUST contain a unique identifier and immutable revision, episode and subject references, method version, target class, proposed action, qualification evidence, constraints, evaluation design and authorization scope. All timestamps use ISO 8601 with an explicit offset. Monetary quantities specify currency, horizon and whether action costs are included.

The following example is a proposed payload, not a complete JSON Schema. References identify illustrative records.

```json
{
  "schema_version": "0.1.0",
  "plan_id": "PLAN-DEMO-001",
  "revision": 1,
  "episode_ref": "EP-DEMO-001@1",
  "subject_ref": "SUB-DEMO-001@1",
  "method_ref": "METHOD-LINK-001@1",
  "target_class": "LINK",
  "action": {"operation": "switch_supplier", "scope": "one_order"},
  "decision_at": "2026-12-22T10:00:00Z",
  "evidence_snapshot_ref": "SNAP-DEMO-001@1",
  "reference_channel_ref": "REF-DEMO-001@1",
  "qualification": {"disposition": "FULL", "scope": "one_order", "report_ref": "QUAL-DEMO-001@1"},
  "window": {"earliest_start": "2026-12-22T10:00:00Z", "latest_start": "2026-12-22T12:00:00Z", "expiry": "2026-12-22T13:00:00Z"},
  "constraints": {"currency": "USD", "max_action_cost": 15, "hard_gates": {"capacity": true, "rights": true, "liquidity": true}},
  "evaluation_ref": "EVAL-DEMO-001@1",
  "authorization": {"status": "PENDING", "grant_ref": null},
  "rollback": {"strategy": "cancel_uncommitted_order", "irreversible_after": "supplier_acceptance"},
  "mode": "SIMULATION"
}
```

A simulation record MUST NOT be accepted by a live executor. The plan above is not authorized. Changing scope, method version, protected constraints or material evidence requires requalification and a new authorization decision.

## 6. Evaluation design and evidence snapshots

Before execution, freeze the primary outcome, comparator, units, horizon, cost accounting, missing-data policy, uncertainty procedure and decision thresholds. Record the reference channel version and the information available at decision time. Evidence availability time, not merely event occurrence time, determines admissibility for an as-of-time decision.

Possible comparators include no action, existing policy, alternative qualified methods and matched historical episodes. The comparator is not automatically safe or feasible. A historical comparison is not automatically a counterfactual.

Where feasible and appropriate, use randomized or credible quasi-experimental designs. Observational estimates require explicit identification assumptions, confounding analysis, interference assessment and sensitivity analysis. In collective systems, one subject's action may affect another subject's outcome, violating independent-unit assumptions. Such dependencies must be recorded rather than ignored.

A revised reference channel may be used in a separately labeled retrospective analysis. It MUST NOT silently replace the frozen reference used to evaluate the original decision.

## 7. Four outcome residuals

Let the actual action trace be A, the authorized plan P, the predicted outcome y_hat, and observed outcome y. The following residuals have distinct responsibilities.

| Residual | Meaning | Typical learning destination |
|---|---|---|
| Execution residual | Difference between A and P | Execution method or interface |
| Prediction residual | y minus y_hat in a declared metric | Forecast or reference model |
| Comparative-effect residual | Estimated comparative effect minus predicted comparative effect | Response method and causal model |
| Qualification residual | Newly discovered differences in prerequisites, constraints or failure boundaries | Inheritance contract |

The comparative-effect residual is unavailable when the effect is not identifiable or no defensible estimate exists. Missing evidence MUST NOT be encoded as zero. Execution residuals may be structured differences rather than scalar subtraction.

These four residuals complement, rather than replace, the inertia, subject-harm and intervention residuals in SPEC-004. The observed response residual defined in SPEC-002 remains a deviation from a reference channel, not proof of harm or causal effect.

## 8. Comparative advantage and uncertainty

For a fixed subject, horizon and perspective, define total loss L(a) as outcome loss plus action cost and other explicitly included costs, without double counting. For baseline b and candidate a, comparative advantage is

`V(a,b | q) = E[L(b) - L(a) | q]`.

Positive V favors the candidate under the declared loss model. Hard constraints remain independent. If dimensions cannot be converted into a common unit, retain a vector and use a qualified Scoring Tree with Uncertainty or explicit partial ordering. Do not sum incompatible units.

For a conservative interval illustration, if baseline total loss lies in [b_low,b_high] and candidate total loss in [a_low,a_high], the difference lies in [b_low-a_high,b_high-a_low] whenever both bounds hold jointly. Marginal confidence intervals do not automatically provide joint coverage. A statistical implementation MUST document the joint uncertainty procedure and its assumptions.

### Synthetic example

| Policy | Outcome loss range | Action cost | Total loss range | Advantage range vs baseline |
|---|---:|---:|---:|---:|
| Existing policy | 90–110 | 0 | 90–110 | comparator |
| Object response | 45–105 | 20 | 65–125 | -35 to 45 |
| Link response | 55–70 | 10 | 65–80 | 10 to 45 |
| Subject response | 70–95 | 5 | 75–100 | -10 to 35 |

Under an illustrative maximum action cost of 15 and minimum conservative advantage of 5, the object response fails the cost gate, the subject response remains uncertain, and the link response passes these two numerical gates. This does not establish causal superiority or authorize execution. The ranges are stipulated synthetic bounds, not confidence intervals.

## 9. Authorization and execution trace

An authorization grant MUST bind the plan revision, subject, allowed operations, resource limits, validity window, approving authority and revocation status. Execution MUST recheck material constraints and grant validity immediately before committing an action. Expired, revoked or mismatched grants fail closed. Retries MUST use an idempotency key or equivalent domain-specific duplicate prevention.

Record actual start and end times, operation results, deviations, costs, external acknowledgments, errors, and stop or rollback events. Partial execution is not equivalent to successful execution. Irreversible actions require explicit identification of the point of no return and an approved contingency plan. Rollback is not presumed possible.

Recommended lifecycle: DRAFT → QUALIFIED → AUTHORIZED → EXECUTING → OBSERVING → VERIFIED → LEARNING_REVIEW. Alternative terminal or holding states include DEFERRED, DENIED, EXPIRED, ABORTED and INCONCLUSIVE. VERIFIED means that a report was produced under the declared procedure; it does not mean that the method succeeded.

## 10. Outcome report contract

```json
{
  "report_id": "OUT-DEMO-001",
  "revision": 1,
  "plan_ref": "PLAN-DEMO-001@1",
  "evaluation_ref": "EVAL-DEMO-001@1",
  "execution_trace_ref": "SIM-TRACE-001@1",
  "mode": "SIMULATION",
  "evidence_kind": "SYNTHETIC",
  "outcome": {"loss": 62, "action_cost": 10, "total_loss": 72, "currency": "USD"},
  "residuals": {"execution": {"deviations": []}, "prediction": {"value": -1, "metric": "total_loss_USD"}, "comparative_effect": null, "qualification": {"new_conditions": []}},
  "causal_status": "NOT_IDENTIFIED",
  "preservation_status": "PASS_IN_SIMULATION",
  "evaluation_status": "COMPLETE",
  "learning_disposition": "CANDIDATE_REVIEW",
  "limitations": ["Synthetic outcome", "No observed counterfactual", "No live authorization"]
}
```

The prediction residual assumes a frozen predicted total loss of 73. The synthetic trace is not evidence that a real supplier change occurred. A report MUST distinguish missing, censored, invalid and not-applicable outcomes. Reports are immutable revisions; corrections retain provenance and supersession links.

## 11. Minimal executable qualification kernel

The following Python example implements only numerical and three-valued hard-gate checks. It deliberately does not authorize execution or estimate causal effects.

```python
from math import isfinite


def evaluate_candidate(baseline, outcome, cost, max_cost, min_gain, gates):
    numbers = (*baseline, *outcome, cost, max_cost, min_gain)
    if not all(isfinite(x) for x in numbers):
        raise ValueError("non-finite input")
    if baseline[0] > baseline[1] or outcome[0] > outcome[1]:
        raise ValueError("invalid interval")
    if cost < 0 or max_cost < 0:
        raise ValueError("invalid cost")
    if not gates or any(g is not True and g is not False and g is not None for g in gates):
        raise ValueError("invalid hard gates")
    low = baseline[0] - outcome[1] - cost
    high = baseline[1] - outcome[0] - cost
    if False in gates or cost > max_cost or high < min_gain:
        status = "REJECT"
    elif None in gates or low < min_gain:
        status = "DEFER"
    else:
        status = "NUMERICALLY_QUALIFIED"
    return {"status": status, "advantage": (low, high), "authorized": False}


b = (90, 110)
assert evaluate_candidate(b, (55, 70), 10, 15, 5, [True])["advantage"] == (10, 45)
assert evaluate_candidate(b, (55, 70), 10, 15, 5, [True])["status"] == "NUMERICALLY_QUALIFIED"
assert evaluate_candidate(b, (45, 105), 20, 15, 5, [True])["status"] == "REJECT"
assert evaluate_candidate(b, (70, 95), 5, 15, 5, [True])["status"] == "DEFER"
assert evaluate_candidate(b, (55, 70), 10, 15, 5, [None])["status"] == "DEFER"
assert evaluate_candidate(b, (55, 70), 10, 15, 5, [False])["status"] == "REJECT"
assert not evaluate_candidate(b, (55, 70), 10, 15, 5, [True])["authorized"]
```

Production implementations must validate named required gates against the preservation contract; the toy function cannot detect omitted gate names. It assumes fixed action cost and jointly valid bounds. It is not an intervention service.

## 12. Verification and learning workflow

1. Retrieve the episode and subject profile as of decision time.
2. Locate candidate methods and preserve negative qualification evidence through Two-Ways CCC.
3. Compare feasible alternatives, including no action, under the preservation contract.
4. Freeze the evaluation design and evidence snapshot.
5. Obtain independent authorization or defer.
6. Recheck the intervention window and constraints; execute within scope.
7. Record actual actions, external changes and outcome evidence.
8. Evaluate execution, prediction, comparative effect and qualification separately.
9. Route each residual to the responsible method, reference, execution or qualification unit.
10. Propose versioned revisions, validate on independent evidence, and retain or reject them.

A failed outcome may indicate a bad method, an unsuitable context, execution failure, an incorrect reference, or an inadequate evaluation design. The workflow MUST preserve these possibilities until evidence differentiates them. A successful outcome does not automatically promote a method.

MTE (Minimal Threshold Evolution) governs proposed local entry and retention opportunities; MET (Method Evolution and Transfer) governs method generation, execution, verification and transfer. Neither replaces evidence requirements. Revisions remain candidates until their declared qualification tests pass.

## 13. Proposed service interfaces

| Operation | Request | Response |
|---|---|---|
| prepare_plan | Episode, subject, method, comparator | Versioned plan |
| qualify_plan | Plan, current snapshot | Gate report and residuals |
| authorize_plan | Qualified plan, authority decision | Scoped grant or denial |
| execute_plan | Plan, grant, idempotency key | Execution trace |
| observe_outcome | Trace, observation window | Evidence records |
| verify_outcome | Frozen evaluation, trace, evidence | Versioned report |
| propose_revision | Report, method lineage | Candidate revision |

Suggested errors: INVALID_CONTRACT, UNKNOWN_HARD_GATE, STALE_EVIDENCE, WINDOW_EXPIRED, GRANT_MISMATCH, DUPLICATE_ACTION, INCOMPLETE_OUTCOME, CAUSAL_NOT_IDENTIFIED and VERSION_CONFLICT. Causal non-identification may be a report status rather than a transport error. Each error should identify the responsible contract and recovery path without exposing protected data.

## 14. Distributed Brain Unit cooperation

A subject BU owns its preservation requirements and delegated authority. A mechanism BU may propose causal explanations, an execution BU may perform scoped actions, and a verification BU may independently assess outcomes. These are responsibilities, not a mandatory fixed topology.

DSMEI-style Digital Handshaking exchanges schema, units, capabilities, evidence availability and permitted operations. Caller-Side Perspective Mapping must preserve semantic differences and report mapping uncertainty. Pairwise alignment and Unaligned AND allow independent constraints to remain independent. Shared evidence IDs prevent multiple echoes of the same observation from being counted as independent confirmation.

Cross-BU verification should record conflicts of interest and permit independent challenge. A consensus score cannot override a subject's hard constraint or authorization boundary. See [SPEC-008](SPEC-008-Multi-BU-Response-and-Learning-Protocol.md) (planned).

## 15. MVP acceptance criteria

| ID | Test | Expected behavior |
|---|---|---|
| AT-01 | Missing plan identity | Reject malformed contract |
| AT-02 | Evidence available after decision | Exclude from original decision snapshot |
| AT-03 | Unknown hard gate | Defer |
| AT-04 | Hard gate false despite high gain | Reject |
| AT-05 | Cost exceeds limit | Reject |
| AT-06 | Advantage interval crosses threshold | Defer numerical qualification |
| AT-07 | Qualified plan without grant | No live execution |
| AT-08 | Expired or revoked grant | No live execution |
| AT-09 | Duplicate execution request | No duplicate commitment |
| AT-10 | Simulation sent to live executor | Reject |
| AT-11 | Partial execution | Preserve deviations and incomplete status |
| AT-12 | Missing counterfactual evidence | No causal claim; effect residual unavailable |
| AT-13 | Reference revised after action | Preserve original evaluation version |
| AT-14 | Outcome unavailable | Record missingness, not zero |
| AT-15 | Method revision proposed | Preserve lineage; require independent validation |
| AT-16 | Composite methods conflict | Requalify composition; reject if hard gate fails |

These are proposed system acceptance tests. The executable example covers only a subset of numerical gate behavior. Full authorization, execution, persistence and causal evaluation services remain unimplemented.

## 16. Open research and engineering relay

| Direction | Priority | Research question |
|---|---|---|
| Intervention residual expression | P0 | Can structural residuals distinguish method effect from background inertia economically? |
| Dynamic counterfactuals | P0 | How can endogenous reference evolution be separated from intervention effects? |
| Subject preservation | P0 | How can hard constraints and uncertain multi-dimensional harm be verified without forced scalarization? |
| Link intervention | P0 | Under what conditions does changing exposure outperform changing the object? |
| Intervention windows | P0 | Can learned actionability windows improve response qualification without lookahead? |
| Method revision | P1 | Which outcome residuals justify local changes, branching or retirement? |
| Collective verification | P1 | Can independent BUs reduce correlated evidence and confirmation bias? |
| GERML transfer | P1 | Which evaluation interfaces transfer across domains without transferring unjustified causal assumptions? |

Experiments should compare against simple no-action and existing-policy baselines, report costs and failures, and use out-of-sample or prospective evaluation where feasible. Negative results are first-class relay assets.

## 17. Summary and related assets

The intervention contract connects subject-centered response intelligence to accountable method learning. Its purpose is not to maximize intervention frequency, but to discover when observation, adaptation, link modification or direct intervention has qualified comparative value while preserving the subject's evolutionary freedom.

**Qualify before acting. Authorize independently. Verify what happened. Distinguish observed improvement from causal contribution. Learn from the remaining residuals.**

Related research: [CORI-010](../papers/CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md), [CORI-012](../papers/CORI-012-Object-Link-and-Subject-Intervention.md), [CORI-017](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md), [CORI-020](../papers/CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md), [CORI-023](../papers/CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society.md).

Planned figures: [Fig-010 — Object, Link and Subject Intervention](../figures/Fig-010-Object-Link-and-Subject-Intervention.png), [Fig-012 — Growing Response Method Learning](../figures/Fig-012-Growing-Response-Method-Learning.png).

Planned validation assets: [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md), [Open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md), [EX-010](../examples/EX-010-End-to-End-Growing-Response-Intelligence.md).
