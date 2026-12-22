# CORI-019 — Perspective-Specific Comparative Advantages

**Collective Overreaction and Response Intelligence (CORI)**  
Part V — Multi-Perspective Financial Intelligence and Growing Method Ecology  
Version: v0.1.0 | December 22, 2026  
Status: Research proposal and engineering framework; experimental validation pending.

![Five financial intelligence perspectives](../figures/Fig-013-Five-Financial-Intelligence-Perspectives.png)

## Abstract

A method that succeeds in one response environment may fail in another. Rather than treating this variation as an inconvenience to be eliminated through global ranking, CORI proposes organizing it as a source of growing intelligence. Comparative advantage is represented as a conditional relationship among a method, a subject, a perspective, a granularity, a historical environment, a baseline, and qualified outcome evidence. Five financial intelligence perspectives introduced in CORI-018 provide a motivating example: business value, reflexivity, macro-cycle organization, statistical residuals, and portfolio exposure. Their differences suggest a multi-perspective differential archive in which local methods, qualification boundaries, and unresolved residuals can accumulate independently. Pairwise alignment, Two-Ways CCC, Unaligned AND, and uncertainty-aware scoring support selective comparison without requiring universal commensurability. The proposed architecture connects conditional method inheritance to collective method learning and Minimal Threshold Evolution (MTE). It is not a claim that these financial approaches have been empirically ranked or that their proprietary algorithms have been reconstructed.

**Keywords:** comparative advantage, perspective, granularity, differential tree, method qualification, Two-Ways CCC, Unaligned AND, MTE, collective learning.

## 1. A simple story: five useful answers to one question

Imagine that a manufacturer faces a sudden increase in the price of a critical material. Five advisers examine the same event. One studies the long-term productive value of suppliers. Another examines whether fear and purchasing behavior reinforce each other. A third studies credit conditions and the economic cycle. A fourth searches for recurring short-term patterns. A fifth examines the manufacturer's total exposure and ability to withstand disruption.

All five can contribute useful intelligence without answering the same question. A long-term valuation argument cannot establish that tomorrow's delivery will arrive. A short-term statistical signal cannot establish that the supplier is economically sustainable. A portfolio exposure assessment may recommend reducing dependence even when the material price is justified.

The manufacturer does not need a universal winner. It needs to know which advice is relevant to its current responsibilities, which methods can be executed, and which combinations preserve its future choices.

This is the practical starting point of perspective-specific comparative advantage.

## 2. From global ranking to conditional comparison

A global ranking normally assumes a common objective, a common evaluation horizon, and comparable constraints. Such a ranking can be useful when those assumptions are justified. It becomes misleading when the objects being ranked perform different intelligence responsibilities.

CORI uses comparative advantage in an operational, conditional sense: an improvement relative to an explicitly declared alternative under specified conditions. This usage is not identical to the classical economic theory of comparative advantage based on opportunity cost. Opportunity cost nevertheless remains relevant when allocating limited intelligence resources.

Let a comparison context be

`K = (S, P, G, T, C, E_t, B)`

where S is the subject, P the perspective, G the structural granularity, T the evaluation horizon, C the constraints and environmental conditions, E_t the information available at decision time t, and B the baseline method.

For a qualified method m, define a candidate advantage:

`A(m | K) = E[L(B) - L(m) | E_t, K]`

L is a declared loss function incorporating relevant costs and consequences without double counting. Positive values favor m relative to B. Negative values favor B. Where consequences cannot responsibly be expressed in common units, retain a vector of measures and a partial comparison instead.

The expectation is an estimate, not proof of a causal benefit. For interventions, identification of the counterfactual requires separate evidence. An observed favorable outcome alone is insufficient.

A method record must therefore answer three questions: where does it help, relative to what, and how confidently do we know?

## 3. Five perspectives as a research laboratory

The following classification extends CORI-018. These are research abstractions inspired by publicly associated approaches, not exhaustive descriptions of individuals or institutions.

