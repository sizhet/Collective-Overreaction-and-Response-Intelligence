# CORI Core Concepts and Structural Algorithms Registry

**Repository:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 · **Date:** 2026-12-22  
**Status:** Proposed research registry; not a certification of implementation or empirical validity.

## 1. Purpose and registry conventions

This registry is a navigable inventory of intelligence assets rather than a second glossary or a replacement for the specifications. It separates semantic objects, computational responsibilities, method-learning assets, and evidence. Stable identifiers below are newly assigned registry identifiers; they are not claims of priority or external standardization. Preserve identifiers across revisions; retire rather than silently reuse them. Each entry points to its principal local research assets.

## 2. Core concept registry

| ID | Concept | Intelligence responsibility and boundary | Principal assets |
|---|---|---|---|
| CC-001 | Collective response episode | Versioned observation of a collective response with shared identity, time, scope and provenance. | [CORI-001](../papers/CORI-001-Collective-Overreaction-and-Response-Intelligence.md), [SPEC-001](../specs/SPEC-001-Collective-Response-Episode.md) |
| CC-002 | Collective overreaction | Candidate excess response relative to a qualified reference; not a moral or causal verdict. | [CORI-002](../papers/CORI-002-Mechanisms-of-Collective-Overreaction.md), [CORI-005](../papers/CORI-005-Rational-and-Observed-Response-Spaces.md) |
| CC-003 | Collective inertia | Persistence of response or organization under changing conditions; may preserve accumulated intelligence. | [CORI-003](../papers/CORI-003-Collective-Inertia-and-MTE-Selection.md), [CORI-009](../papers/CORI-009-Benign-Harmful-and-Actionable-Inertia.md) |
| CC-004 | Mechanism-Incomplete Comparative Intelligence (MICI) | Local comparative advantage may be investigated without complete mechanism knowledge; causal intervention remains separately qualified. | [CORI-004](../papers/CORI-004-Mechanism-Incomplete-Comparative-Intelligence.md) |
| CC-005 | Rational and observed response spaces | Separate reference construction from observation; neither is assumed infallible. | [CORI-005](../papers/CORI-005-Rational-and-Observed-Response-Spaces.md) |
| CC-006 | Reference Response Channel | Versioned lower and upper response boundaries with uncertainty, units and validity horizon. | [CORI-006](../papers/CORI-006-Reference-Response-Channels-and-Residuals.md), [SPEC-002](../specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md) |
| CC-007 | Directional response residual | Signed distance outside a qualified channel; zero inside is not proof of health. | [CORI-006](../papers/CORI-006-Reference-Response-Channels-and-Residuals.md), [SPEC-002](../specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md) |
| CC-008 | VIP event language | Open typed vocabulary for salient response events and their temporal relations. | [CORI-007](../papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md), [SPEC-003](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md) |
| CC-009 | Adjacent Delta | Difference between successive event measurements. | [CORI-007](../papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md), [SPEC-003](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md) |
| CC-010 | Triggering Anchor Relative Measures | Measurements relative to a qualified triggering anchor, distinct from adjacent differences. | [CORI-007](../papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md), [SPEC-003](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md) |
| CC-011 | Dynamic Filler | Explicit handling of intervening events in sequence search, with controlled matching policy. | [CORI-007](../papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md), [SPEC-003](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md) |
| CC-012 | Multi-perspective response representation | Independent event, anchor, geometric, temporal, distribution, propagation, context and uncertainty views. | [CORI-008](../papers/CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md) |
| CC-013 | Subject–Object Link | Exposure, dependence and propagation relation through which object behavior affects a subject. | [CORI-009](../papers/CORI-009-Benign-Harmful-and-Actionable-Inertia.md), [SPEC-004](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md) |
| CC-014 | Subject harm | Subject-specific adverse effect, distinguished from object residual and causal attribution. | [CORI-009](../papers/CORI-009-Benign-Harmful-and-Actionable-Inertia.md), [SPEC-004](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md) |
| CC-015 | Subject-Preservation Intelligence (SPI) | Preserve resources, function, rights, action capacity and evolutionary freedom; not a promise of zero loss. | [CORI-010](../papers/CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md) |
| CC-016 | Actionability | Time-dependent qualification of a response under evidence, resources, constraints and authority. | [CORI-011](../papers/CORI-011-Actionable-Harmful-Inertia-Localization.md), [EXT-003](../extensions/EXT-003-Intervention-Windows-and-Actionability-Evolution.md) |
| CC-017 | Actionable Harmful Inertia Localization (AHIL) | Progressive localization of subject-relevant harmful inertia and feasible response opportunities. | [CORI-011](../papers/CORI-011-Actionable-Harmful-Inertia-Localization.md), [SPEC-004](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md) |
| CC-018 | Object–Link–Subject intervention | Three distinct, composable response target spaces; composition requires independent verification. | [CORI-012](../papers/CORI-012-Object-Link-and-Subject-Intervention.md), [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md) |
| CC-019 | Multi-perspective differential archive | Independent local representations and indexes joined by episode identity and provenance. | [CORI-013](../papers/CORI-013-Multi-Perspective-Differential-Archiving.md), [SPEC-005](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md) |
| CC-020 | Per-Node Intelligence | Node-local knowledge of methods, boundaries and evidence; not universal validity. | [CORI-013](../papers/CORI-013-Multi-Perspective-Differential-Archiving.md), [CORI-015](../papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md) |
| CC-021 | Secondary structure compensation | Recover candidates omitted by primary partition boundaries, with explicit cost and coverage evaluation. | [CORI-014](../papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md), [SPEC-005](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md) |
| CC-022 | Mountain-Echo | Calling, Echoing, Grouping and Recalling across qualified local structures. | [CORI-014](../papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md), [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md) |
| CC-023 | Two-Ways CCC | Positive commonality and exclusion/boundary evidence for conditional inheritance; not merely similarity. | [CORI-015](../papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md), [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md) |
| CC-024 | Conditional method inheritance | Reuse only qualified method components and conditions, with lineage and new verification. | [CORI-015](../papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md), [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md) |
| CC-025 | Generalized Event-Residual Method Learning (GERML) | Shared structural method-learning skeleton with independent domain plugins. | [CORI-016](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md), [EXT-006](../extensions/EXT-006-Cross-Domain-Subject-Centric-Response-Intelligence.md) |
| CC-026 | Outcome residuals | Execution, prediction, comparative-effect and qualification discrepancies retained separately. | [CORI-017](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md), [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md) |
| CC-027 | Perspective-specific comparative advantage | Local advantage under declared subject, perspective, granularity and constraints. | [CORI-019](../papers/CORI-019-Perspective-Specific-Comparative-Advantages.md), [EX-007](../examples/EX-007-Five-Perspectives-on-One-Market-Event.md) |
| CC-028 | Endogenous Reference Residual | Causal contribution of response feedback to reference evolution, requiring counterfactual assumptions or evidence. | [CORI-020](../papers/CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md), [EXT-001](../extensions/EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution.md) |
| CC-029 | Financial Intelligence Method and Evidence Registry (FIMER) | Evidence-aware registry of financial methods, perspectives, outcomes and failure boundaries. | [CORI-021](../papers/CORI-021-Financial-Method-and-Evidence-Registry.md) |
| CC-030 | Method Habitat | Local conditions under which a method can survive, compete and grow. | [CORI-022](../papers/CORI-022-MTE-Selection-and-Growing-Method-Ecology.md), [EXT-004](../extensions/EXT-004-Method-Competition-Cooperation-and-Proliferation.md) |
| CC-031 | Minimal Threshold Evolution (MTE) | Selection through local viability thresholds; not necessarily global optimization. | [CORI-003](../papers/CORI-003-Collective-Inertia-and-MTE-Selection.md), [CORI-022](../papers/CORI-022-MTE-Selection-and-Growing-Method-Ecology.md) |
| CC-032 | Method Evolution and Transfer (MET) | Generation, execution and verification of evolving transferable methods; distinct from MTE. | [CORI-016](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md), [CORI-017](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md) |
| CC-033 | Financial Brain Unit Society | Independent financial intelligence responsibilities cooperating through explicit interfaces. | [CORI-023](../papers/CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society.md), [EX-009](../examples/EX-009-Financial-Brain-Unit-Society-Lab.md) |
| CC-034 | Progressive Digital Handshaking | Incremental discovery, capability, semantic, task and commitment qualification. | [CORI-023](../papers/CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society.md), [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md) |
| CC-035 | Caller-Side Mapping | Calling unit assumes responsibility for translating its perspective into a partner's declared interface. | [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md), [EXT-005](../extensions/EXT-005-Collective-Inertia-in-Brain-Unit-Societies.md) |
| CC-036 | Pairwise Alignment and Unaligned AND | Qualify local mappings and combine compatible predicates without forcing a universal metric. | [CORI-019](../papers/CORI-019-Perspective-Specific-Comparative-Advantages.md), [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md) |
| CC-037 | Inertia–Harm Trajectory Channel (IHTC) | Temporal organization of object inertia, interaction link, subject state, harm and actionability. | [EXT-002](../extensions/EXT-002-Inertia-Harm-Trajectory-Channels.md) |
| CC-038 | Intervention Windows | Evidence, initiation, effect and recovery windows, each independently qualified. | [EXT-003](../extensions/EXT-003-Intervention-Windows-and-Actionability-Evolution.md) |
| CC-039 | Growing Actionability | Expand future feasible responses through evidence, resources, links, methods and cooperation. | [EXT-003](../extensions/EXT-003-Intervention-Windows-and-Actionability-Evolution.md) |
| CC-040 | Controlled Method Proliferation | Residual-driven child generation under bounded experiments, lineage and diversity preservation. | [EXT-004](../extensions/EXT-004-Method-Competition-Cooperation-and-Proliferation.md) |
| CC-041 | Organizational Inertia | Useful or harmful persistence in partners, calling paths, semantics, methods, consensus, governance and resources. | [EXT-005](../extensions/EXT-005-Collective-Inertia-in-Brain-Unit-Societies.md) |
| CC-042 | Cross-Domain Subject-Centric Response Intelligence (CSRI) | Candidate generalization of shared response intelligence with locally qualified domain methods. | [EXT-006](../extensions/EXT-006-Cross-Domain-Subject-Centric-Response-Intelligence.md) |

