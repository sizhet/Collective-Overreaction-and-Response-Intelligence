# Collective Overreaction and Response Intelligence (CORI)

### From Collective Inertia and Subject Preservation to Differential Archiving, Growing Response Methods, and Multi-Perspective Intelligence Ecology

**DBM-SI Research Series No. 119 · v0.1.0 · December 22, 2026**

**Research status:** Theory-first, specification-oriented, open experimental validation.

> A subject need not understand every mechanism of collective behavior, or change the entire collective, before it can learn a qualified way to preserve itself and improve its local outcomes.

CORI is an open Structural Intelligence (SI) research framework for recognizing collective responses, differentiating their consequences, localizing actionable harmful inertia, and growing reusable response methods. It connects event-residual representation, differential archives, subject preservation, conditional method inheritance, and autonomous cooperation among specialized intelligence units.

<!-- Release preparation: insert the corrected figures/Fig-001-CORI-Overview.png here after checking its terminology and evidence labels. -->

## 1. Start with a simple story

A manufacturer hears that an important component may become scarce. Buyers place precautionary orders. Suppliers extend delivery estimates. Other buyers interpret these delays as evidence of scarcity and order even more. The response persists after the original announcement is clarified.

The manufacturer does not control the collective. It may not know every reason behind the shortage. Nevertheless, it can investigate which dependencies threaten production, qualify alternative suppliers, reschedule work, or preserve inventory. Some other participants may benefit from the same collective movement.

The intelligence problem is not simply how to predict or suppress the collective response. It is how to identify what matters to a particular subject, discover feasible responses, verify their consequences, and retain what can be learned.

Start with [EX-001 — A Simple Story of Collective Overreaction](examples/EX-001-A-Simple-Story-of-Collective-Overreaction.md) and [EX-003 — Benign and Harmful Inertia Lab](examples/EX-003-Benign-and-Harmful-Inertia-Lab.md).

## 2. Three originating research directions

| Research seed | Structural development |
|---|---|
| Collective overreaction | Mechanism-Incomplete Comparative Intelligence (MICI), dynamic reference channels, event-residual encoding and progressive localization |
| Collective inertia and subject preservation | Subject-centric differentiation, Actionable Harmful Inertia Localization (AHIL), Object–Link–Subject intervention and growing actionability |
| Five financial intelligence machines | Multi-perspective differential trees, local comparative advantage, conditional method inheritance and collective method learning |

These directions converge on a common question: how can bounded, independently verifiable intelligence grow from historical experience without requiring complete knowledge or a single universal representation?

The original research progression is preserved in [DISC-001](discussions/DISC-001-Original-Proposal-and-Collective-Overreaction.md), [DISC-002](discussions/DISC-002-Collective-Inertia-and-Subject-Preservation.md), [DISC-003](discussions/DISC-003-Five-Financial-Intelligence-Machines.md), and [DISC-004](discussions/DISC-004-Research-Synthesis-and-Relay-Architecture.md). These are thematic reconstructions, not verbatim transcripts.

## 3. Core research architecture

```mermaid
flowchart TD
    E[Collective episode] --> R[Reference channel and event residuals]
    R --> A[Multi-perspective differential archive]
    A --> L[Progressive localization]
    L --> H[Subject-specific harm and actionability]
    H --> Q[Two-Ways CCC and method qualification]
    Q --> G[Generate or adapt response method]
    G --> P{Independent execution authorization}
    P -->|Authorized| X[Execute within constraints]
    P -->|Not authorized| N[Observe, defer or prepare]
    X --> V[Independent outcome verification]
    N --> V
    V --> M[Versioned method and evidence lineage]
    M --> A
    M --> G
    B[Specialized Brain Units] <-->|Qualified cooperation| Q
```

The diagram is a proposed responsibility architecture, not a mandatory centralized execution topology. Offline archiving and online localization may evolve independently. Qualification, authorization and verification remain distinct even when implemented by cooperating units.

## 4. Reference response channels and event-residual intelligence

CORI extends the rational-versus-selection-space distinction of RIMTE-SI into time-dependent collective responses. Let `y(t)` be an observed response and `B(t) = [L(t), U(t)]` a qualified provisional reference channel under a specified perspective.

```text
r(t) = y(t) - U(t),  if y(t) > U(t)
       0,           if L(t) <= y(t) <= U(t)
       y(t) - L(t),  if y(t) < L(t)
```

