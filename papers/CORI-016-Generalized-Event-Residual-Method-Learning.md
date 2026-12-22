# CORI-016 — Generalized Event-Residual Method Learning

## From Domain-Specific Pattern Search to Shared Algorithm Skeletons and Growing Object Plugins

**Project:** Collective Overreaction and Response Intelligence (CORI)  
**Version:** v0.1.0 · December 22, 2026  
**Research status:** Proposed architecture and illustrative engineering design; comparative advantages remain to be experimentally established.

![Growing response method learning](../figures/Fig-012-Growing-Response-Method-Learning.png)

## Abstract

Market curve pattern matching and collective response intelligence appear to address different objects. Yet both require the identification of meaningful events, construction of relative representations, localization of historical experience, qualification of reusable methods, and verification of outcomes. This paper proposes Generalized Event-Residual Method Learning (GERML), an architecture for extracting and growing their shared computational responsibilities while preserving domain-specific semantics and constraints through object plugins. GERML separates method generation, execution, and verification; distinguishes episode similarity from method inheritance qualification; and treats residuals at each interface as potential drivers of controlled method growth. Its initial research relay connects MCPMA-2027 and CORI. The objective is not a universal predictor or an unconditional transfer algorithm, but a testable framework for discovering which parts of method intelligence can be inherited across objects, perspectives, and domains.

**Keywords:** event sequence, anchor-relative encoding, differential tree, Two-Ways CCC, method learning, object plugin, conditional inheritance, Structural Intelligence.

## 1. Two problems, one emerging computational family

Imagine two researchers working independently. The first searches historical market curves for a sequence of acceleration, reversal, and recovery events. The second studies how a shortage rumor causes orders to surge, inventories to disappear, and delivery times to increase. Both have extensive historical records, but neither wants to compare every raw observation against every other observation.

The market researcher wants to locate comparable patterns and evaluate their subsequent trajectories. The supply-chain researcher wants to locate comparable collective responses and identify qualified ways of preserving production continuity. The latter may change a supplier relationship or reschedule production; the former may only be studying a pattern. Their outcome semantics and authority to act are different.

Nevertheless, both researchers can ask:

- Which events matter, and which observations are merely background variation?
- What is the appropriate anchor for comparison?
- Which historical episodes share relevant structural properties?
- Which differences prevent the reuse of a historical method?
- What should be retained after an unsuccessful prediction or response?

The recurring responsibilities motivate a shared architecture. The commonality is a research hypothesis about computational structure, not proof that the two domains have identical dynamics.

## 2. The research proposition

**GERML proposition:** For a qualified family of event-driven objects, a reusable event-residual method-learning skeleton can organize representation, localization, method qualification, execution, verification, and controlled growth, while object plugins retain the semantics and constraints that cannot safely be generalized.

The proposition is conditional. An object belongs to the family only when its observations can support meaningful event definitions, comparable relative measures, a declared task, and an evaluable outcome. A domain without reliable observations or a meaningful outcome contract may support exploratory representation but not validated method learning.

Three kinds of reuse must be distinguished:

1. **Infrastructure reuse:** shared indexing, versioning, provenance, and orchestration.
2. **Structural method reuse:** shared event matching, anchor framing, candidate localization, or qualification procedures.
3. **Domain method reuse:** inheritance of a particular predictive or responsive method across qualified contexts.

Success at the first level does not establish success at the third. A shared search routine may be useful even when no response method transfers between domains.

## 3. The shared event-residual representation

Let an episode be represented by the tuple

```text
X = (identity, object_type, perspective, granularity,
     evidence_snapshot, events, anchors, reference,
     residuals, context, uncertainty, provenance)
```

An event record contains a typed event, occurrence time or interval, observation availability time, value, unit, confidence, and extraction version. A VIP event is a selected structurally important event under a declared extraction method; importance is not an intrinsic universal property of a data point.

For consecutive events i-1 and i, the adjacent-delta representation is

```text
D_adj(i) = (t_i - t_(i-1), y_i - y_(i-1))
```

For an eligible anchor a, the anchor-relative representation is

```text
D_anchor(i,a) = (t_i - t_a, y_i - y_a)
```

