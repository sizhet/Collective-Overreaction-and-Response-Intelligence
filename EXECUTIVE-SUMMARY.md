# Executive Summary

## Collective Overreaction and Response Intelligence (CORI)

*From Collective Inertia and Subject Preservation to Differential Archiving, Growing Response Methods, and Multi-Perspective Intelligence Ecology*

**DBM-SI No. 119 | v0.1.0 | December 22, 2026**  
**Status:** Theory-first research, specification-oriented engineering, open experimental validation.

## 1. Executive proposition

Collective behavior can persist after its initiating conditions have changed. Financial markets, supply chains, organizations and societies of autonomous intelligence units all provide settings in which persistent responses may be useful, harmless, costly or dangerous to particular subjects. Understanding every mechanism behind such behavior is desirable, but it need not be a prerequisite for investigating a locally useful response.

CORI proposes an architecture for turning collective response episodes into qualified, reusable and growing response intelligence. Its central objective is not to eliminate collective inertia or predict every collective movement. It is to preserve useful inertia, identify subject-specific harm, qualify feasible responses, verify their outcomes and enlarge the subject's future response space.

The proposed architecture connects structural representation, differential localization, subject preservation, method learning and autonomous cooperation. It is intended to complement established domain methods rather than replace them indiscriminately.

## 2. Why the problem matters

A conventional response system may identify an anomaly, classify a situation and recommend an action. Three gaps remain. First, a deviation from an estimated reference is not necessarily an irrational response. Second, the same collective behavior may benefit one subject and harm another. Third, an apparently effective historical response may be unavailable, inappropriate or unauthorized in a new context.

CORI treats these gaps as separate intelligence responsibilities. It distinguishes the observed object from the subject exposed to it, the interaction link from both, and the qualification of a method from permission to execute it. It also treats failed responses as potential learning assets rather than merely unsuccessful predictions.

The resulting research question is whether a system can acquire comparative response intelligence under incomplete knowledge, limited resources and heterogeneous constraints, while retaining the ability to revise its own methods.

## 3. Three research seeds and their synthesis

| Research seed | Structural contribution | Intended value |
|---|---|---|
| Collective overreaction | Reference channels, event sequences, anchor-relative residuals | Search and compare response episodes without requiring complete mechanism identification |
| Collective inertia and subject preservation | Subject-centric harm differentiation, actionable harmful inertia localization | Allocate attention and resources to relevant, feasible responses |
| Five financial intelligence perspectives | Multi-perspective differential archives and qualified method inheritance | Preserve heterogeneous expertise and enable collective method learning |

These seeds converge on Mechanism-Incomplete Comparative Intelligence (MICI): the hypothesis that qualified local comparative advantage may be obtainable without a complete explanation of the collective system. This is not a license to infer causation from similarity or to intervene without adequate evidence.

## 4. Structural representation and localization

A response episode is represented relative to a perspective-specific reference channel B(t) = [L(t), U(t)]. For observed response y(t), its signed residual is y(t) − U(t) above the channel, zero inside it, and y(t) − L(t) below it. The reference is itself a model with assumptions, uncertainty and a versioned information cutoff.

CORI distinguishes observed response residuals, changes in the reference channel, and endogenous reference residuals relative to a no-feedback counterfactual. The third requires independent causal identification; it cannot be read directly from a moving reference. A zero observed residual does not establish that the system has recovered or that the subject is safe.

VIP events, adjacent differences and triggering-anchor-relative measures provide a proposed compact representation of episode geometry and temporal development. The initial implementation should concentrate on event sequence, anchor-relative geometry and their qualification. Richer propagation, distribution, context and uncertainty features can be introduced when justified by measured residuals.

The archive maintains shared episode identities while permitting distinct representations across perspectives and granularities. Progressive localization can reuse MCPMA-2027's event sequence search, triggering-anchor framing and fine matching. Mountain-Echo calling and secondary structures for boundary compensation are candidate extensions. Retrieval accuracy, search cost, index maintenance and boundary misses must all be measured. A close episode match is not sufficient evidence for method inheritance.

## 5. Subject preservation and selective response

Subject-Preservation Intelligence (SPI) distinguishes preservation of resources, functions, rights and action capacity from adaptation and pursuit of comparative advantage. It does not promise that a subject will never suffer losses.

Two independent axes organize collective inertia: its consequences for a specified subject (beneficial, neutral, harmful or uncertain), and its actionability (qualified, unavailable or unresolved). Useful inertia should not be disrupted merely because it persists. The proportion of inertia that can be treated as background is an empirical question, not a universal constant.

Actionable Harmful Inertia Localization (AHIL) progressively narrows the search from collective inertia to subject-linked inertia, harmful consequences, causal evidence and qualified response opportunities. Unknown cases remain visible rather than being silently discarded.

Three intervention locations are considered independently and in combination:

- **Object:** change the collective process itself, where evidence and authority permit.
- **Link:** change the subject's exposure, dependency or interaction with that process.
- **Subject:** change the subject's own resources, schedule, configuration or preparation.