| Perspective | Candidate reference | Candidate residual | Typical qualification question |
|---|---|---|---|
| Business value | Range of sustainable business value | Price relative to value | Is the valuation still credible under changed fundamentals? |
| Reflexivity | Conditional belief–behavior–reality trajectory | Reinforcing or reversing feedback | Is the feedback mechanism still operating? |
| Macro-cycle | Conditional economic and credit regime | Departure from regime expectations | Has the regime changed? |
| Statistical residual | Estimated conditional distribution or pattern | Local statistical deviation | Does the signal survive costs and out-of-sample tests? |
| Portfolio exposure | Subject-specific risk and capacity envelope | Exposure outside acceptable bounds | Can the subject withstand adverse joint outcomes? |

These perspectives are associated in CORI-018 with Warren Buffett, George Soros, Ray Dalio, Jim Simons, and BlackRock respectively. BlackRock is an institution with multiple businesses and strategies, not an individual investor. The table neither ranks their returns nor implies that each uses only one perspective.

A single episode can enter all five archives. It can be relevant to one perspective and uninformative to another. Such differences should be recorded rather than averaged away.

## 4. Granularity is part of method intelligence

Perspective determines what is examined. Granularity determines the resolution at which it is examined. A daily price deviation, a multi-month credit transition, and a multi-year change in productive capacity may coexist in one episode.

Temporal granularity includes observation intervals, event duration, and decision horizon. Structural granularity includes individual assets, firms, sectors, networks, portfolios, and economies. Event granularity includes individual VIP events, event sequences, and complete response episodes.

A method can be qualified at one resolution and unqualified at another. Aggregation may conceal a short-lived harmful exposure; disaggregation may introduce noise or destroy the meaning of a collective measure. A longer horizon does not automatically make a method more rational.

CORI therefore stores the resolution, aggregation operator, time support, and uncertainty alongside each measure. Cross-granularity transfer is a method requiring qualification, not an automatic change of units.

## 5. Differential tree nodes as local intelligence habitats

Following CORI-013, each perspective can maintain its own differential tree. A node represents a region of qualified structural similarity under a declared partition and metric. It may contain historical episodes, candidate methods, failure evidence, local reference models, and links to neighboring regions.

A node is not a permanent category of truth. Its boundaries are engineering choices that may change as evidence grows. A method may belong to several nodes, and a node may support several competing methods.

A useful local method record contains:

- Positive evidence of capability and the conditions under which it was obtained.
- Negative evidence, including failures, exclusions, and known incompatibilities.
- Unknown conditions and unresolved uncertainty.
- The cost of execution, verification, and continued maintenance.
- Links to related nodes and alternative methods.

Node intelligence grows when it improves both its response capabilities and its understanding of their boundaries. Secondary structures from SISL may compensate for partition boundaries where nearby relevant episodes are otherwise missed.

## 6. Pairwise alignment before comparison

Two methods should not be compared numerically merely because both return numbers. CORI proposes a pairwise alignment contract identifying the dimensions on which a comparison is meaningful.

A contract declares the shared subject or compatible subject classes, objective, horizon, baseline, units, information cutoff, resource constraints, and uncertainty treatment. It also records dimensions that remain unaligned.

For example, two short-term inventory scheduling methods may be compared by total disruption cost over seven days. A long-term supplier valuation method and a seven-day scheduling method may instead be complementary. Forcing both into the same cost ranking would hide their different responsibilities.

Pairwise alignment is local. If A aligns with B on cost, and B aligns with C on resilience, it does not follow that A aligns with C on either dimension. A graph of alignment contracts is more faithful than assuming a universal comparison space.

## 7. Two-Ways CCC and qualification residuals

Two-Ways CCC provides a proposed structural interface for finding both common qualified evidence and directional differences between a historical method context and a target context.

The positive direction identifies inherited prerequisites, comparable evidence, and useful capabilities. The negative direction identifies missing prerequisites, incompatible conditions, counterexamples, and conditions that invalidate a comparison. Unknown evidence must remain unknown rather than being treated as a confirmed negative or positive.