A nonzero residual indicates deviation from the specified channel, not proof of irrationality, causation or actionable harm. The channel itself has uncertainty, provenance, version and an information-availability time. It may change because of external conditions or endogenous feedback.

Three distinct research objects must be preserved:

- Observed response residual: deviation from the current reference channel.
- Reference evolution: changes in the channel boundaries over time.
- Endogenous reference residual: the difference between the actual reference channel and a counterfactual no-feedback channel, requiring separate causal identification.

For efficient historical search, CORI proposes VIP event sequences, adjacent-event differences and triggering-anchor-relative measures. The archive retains episode identity across perspectives without requiring a universal distance function.

The MCPMA-2027-inspired localization route uses inexpensive event-sequence screening, anchor-relative framing and fine matching. Euclidean distance, exact search, DTW and other suitable algorithms remain comparison baselines or reusable components. Boundary compensation and Mountain-Echo may help recover missed candidates; their cost and recall must be measured.

Read [CORI-006](papers/CORI-006-Reference-Response-Channels-and-Residuals.md), [CORI-007](papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md), [CORI-013](papers/CORI-013-Multi-Perspective-Differential-Archiving.md), [CORI-014](papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md), and [EXT-001](extensions/EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution.md).

## 5. Subject preservation and actionable harmful inertia

Collective inertia is neither universally harmful nor universally avoidable. Useful persistence can preserve cooperation, continuity and accumulated intelligence. The same object can affect different subjects differently.

CORI differentiates two independent axes:

| Axis | Possible states |
|---|---|
| Subject-specific impact | Beneficial, neutral, harmful, uncertain |
| Actionability | Qualified, unavailable, unresolved |

Subject-Preservation Intelligence (SPI) protects resources, functions, rights, action capacity and evolutionary freedom. It does not guarantee zero loss. AHIL progressively localizes subject-linked harmful inertia, investigates relevant causal evidence and identifies qualified response opportunities.

Three response spaces are independently available for investigation:

| Space | Illustrative response |
|---|---|
| Object | Change the source of a harmful process, where authorized and causally justified |
| Link | Change exposure, dependency or interaction with the object |
| Subject | Adapt the subject's own resources, scheduling or capabilities |

**A subject need not change the object to change the object's impact on itself.** No action, observation and preparation remain legitimate alternatives. Combinations require independent qualification because their effects and costs may overlap.

### A small synthetic example

The following values are inherited from EX-003. The post-clarification inertia proxy is 80 index-days. Three subjects experience different net harm or actionability: A benefits (-24 harm units), B experiences harm (+56) without a currently available alternative, and C experiences the same harm (+56) with candidate alternatives.

| Subject C response | Modeled total loss | Net advantage vs. no action | Disposition |
|---|---:|---:|---|
| No intervention | 56 | 0 | Baseline |
| Object intervention | 53 | 3 | Rejected: hard constraints |
| Link intervention | 37 | 19 | Candidate |
| Subject intervention | 44 | 12 | Candidate |

These are stipulated synthetic outcomes, not measured causal effects. Candidate status does not authorize execution. Subject B may learn preparation methods that grow its future actionability rather than forcing a presently unavailable intervention.

Read [CORI-009](papers/CORI-009-Benign-Harmful-and-Actionable-Inertia.md), [CORI-010](papers/CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md), [CORI-011](papers/CORI-011-Actionable-Harmful-Inertia-Localization.md), [CORI-012](papers/CORI-012-Object-Link-and-Subject-Intervention.md), and [EXT-003](extensions/EXT-003-Intervention-Windows-and-Actionability-Evolution.md).

## 6. From response algorithms to growing method intelligence

A historical match is not automatically a reusable method. Two-Ways CCC evaluates positive compatibility and exclusion evidence. Method inheritance can be FULL, PARTIAL, CONDITIONAL, DEFER or REJECT. Missing hard prerequisites must not silently become positive evidence.

MET (Method Evolution and Transfer) separates method generation, execution and verification. A method is a versioned intelligence object with components, prerequisites, evidence, failure boundaries and lineage. Execution, prediction, comparative-effect and qualification residuals may drive different kinds of child-method development.

MTE (Minimal Threshold Evolution) concerns local viability and selection under thresholds. It is not MET, and threshold survival does not establish global optimality, comparative superiority or authorization.