A subject need not change the object to change the object's effect on itself. This is a central engineering opportunity for Small-Change intelligence. Combinations require independent evaluation because their effects and costs may overlap.

### Illustrative decision case

In the synthetic shortage episode in [EX-003](examples/EX-003-Benign-and-Harmful-Inertia-Lab.md), the same inertia proxy of 80 produces modeled net harm of −24 for Subject A and +56 for Subjects B and C. B lacks a qualified alternative; C has candidate responses.

| Response for C | Modeled total loss | Net advantage vs. no response | Disposition |
|---|---:|---:|---|
| No intervention | 56 | 0 | Baseline |
| Object intervention | 53 | 3 | Rejected: hard constraints |
| Link intervention | 37 | 19 | Candidate |
| Subject adaptation | 44 | 12 | Candidate |

These are constructed values, not empirical results. The object intervention illustrates why positive modeled advantage cannot override budget, authority or downside constraints. Neither candidate is authorized for real execution. The example also shows why actionability can grow independently of harm: B may later acquire a qualified alternative without any change in the collective object.

## 6. From response selection to growing method intelligence

CORI proposes a method lifecycle in which historical methods are retrieved, qualified, adapted, executed only when authorized, and independently verified. Two-Ways CCC organizes supporting and exclusion evidence. Conditional inheritance distinguishes FULL, PARTIAL, CONDITIONAL, DEFER and REJECT dispositions; none is itself an execution authorization.

A method record should retain its context, prerequisites, constraints, evidence, version, parent lineage, expected outcome, failure boundary and verification responsibility. Missing evidence is a reason to defer rather than a reason to assume suitability.

The learning loop separates method generation, execution and verification in accordance with MET (Method Evolution and Transfer). Outcome residuals distinguish execution discrepancy, prediction discrepancy, comparative-effect discrepancy and qualification discrepancy. Retrieval and coverage failures can separately drive archive and method-space growth.

MTE (Minimal Threshold Evolution) concerns local viability and selection under thresholds. It is distinct from MET. Passing a viability threshold does not establish global optimality, superior performance or authorization. Threshold debt, lock-in and loss of alternative methods are important evolutionary risks.

Growing actionability is a further learning target: evidence acquisition, preparation, new resources, alternative links, partner cooperation and method development may enlarge the future qualified response space. Such growth must be verified rather than inferred from the number of stored methods.

## 7. GERML: a reusable structural architecture

Generalized Event-Residual Method Learning (GERML) is the proposed shared skeleton connecting CORI with MCPMA-2027 and other event-oriented applications.

```mermaid
flowchart TD
    A[Object and event encoding] --> B[Reference and residual]
    B --> C[Differential archive and localization]
    C --> D[Method retrieval and qualification]
    D --> E[Method generation or adaptation]
    E --> F{Execution authorized?}
    F -->|Yes| G[Execute and independently verify]
    F -->|No| H[Defer or reject; record evidence gap]
    G --> I[Residual-driven method growth]
    H --> I
    I --> C
```

Nine candidate plugin responsibilities are Object Adapter, Event Extractor, Anchor Selector, Reference Builder, Residual Encoder, Perspective Provider, Response Method Provider, Outcome Evaluator and Constraint Provider. CORI adds subject-harm, causal intervention, feedback and rights-specific responsibilities through these interfaces or explicit extensions.

Three levels of reuse must be distinguished: infrastructure reuse, structural method reuse and domain method reuse. Successful reuse of a data interface does not demonstrate transfer of a qualified domain method. The proposed GERML companion Relay Piece in MCPMA-2027 should investigate this distinction through matched cross-domain experiments; its formal relay identifier remains open.

## 8. Financial intelligence as a heterogeneous method ecology

Five illustrative perspectives are inspired by publicly associated approaches, not reconstructions of proprietary systems:

| Perspective | Representative inspiration | Distinct responsibility |
|---|---|---|
| Business value | Buffett | Enterprise value and patient capital |
| Reflexivity | Soros | Feedback between perception, action and reality |
| Macro cycles and risk | Dalio | Macro relationships, regimes and risk |
| Statistical residuals | Simons | Statistical signals and systematic methods |
| Portfolio and exposure | BlackRock | Portfolio construction, exposure and institutional risk |

BlackRock is an institution rather than an individual. These perspectives are neither exhaustive nor directly rankable; not all financial methods depend on overreaction. Their value to CORI is as research seeds for overlapping differential trees with different horizons, metrics, evidence and subject constraints.

The Financial Intelligence Method and Evidence Registry (FIMER) provides a proposed organization for episodes, methods, qualifications, evidence, comparative claims and failure boundaries. It preserves information availability dates and provenance, including negative evidence. Financial validation requires out-of-sample testing, transaction costs, risk, survivorship controls and protection against look-ahead bias. No investment performance claim is made.

A Financial Brain Unit Society extends this ecology through autonomous specialized units, progressive handshaking, caller-side mapping and bidirectional Mountain-Echo cooperation. Pairwise alignment and Unaligned AND preserve useful differences without forcing a universal score or consensus. Collective observation, collective response and collective method learning are separate milestones. The architecture standardizes cooperation boundaries, not internal intelligence.