For method inheritance, the source-to-target direction asks which source capabilities remain usable. The target-to-source direction asks which target requirements are not covered by the source method. The resulting qualification residual can drive adaptation, a new method branch, or a decision to defer.

A high episode similarity score must not override a hard preservation constraint. A statistically familiar pattern may still be unsuitable when liquidity, authority, resources, or execution conditions differ.

## 8. Unaligned AND and uncertainty-aware scoring

Multiple perspectives may contribute conditions without sharing a numerical scale. A subject might require that a proposed action satisfy an exposure limit AND a resource constraint AND an independently verified operational prerequisite. These predicates can be evaluated in their native spaces.

CORI inherits the Unaligned AND concept from RIMTE-SI as a candidate mechanism for such combinations. It does not imply that arbitrary heterogeneous scores can be multiplied or averaged. For a mandatory condition, false blocks qualification; unknown defers qualification unless an explicitly authorized conservative fallback exists.

After mandatory gates, a Scoring Tree with Uncertainty can organize softer criteria. Each leaf carries a measure, unit, direction of preference, evidence provenance, and uncertainty. Aggregation is allowed only within declared comparable groups. Correlated evidence should not be counted as independent confirmation.

The output can be a partial order, a set of nondominated methods, or a qualified choice under a declared policy. A single score is optional, not the objective of the architecture.

## 9. A synthetic numerical laboratory

Consider a seven-day supply disruption. The baseline expected loss is 100 cost units. The following candidate methods are evaluated under the same illustrative loss definition. All figures are invented for teaching purposes.

| Method | Remaining disruption loss | Execution cost | Additional risk allowance | Total | Advantage |
|---|---:|---:|---:|---:|---:|
| Baseline | 100 | 0 | 0 | 100 | 0 |
| A: reschedule | 65 | 10 | 5 | 80 | 20 |
| B: alternate supplier | 45 | 20 | 10 | 75 | 25 |
| C: emergency stock | 30 | 55 | 25 | 110 | -10 |

B appears preferable on the aligned seven-day cost measure. Suppose, however, that the subject has a hard immediate expenditure limit of 15 units. B and C fail that gate; A remains qualified. The comparison changes because the subject changes, not because the historical episode changes.

Suppose further that a longer-horizon business-value perspective identifies a potential supplier development project. Its benefits occur over a year and are not estimated in the table. It should remain unaligned with the seven-day ranking until a justified common evaluation contract is established.

If B's estimated total loss has an interval of [60, 115] and A's interval is [70, 90], the intervals overlap. The point estimates do not establish robust superiority. A decision may require further evidence or a conservative policy. These illustrative intervals have no claimed statistical coverage.

## 10. Minimal executable illustration

The following Python example implements only the aligned cost calculation and a hard qualification gate. It is not a full Two-Ways CCC or Scoring Tree implementation.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Method:
    name: str
    remaining_loss: float
    execution_cost: float
    risk_allowance: float
    prerequisite: bool | None = True

    @property
    def total(self):
        return self.remaining_loss + self.execution_cost + self.risk_allowance

methods = [Method('A', 65, 10, 5),
           Method('B', 45, 20, 10),
           Method('C', 30, 55, 25)]

def qualify(m, budget):
    if m.prerequisite is False or m.execution_cost > budget:
        return 'reject'
    if m.prerequisite is None:
        return 'defer'
    return 'qualified'

def select(methods, budget, baseline=100):
    candidates = [(baseline - m.total, m.name) for m in methods
                  if qualify(m, budget) == 'qualified' and m.total < baseline]
    return max(candidates, default=(0, 'baseline'))