## 3. Structural algorithm registry

All algorithms below are proposed responsibilities or reference kernels. A registry entry does not imply that a complete algorithm has been implemented. The specifications govern interchange contracts.

| ID | Algorithm | Input | Output | Qualification boundary | Principal assets |
|---|---|---|---|---|---|
| SA-001 | Episode normalization | Raw observations, scope, cutoff, schema | Versioned episode | Reject ambiguous identity or unavailable as-of-time evidence. | [SPEC-001](../specs/SPEC-001-Collective-Response-Episode.md), [EX-001](../examples/EX-001-A-Simple-Story-of-Collective-Overreaction.md) |
| SA-002 | Channel qualification and residual encoding | Aligned observation and reference bounds | Signed residual and validity flags | Reject invalid bounds, units or stale reference; missing is not zero. | [SPEC-002](../specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md), [EX-002](../examples/EX-002-Reference-Channel-and-Residual-Measurement-Lab.md) |
| SA-003 | VIP extraction and delta encoding | Episode, event policy, anchor | Typed sequence, adjacent and anchor deltas | Missing anchor or uncertain event remains explicit. | [SPEC-003](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md), [CORI-007](../papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md) |
| SA-004 | Reference evolution decomposition | Frozen, evolving and counterfactual channels | Response residual, reference drift, causal component if qualified | Counterfactual not identified by subtraction alone. | [EXT-001](../extensions/EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution.md), [CORI-020](../papers/CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md) |
| SA-005 | Subject-centric differentiation | Inertia, link, subject, harm evidence | Impact class and actionability class | Keep uncertain impact distinct from neutral; preserve beneficial inertia. | [SPEC-004](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md), [EX-003](../examples/EX-003-Benign-and-Harmful-Inertia-Lab.md) |
| SA-006 | AHIL progressive screening | Subject profile and candidate inertia | Qualified opportunities and exclusion reasons | No causal or execution permission inferred from association. | [CORI-011](../papers/CORI-011-Actionable-Harmful-Inertia-Localization.md), [SPEC-004](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md) |
| SA-007 | Trajectory construction | Time-indexed inertia, exposure, state and harm | IHTC with delays and uncertainty | Do not infer causality from lag or correlation. | [EXT-002](../extensions/EXT-002-Inertia-Harm-Trajectory-Channels.md) |
| SA-008 | Differential insertion and update | Versioned episode, perspective, granularity | Local node membership and indexes | Retain provenance; invalidate stale derived entries. | [SPEC-005](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md), [CORI-013](../papers/CORI-013-Multi-Perspective-Differential-Archiving.md) |
| SA-009 | Event sequence search | VIP sequence, matching policy | Coarse candidate set | Dynamic Filler must not erase decisive exclusions. | [SPEC-003](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md), [EX-005](../examples/EX-005-Event-Residual-Differential-Archive-Lab.md) |
| SA-010 | Anchor framing | Candidate anchors and geometric tolerances | Reduced candidate set | Optional Half-Magnitude filter must be evaluated for false exclusions. | [CORI-014](../papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md), [EX-005](../examples/EX-005-Event-Residual-Differential-Archive-Lab.md) |
| SA-011 | Fine matching | Aligned events and scoring policy | Ranked local matches and uncertainty | Similarity does not establish method qualification. | [CORI-014](../papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md), [SPEC-005](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md) |
| SA-012 | Boundary compensation | Primary cells and impacting-point index | Additional candidate set | Measure recall gain against maintenance and query cost. | [SPEC-005](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md), [EX-005](../examples/EX-005-Event-Residual-Differential-Archive-Lab.md) |
| SA-013 | Mountain-Echo dispatch | Calling driver, local perspective, partner contract | Provenanced echoes and groups | Missing echo is not negative evidence; enforce resource bounds. | [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md), [CORI-014](../papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md) |
| SA-014 | Two-Ways CCC qualification | Target context, method, positive and exclusion evidence | Inheritance disposition and reasons | Unknown required evidence defers; hard contradiction rejects. | [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md), [EX-006](../examples/EX-006-Historical-Response-Method-Inheritance-Lab.md) |
| SA-015 | Object–Link–Subject method comparison | Qualified candidates, baseline, cost and risk | Local comparative advantage intervals | Avoid double-counting effects and costs; no forced cross-domain score. | [CORI-012](../papers/CORI-012-Object-Link-and-Subject-Intervention.md), [EX-004](../examples/EX-004-Object-Link-and-Subject-Response-Lab.md) |
| SA-016 | Temporal window screening | Evidence validity, delay, effect horizon, recovery constraints | Feasible initiation times | A method may expire before evidence arrives. | [EXT-003](../extensions/EXT-003-Intervention-Windows-and-Actionability-Evolution.md) |
| SA-017 | Independent authorization | Qualified plan, scope, authority and current constraints | Execution permission or denial | Qualification is not authorization; recheck at execution. | [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md), [EX-010](../examples/EX-010-End-to-End-Growing-Response-Intelligence.md) |
| SA-018 | Outcome verification | Execution trace, prediction, counterfactual evidence | Four outcome residuals and evidence status | Unidentified counterfactual remains unknown. | [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md), [CORI-017](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md) |
| SA-019 | Residual-driven method generation | Residual, parent versions, experiment budget | Candidate child and lineage | No automatic promotion; independent verification and rollback. | [EXT-004](../extensions/EXT-004-Method-Competition-Cooperation-and-Proliferation.md), [EX-010](../examples/EX-010-End-to-End-Growing-Response-Intelligence.md) |
| SA-020 | Local MTE selection | Qualified methods and habitat thresholds | Locally viable set | Do not erase alternatives solely because of current ranking. | [CORI-022](../papers/CORI-022-MTE-Selection-and-Growing-Method-Ecology.md), [EXT-004](../extensions/EXT-004-Method-Competition-Cooperation-and-Proliferation.md) |
| SA-021 | Progressive handshake and mapping | Partner profiles, task, schema and constraints | Qualified cooperation contract | Respect consent, rights and local autonomy. | [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md), [EX-009](../examples/EX-009-Financial-Brain-Unit-Society-Lab.md) |
| SA-022 | Pairwise alignment and Unaligned AND | Local predicates and qualified mappings | Joint result with unresolved predicates | Unknown is not true; do not compare incompatible scores. | [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md), [CORI-019](../papers/CORI-019-Perspective-Specific-Comparative-Advantages.md) |
| SA-023 | Organizational inertia screening | Calling paths, partner history, governance evidence | Preservation or revision candidates | Governance changes require legitimate authority and independent review. | [EXT-005](../extensions/EXT-005-Collective-Inertia-in-Brain-Unit-Societies.md) |
| SA-024 | GERML plugin transfer | Shared interface and target-domain adapter | Transfer record and local qualification | Infrastructure reuse does not imply domain-method reuse. | [CORI-016](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md), [EXT-006](../extensions/EXT-006-Cross-Domain-Subject-Centric-Response-Intelligence.md) |