## 9. Implementation and validation roadmap

| Stage | Minimum deliverable | Primary evaluation |
|---|---|---|
| MVP 0 | Synthetic episode laboratory | Known mechanism and ground-truth consistency |
| MVP 1 | Event-residual encoding | Representation correctness and uncertainty |
| MVP 2 | Differential archive and localization | Recall, latency, maintenance and boundary misses |
| MVP 3 | Subject-centric differentiation | Harm localization, missed harm and response cost |
| MVP 4 | Qualified response selection | Hard constraints, comparative loss and authorization separation |
| MVP 5 | Growing response methods | Paired parent-child tests and inheritance errors |
| MVP 6 | GERML plugin transfer | Transfer correctness, effort and semantic failures |
| MVP 7 | Brain Unit Society laboratory | Collective learning under matched resource budgets |

Start with deterministic synthetic fixtures and small, independently testable modules. Compare against simple thresholds, exact search, Euclidean distance, kNN, DTW, subject-aware rules, case-based reasoning and stronger domain-appropriate methods. Add complexity only when a measured limitation warrants it. An independent empirical track may proceed in parallel, subject to data quality and appropriate evaluation design.

For each stage, predefine a practically meaningful advantage threshold, uncertainty treatment, hard constraints and failure conditions. Report supported, contradicted and inconclusive results. An unsuccessful experiment should expose a localized research residual rather than automatically trigger unbounded method proliferation.

## 10. Research priorities and evidence boundaries

The immediate priorities are RD-01 event-residual representation and localization; RD-02 uncertain and endogenous reference channels; RD-03 AHIL; RD-04 intervention qualification; and RD-05 GERML interfaces and transfer. The next research tier covers RD-06 financial evidence ecology, RD-07 collective method learning and RD-08 growing actionability and governance.

The release organizes 24 research claims and ten testable hypotheses, with evidence categories E0–E5 ranging from proposal to replicated operational evidence. Formal reasoning under stated assumptions and synthetic demonstrations are distinct from empirical validation. The repository does not establish E3–E5 empirical or operational results for CORI. No general causal effectiveness, guaranteed subject preservation, investment return or superiority over existing methods is asserted.

The principal risks are reference misspecification, causal misattribution, inappropriate inheritance, hidden exposure, stale qualification, data leakage, resource overhead and collective lock-in. Independent verification, versioned records, explicit constraints and preservation of alternative methods are proposed mitigations, themselves subject to testing.

## 11. Research dependencies and relay

CORI inherits and proposes feedback to eight SI research families: RIMTE-SI (selection and response spaces); MCPMA-2027 (event-anchor localization and GERML); RDI/TCI (directional residuals and inertia-harm trajectories); SISL (boundary compensation); NCII (conditional inheritance); MET/FIU (method generation, execution, verification and composition); EFI (evolutionary freedom); and DSMEI/BUSI (cross-system cooperation and collective learning).

These are research relationships, not claims of implemented software dependencies. The proposed Structural Intelligence Research Dependency and Growth Map, planned as DBM-SI No. 120, can inherit CORI's conceptual, algorithmic, interface, validation and residual-feedback edges. Formal cross-repository version binding remains a release or future research responsibility.

## 12. Recommended entry points

| Reader or responsibility | Starting asset |
|---|---|
| General orientation | [README](README.md), [Abstract](ABSTRACT.md) |
| Research leadership | [Research principles](research/GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS.md) |
| Algorithm engineering | [Core concepts and algorithms](registry/CORE-CONCEPTS-AND-STRUCTURAL-ALGORITHMS.md), [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) |
| Method learning | [CORI-016](papers/CORI-016-Generalized-Event-Residual-Method-Learning.md), [CORI-017](papers/CORI-017-Growing-Response-Methods-and-Outcome-Verification.md) |
| Financial research | [CORI-018](papers/CORI-018-Five-Financial-Intelligence-Machines.md), [FIMER](registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json) |
| Independent validation | [Claims](research/CLAIMS-AND-EVIDENCE.md), [Hypotheses](research/TESTABLE-HYPOTHESES.md), [Baselines](research/BASELINES-AND-RELATED-WORK.md) |
| Research contributors | [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md), [Research synthesis](discussions/DISC-004-Research-Synthesis-and-Relay-Architecture.md) |

## 13. Closing perspective

CORI's intended contribution is a research architecture in which collective behavior becomes a source of structured experience, subject-specific response becomes a qualified method-learning problem, and heterogeneous expertise becomes a growing ecology rather than a forced consensus.

The practical starting point is deliberately small: one episode, one reference channel, one subject, one interaction link, one candidate method and one independently verifiable outcome. The long-term ambition is to grow from that loop without sacrificing evidence discipline, autonomy or evolutionary freedom.

**Preserve useful inertia. Localize subject-specific harm. Qualify the smallest useful response. Let independently verified residuals grow the next generation of intelligence.**
