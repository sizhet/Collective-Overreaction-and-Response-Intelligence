# CORI-001 — Collective Overreaction and Response Intelligence

## From Collective Inertia and Subject Preservation to Differential Archiving, Growing Response Methods, and Multi-Perspective Intelligence Ecology

**Research series:** DBM-SI No. 119  
**Version:** v0.1.0  
**Date:** December 22, 2026  
**Status:** Conceptual framework and research proposal; experimental validation pending.

![CORI conceptual overview](../figures/Fig-001-CORI-Overview.png)

*Figure 1. Proposed CORI architecture: from collective behavior and subject-conditioned residuals to qualified response and growing method intelligence.*

## Abstract

Collective behavior creates persistent movements, feedback loops, and sometimes responses that exceed a defensible reference range. An intelligent subject cannot necessarily stop these movements, nor does it need to understand every mechanism behind them before developing useful response capabilities. It can instead learn to recognize relevant structures, differentiate their consequences, localize actionable residuals, and develop qualified response methods.

Collective Overreaction and Response Intelligence (CORI) proposes a Structural Intelligence (SI) framework for this purpose. It integrates uncertain reference response channels, event-sequence and anchor-relative encoding, multi-perspective differential archiving, subject-centric inertia differentiation, conditional method inheritance, and outcome verification. It distinguishes intervention on an object from intervention on its relationship with a subject or on the subject itself. Financial methodologies provide an illustrative laboratory for studying how comparative advantages can coexist across different perspectives, temporal scales, and structural nodes. The longer-term objective is an open ecology in which specialized intelligence units learn independently and cooperate through qualified interfaces.

CORI is a research architecture, not a validated forecasting system, trading strategy, or claim that collective behavior is universally irrational.

**Keywords:** collective overreaction, collective inertia, subject preservation, differential tree, residual intelligence, Two-Ways CCC, Mountain-Echo, method learning, MTE, Brain Unit Society.

## 1. A familiar problem

Imagine a small manufacturer facing a sudden shortage of a component. Buyers begin placing precautionary orders. Suppliers see increasing demand and extend delivery estimates. Other buyers interpret those estimates as evidence of scarcity and order still more. Some of this response is reasonable; some may amplify the shortage.

The manufacturer cannot control the entire market. It nevertheless has choices: identify which orders are genuinely at risk, qualify an alternative supplier, change production schedules, or redesign a dependency. It may improve its position without knowing precisely why every other buyer acted as they did.

Three questions arise:

1. What part of the collective movement is relevant to the manufacturer?
2. Which part threatens its objectives, and which part can it influence or adapt to?
3. How can the experience become a reusable, testable response method rather than an isolated decision?

CORI addresses these questions as one connected intelligence problem.

## 2. From collective choice to collective response

Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI) distinguishes rational evaluation from the choices that become collectively acceptable under heterogeneous constraints. CORI extends that distinction into time-dependent behavior.

A collective choice can generate a trajectory of subsequent responses. Those responses can reinforce one another, persist after the original trigger changes, or modify the environment that originally justified them.

Possible mechanisms include information asymmetry, heterogeneous acceptance thresholds, cognitive distortion, social reinforcement, incentive misalignment, strategic manipulation, structural constraints, and endogenous feedback. These are candidate mechanism families, not an exhaustive or mutually exclusive taxonomy.

Individual rationality does not guarantee collective rationality. Conversely, a collective response is not irrational merely because it is widespread, unusual, or inconsistent with one observer's expectations.

CORI therefore separates three questions: what happened, what might explain it, and what a particular subject can usefully do about it.

## 3. Mechanism-incomplete comparative intelligence

A central CORI proposition is that useful local comparative advantage may be attainable before complete causal understanding.

For example, a recurring pattern of delivery delays may support a better scheduling method even when the full network of supplier decisions remains unknown. The method must still be evaluated against alternatives and under changing conditions.

This proposition does not eliminate the need for causal reasoning. Recognition, prediction, adaptation, and intervention have different evidence requirements. An observed association may justify further monitoring or a reversible adaptation; it does not by itself justify an intervention on other actors.

The research question is whether bounded, evidence-bearing local methods can accumulate reliable advantages while mechanism knowledge remains incomplete. CORI-004 develops this proposition and its qualification boundaries.

## 4. Measuring collective response

### 4.1 Reference and observed response spaces