## 4. Structural dependency and execution graph

```mermaid
flowchart TD
 A[Episode and reference] --> B[Event and residual encoding]
 B --> C[Differential archive and localization]
 B --> D[Subject harm and AHIL]
 C --> E[Method retrieval and qualification]
 D --> E
 E --> F[Temporal and preservation gates]
 F --> G[Independent authorization]
 G --> H[Execution and verification]
 H --> I[Residual-driven method generation]
 I --> E
 H --> J[Versioned archive update]
 J --> C
 K[Independent Brain Units and plugins] -.-> C
 K -.-> E
 K -.-> H
```

The graph expresses responsibility dependencies, not a mandatory centralized topology. Observation, retrieval, qualification, execution and verification can be assigned to independent units. MTE filters local viability; MET organizes method generation, execution and verification. Neither replaces the other.

## 5. Minimal mathematical contracts

For aligned observation $y_t$ and qualified channel $[L_t,U_t]$:

$$r_t=y_t-\min(U_t,\max(L_t,y_t)).$$

The signed residual is zero inside the channel. Channel uncertainty and invalid observations are represented separately. For ordered event measurements $x_i$, adjacent delta is $x_i-x_{i-1}$ and anchor delta is $x_i-x_a$. They encode different relationships and must not be substituted for each other.