CORI proposes **Generalized Event-Residual Method Learning (GERML)** as a shared structural skeleton spanning event encoding, reference construction, residual representation, archiving, localization, method qualification, generation, execution, verification and growth. Nine proposed plugin responsibilities are Object Adapter, Event Extractor, Anchor Selector, Reference Builder, Residual Encoder, Perspective Provider, Response Method Provider, Outcome Evaluator and Constraint Provider.

GERML distinguishes infrastructure reuse, structural method reuse and domain method reuse. Each requires its own evidence. CORI retains domain-specific causal, subject-preservation and intervention constraints rather than transferring them indiscriminately to other domains.

Read [CORI-015](papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md), [CORI-016](papers/CORI-016-Generalized-Event-Residual-Method-Learning.md), [CORI-017](papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md), and [EX-010](examples/EX-010-End-to-End-Growing-Response-Intelligence.md).

## 7. Five financial intelligence perspectives

| Research inspiration | Perspective | Illustrative responsibility |
|---|---|---|
| Warren Buffett | Business Value | Enterprise value and patient capital |
| George Soros | Reflexivity | Feedback and endogenous reference evolution |
| Ray Dalio | Macro Cycles & Risk | Macro relationships, cycles and risk |
| Jim Simons | Statistical Residuals | Statistical structure and systematic methods |
| BlackRock | Portfolio & Exposure | Portfolio-level exposures and institutional risk organization |

These are stylized research perspectives, not complete descriptions of the named people or institution, replicas of proprietary algorithms, performance rankings or investment recommendations. BlackRock is an institution, unlike the four individual inspirations. Not all financial methods depend on collective overreaction.

The same episode can be archived in multiple differential trees at different granularities. Pairwise alignment and Unaligned AND preserve independent evidence where a common metric is inappropriate. Scoring Trees with Uncertainty may support subject-specific comparisons without forcing a universal ranking.

The [Financial Intelligence Method and Evidence Registry (FIMER)](registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json) provides proposed machine-readable research records. Its seed methods and synthetic examples are not validated trading methods.

A Financial Brain Unit Society (FBUS) may grow from independent observation to qualified cooperation and collective method learning. Progressive handshaking, caller-side perspective mapping, Calling–Echoing–Grouping–Recalling, structural contracts and independent verification support this proposed architecture. Standardize cooperation boundaries, not internal intelligence.

Read [CORI-018](papers/CORI-018-Five-Financial-Intelligence-Machines.md), [CORI-019](papers/CORI-019-Perspective-Specific-Comparative-Advantages.md), [CORI-021](papers/CORI-021-Financial-Method-and-Evidence-Registry.md), and [CORI-023](papers/CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society.md).

## 8. Reading paths

| Reader | Suggested path |
|---|---|
| First-time reader | [EX-001](examples/EX-001-A-Simple-Story-of-Collective-Overreaction.md) → [CORI-001](papers/CORI-001-Collective-Overreaction-and-Response-Intelligence.md) → [DISC-004](discussions/DISC-004-Research-Synthesis-and-Relay-Architecture.md) |
| Algorithm engineer | [Core registry](registry/CORE-CONCEPTS-AND-STRUCTURAL-ALGORITHMS.md) → [SPEC-002](specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md) → [SPEC-005](specs/SPEC-005-Differential-Archive-and-Localization-Interface.md) → [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) |
| Method-learning researcher | [CORI-015](papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md) → [CORI-016](papers/CORI-016-Generalized-Event-Residual-Method-Learning.md) → [EX-010](examples/EX-010-End-to-End-Growing-Response-Intelligence.md) |
| Financial researcher | [EX-007](examples/EX-007-Five-Perspectives-on-One-Market-Event.md) → [FIMER](registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json) → [CORI-020](papers/CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md) |
| Independent validator | [Claims](research/CLAIMS-AND-EVIDENCE.md) → [Hypotheses](research/TESTABLE-HYPOTHESES.md) → [Baselines](research/BASELINES-AND-RELATED-WORK.md) |
| Research contributor | [High-water marks](research/GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS.md) → [Open residuals](research/OPEN-RESIDUALS-AND-RELAY.md) |

## 9. Repository map

The v0.1.0 release contains 93 files, including 16 figures. This is the release inventory, not a claim that every planned asset has passed release review.