Let `Y(t)` denote an observed scalar response under a specified perspective. Instead of assuming that there is one objectively correct rational trajectory, define a provisional reference channel:

`B(t) = [L(t), U(t)]`, with `L(t) <= U(t)`.

The channel represents a defensible range conditional on available evidence, objectives, assumptions, and time. Its construction and uncertainty must be recorded.

A simple signed residual is:

```text
r(t) = Y(t) - U(t)    if Y(t) > U(t)
       0              if L(t) <= Y(t) <= U(t)
       Y(t) - L(t)    if Y(t) < L(t)
```

Positive and negative residuals represent deviations in opposite directions, not automatic judgments of good and bad. A nonzero residual is candidate evidence of an unusual response relative to this reference, not proof of irrationality or harm.

For an illustrative reference interval of [90, 110] and an observation of 130, the residual is +20. If new, independently justified information changes the interval to [110, 140], the same observation has zero residual. Reference qualification is therefore an intelligence responsibility in its own right.

### 4.2 Event and anchor-relative representation

A response episode is more than a peak deviation. Its onset, acceleration, persistence, reversal, and recovery may carry different intelligence.

Drawing on MCPMA-2027, CORI proposes three complementary representations:

- **VIP event sequence:** structurally important events such as trigger, onset, acceleration, peak, reversal, and stabilization.
- **Adjacent Delta:** local changes between neighboring events.
- **Triggering-Anchor Relative Measures:** temporal and geometric relationships to a qualified triggering anchor.

For example, two episodes with equal peak residuals may differ substantially if one develops gradually and the other emerges through rapid feedback. The event sequence and anchor-relative geometry can preserve that distinction.

A proposed general episode descriptor is `R = (E, A, G, T, D, P, C, U)`, representing events, anchor relations, geometry, temporal characteristics, distribution, propagation, context, and uncertainty. An initial MVP may concentrate on E, A, and G while retaining essential provenance and uncertainty metadata. The appropriate metrics and encoding invariants remain open research questions.

See CORI-005 through CORI-008 and SPEC-001 through SPEC-003.

## 5. Collective inertia and subject preservation

Collective inertia is the persistence of a collective movement or organization under its existing conditions. It may arise from accumulated commitments, resource constraints, established habits, feedback, or historically accepted choices. CORI proposes investigating its relationship with Minimal Threshold Evolution (MTE), without assuming that MTE explains every form of inertia.

Inertia is not inherently harmful. Stable supply relationships, trusted conventions, and persistent productive activity may be valuable. Attempting to resist every persistent movement wastes resources and may damage useful structures.

The important differentiation is subject-conditioned. The same movement may benefit one subject, harm another, and be irrelevant to a third.

| Subject-conditioned impact | Limited feasible influence | Qualified feasible influence |
|---|---|---|
| Benign or beneficial | Accept, monitor, adapt | Preserve, cooperate, reinforce where appropriate |
| Harmful | Reduce exposure, isolate, adapt | Localize, qualify response, intervene where justified |

Unknown or disputed impact and actionability should remain explicitly unresolved rather than being forced into a quadrant.

This distinction supports two complementary engineering responsibilities:

- **Background Inertia Intelligence:** recognize, anticipate, and adapt to relevant persistent structures that do not presently justify direct intervention.
- **Actionable Inertia Intelligence:** identify local structures for which a feasible and qualified response may improve subject outcomes.

The proposition that background inertia constitutes most collective movement is an empirical hypothesis, not a universal quantitative law.

Subject-Preservation Intelligence (SPI) concerns maintaining the subject's resources, essential functions, rights, action capacity, and evolutionary freedom. It does not promise zero loss or authorize shifting harm onto others without constraint.

## 6. Actionable harmful inertia localization

The entire collective movement is rarely the appropriate unit of intervention. CORI proposes Actionable Harmful Inertia Localization (AHIL): progressively narrow the problem to subject-relevant structures with evidence of harm and qualified response possibilities.

```text
Collective inertia
    -> Subject-linked structures
    -> Candidate harmful structures
    -> Evidence-qualified harm relationships
    -> Feasible response candidates
    -> Qualified action or continued observation
```

Each stage can exclude, retain, or defer candidates. A deferred candidate may become actionable when evidence, resources, methods, or circumstances change.

Two-Ways CCC (Common Concept Core) provides a proposed structural basis for identifying relevant common evidence while using counterevidence and exclusion conditions to reject unsuitable candidates. It should be tested against simpler filtering and retrieval methods rather than presumed superior.