For a subject-specific method $m$, a local net advantage model is $V_m=E[H_0-H_m]-C_m-R_m$, provided harm, cost and risk are commensurable and non-overlapping. Otherwise retain separate constraints or a scoring tree with uncertainty. A conservative interval bound may be used for screening, not as a proof of causal effect.

A feasible initiation time requires valid evidence, a qualified method, adequate resources, a viable effect window and a feasible recovery plan. Authorization is a separate gate. Unknown mandatory evidence must remain unknown.

## 6. Method-learning asset registry

| ID | Learning object | Residual or growth driver | Verification target |
|---|---|---|---|
| ML-001 | Reference builder | Reference drift and calibration error | As-of-time coverage and independent evidence |
| ML-002 | Event extractor and anchor selector | Missed or unstable VIP events | Event correspondence and retrieval recall |
| ML-003 | Archive and localization policy | False exclusion and boundary misses | Recall, latency and maintenance cost |
| ML-004 | Subject harm model | Prediction and attribution residuals | Calibrated harm and causal evidence |
| ML-005 | Response method component | Execution or comparative-effect residual | Independent outcome and preservation gates |
| ML-006 | Qualification policy | False acceptance or false rejection | Boundary tests and evidence calibration |
| ML-007 | Preparation method | Lost intervention windows | Future feasible opportunities net of preparation cost |
| ML-008 | Cooperation and mapping method | Translation and coordination residuals | Semantic fidelity and collective outcomes |
| ML-009 | Method habitat and coverage policy | Uncovered local contexts | Coverage, diversity and resource cost |
| ML-010 | Governance method | Harmful organizational inertia | Legitimate revision, independent review and reversibility |

