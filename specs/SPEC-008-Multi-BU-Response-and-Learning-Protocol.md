# SPEC-008 — Multi-BU Response and Learning Protocol

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0  
**Date:** 2026-12-22  
**Status:** Proposed engineering specification; reference example tested, distributed implementation pending.

![Financial Brain Unit Society](../figures/Fig-015-Financial-Brain-Unit-Society.png)

## 1. Purpose and scope

A market disturbance may be interpreted as a temporary valuation discrepancy, a reflexive feedback loop, a macroeconomic transition, a statistical anomaly, or a portfolio exposure problem. Each interpretation can be useful without being universally superior. A supply-chain disturbance presents an analogous problem: procurement, logistics, production, and risk specialists observe different parts of the same episode.

CORI proposes that these professional intelligence responsibilities can be carried by autonomous Brain Units (BUs). This specification defines how they discover one another, exchange qualified observations, negotiate cooperation, propose responses, verify outcomes, and learn collectively. It does not require a shared internal model, common differential tree, fixed number of BUs, or centralized decision maker.

The protocol builds on BUSI (Brain Unit Society Intelligence), DSMEI (Dual-System Mountain-Echo Intelligence), and the preceding seven CORI specifications. It is an application-level contract, not a network transport standard or a claim of demonstrated superiority.

## 2. Normative principles

MUST denotes a required property of a conforming implementation of this proposed specification; SHOULD denotes a recommended default; MAY denotes an optional extension.

- A BU MUST retain authority over its internal representation, methods, and disclosure policies.
- Shared episode identity MUST NOT imply shared perspective or equivalent measurements.
- The caller MUST own the qualification of its mapping into the responding BU's declared perspective; the responder MUST be able to reject an invalid mapping.
- Retrieval, inheritance qualification, cooperation commitment, and execution authorization MUST remain separate decisions.
- Unknown evidence MUST NOT be converted into positive evidence or silently treated as a negative observation.
- A cooperation protocol MUST preserve disagreement, provenance, and unresolved residuals.
- A subject's preservation constraints MUST NOT be overridden by a collective score.
- A BU MAY leave a collaboration, subject to explicit commitments and applicable obligations.

## 3. Intelligence responsibilities and local autonomy

| Responsibility | Typical contribution | Boundary |
|---|---|---|
| Event BU | Trigger and VIP event extraction | Does not establish causality from sequence alone |
| Reference BU | Qualified reference channels | Does not declare its reference universally rational |
| Residual BU | Directional and temporal residuals | Does not infer harm without a subject profile |
| Archive BU | Differential localization and candidate retrieval | Does not authorize inherited methods |
| Mechanism BU | Causal hypotheses and evidence challenges | Does not equate plausible mechanisms with proof |
| Method BU | Method proposals and conditional inheritance | Does not execute without authorization |
| Response BU | Subject-specific action plans | Does not override preservation constraints |
| Verification BU | Outcome and comparative-effect assessment | Does not silently reuse correlated evidence as independent |
| Coordination BU | Session routing, commitments and conflict reporting | Does not acquire universal epistemic authority |

These are roles, not mandatory physical units. One BU may implement several roles; several BUs may independently implement the same role. A financial society may instead organize around intrinsic value, reflexivity, macro-cycle, statistical residual, and portfolio exposure perspectives. These are illustrative professional responsibilities, not replicas of named investors or their proprietary systems.

## 4. Shared identity and independent perspectives

Each collaboration references an immutable episode revision from SPEC-001. A BU can maintain its own local episode identifier, reference channel, VIP vocabulary, granularity, archive node, and method registry. The shared identifier provides a join key, not semantic equivalence.

A perspective descriptor MUST declare its object type, measure, units, temporal horizon, granularity, reference semantics, evidence cutoff, version, and supported operations. Mapping records MUST identify the source and target descriptors, mapping version, known losses, uncertainty, and validity conditions. A changed descriptor invalidates dependent mappings unless compatibility is explicitly established.

A missing mapping is a research residual. It is not permission to coerce heterogeneous quantities into a common vector.

## 5. Progressive Digital Handshaking