| Directory / asset family | Count | Responsibility |
|---|---:|---|
| papers/ | 24 | Research propositions and structural algorithms |
| specs/ | 8 | Interfaces and qualification contracts |
| examples/ | 10 | Bottom-up stories and synthetic labs |
| extensions/ | 6 | Open evolutionary directions |
| registry/ | 2 | Concepts, algorithms and financial evidence records |
| research/ | 6 | Claims, hypotheses, baselines, roadmap and residuals |
| discussions/ | 4 | Originating research progression |
| figures/ | 16 | Research architecture illustrations |
| Root navigation documents | 8 | Reader guidance and research compass |
| Implementation, relay and release assets | 9 | Future implementation entry, contribution and publication metadata |
| Total | 93 | Release scope |


<details>
<summary>Papers — complete index</summary>

- [CORI-001-Collective-Overreaction-and-Response-Intelligence](papers/CORI-001-Collective-Overreaction-and-Response-Intelligence.md)
- [CORI-002-Mechanisms-of-Collective-Overreaction](papers/CORI-002-Mechanisms-of-Collective-Overreaction.md)
- [CORI-003-Collective-Inertia-and-MTE-Selection](papers/CORI-003-Collective-Inertia-and-MTE-Selection.md)
- [CORI-004-Mechanism-Incomplete-Comparative-Intelligence](papers/CORI-004-Mechanism-Incomplete-Comparative-Intelligence.md)
- [CORI-005-Rational-and-Observed-Response-Spaces](papers/CORI-005-Rational-and-Observed-Response-Spaces.md)
- [CORI-006-Reference-Response-Channels-and-Residuals](papers/CORI-006-Reference-Response-Channels-and-Residuals.md)
- [CORI-007-Event-Sequence-and-Anchor-Relative-Encoding](papers/CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md)
- [CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures](papers/CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md)
- [CORI-009-Benign-Harmful-and-Actionable-Inertia](papers/CORI-009-Benign-Harmful-and-Actionable-Inertia.md)
- [CORI-010-Subject-Preservation-and-Evolutionary-Freedom](papers/CORI-010-Subject-Preservation-and-Evolutionary-Freedom.md)
- [CORI-011-Actionable-Harmful-Inertia-Localization](papers/CORI-011-Actionable-Harmful-Inertia-Localization.md)
- [CORI-012-Object-Link-and-Subject-Intervention](papers/CORI-012-Object-Link-and-Subject-Intervention.md)
- [CORI-013-Multi-Perspective-Differential-Archiving](papers/CORI-013-Multi-Perspective-Differential-Archiving.md)
- [CORI-014-Two-Phase-Localization-and-Mountain-Echo](papers/CORI-014-Two-Phase-Localization-and-Mountain-Echo.md)
- [CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance](papers/CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md)
- [CORI-016-Generalized-Event-Residual-Method-Learning](papers/CORI-016-Generalized-Event-Residual-Method-Learning.md)
- [CORI-017-Growing-Response-Methods-and-Outcome-Verification](papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md)
- [CORI-018-Five-Financial-Intelligence-Machines](papers/CORI-018-Five-Financial-Intelligence-Machines.md)
- [CORI-019-Perspective-Specific-Comparative-Advantages](papers/CORI-019-Perspective-Specific-Comparative-Advantages.md)
- [CORI-020-Reflexivity-and-Endogenous-Reference-Residuals](papers/CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md)
- [CORI-021-Financial-Method-and-Evidence-Registry](papers/CORI-021-Financial-Method-and-Evidence-Registry.md)
- [CORI-022-MTE-Selection-and-Growing-Method-Ecology](papers/CORI-022-MTE-Selection-and-Growing-Method-Ecology.md)
- [CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society](papers/CORI-023-From-Financial-Intelligence-to-Brain-Unit-Society.md)
- [CORI-024-Comparative-Advantages-Open-Residuals-and-Research-Relay](papers/CORI-024-Comparative-Advantages-Open-Residuals-and-Research-Relay.md)

</details>

<details>
<summary>Specs — complete index</summary>