## 7. Research dependencies and relay map

| Research family | Contribution to CORI | Return research opportunity |
|---|---|---|
| RIMTE-SI | Rational/selection space distinction, MTE, pairwise alignment | Empirical response/reference and subject-harm differentiation |
| MCPMA-2027 | VIP sequence, anchor framing and fine matching | GERML generalization and response-method retrieval |
| RDI / TCI | Directional residuals and trajectory channels | Delayed harm, intervention windows and reference feedback |
| NCII / SISL | Conditional inheritance and secondary boundary compensation | Method qualification and recall-cost experiments |
| MET / DGML-IFL / FIU | Method learning, counterexamples and compositional flow units | Outcome residuals and cooperative child methods |
| EFI / MCN-MLP | Evolutionary freedom and controlled proliferation | Habitat coverage and method ecology |
| DSMEI / BUSI | Cross-system Mountain-Echo and autonomous cooperation | Recursive organizational inertia and governance |
| SI-CARO | Comparative advantage and research qualification | Local, testable response-intelligence comparisons |

These are conceptual dependencies and proposed return relays, not evidence that the external repositories implement CORI. External DOI and version pins should be added after release verification.

## 8. Evidence and validation discipline

Use separate fields for asset maturity and evidence provenance. Proposed theory, specified interface, synthetic illustration, executable reference kernel and empirical validation are different states. A passing toy assertion does not establish real-world advantage. Record the dataset, cutoff, baseline, metric, uncertainty, negative results and reproducibility artifact before promoting any empirical claim.