These representations complement each other. Adjacent deltas retain local transitions; anchor deltas retain the geometry of the larger response. Normalization must declare its scale, units, and treatment of zero or uncertain denominators. Multiple anchors may coexist when trigger identification is ambiguous.

CORI additionally constructs a reference response channel B(t) = [L(t), U(t)] and a signed residual:

```text
r(t) = y(t) - U(t)   if y(t) > U(t)
       0             if L(t) <= y(t) <= U(t)
       y(t) - L(t)   if y(t) < L(t)
```

A zero residual means membership in the declared channel, not proof of rationality or absence of harm. MCPMA may instead use a target pattern and geometric mismatch as its reference. The plugin must declare which reference semantics apply; the skeleton must not silently equate them.

## 4. From MCPMA to GERML

MCPMA-2027 provides a proposed three-stage pattern-search architecture. Its responsibilities can be abstracted without discarding their original domain meaning.

| MCPMA responsibility | GERML abstraction | CORI specialization |
|---|---|---|
| Event Sequence Search | Typed event candidate retrieval | Collective response event retrieval |
| Adjacent-Delta and Dynamic Filler | Local transitions and controlled sequence flexibility | Missing, optional, or additional response events |
| Triggering-Anchor Framing | Anchor-relative candidate filtering | Trigger and residual trajectory framing |
| Half-Magnitude filtering | Optional qualified geometric pruning | Domain-calibrated residual filtering |
| Fine Matching | Local correspondence and comparative scoring | Episode and reference-channel comparison |
| Pattern outcome evaluation | Task-specific outcome contract | Subject harm and response verification |

GERML does not require every plugin to implement every filter. In particular, Half-Magnitude filtering is a candidate optimization whose recall and applicability must be measured. A filter that is effective for one curve family may discard important episodes in another.

Two-phase localization and the three-stage MCPMA pipeline are compatible at different levels of decomposition: coarse localization can include sequence retrieval and anchor framing; fine localization can include detailed correspondence. Method qualification remains a separate responsibility after episode localization.

## 5. The shared algorithm skeleton

The proposed skeleton consists of eight responsibilities, not eight mandatory centralized services.

| Stage | Responsibility | Principal output |
|---|---|---|
| G1 | Object and event encoding | Versioned event sequence |
| G2 | Reference and residual construction | Relative structural representation |
| G3 | Differential archiving | Perspective-specific index entries |
| G4 | Multi-phase localization | Qualified episode candidates |
| G5 | Method retrieval and qualification | Method candidates and qualification residuals |
| G6 | Method generation and execution | Authorized action or prediction record |
| G7 | Outcome verification | Comparative evidence and uncertainty |
| G8 | Method growth and inheritance | Versioned retained, revised, or rejected methods |

The skeleton is recursive. A localization method can itself be the object of a GERML experiment: its search failures become events, its expected recall and cost become references, and its performance gaps become residuals. This recursion should be bounded by an explicit task and resource budget rather than allowed to proliferate indefinitely.

## 6. Object plugins and responsibility boundaries

An object plugin is not merely a data-format adapter. It owns the meaning of observations and the validity conditions of domain operations. The following interfaces are proposed for the initial implementation.

| Interface | Responsibility |
|---|---|
| Object Adapter | Validate identity, observation schema, units and availability |
| Event Extractor | Define and detect typed VIP events |
| Anchor Selector | Propose anchors with confidence and eligibility |
| Reference Builder | Construct versioned task-specific references |
| Residual Encoder | Compute qualified differences and uncertainty |
| Perspective Provider | Define admissible comparisons and index coordinates |
| Response Method Provider | Propose domain-specific method candidates |
| Outcome Evaluator | Define baseline, horizon, evidence and evaluation |
| Constraint Provider | Enforce authority, preservation and operational constraints |

The skeleton owns orchestration and the lifecycle of evidence. Plugins own domain semantics. A plugin must not bypass a failed hard constraint by returning a high similarity score. An evaluator must not use information unavailable at the original decision time to reconstruct a supposedly prospective result.

A useful interface is deliberately smaller than a universal ontology. Additional fields should be introduced when an observed qualification or verification residual demonstrates their value.

## 7. Differential archiving and distributed localization

A GERML archive stores a shared episode identity and multiple independent perspective representations. Euclidean differentiation is a practical MVP starting point where numerical coordinates have qualified scales. Other metric or nonmetric representations may be added without requiring a global embedding.