The protocol follows the BUSI progression from greeting to deeper discussion, negotiated cooperation, and structural commitment.

| Stage | Exchange | Result |
|---|---|---|
| H0 Discovery | Identity, endpoint, public capability summary | Candidate partner |
| H1 Capability | Supported schemas, perspectives, operations, constraints | Capability compatibility |
| H2 Semantic | Local perspective mapping, units, test examples | Qualified or deferred mapping |
| H3 Task | Episode revision, question, cutoff, resource budget | Accepted or rejected task |
| H4 Commitment | Deliverables, obligations, expiry, withdrawal conditions | Explicit cooperation contract |

Simple read-only queries MAY stop at H3. An execution-bearing cooperation MUST reach H4 and separately satisfy SPEC-007 authorization. Handshaking MUST NOT disclose private archives or methods by default. Authentication, authorization, and transport encryption are deployment responsibilities; an identity string alone is not proof of identity.

## 6. Message envelope and contracts

The following JSON illustrates a synthetic session. IDs and timestamps are examples, not live endpoints or market records.

```json
{
  "protocol_version": "0.1.0",
  "session_id": "CORI-SESSION-001",
  "message_id": "MSG-003",
  "in_reply_to": "MSG-002",
  "message_type": "CALL",
  "sender_bu": "BU-EXPOSURE",
  "recipient_bu": "BU-STATISTICAL",
  "episode_ref": {"id": "EP-DEMO-001", "revision": 1},
  "issued_at": "2026-12-22T10:00:00Z",
  "evidence_cutoff": "2026-12-22T09:55:00Z",
  "expires_at": "2026-12-22T10:05:00Z",
  "perspective_mapping_ref": "MAP-001@1",
  "contract_ref": "CONTRACT-001@1",
  "payload": {
    "question": "Locate comparable residual trajectories",
    "operation": "LOCALIZE",
    "max_candidates": 5,
    "subject_profile_ref": "SUBJECT-DEMO@1",
    "required_evidence": ["provenance", "as_of_time", "failure_boundaries"]
  }
}
```

The envelope MUST be validated before the payload is processed. Message identifiers MUST be unique within a sender namespace. Retries MUST preserve the original identifier and payload digest; conflicting reuse MUST be rejected. Replies MUST reference the original call. Evidence available after the cutoff MUST NOT enter a historical as-of-time query. Late replies MAY be retained for a later revision, but MUST NOT silently change a closed decision.

| Message type | Purpose |
|---|---|
| HELLO / PROFILE | Discover capabilities and disclosure boundaries |
| MAP_PROPOSAL / MAP_RESULT | Negotiate semantic compatibility |
| CALL / ECHO | Request and return qualified intelligence |
| RECALL / CHALLENGE | Refine a question or challenge an evidence claim |
| PROPOSAL / QUALIFICATION | Exchange methods and inheritance dispositions |
| COMMIT / DECLINE / WITHDRAW | Establish or terminate explicit obligations |
| OUTCOME / VERIFY | Exchange execution observations and independent assessments |
| LEARNING_PATCH | Propose a versioned improvement, not an automatic update |
| ERROR | Report a typed failure and possible recovery |

## 7. Bidirectional Mountain-Echo

Calling–Echoing–Grouping–Recalling is a progressive discovery mechanism. A caller first selects relevant BUs using capability profiles and low-cost local qualification. It translates the question into each target perspective, subject to mapping validation. Each responder localizes relevant intelligence in its own structures and returns a bounded echo.

An echo SHOULD contain candidate references, evidence provenance, local comparison semantics, uncertainty, exclusions, and unresolved questions. Grouping organizes compatible echoes and preserves incompatible ones as separate branches. Recalling asks narrower questions where the expected information gain justifies the cost.

The responding BU may become a caller, initiating a reverse query to clarify the subject's constraints or the original perspective. This is bidirectional Mountain-Echo, not merely an acknowledgement message. Recursion MUST have a depth limit, deadline, and resource budget. Duplicate calls and cycles SHOULD be detected using session ancestry and query fingerprints.

## 8. Pairwise alignment and Unaligned AND