The five financial perspectives are public conceptual inspirations: enterprise value, reflexivity, macro/risk, statistical residuals and portfolio/exposure. They are not reconstructions of proprietary methods or a ranking of investors. FIMER should preserve failures, survivorship limitations and as-of-time evidence.

## 9. Registry maintenance and release gates

- Check unique identifiers and resolvable local links.
- Preserve MTE = Minimal Threshold Evolution and MET = Method Evolution and Transfer.
- Keep shared episode identity separate from perspective-specific representations.
- Keep similarity, inheritance qualification and execution authorization separate.
- Preserve unknown evidence, uncertainty, negative results and version lineage.
- Add explicit supersession links when an asset changes; never silently promote a hypothesis.
- Cross-check claims and hypotheses against the forthcoming research registry before release.

## 10. Complete local research asset index

The following index enumerates the available research files by family. Inclusion is navigational, not an empirical endorsement.

### Papers

- [CORI-001-Collective-Overreaction-and-Response-Intelligence](../papers/CORI-001-Collective-Overreaction-and-Response-Intelligence.md)
- [CORI-002-Mechanisms-of-Collective-Overreaction](../papers/CORI-002-Mechanisms-of-Collective-Overreaction.md)
- [CORI-003-Collective-Inertia-and-MTE-Selection](../papers/CORI-003-Collective-Inertia-and-MTE-Selection.md)
- [CORI-004-Mechanism-Incomplete-Comparative-Intelligence](../papers/CORI-004-Mechanism-Incomplete-Comparative-Intelligence.md)
- [CORI-005-Rational-and-Observed-Response-Spaces](../papers/CORI-005-Rational-and-Observed-Response-Spaces.md)
- [CORI-006-Reference-Response-Channels-and-Residuals](../papers/CORI-006-Reference-Response-Channels-and-Residuals.md)
- [CORI-007-Event-Sequence-and-Anchor-Relative-Encoding](../papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md)
- [CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures](../papers/CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md)
- [CORI-009-Benign-Harmful-and-Actionable-Inertia](../papers/CORI-009-Benign-Harmful-and-Actionable-Inertia.md)
- [CORI-010-Subject-Preservation-and-Evolutionary-Freedom](../papers/CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md)
- [CORI-011-Actionable-Harmful-Inertia-Localization](../papers/CORI-011-Actionable-Harmful-Inertia-Localization.md)
- [CORI-012-Object-Link-and-Subject-Intervention](../papers/CORI-012-Object-Link-and-Subject-Intervention.md)
- [CORI-013-Multi-Perspective-Differential-Archiving](../papers/CORI-013-Multi-Perspective-Differential-Archiving.md)
- [CORI-014-Two-Phase-Localization-and-Mountain-Echo](../papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md)
- [CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance](../papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md)
- [CORI-016-Generalized-Event-Residual-Method-Learning](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md)
- [CORI-017-Growing-Response-Methods-and-Outcome-Verification](../papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md)
- [CORI-018-Five-Financial-Intelligence-Machines](../papers/CORI-018-Five-Financial-Intelligence-Machines.md)
- [CORI-019-Perspective-Specific-Comparative-Advantages](../papers/CORI-019-Perspective-Specific-Comparative-Advantages.md)
- [CORI-020-Reflexivity-and-Endogenous-Reference-Residuals](../papers/CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md)
- [CORI-021-Financial-Method-and-Evidence-Registry](../papers/CORI-021-Financial-Method-and-Evidence-Registry.md)
- [CORI-022-MTE-Selection-and-Growing-Method-Ecology](../papers/CORI-022-MTE-Selection-and-Growing-Method-Ecology.md)
- [CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society](../papers/CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society.md)
- [CORI-024-Comparative-Advantages-Open-Residuals-and-Research-Relay](../papers/CORI-024-Comparative-Advantages-Open-Residuals-and-Research-Relay.md)