Each differential-tree node may accumulate local episode evidence, candidate methods, applicability conditions, and failure boundaries. Cross-tree mappings are qualified and versioned. Unaligned AND can combine independently evaluated requirements without forcing them into one numerical space; an unknown critical requirement remains unknown rather than being treated as satisfied.

For distributed archives, a Mountain-Echo Calling Driver can carry event signatures, anchor descriptors, requested perspectives, evidence cutoff, and a computation budget. Receiving Brain Units return local candidate evidence and qualification limits. Caller-side perspective mapping and digital handshaking support cross-system translation. A missing echo is not negative evidence unless coverage and response guarantees justify that interpretation.

Secondary structures such as OIPC may compensate for differential partition boundaries. Their offline construction, online retrieval, and maintenance costs must be included in evaluation.

## 8. Two-Ways CCC and conditional method inheritance

Episode similarity answers whether two episodes share relevant structural properties. Method inheritance asks whether a source method can operate under target conditions. GERML retains these as independent qualification spaces.

A Two-Ways CCC interface records common supporting conditions and directional differences, including target requirements absent from the source evidence and source prerequisites absent from the target. Positive evidence supports a candidate; negative evidence can exclude it at low cost. Unknown critical conditions cause deferral, not automatic acceptance.

Possible dispositions include full inheritance, partial inheritance, conditional inheritance, deferral, and rejection. A partial inheritance may preserve the event extractor while replacing the response policy. Conditional inheritance may require an additional supplier qualification or a new liquidity check. A rejection may still yield useful knowledge about the boundary of the method.

This interface is an engineering adaptation of the SI research direction, not a claim that a complete Two-Ways CCC implementation has already been delivered.

## 9. Method generation, execution, and verification

GERML separates three responsibilities inherited from MET (Method Evolution and Transfer):

- Generation proposes a method or a controlled modification of an existing method.
- Execution applies an authorized, qualified method under recorded constraints.
- Verification evaluates the result against a declared baseline and uncertainty model.

A proposal is not execution authority. A successful execution is not proof of comparative advantage. A single favorable outcome is not sufficient for unrestricted inheritance.

CORI requires particular care because an intervention may change the future response trajectory and the reference channel itself. The outcome evaluator must distinguish observed change from causal effect. Where counterfactual evidence is inadequate, the result can be retained as observational evidence without claiming intervention effectiveness.

The default baseline may be no action, an existing operating policy, or a simple prediction method, depending on the task. The comparison should include relevant costs, risks, external effects, and preservation constraints.

## 10. Illustrative cross-domain experiment

Consider two synthetic episodes sampled at four equally spaced times. The first is a market price index and the second a supplier lead-time index. Both are normalized to their own trigger value for geometric comparison only.

| Time | Market index | Lead-time index | Market anchor delta | Lead-time anchor delta |
|---|---:|---:|---:|---:|
| 0 | 100 | 100 | 0 | 0 |
| 1 | 110 | 108 | 10 | 8 |
| 2 | 120 | 118 | 20 | 18 |
| 3 | 112 | 111 | 12 | 11 |

Both have the illustrative event sequence TRIGGER, ACCELERATION, PEAK, RECOVERY. Their adjacent deltas are (10, 10, -8) and (8, 10, -7). The Euclidean distance between their anchor-delta vectors is 3 normalized index points. This establishes only a geometric comparison under the chosen normalization.

Suppose the lead-time reference channel has upper bounds (102, 104, 106, 106) and lower bounds (98, 98, 99, 99). Its signed residuals are (0, 4, 12, 5). The market pattern does not acquire these residual semantics simply because its geometry is similar.

A shared anchor-distance routine is a plausible reusable structural method. A market prediction rule is not automatically a qualified supplier response. For the latter, a supplier-switching method requires independent evidence about capacity, quality, contractual authority, and shared upstream dependencies.

This example demonstrates the boundary between reusable computation and domain-specific intelligence. It is synthetic, not a backtest or an empirical finding.

## 11. Minimal executable illustration

The following standard-library example demonstrates a shared representation routine and a separate domain qualification gate. It does not implement a complete differential tree, CCC engine, or causal evaluator.