Three distinct residuals should be preserved:

| Residual | Meaning |
|---|---|
| Inertia residual | Deviation from a qualified reference response |
| Subject harm residual | Subject-conditioned adverse consequence relative to an explicit objective or baseline |
| Intervention residual | Estimated or evaluated difference in harm under alternative response conditions |

These quantities need not share a unit or move together. In particular, intervention effects require an appropriate counterfactual or other credible evaluation design; before-and-after differences alone are insufficient.

## 7. Object–Link–Subject response intelligence

A subject need not change an entire object to change the object's consequences for itself.

CORI distinguishes three response spaces:

| Response space | Example in the manufacturer story |
|---|---|
| Object | Work with a supplier to improve component availability |
| Link | Qualify another supplier or modify a procurement dependency |
| Subject | Reschedule production or adjust inventory policy |

Methods may combine these spaces. The classification concerns the target of structural change, not a fixed hierarchy of preferred actions.

Where outcomes can be expressed in comparable units, a provisional response evaluation is:

`V(a) = E[H(0) - H(a)] - C(a) - R(a)`

Here `H(0)` is harm under a specified baseline response, `H(a)` is harm under candidate action `a`, `C(a)` is action cost, and `R(a)` is an additional risk penalty not already counted in harm or cost. Expectations are conditional on available evidence. Where objectives are not commensurable, use an explicit multi-criteria Scoring Tree with uncertainty and hard constraints rather than forcing a scalar score.

Authority, safety, rights, feasibility, and acceptable downside remain qualification conditions. Continued observation or no additional action must remain available alternatives.

See CORI-009 through CORI-012 and SPEC-004 and SPEC-007.

## 8. Differential archiving and localization

Historical response episodes should become navigable intelligence assets rather than an undifferentiated collection of records.

A proposed archive organizes episodes across multiple perspectives: event geometry, temporal scale, reference assumptions, mechanism evidence, subject exposure, response method, and observed outcome. The same episode may participate in several differential trees without requiring a single universal classification.

An initial implementation can use Euclidean differential organization over qualified numerical descriptors. Event-sequence filtering and anchor-relative framing can then support multi-phase localization, followed by finer structural comparison. Mountain-Echo Search offers a candidate mechanism for discovering relevant nodes across distributed archives. Secondary structures may compensate for partition-boundary distortions where testing demonstrates a need.

Crucially, episode similarity and method inheritance qualification are separate responsibilities. Two similar trajectories may have different causes, constraints, or intervention windows. A retrieved method is a candidate, not an instruction to execute.

Every archive record should preserve evidence provenance, observation time, availability time, reference version, and uncertainty. Historical retrieval must use only information available at the decision time when evaluating prospective performance.

See CORI-013 through CORI-015 and SPEC-005 and SPEC-006.

## 9. From response experience to growing method intelligence

CORI proposes a reusable learning cycle rather than a fixed response algorithm:

```text
Observe and encode episode
    -> Construct and qualify reference and residual
    -> Differentiate subject impact and actionability
    -> Localize historical evidence and candidate methods
    -> Qualify, adapt, or generate a response method
    -> Execute within authorized constraints, or observe
    -> Verify outcomes and compare alternatives
    -> Archive evidence, failures, and method revisions
    -> Reuse qualified intelligence in future episodes
```

Method generation, execution, and verification are distinct responsibilities. A method may be retained, restricted, revised, branched, or retired according to its evidence. Negative results are valuable assets for subsequent exclusion and method qualification.

The proposed Generalized Event-Residual Method Learning (GERML) architecture separates a shared learning skeleton from domain-specific object plugins. Candidate plugin responsibilities include event extraction, anchor selection, reference construction, residual encoding, perspective provision, response method provision, outcome evaluation, and constraint provision.

MCPMA-2027 and CORI provide two initial domains for testing this separation. Their shared structure does not imply identical causal assumptions, outcome metrics, or intervention permissions.

Growing actionability is a further research direction: a previously unmanageable residual may become manageable through newly learned methods, improved interfaces, or cooperation. Conversely, a formerly useful method may lose qualification as its environment changes.

See CORI-016 and CORI-017, and EXT-003 and EXT-004.

## 10. Five financial intelligence perspectives

Publicly described financial methodologies offer an accessible research laboratory for studying differentiated comparative advantage.