### Specs

- [SPEC-001-Collective-Response-Episode](../specs/SPEC-001-Collective-Response-Episode.md)
- [SPEC-002-Reference-Channel-and-Residual-Encoding](../specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md)
- [SPEC-003-VIP-Event-and-Anchor-Representation](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md)
- [SPEC-004-Subject-Inertia-and-Harm-Profile](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md)
- [SPEC-005-Differential-Archive-and-Localization-Interface](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md)
- [SPEC-006-Response-Method-and-Inheritance-Contract](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md)
- [SPEC-007-Intervention-and-Outcome-Verification](../specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- [SPEC-008-Multi-BU-Response-and-Learning-Protocol](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md)

### Examples

- [EX-001-A-Simple-Story-of-Collective-Overreaction](../examples/EX-001-A-Simple-Story-of-Collective-Overreaction.md)
- [EX-002-Reference-Channel-and-Residual-Measurement-Lab](../examples/EX-002-Reference-Channel-and-Residual-Measurement-Lab.md)
- [EX-003-Benign-and-Harmful-Inertia-Lab](../examples/EX-003-Benign-and-Harmful-Inertia-Lab.md)
- [EX-004-Object-Link-and-Subject-Response-Lab](../examples/EX-004-Object-Link-and-Subject-Response-Lab.md)
- [EX-005-Event-Residual-Differential-Archive-Lab](../examples/EX-005-Event-Residual-Differential-Archive-Lab.md)
- [EX-006-Historical-Response-Method-Inheritance-Lab](../examples/EX-006-Historical-Response-Method-Inheritance-Lab.md)
- [EX-007-Five-Perspectives-on-One-Market-Event](../examples/EX-007-Five-Perspectives-on-One-Market-Event.md)
- [EX-008-Supply-Chain-Inertia-and-Subject-Preservation](../examples/EX-008-Supply-Chain-Inertia-and-Subject-Preservation.md)
- [EX-009-Financial-Brain-Unit-Society-Lab](../examples/EX-009-Financial-Brain-Unit-Society-Lab.md)
- [EX-010-End-to-End-Growing-Response-Intelligence](../examples/EX-010-End-to-End-Growing-Response-Intelligence.md)

### Extensions

- [EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution](../extensions/EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution.md)
- [EXT-002-Inertia-Harm-Trajectory-Channels](../extensions/EXT-002-Inertia-Harm-Trajectory-Channels.md)
- [EXT-003-Intervention-Windows-and-Actionability-Evolution](../extensions/EXT-003-Intervention-Windows-and-Actionability-Evolution.md)
- [EXT-004-Method-Competition-Cooperation-and-Proliferation](../extensions/EXT-004-Method-Competition-Cooperation-and-Proliferation.md)
- [EXT-005-Collective-Inertia-in-Brain-Unit-Societies](../extensions/EXT-005-Collective-Inertia-in-Brain-Unit-Societies.md)
- [EXT-006-Cross-Domain-Subject-Centric-Response-Intelligence](../extensions/EXT-006-Cross-Domain-Subject-Centric-Response-Intelligence.md)

## 11. Research high-water mark

**Preserve the identity of intelligence assets, differentiate their responsibilities, qualify their inheritance, and make their growth and evidence independently inspectable.**

This registry is intended to support the future Structural Intelligence Research Dependency and Growth Map. It is a local CORI inventory, not yet a complete SI-wide dependency graph.