```python
from math import dist


def encode(values):
    if not values:
        raise ValueError('empty episode')
    return {
        'adjacent': [b-a for a, b in zip(values, values[1:])],
        'anchor': [v-values[0] for v in values],
    }


def channel_residual(values, lower, upper):
    if not (len(values) == len(lower) == len(upper)):
        raise ValueError('unaligned samples')
    if any(lo > hi for lo, hi in zip(lower, upper)):
        raise ValueError('invalid channel')
    return [v-hi if v > hi else v-lo if v < lo else 0
            for v, lo, hi in zip(values, lower, upper)]


def qualify(required, evidence):
    failed = [k for k in required if evidence.get(k) is False]
    unknown = [k for k in required if evidence.get(k) is None]
    if failed:
        return 'reject', failed
    if unknown:
        return 'defer', unknown
    if not all(evidence.get(k) is True for k in required):
        return 'defer', ['invalid evidence type']
    return 'candidate', []

market = encode([100, 110, 120, 112])
supply = encode([100, 108, 118, 111])
assert dist(market['anchor'], supply['anchor']) == 3.0
assert channel_residual([100,108,118,111],
                        [98,98,99,99], [102,104,106,106]) == [0,4,12,5]
assert qualify(['capacity', 'authority'],
               {'capacity': True, 'authority': None}) == ('defer', ['authority'])
```

Equal-length aligned samples and compatible normalized units are assumptions of this minimal example. Production implementations need explicit event correspondence, uncertainty propagation, and evidence validation.

## 12. A versioned method contract

```yaml
method_id: GERML-DEMO-001
version: 0.1.0
responsibility: anchor_relative_candidate_comparison
status: candidate
source_domain: market_curve_pattern_search
target_domain: collective_response_analysis
reusable_component: euclidean_anchor_delta_distance
required_conditions:
  - qualified_anchor_correspondence
  - compatible_normalized_units
  - aligned_event_coordinates
excluded_claims:
  - equivalent_causal_mechanisms
  - transferable_response_policy
  - verified_intervention_effectiveness
qualification:
  disposition: conditional
  unresolved: [normalization_robustness, event_alignment_error]
evidence:
  type: synthetic_illustration
  empirical_validation: pending
lineage:
  parent: MCPMA-anchor-framing-concept
  parent_version: proposed
```

This contract is illustrative and should be reconciled with the repository's later formal specifications. The method identity and version must distinguish a reusable component from a complete response method.

## 13. The growing method loop

```text
freeze evidence snapshot and task contract
validate object plugin and available observations
extract events, anchors, references and residuals
localize candidate episodes in qualified perspectives
retrieve methods with provenance and failure boundaries
qualify methods using positive and negative evidence
if no method qualifies:
    retain qualification residuals
    propose bounded adaptation or defer
else:
    select an authorized candidate under preservation constraints
    execute or observe under the declared evaluation protocol
    verify outcome against baseline and uncertainty
    retain evidence, including failures
    propose a versioned method update if warranted
validate updates before promotion; preserve rollback paths
```

Three growth loops are especially important. Representation growth responds to missed events or inadequate references. Localization growth responds to retrieval errors and excessive computation. Response method growth responds to failed qualification or poor outcomes. Each loop has its own baseline and acceptance test.

A failed method can reveal a missing plugin capability rather than a deficient shared skeleton. Conversely, repeated equivalent failures across independent plugins may justify extracting a new shared responsibility. The decision to generalize should itself be evidence-driven.

## 14. Controlled proliferation and computational economics

Method proliferation is valuable only when retained variants provide distinguishable capabilities. A new variant should declare its parent, structural change, expected advantage, qualification scope, and retirement condition. Near-duplicate variants can be grouped without deleting their provenance.

Small-Change experiments modify one responsibility where practical. Compare a revised anchor selector while holding the evaluator and archive constant, or compare an index compensation method while holding the matching rule constant. Interacting modifications may require factorial experiments.

The cost model includes extraction, indexing, retrieval, mapping, qualification, execution, verification, and maintenance. A fast online search that requires excessive offline rebuilding may not offer net advantage. The evaluation should report both online latency and amortized total cost, together with recall and failure rates.

MTE (Minimal Threshold Evolution) provides a research lens for local retention: a method may survive within a declared context by satisfying a local acceptance threshold rather than achieving global optimality. This is distinct from MET and does not justify relaxing safety or preservation requirements.