| Illustrative source | Candidate SI perspective |
|---|---|
| Warren Buffett | Enterprise value, long-horizon productive inertia, and price–value deviations |
| George Soros | Reflexive relationships between beliefs, behavior, and changing fundamentals |
| Ray Dalio | Macroeconomic mechanisms, cycles, and risk allocation |
| Jim Simons | Statistical patterns and systematic, locally qualified methods |
| BlackRock | Portfolio, exposure, liquidity, and institutional risk-management structures |

These are proposed research mappings, not comprehensive accounts of the organizations or individuals, reconstructions of proprietary algorithms, or evidence that their methods outperform alternatives. BlackRock is an institution with multiple businesses and strategies, not a single investor or a directly comparable trading method.

CORI hypothesizes that these perspectives may occupy overlapping regions of multiple differential trees. Comparative evaluation requires aligned objectives, time horizons, risk, costs, capacity, constraints, and evidence. Where alignment is incomplete, differences should be preserved rather than concealed by a universal ranking.

A particularly important extension is the endogenous reference residual: collective behavior may change the very fundamentals used to construct its reference channel. Reflexive reference evolution must therefore be distinguished from simple deviation around a fixed baseline.

The proposed Financial Method and Evidence Registry will organize documented methods, episodes, qualification conditions, failures, and provenance. It must include unsuccessful cases and distinguish public evidence from inferred structural mappings.

See CORI-018 through CORI-022 and EXT-001.

## 11. From professional intelligence to Brain Unit Society

A single intelligence unit need not master every perspective. Specialized units may independently develop reference construction, event encoding, archive search, mechanism analysis, response methods, and verification intelligence.

The BUSI and DSMEI research lines offer candidate organizational primitives: progressive handshaking, caller-side perspective mapping, qualified calling and echoing, and explicit cooperation commitments. CORI proposes testing these primitives in a distributed response-learning environment.

For instance, one unit may detect a statistical deviation, another may challenge its reference assumptions, and a third may assess subject exposure. Their outputs need not be reduced to a majority vote. Pairwise alignment and Unaligned AND can preserve useful evidence and unresolved differences while supporting bounded joint decisions.

Collective learning should improve the participating units and their cooperation methods, not merely aggregate their current outputs. The organization itself may develop beneficial or harmful inertia, making CORI recursively applicable to its own intelligence ecology.

See CORI-023 and EXT-005.

## 12. Research inheritance and responsibilities

| Existing SI research line | Proposed CORI responsibility |
|---|---|
| RIMTE-SI | Heterogeneous rationality, selection spaces, and MTE-conditioned evolution |
| MCPMA-2027 | Event sequence, anchor framing, and fine matching |
| RDI and TCI | Residual, directional, and trajectory-channel representations |
| SISL | Secondary structural compensation and responsibility allocation |
| MES-SI and DSMEI | Distributed localization and cross-system interaction |
| NCII | Conditional intelligence inheritance and exclusion |
| MET and DGML-IFL | Method evolution, transfer, falsification, and revision |
| FIU | Composable flow-based intelligence responsibilities |
| EFI | Open-ended growth and evolutionary freedom |
| BUSI | Cooperation, collective learning, and organization evolution |

MTE means **Minimal Threshold Evolution**. MET means **Method Evolution and Transfer**. They are distinct concepts.

CORI is intended to compose and extend these proposed research assets rather than reproduce their complete theories. Their availability as conceptual structures does not establish their empirical effectiveness.

## 13. Minimal validation roadmap

| Stage | Research task | Example evaluation |
|---|---|---|
| MVP-0 | Synthetic response episodes | Residual correctness and reference sensitivity |
| MVP-1 | Event and anchor encoding | Representation stability under controlled variation |
| MVP-2 | Differential archive and localization | Retrieval quality, latency, and cost versus Euclidean, DTW, and KNN baselines |
| MVP-3 | Subject-centric inertia differentiation | Harm classification, missed relevant cases, and unnecessary response cost |
| MVP-4 | Response method qualification | Comparison with no additional action and object/link/subject alternatives |
| MVP-5 | Growing method intelligence | Out-of-sample inheritance, failure retention, revision, and rollback |
| MVP-6 | Cross-domain plugin transfer | Reused components, adaptation cost, and domain-specific performance |
| MVP-7 | Collective method learning | Distributed versus single-unit and simple aggregation baselines |