assert select(methods, 100) == (25, 'B')
assert select(methods, 15) == (20, 'A')
assert select(methods, 0) == (0, 'baseline')
assert qualify(Method('D', 20, 5, 0, None), 15) == 'defer'
```

The example intentionally avoids combining unaligned horizons. A production system would also need evidence snapshots, uncertainty propagation, counterfactual estimation, and execution authorization.

## 11. A comparative advantage record

A proposed extension to the Financial Method and Evidence Registry (FIMER) is illustrated below. Field names are provisional and should be reconciled with the repository specifications before implementation.

```yaml
record_id: CA-DEMO-001
method_id: DEMO-RESCHEDULE-A
perspective: operational-continuity
node_id: DEMO-SUPPLY-DISRUPTION-01
granularity:
  object: manufacturing-site
  observation_interval: day
  evaluation_horizon_days: 7
subject_profile: DEMO-SUBJECT-01
baseline: no-additional-response
information_cutoff: synthetic-decision-time
measure:
  unit: synthetic-cost-unit
  baseline_loss: 100
  candidate_loss: 80
  estimated_advantage: 20
qualification:
  required_budget: 10
  available_budget: 15
  disposition: qualified-in-illustration
  unknowns: [real-world-causal-effect]
alignment:
  comparable_dimensions: [seven-day-total-cost]
  unaligned_dimensions: [long-term-supplier-value]