## 15. Testable hypotheses and MVP roadmap

| ID | Hypothesis | Proposed test |
|---|---|---|
| GERML-H01 | A shared skeleton reduces duplicated implementation effort | Compare independently built plugins against separate pipelines; measure development and maintenance effort |
| GERML-H02 | Event and anchor encoding improves retrieval economics under qualified conditions | Compare recall, latency and total cost against raw Euclidean, DTW and nearest-neighbor baselines |
| GERML-H03 | Separate method qualification reduces invalid transfer | Compare similarity-only retrieval with qualification-aware retrieval on labeled transfer cases |
| GERML-H04 | Residual-driven adaptation improves local method performance | Compare fixed methods with versioned adaptation on chronological held-out episodes |
| GERML-H05 | Plugin boundaries preserve domain-specific constraints | Inject incompatible units, missing authority and unavailable evidence; measure unsafe acceptance and abstention |
| GERML-H06 | Cross-plugin learning can identify reusable structural improvements | Transfer one validated component to a second domain and compare against a domain-only baseline |

Begin with synthetic episodes and deterministic tests. Next implement two plugins with the same skeleton and independent evaluators. Introduce differential indexing and compare against exhaustive search. Then add qualification records, versioned adaptations, and chronological evaluation. Finally explore distributed Brain Unit cooperation.

All real-data tests must preserve as-of-time evidence, include unsuccessful episodes, separate tuning from evaluation, and report uncertainty. No comparative advantage is asserted in advance. A negative result may indicate that the shared abstraction is too broad or that its overhead exceeds its benefit.

## 16. Open residuals and research relay

| Priority | Open direction |
|---|---|
| P0 | Discover the smallest stable shared event-residual interface |
| P0 | Establish anchor correspondence and normalization qualification across objects |
| P0 | Distinguish reusable structural methods from domain-specific response methods |
| P0 | Develop executable Two-Ways CCC qualification contracts |
| P0 | Design intervention verification with counterfactual and preservation constraints |
| P1 | Study adaptive differential trees and secondary index compensation economics |
| P1 | Learn when to extract a shared component from multiple specialized plugins |
| P1 | Organize collective method learning through independent Brain Units |

The planned GERML Relay Piece in MCPMA-2027 should own the detailed shared skeleton and plugin engineering experiments. CORI retains responsibility for collective inertia, subject preservation, actionability, and response verification. The relay directory identifier is intentionally left open until the MCPMA repository's existing numbering is checked.

Connections to NCII concern conditional inheritance; MET concerns generation, execution and verification; FIU concerns composable flow intelligence units; SISL concerns secondary structures; DSMEI and BUSI concern cross-system calls and collective learning; EFI concerns open-ended but controlled intelligence growth. These are proposed research connections, not assertions of completed integrations.

## 17. Conclusion

GERML offers a path from a collection of specialized pattern-search and response algorithms toward a growing ecology of shared structural methods and professional object plugins. Its central discipline is to generalize computational responsibilities without erasing the conditions that give domain methods their meaning.

The most valuable outcome may not be a single universal algorithm. It may be an increasingly capable architecture for discovering what can be shared, what must remain specialized, what can be conditionally inherited, and what must be learned anew.

**A shared algorithm skeleton should grow through evidence of reusable intelligence, not through the premature elimination of domain differences.**

---

### Repository navigation

- Previous: [CORI-015 — Two-Ways CCC and Conditional Method Inheritance](CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md)
- Next: [CORI-017 — Growing Response Methods and Outcome Verification](CORI-017-Growing-Response-Methods-and-Outcome-Verification.md)
- Related: [CORI-007 — Event Sequence and Anchor-Relative Encoding](CORI-007-Event-Sequence-and-Anchor-Relative-Encoding.md)
- Related: [CORI-014 — Two-Phase Localization and Mountain-Echo](CORI-014-Two-Phase-Localization-and-Mountain-Echo.md)
- Engineering: [SPEC-006 — Response Method and Inheritance Contract](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md)
- Research: [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- Relay: [Research Relay](../relay/README.md)

*Repository links anticipate the planned v0.1.0 structure; companion files and figures may still be under preparation.*