- [SPEC-001-Collective-Response-Episode](specs/SPEC-001-Collective-Response-Episode.md)
- [SPEC-002-Reference-Channel-and-Residual-Encoding](specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md)
- [SPEC-003-VIP-Event-and-Anchor-Representation](specs/SPEC-003-VIP-Event-and-Anchor-Representation.md)
- [SPEC-004-Subject-Inertia-and-Harm-Profile](specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md)
- [SPEC-005-Differential-Archive-and-Localization-Interface](specs/SPEC-005-Differential-Archive-and-Localization-Interface.md)
- [SPEC-006-Response-Method-and-Inheritance-Contract](specs/SPEC-006-Response-Method-and-Inheritance-Contract.md)
- [SPEC-007-Intervention-and-Outcome-Verification](specs/SPEC-007-Intervention-and-Outcome-Verification.md)
- [SPEC-008-Multi-BU-Response-and-Learning-Protocol](specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md)

</details>

<details>
<summary>Examples — complete index</summary>

- [EX-001-A-Simple-Story-of-Collective-Overreaction](examples/EX-001-A-Simple-Story-of-Collective-Overreaction.md)
- [EX-002-Reference-Channel-and-Residual-Measurement-Lab](examples/EX-002-Reference-Channel-and-Residual-Measurement-Lab.md)
- [EX-003-Benign-and-Harmful-Inertia-Lab](examples/EX-003-Benign-and-Harmful-Inertia-Lab.md)
- [EX-004-Object-Link-and-Subject-Response-Lab](examples/EX-004-Object-Link-and-Subject-Response-Lab.md)
- [EX-005-Event-Residual-Differential-Archive-Lab](examples/EX-005-Event-Residual-Differential-Archive-Lab.md)
- [EX-006-Historical-Response-Method-Inheritance-Lab](examples/EX-006-Historical-Response-Method-Inheritance-Lab.md)
- [EX-007-Five-Perspectives-on-One-Market-Event](examples/EX-007-Five-Perspectives-on-One-Market-Event.md)
- [EX-008-Supply-Chain-Inertia-and-Subject-Preservation](examples/EX-008-Supply-Chain-Inertia-and-Subject-Preservation.md)
- [EX-009-Financial-Brain-Unit-Society-Lab](examples/EX-009-Financial-Brain-Unit-Society-Lab.md)
- [EX-010-End-to-End-Growing-Response-Intelligence](examples/EX-010-End-to-End-Growing-Response-Intelligence.md)

</details>

<details>
<summary>Extensions — complete index</summary>

- [EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution](extensions/EXT-001-Endogenous-Reference-Channels-and-Reflexive-Evolution.md)
- [EXT-002-Inertia-Harm-Trajectory-Channels](extensions/EXT-002-Inertia-Harm-Trajectory-Channels.md)
- [EXT-003-Intervention-Windows-and-Actionability-Evolution](extensions/EXT-003-Intervention-Windows-and-Actionability-Evolution.md)
- [EXT-004-Method-Competition-Cooperation-and-Proliferation](extensions/EXT-004-Method-Competition-Cooperation-and-Proliferation.md)
- [EXT-005-Collective-Inertia-in-Brain-Unit-Societies](extensions/EXT-005-Collective-Inertia-in-Brain-Unit-Societies.md)
- [EXT-006-Cross-Domain-Subject-Centric-Response-Intelligence](extensions/EXT-006-Cross-Domain-Subject-Centric-Response-Intelligence.md)

</details>

<details>
<summary>Registry — complete index</summary>

- [CORE-CONCEPTS-AND-STRUCTURAL-ALGORITHMS](registry/CORE-CONCEPTS-AND-STRUCTURAL-ALGORITHMS.md)
- [FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY](registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json)

</details>

<details>
<summary>Research — complete index</summary>

- [BASELINES-AND-RELATED-WORK](research/BASELINES-AND-RELATED-WORK.md)
- [CLAIMS-AND-EVIDENCE](research/CLAIMS-AND-EVIDENCE.md)
- [GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS](research/GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS.md)
- [MVP-VALIDATION-ROADMAP](research/MVP-VALIDATION-ROADMAP.md)
- [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md)
- [TESTABLE-HYPOTHESES](research/TESTABLE-HYPOTHESES.md)

</details>

<details>
<summary>Discussions — complete index</summary>

- [DISC-001-Original-Proposal-and-Collective-Overreaction](discussions/DISC-001-Original-Proposal-and-Collective-Overreaction.md)
- [DISC-002-Collective-Inertia-and-Subject-Preservation](discussions/DISC-002-Collective-Inertia-and-Subject-Preservation.md)
- [DISC-003-Five-Financial-Intelligence-Machines](discussions/DISC-003-Five-Financial-Intelligence-Machines.md)
- [DISC-004-Research-Synthesis-and-Relay-Architecture](discussions/DISC-004-Research-Synthesis-and-Relay-Architecture.md)