Synthetic experiments establish only controlled behavior. Real-world evaluation requires point-in-time data, appropriate holdouts, costs, uncertainty, and controls for leakage and selection bias. Intervention studies require suitable causal evaluation and authorization. No stage is represented here as completed.

## 14. Comparative advantages to investigate

CORI's proposed contribution is the integration of response measurement, subject-conditioned actionability, differential memory, qualified method learning, and distributed intelligence organization into a connected architecture.

Its potential advantages include localized computation, reduced unnecessary intervention, reusable response methods, explicit failure boundaries, and cross-domain structural transfer. These are testable propositions, not established performance claims.

Relevant comparisons include behavioral finance, social learning and information cascades, threshold models, adaptive control, case-based reasoning, continual learning, causal inference, and multi-agent learning. CORI does not claim that these disciplines lack response intelligence or method adaptation. A systematic related-work review and controlled experiments are needed to determine where the proposed composition offers genuinely distinct advantages.

## 15. Open residuals and research relay

The following directions are deliberately left open for independent investigation:

1. **Elegant residual expression:** discover compact, composable event and anchor representations without losing decision-relevant evidence.
2. **Uncertain and endogenous references:** learn reference channels that can evolve without retrospectively explaining away every error.
3. **Actionable harmful inertia localization:** qualify subject-conditioned harm, feasibility, and intervention windows with low computational cost.
4. **Object–Link–Subject response qualification:** compare alternative structural interventions under causal, resource, and governance constraints.
5. **Generalized method-learning skeleton:** determine which interfaces transfer across domains and which must remain domain-specific.
6. **Financial method evidence:** construct a provenance-bearing registry that preserves failures and avoids survivorship bias.
7. **Collective method learning:** test whether heterogeneous units improve one another's methods rather than simply combining outputs.
8. **Growing actionability and organizational inertia:** investigate how new methods and relationships expand feasible response spaces while preserving evolutionary freedom.

The first five are proposed initial engineering priorities. The remaining directions provide substantial longer-term research relay opportunities.

## 16. Conclusion

Collective movement is not something an intelligent subject must always oppose. Much of it may be accepted, accommodated, or productively inherited. The central challenge is to distinguish the structures that matter to a subject, identify the local residuals that justify attention, and develop qualified methods for responding to them.

CORI shifts the research emphasis from explaining every collective movement to building an intelligence architecture capable of learning from collective movement. It combines incomplete but useful mechanism knowledge, explicit uncertainty, structural localization, conditional inheritance, and open cooperation.

The objective is not a universal response method or a sixth financial intelligence machine that defeats all others. It is an open structure capable of discovering, qualifying, organizing, and growing multiple forms of professional response intelligence.

> Recognize inertia. Respect its constraints. Differentiate its consequences. Localize actionable harm. Learn qualified response methods. Preserve the subject's evolutionary freedom.

## Selected background and research connections

The following works provide starting points for related-work comparison, not empirical validation of CORI:

- Granovetter, M. (1978). Threshold Models of Collective Behavior. *American Journal of Sociology*, 83(6), 1420–1443. https://doi.org/10.1086/226707
- De Bondt, W. F. M., & Thaler, R. (1985). Does the Stock Market Overreact? *Journal of Finance*, 40(3), 793–805. https://doi.org/10.1111/j.1540-6261.1985.tb05004.x
- Hong, H., & Stein, J. C. (1999). A Unified Theory of Underreaction, Momentum Trading, and Overreaction in Asset Markets. *Journal of Finance*, 54(6), 2143–2184.
- [RIMTE-SI](https://github.com/sizhet/Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies)
- [MCPMA-2027](https://github.com/sizhet/Market-Curve-Pattern-Match-Algorithm-2027)
- [MET](https://github.com/sizhet/Method-Evolution-and-Transfer)
- [BUSI](https://github.com/sizhet/Brain-Unit-Society-Intelligence)
- [DSMEI](https://github.com/sizhet/Dual-System-Mountain-Echo-Intelligence)

## Repository navigation

- [Research compass](../RESEARCH-COMPASS.md)
- [Claims and evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Open residuals and relay](../research/OPEN-RESIDUALS-AND-RELAY.md)
- Next paper: [CORI-002 — Mechanisms of Collective Overreaction](CORI-002-Mechanisms-of-Collective-Overreaction.md)

*Navigation and figure references follow the planned v0.1.0 repository structure; companion assets are to be generated during repository construction.*