evidence_provenance: synthetic-teaching-example
validation_status: illustrative-only
```

The record should be versioned. New evidence may revise the estimated advantage, restrict inheritance, or invalidate the node association without deleting the historical record.

## 12. From local advantage to collective method learning

A Financial Brain Unit Society can distribute the five perspectives among specialized Brain Units. Each unit maintains its own reference structures, methods, evidence standards, and failure boundaries. A caller uses Mountain-Echo to request relevant local intelligence, with caller-side perspective mapping and Digital Handshaking where necessary.

An echo should state what responsibility it addresses, what evidence supports it, what remains uncertain, and whether it proposes observation, adaptation, or intervention. The caller must not interpret silence as agreement. Conflicting echoes may reveal a new qualification residual rather than a defect requiring immediate consensus.

The society can learn from the differences between its members. A statistical unit may identify a pattern that prompts a reflexivity unit to investigate a feedback mechanism. A portfolio unit may identify a preservation constraint that prompts a method unit to generate a lower-cost alternative. A verification unit can test whether the resulting composition actually improves outcomes.

This is collective method learning, not merely collective prediction or voting.

## 13. MTE selection and method ecology

Minimal Threshold Evolution (MTE) suggests a research hypothesis: heterogeneous methods may persist because they cross different local viability thresholds, rather than because one is globally optimal. A method that is adequate for a narrow responsibility can accumulate experience, improve its boundaries, and become a component of a larger method structure.

Persistence is not proof of superiority. Historical survival may reflect luck, access to resources, institutional protection, or selection bias. A method ecology must preserve failure evidence and distinguish observed persistence from validated comparative advantage.

Method Evolution and Transfer (MET), distinct from MTE, provides the generation–execution–verification organization through which local methods can be adapted and tested. Together these ideas suggest an open ecology in which specialization, cooperation, competition, and conditional inheritance coexist.

## 14. Proposed algorithm skeleton

```text
INPUT: target episode, subject profile, evidence snapshot, budget
1. Declare subject preservation constraints and decision responsibilities.
2. Encode the episode under each qualified perspective and granularity.
3. Localize relevant differential nodes and request qualified echoes.
4. Retrieve candidate methods and their positive/negative evidence.
5. Apply Two-Ways CCC to source and target qualification conditions.
6. Reject incompatible methods; defer unresolved critical conditions.
7. Construct pairwise alignment contracts for remaining candidates.
8. Apply native-space mandatory predicates using Unaligned AND.
9. Compare aligned measures with uncertainty; retain unaligned evidence.
10. Select, compose, or abstain under an authorized response policy.
11. Verify execution and outcomes against declared baselines.
12. Archive evidence, update qualification boundaries, and propose growth.
OUTPUT: qualified response candidates, comparison graph, open residuals
```

The algorithm may return no qualified method. Abstention is a legitimate outcome, particularly when preservation constraints cannot be established. The cost of additional localization and evidence acquisition must also be considered.

## 15. Testable hypotheses and validation

| ID | Hypothesis | Proposed test |
|---|---|---|
| CA-H01 | Local qualification improves method selection over global ranking in heterogeneous contexts. | Compare held-out loss and constraint violations. |
| CA-H02 | Explicit granularity reduces inappropriate method transfer. | Ablate horizon and resolution metadata. |
| CA-H03 | Two-Ways CCC improves detection of incompatible inheritance. | Measure false qualification and missed valid transfer. |
| CA-H04 | Unaligned AND preserves hard constraints better than unconstrained weighted scoring. | Compare violation rates under matched candidate sets. |
| CA-H05 | Multi-perspective archives improve useful candidate coverage at acceptable cost. | Measure recall, latency, maintenance cost, and outcome quality. |
| CA-H06 | Qualified cross-unit cooperation improves method growth over isolated units in some tasks. | Compare new validated methods and total learning cost. |

Use synthetic episodes first, followed by point-in-time historical data with chronological train/test separation. Compare against global scoring, single-perspective nearest neighbors, independent specialist policies, and simple rule-based gates. Include failed methods, transaction or execution costs, capacity constraints, regime shifts, and uncertainty calibration. Evaluate the incremental benefit of each structural component rather than attributing all improvement to the complete framework.

## 16. Open research residuals and relay directions

| Priority | Direction | Open question |
|---|---|---|
| P0 | Conditional advantage representation | What is the smallest useful context contract? |
| P0 | Pairwise alignment | How can mappings be learned and independently qualified? |
| P0 | Uncertainty-aware comparison | How should correlated and incomplete evidence propagate? |
| P0 | Node-level qualification | When should a method boundary trigger a split or secondary structure? |
| P1 | Multi-granularity transfer | Which measures survive aggregation and which require new methods? |
| P1 | Computational economics | When does specialist cooperation justify its communication cost? |
| P1 | MTE method ecology | Can local viability thresholds explain diversity beyond selection bias? |
| P1 | Collective method learning | How can complementary methods be composed without erasing disagreement? |

These directions are invitations to independent research. They are not claims of established algorithmic superiority. Related areas include multi-criteria decision analysis, Pareto optimization, case-based reasoning, ensemble learning, risk management, and distributed decision systems. A systematic comparison with these baselines remains necessary.

## 17. Conclusion

The higher form of method comparison is discovering the conditions under which methods possess comparative advantage. The higher form of method organization is using these differences to support collective learning.

CORI proposes that comparative advantage be archived as conditional, local, evidence-bearing intelligence. Perspective-specific differential trees preserve specialization; pairwise alignment enables justified comparisons; Two-Ways CCC identifies inheritance boundaries; Unaligned AND preserves independent requirements; and uncertainty-aware verification supports method growth.

The objective is not to build a universal winner among financial intelligence machines. It is to build an open intelligence ecology capable of discovering, qualifying, inheriting, composing, and improving specialized methods while preserving the subject's evolutionary freedom.

---

**Research navigation**

- Previous: [CORI-018 — Five Financial Intelligence Machines](CORI-018-Five-Financial-Intelligence-Machines.md)
- Next: [CORI-020 — Reflexivity and Endogenous Reference Residuals](CORI-020-Reflexivity-and-Endogenous-Reference-Residuals.md)
- Foundations: [CORI-008](CORI-008-Multi-Perspective-and-Multi-Granularity-Response-Measures.md), [CORI-013](CORI-013-Multi-Perspective-Differential-Archiving.md), [CORI-015](CORI-015-Two-Ways-CCC-and-Conditional-Method-Inheritance.md), [CORI-017](CORI-017-Growing-Response-Methods-and-Outcome-Verification.md)
- Registry: [Financial Method and Evidence Registry](../registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json)
- Relay: [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

Repository links refer to the planned v0.1.0 structure; their targets may not yet exist during authoring.