Pairwise alignment establishes compatibility for a specific operation, not a universal equivalence relation. If A aligns with B and B aligns with C, A and C are not automatically aligned. Each edge carries its own qualification and uncertainty.

For heterogeneous conditions, Unaligned AND retains the original semantics of each condition. For example, a liquidity BU may require sufficient cash coverage, a statistical BU may require a stable residual pattern, and a risk BU may require a bounded loss. These conditions need not share units to form a conjunction.

For the MVP, each required condition has PASS, FAIL, or UNKNOWN status. Any FAIL blocks the proposed action; otherwise any UNKNOWN defers it; only all PASS qualifies it for separate authorization. This conservative three-valued gate is a minimal implementation interface, not the full SI Unaligned AND algorithm. Soft preferences MAY be represented by a qualified Scoring Tree with Uncertainty after hard gates are satisfied. Correlated evidence MUST be identified rather than counted as independent votes.

## 9. Method inheritance and cooperation

A method proposal MUST reference the method contract defined in SPEC-006, including version, evidence, applicability conditions, failure boundaries, and lineage. The receiving BU independently returns FULL, PARTIAL, CONDITIONAL, DEFER, or REJECT. A PARTIAL result MUST identify independently qualified components. A CONDITIONAL result MUST identify unresolved conditions and their verification procedure.

A cooperation contract SHOULD specify participants, subject, scope, deliverables, resource limits, evidence rights, deadlines, withdrawal rules, and dispute handling. A composite method requires its own qualification: individually qualified components may interfere with one another. No COMMIT message constitutes execution authorization by itself.

MTE (Minimal Threshold Evolution) concerns local entry, viability, and selection opportunities. MET (Method Evolution and Transfer) concerns method generation, execution, verification, adaptation, and transfer. Their interaction may support a growing method ecology, but local survival does not prove global optimality or even reliable causal effectiveness.

## 10. Response and verification lifecycle

A proposed session lifecycle is:

```text
DISCOVER → HANDSHAKE → MAP → CALL → ECHO → GROUP/RECALL
→ PROPOSE → QUALIFY → COMMIT → AUTHORIZE → EXECUTE
→ VERIFY → LEARN → CLOSE
```

Read-only sessions may close after grouping. Any stage may defer, decline, expire, or terminate safely. Authorization MUST be scoped to the subject, action, method revision, and time window. If a relevant constraint, evidence revision, or intervention window changes, qualification and authorization MUST be reconsidered. Execution MUST produce an auditable outcome record.

Verification follows SPEC-007: execution residual, prediction residual, comparative-effect residual, and qualification residual are recorded separately. Observed improvement is not sufficient evidence of causal contribution. Independent verification SHOULD be used when the cost and risk justify it; independence concerns evidence and incentives, not merely distinct BU identifiers.

## 11. Synthetic collaboration example

A manufacturing subject faces a shortage rumor. Its objective is to preserve production continuity while limiting additional cost. Three candidate methods are considered: change supplier, modify delivery links, or increase internal inventory. The example uses fictional loss units over a common horizon; lower is better.

| Candidate | Modeled loss interval | Supply feasibility | Preservation gate |
|---|---:|---|---|
| No action (baseline) | 90–110 | PASS | UNKNOWN |
| Object: supplier change | 60–125 | UNKNOWN | FAIL |
| Link: split deliveries | 72–85 | PASS | PASS |
| Subject: inventory buffer | 65–105 | PASS | UNKNOWN |

The subject's maximum modeled loss is 100. The link method has a conservative modeled improvement of 90 − 85 = 5 units against the baseline interval. This is a bound under the illustrative interval assumptions, not a calibrated confidence interval or a causal estimate. The method qualifies for further authorization; it is not automatically executed. The baseline itself is not guaranteed safe. Unknown alternatives remain available for further investigation.

The following Python reference kernel demonstrates hard-gate aggregation and conservative interval comparison. It does not implement networking, differential trees, or causal inference.