</details>

## 10. MVP and validation roadmap

| Stage | Independent validation responsibility |
|---|---|
| MVP 0 | Synthetic episodes and known ground truth |
| MVP 1 | Reference channels and event-residual encoding |
| MVP 2 | Differential archive and progressive localization |
| MVP 3 | Subject-centric harm and actionability differentiation |
| MVP 4 | Qualified Object–Link–Subject response alternatives |
| MVP 5 | Conditional inheritance and growing response methods |
| MVP 6 | GERML cross-domain plugin transfer |
| MVP 7 | Brain Unit Society and collective method learning |

An independent empirical track can begin before all stages are complete. Use as-of-time information, held-out episodes, matched resource budgets, strong baselines, uncertainty estimates and explicit failure boundaries. Preserve negative results and distinguish implementation correctness from empirical superiority. The ten hypotheses H01–H10 remain open. The full eight-stage system is not claimed to be implemented.

## 11. Research high-water marks and open residuals

The ten high-water marks preserve conceptual research advances rather than measured performance records: MICI, Reference Response Channels, Event-Residual Encoding, Subject-Centric Inertia Differentiation, SPI, Object–Link–Subject Intervention, Conditional Method Inheritance, Perspective-Specific Comparative Advantage, Growing Actionability and Growing Collective Method Ecology.

| Open residual | Priority |
|---|---|
| RD-01 Elegant event-residual representation and localization | P0 |
| RD-02 Uncertain and endogenous reference channels | P0 |
| RD-03 Actionable harmful inertia localization | P0 |
| RD-04 Object–Link–Subject qualification | P0 |
| RD-05 GERML shared skeleton and plugins | P0 |
| RD-06 Financial method and evidence ecology | P1 |
| RD-07 Collective method learning | P1 |
| RD-08 Growing actionability and recursive governance | P1 |

## 12. Open research relay ecology

| SI research family | Inherited research direction | Proposed return contribution |
|---|---|---|
| RIMTE-SI | Rational and selection spaces | Dynamic response spaces and inertia |
| MCPMA-2027 | Event and anchor search | GERML shared method-learning skeleton |
| RDI / TCI | Directional residuals and trajectory channels | Inertia–harm trajectories |
| SISL | Secondary structures and boundary compensation | Qualified case retrieval across partitions |
| NCII | Conditional intelligence inheritance | Response method qualification |
| MET / FIU | Method learning and recursive composition | Growing response and preparation methods |
| EFI | Evolutionary freedom | Growing actionability |
| DSMEI / BUSI | Cross-system cooperation | Collective response and method learning |

These are proposed research relationships, not verified software dependencies. The companion GERML relay under MCPMA-2027 and the planned Structural Intelligence Research Dependency and Growth Map (No. 120) are future research destinations; their formal version bindings and relay identifiers remain open.

## 13. Contributing, citation and release status

Independent contributions are welcome: a counterexample, a better reference model, a boundary-recovery experiment, a more reliable qualification policy, or a reproducible failure can all advance the research. Identify the relevant claim or residual, describe data and constraints, provide a reproducible comparison, and preserve uncertainty and negative evidence. Do not equate a proposed method with permission to execute it.

Suggested provisional citation: *Collective Overreaction and Response Intelligence (CORI): From Collective Inertia and Subject Preservation to Differential Archiving, Growing Response Methods, and Multi-Perspective Intelligence Ecology*, DBM-SI Research Series No. 119, v0.1.0, 2026. Use the final CITATION.cff and registered DOI once available. No DOI is asserted here. Consult the repository LICENSE when finalized for applicable permissions.

Release preparation must verify figure terminology, formulas, evidence labels, relative paths, citation metadata and cross-repository version references. In particular, the overview illustration should be inserted only after correction. Synthetic examples are educational research assets, not investment advice or authorization for real-world interventions.

**Human Author and Research Lead:** Sizhe Tan  
**AI Research Collaborator (acknowledged):** GPT-Obot (ChatGPT, OpenAI)

**Version:** v0.1.0 (conceptual research collection)  
**License:** Apache-2.0

**DOI:** TBD

---

## DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**Preserve useful inertia. Localize subject-specific harm. Qualify the smallest useful response. Let independently verified residuals grow the next generation of intelligence.**