```python
from math import isfinite


def gate(statuses):
    statuses = tuple(statuses)
    if not statuses or any(s not in {"PASS", "FAIL", "UNKNOWN"}
                           for s in statuses):
        raise ValueError("invalid or empty gate set")
    if "FAIL" in statuses:
        return "FAIL"
    return "UNKNOWN" if "UNKNOWN" in statuses else "PASS"


def assess(baseline, candidate, max_loss, feasibility, preservation):
    for lo, hi in (baseline, candidate):
        if not all(map(isfinite, (lo, hi))) or lo > hi:
            raise ValueError("invalid loss interval")
    if not isfinite(max_loss):
        raise ValueError("invalid loss limit")
    bound = baseline[0] - candidate[1]
    loss_gate = "PASS" if candidate[1] <= max_loss else "FAIL"
    advantage_gate = "PASS" if bound > 0 else "UNKNOWN"
    result = gate([feasibility, preservation, loss_gate, advantage_gate])
    return {"qualification": result, "lower_improvement": bound,
            "authorized": False}


assert gate(["PASS", "UNKNOWN"]) == "UNKNOWN"
assert gate(["UNKNOWN", "FAIL"]) == "FAIL"
assert gate(["PASS", "PASS"]) == "PASS"
assert assess((90, 110), (72, 85), 100, "PASS", "PASS") == {
    "qualification": "PASS", "lower_improvement": 5, "authorized": False}
assert assess((90, 110), (60, 125), 100, "UNKNOWN", "FAIL")["qualification"] == "FAIL"
assert assess((90, 110), (80, 95), 100, "PASS", "PASS")["qualification"] == "UNKNOWN"
```

## 12. Collective learning and organizational growth

Collective learning differs from collecting more observations. A verified outcome may improve a local reference channel, event language, archive, qualification rule, response method, or collaboration protocol. Each change has a distinct owner and evidence requirement.

A LEARNING_PATCH MUST include the target object and base revision, proposed change, supporting evidence, negative evidence, validation plan, affected contracts, and rollback conditions. Recipients independently accept, reject, or defer the patch. Acceptance by one BU MUST NOT overwrite another BU's method library. FIMER records SHOULD preserve evidence identity, lineage, local applicability, and failed trials.

The organization itself may learn: which partners are useful for particular queries, which mappings are unreliable, which cooperation patterns waste resources, and which commitments produce robust outcomes. Beneficial organizational inertia includes stable interfaces and earned trust. Harmful inertia may include stale mappings, exclusion of dissent, duplicated evidence, and dependence on a single coordinator. CORI's subject-centric differentiation and AHIL can be applied recursively to the BU society itself.

## 13. Proposed service interfaces

| Operation | Input | Output |
|---|---|---|
| discover | Capability query, disclosure scope | Candidate profiles |
| handshake | Profiles, mapping proposal, task | Qualified mapping and session state |
| call | Envelope, query, budget | Echo or typed error |
| qualify | Method reference, subject, evidence | Inheritance disposition and residuals |
| commit | Qualified proposal, obligations | Versioned cooperation contract |
| verify | Execution and outcome references | Verification record |
| propose_learning | Verified residual, patch | Local acceptance disposition |

Implementations SHOULD distinguish INVALID_SCHEMA, MAPPING_UNQUALIFIED, EVIDENCE_AFTER_CUTOFF, ACCESS_DENIED, BUDGET_EXHAUSTED, EXPIRED, CONFLICT, and UNAVAILABLE. Unavailability is not evidence of absence. Recovery may include a revised query, alternative partner, reduced scope, or explicit deferral. No error recovery may bypass subject constraints or authorization.

## 14. MVP acceptance tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Two independent perspectives share episode ID | Local representations remain distinct |
| T02 | Incompatible units | Mapping rejected or deferred |
| T03 | Mapping revision changes | Dependent qualification invalidated |
| T04 | Evidence after cutoff | Excluded from historical query |
| T05 | Duplicate message | Idempotent processing |
| T06 | Same ID, changed payload | Conflict reported |
| T07 | Late echo | No silent update to closed decision |
| T08 | Recursive calling cycle | Budget or cycle guard terminates it |
| T09 | Required condition unknown | Qualification deferred |
| T10 | Hard preservation failure | Action blocked |
| T11 | All gates pass, no authorization | No execution |
| T12 | Individually qualified methods conflict | Composite requalification required |
| T13 | Shared evidence from two BUs | Provenance retained; no false independence |
| T14 | Partner withdraws | Contract rules applied; unresolved obligations recorded |
| T15 | Learning patch rejected | Local method version unchanged |
| T16 | Observed improvement without causal evidence | Causal claim remains unverified |

These are proposed acceptance criteria, not completed distributed-system tests. The initial MVP SHOULD use three local simulated BUs, immutable JSON records, deterministic routing, and explicit human authorization. Later experiments can compare a single BU, centralized aggregation, and autonomous multi-BU collaboration under equal evidence and resource budgets. Measure localization recall, qualification error, communication cost, decision latency, constraint violations, and verified learning gains separately.

## 15. Open research and engineering relay

| ID | Priority | Research question |
|---|---|---|
| R01 | P0 | Can caller-side mapping be learned and validated economically across non-isomorphic differential trees? |
| R02 | P0 | Which calling and recalling policies improve recall under bounded communication cost? |
| R03 | P0 | How can Two-Ways CCC and Unaligned AND preserve meaningful exclusions across heterogeneous BUs? |
| R04 | P0 | How can composite methods be qualified under interaction and uncertainty? |
| R05 | P0 | How can causal verification and evidence dependence be represented without a central epistemic authority? |
| R06 | P1 | Can partner selection and cooperation methods grow through MTE and MET without premature lock-in? |
| R07 | P1 | How can organizational inertia be differentiated and harmful actionable parts localized? |
| R08 | P1 | Which protocol primitives transfer across finance, supply chains, and other GERML object plugins? |

The central hypothesis is that qualified heterogeneity can improve collective learning relative to uniform aggregation under identifiable conditions. It must be tested against communication overhead, correlated error, strategic behavior, and governance costs. A society of BUs is not automatically more intelligent than a single well-designed BU.

## 16. Related specifications and research

- [SPEC-001 — Collective Response Episode](SPEC-001-Collective-Response-Episode.md)
- [SPEC-002 — Reference Channel and Residual Encoding](SPEC-002-Reference-Channel-and-Residual-Encoding.md)
- [SPEC-003 — VIP Event and Anchor Representation](SPEC-003-VIP-Event-and-Anchor-Representation.md)
- [SPEC-004 — Subject Inertia and Harm Profile](SPEC-004-Subject-Inertia-and-Harm-Profile.md)
- [SPEC-005 — Differential Archive and Localization Interface](SPEC-005-Differential-Archive-and-Localization-Interface.md)
- [SPEC-006 — Response Method and Inheritance Contract](SPEC-006-Response-Method-and-Inheritance-Contract.md)
- [SPEC-007 — Intervention and Outcome Verification](SPEC-007-Intervention-and-Outcome-Verification.md)
- [CORI-022 — MTE Selection and Growing Method Ecology](../papers/CORI-022-MTE-Selection-and-Growing-Method-Ecology.md)
- [CORI-023 — From Financial Intelligence to Brain Unit Society](../papers/CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society.md)
- [CORI-024 — Comparative Advantages, Open Residuals and Research Relay](../papers/CORI-024-Comparative-Advantages-Open-Residuals-and-Research-Relay.md)
- [EX-009 — Financial Brain Unit Society Lab](../examples/EX-009-Financial-Brain-Unit-Society-Lab.md)
- [EXT-005 — Collective Inertia in Brain Unit Societies](../extensions/EXT-005-Collective-Inertia-in-Brain-Unit-Societies.md)

Links refer to the planned repository layout. Cross-repository BUSI, DSMEI, NCII, RIMTE-SI, and GERML interfaces remain subject to version alignment.

## 17. Closing principle

**Standardize the cooperation boundary, not the intelligence within it.**

A Brain Unit Society should grow through qualified calls, meaningful differences, accountable commitments, independently verified outcomes, and voluntary method inheritance. Its protocol should make cooperation easier without turning professional autonomy into compulsory consensus. The long-term research objective is not merely a society that produces responses, but a society that learns how to produce better responses together while preserving the evolutionary freedom of its members.
