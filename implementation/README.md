# CORI Implementation Laboratory

**Collective Overreaction and Response Intelligence (CORI)**  
*From a minimal event-residual kernel to growing subject-centric response methods*  
DBM-SI No. 119 · v0.1.0 · December 22, 2026

**Status:** Proposed implementation architecture and experimental entry point. This directory is not a completed software package, production trading system, or autonomous intervention service. The executable teaching kernel below is deliberately small; it does not implement the full specifications.

## 1. Start with one independently verifiable loop

A collective purchasing surge persists after a shortage announcement is clarified. One supplier benefits, while two buyers suffer different consequences. One buyer has an alternative supply link; the other does not. The observed collective trajectory is identical for all three subjects, but the appropriate response is not.

The first implementation should answer five questions: What deviates from a declared reference? Which subject is affected? Which interaction link carries that effect? Which response is qualified under current constraints? What independently observable outcome would justify retaining or revising the method?

Begin with [QUICKSTART](../QUICKSTART.md) and [EX-003](../examples/EX-003-Benign-and-Harmful-Inertia-Lab.md). Read the [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md) before expanding the laboratory. The objective is not to implement every structural algorithm at once, but to grow independently testable intelligence responsibilities.

## 2. Implementation boundaries

- Preserve raw observations, timestamps, units, reference versions and evidence availability times.
- A response residual is not proof of irrationality, causal harm or a profitable opportunity.
- Separate subject impact from actionability. Beneficial or neutral inertia need not be removed.
- Separate localization, method qualification, authorization, execution and outcome verification.
- Never compensate for a failed hard constraint with a high aggregate score.
- Treat missing mandatory evidence as unresolved, not as positive evidence or a zero measurement.
- Preserve failed methods and counterexamples alongside successful ones.
- MTE means **Minimal Threshold Evolution**; MET means **Method Evolution and Transfer**. Local viability and selection under MTE are distinct from the generation, execution and verification responsibilities of MET.

## 3. Proposed lightweight directory structure

The following is a suggested future layout, not a listing of existing software. Start with a single Python file and extract modules only when independent tests or reuse justify doing so.

```text
implementation/
  README.md
  cori_lab/                  # proposed
    episodes.py              # observations, fixtures, identity
    encoding.py              # reference, residual, VIP, anchor
    archive.py               # perspectives, candidate search
    subjects.py              # links, exposure, harm, actionability
    qualification.py         # prerequisites, exclusions, constraints
    learning.py              # method lineage and verification residuals
    plugins.py               # GERML interfaces
    cooperation.py           # multi-BU contracts and evidence
  fixtures/                  # synthetic, versioned inputs
  tests/                     # arithmetic, contracts, counterexamples
  experiments/               # configurations and reproducible runs
  results/                   # manifests, metrics, negative results
```

Python 3.10+ and the standard library are sufficient for the first kernel. JSON records and deterministic functions are preferred initially. NumPy, indexing libraries, SQL engines or distributed services may be introduced when a measured bottleneck or a research question warrants them. No dependency installation is required for the example below.

## 4. Run the first kernel

Save the following as `cori_kernel.py` in a local working directory and run `python3 cori_kernel.py`. It reproduces the response arithmetic and selected hard-gate comparisons from EX-003. The losses, costs, downside bounds and permissions are stipulated synthetic inputs, not estimated effects.

```python
from dataclasses import dataclass


def residual(y, lower, upper):
    if lower > upper:
        raise ValueError("invalid reference channel")
    if y is None:
        return None
    return y - upper if y > upper else y - lower if y < lower else 0


observed = [100, 130, 160, 150, 140, 120, 105]
r = [residual(y, 90, 110) for y in observed]
# Unit-day sampling, left-hold integration on [0, 6).
area = sum(max(0, x) for x in r[:-1])
post_clarification = sum(max(0, x) for x in r[3:-1])
assert r == [0, 20, 50, 40, 30, 10, 0]
assert area == 150 and post_clarification == 80
assert residual(75, 90, 110) == -15
assert residual(None, 90, 110) is None


@dataclass(frozen=True)
class Method:
    name: str
    remaining_harm: int
    cost: int
    risk_allowance: int
    downside: int
    days: int
    permission: bool
    rollback: bool
    evidence: bool | None

    @property
    def loss(self):
        return self.remaining_harm + self.cost + self.risk_allowance


def screen(m, budget=20, limit=60, window=2, baseline=56):
    # A screening result is not a formal inheritance disposition.
    failures = []
    if m.cost > budget:
        failures.append("budget")
    if m.downside > limit:
        failures.append("downside")
    if m.days > window:
        failures.append("window")
    if not m.permission:
        failures.append("permission prerequisite")
    if not m.rollback:
        failures.append("rollback prerequisite")
    if failures:
        return "REJECT", failures
    if m.evidence is not True:
        return "DEFER", ["necessary evidence unresolved"]
    if m.loss >= baseline:
        return "REJECT", ["no positive modeled advantage"]
    return "CANDIDATE", []


methods = [
    Method("object", 15, 30, 8, 70, 2, False, False, True),
    Method("link", 20, 12, 5, 52, 1, True, True, True),
    Method("subject", 32, 8, 4, 58, 2, True, True, True),
]
assert [m.loss for m in methods] == [53, 37, 44]
assert [screen(m)[0] for m in methods] == ["REJECT", "CANDIDATE", "CANDIDATE"]
assert screen(methods[1], budget=10)[0] == "REJECT"
from dataclasses import replace
assert screen(replace(methods[1], evidence=None))[0] == "DEFER"
assert screen(methods[2], window=1)[0] == "REJECT"
print("residuals:", r, "area:", area, "inertia proxy:", post_clarification)
for m in methods:
    status, reasons = screen(m)
    print(m.name, status, "loss:", m.loss, "advantage:", 56-m.loss,
          "reasons:", reasons, "execution_authorized:", False)
```

Expected candidate losses are 37 for the link method and 44 for subject adaptation, versus a no-action baseline of 56. The object method is rejected despite a modeled improvement of 3. A positive point estimate is insufficient to establish real comparative advantage. `CANDIDATE` is a preliminary screening label, not FULL inheritance or permission to execute. The permission flag represents a stipulated prerequisite only; no action is authorized by this script. The kernel does not estimate causal harm, uncertainty, or actual intervention effects.

## 5. Eight independent implementation increments

| Stage | Minimum deliverable | Verification gate |
|---|---|---|
| MVP 0 | Seeded synthetic episodes and hidden mechanism truth | Reproducible fixtures; separate visible and evaluator-only data |
| MVP 1 | Reference channel, signed residual, VIP events and anchor deltas | Exact arithmetic; missingness and reference uncertainty preserved |
| MVP 2 | Multi-perspective archive and progressive localization | Recall and full lifecycle cost against exact search, Euclidean, kNN and DTW baselines |
| MVP 3 | Subject/link profiles, harm and actionability | Different subjects on the same episode; delayed harm and uncertain cases |
| MVP 4 | Object–Link–Subject candidate qualification | Hard gates, no-action baseline, uncertainty and separate authorization |
| MVP 5 | Versioned mother/child methods and outcome verification | Conditional inheritance and paired independent child-method evaluation |
| MVP 6 | GERML shared kernel and domain plugins | Transfer with qualified adapters; report adaptation cost and failures |
| MVP 7 | Independent cooperating Brain Units | Resource-matched collective learning, evidence independence and governance |

These are research dependency gates, not a fixed delivery schedule. A contributor can implement an isolated component using fixtures from an earlier stage. No gate is passed merely because a module or specification exists. The empirical track is separate and requires as-of-time, out-of-sample evaluation.

## 6. Contracts and intelligence responsibilities

| Contract | Implementation responsibility |
|---|---|
| [SPEC-001](../specs/SPEC-001-Collective-Response-Episode.md) | Episode identity, observation and provenance |
| [SPEC-002](../specs/SPEC-002-Reference-Channel-and-Residual-Encoding.md) | Reference versions, uncertainty and residual encoding |
| [SPEC-003](../specs/SPEC-003-VIP-Event-and-Anchor-Representation.md) | Event words, adjacent and anchor-relative deltas |
| [SPEC-004](../specs/SPEC-004-Subject-Inertia-and-Harm-Profile.md) | Subject-specific exposure, harm and actionability |
| [SPEC-005](../specs/SPEC-005-Differential-Archive-and-Localization-Interface.md) | Perspective-specific retrieval and exclusion evidence |
| [SPEC-006](../specs/SPEC-006-Response-Method-and-Inheritance-Contract.md) | Method identity, lineage, prerequisites and inheritance |
| [SPEC-007](../specs/SPEC-007-Intervention-and-Outcome-Verification.md) | Authorization boundary, execution and independent outcomes |
| [SPEC-008](../specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md) | Cooperation, semantic mapping and collective learning |

The localization pipeline should begin with exhaustive search. Then introduce event sequence search, triggering-anchor framing and fine matching. A two-phase implementation may group the first two into candidate generation and reserve exact fine verification for the second phase. Preserve neighboring-cell misses and test SISL-style compensation as a separate ablation. Similarity retrieves intelligence candidates; Two-Ways CCC evaluates positive and exclusion evidence for method inheritance.

The formal inheritance dispositions are FULL, PARTIAL, CONDITIONAL, DEFER and REJECT. Bind every disposition to the method version, subject, perspective, episode and evidence snapshot. Execution authorization remains a separate record. Preserve an explicit no-action alternative.

## 7. GERML: share the skeleton, qualify the plugins

The Generalized Event-Residual Method Learning (GERML) architecture is a candidate reusable kernel shared with MCPMA-2027. Its nine proposed plugin responsibilities are Object Adapter, Event Extractor, Anchor Selector, Reference Builder, Residual Encoder, Perspective Provider, Response Method Provider, Outcome Evaluator and Constraint Provider.

A plugin must declare input/output types, units, version, assumptions, failure boundaries and tests. Reusing an archive or event encoder does not automatically qualify a domain response method. Keep infrastructure reuse, structural algorithm reuse and domain method inheritance separate. CORI adds subject-specific causal evidence, rights, feedback and intervention qualification requirements.

See [CORI-016](../papers/CORI-016-Generalized-Event-Residual-Method-Learning.md) and [EXT-006](../extensions/EXT-006-Cross-Domain-Subject-Centric-Response-Intelligence.md). The companion MCPMA relay is a proposed cross-repository research connection; no external package or fixed relay identifier is required here.

## 8. MET and growing actionability

Implement generation, execution and verification as distinct interfaces. Generation may propose a small change to a parent method. Execution must be sandboxed for synthetic experiments and separately authorized for any real application. Verification compares outcomes with a declared baseline and retains execution, prediction, comparative-effect and qualification residuals. Where a counterfactual is not identified, report uncertainty rather than inventing an observed alternative outcome.

A child method can improve the response itself, or improve the conditions under which a response becomes available: evidence acquisition, resource preparation, alternative links or qualified cooperation. Preserve lineage and test a child against its parent under matched conditions. Do not infer learning progress from different episodes alone. See [EX-010](../examples/EX-010-End-to-End-Growing-Response-Intelligence.md) and [EXT-003](../extensions/EXT-003-Intervention-Windows-and-Actionability-Evolution.md).

## 9. Tests, baselines and evidence

Minimum regression tests should include channel boundary equality, negative residuals, missing observations, invalid intervals, reference version changes, ambiguous anchors, neighboring archive cells, beneficial inertia, harmful but unavailable responses, missing evidence, failed hard gates, stale authorization and nonadditive method composition. Test feedback scenarios in which an observed residual becomes zero while the reference deteriorates. Reference evolution is not itself a causal endogenous reference residual.

Record dataset and configuration hashes, seed, code and method versions, reference snapshot, evidence cutoff, baseline, metric definitions, uncertainty, resource budget, results and failure boundaries. Separate synthetic evidence from retrospective, prospective and replicated operational evidence. Report negative and inconclusive results. For financial experiments include transaction costs, liquidity, risk, survivorship and look-ahead controls; the [FIMER registry](../registry/FINANCIAL-METHOD-AND-EVIDENCE-REGISTRY.json) is a research seed, not a validated trading strategy collection.

Use [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md) and [Baselines](../research/BASELINES-AND-RELATED-WORK.md) to select evaluation criteria before observing results. A passing arithmetic test does not validate a social or financial hypothesis.

## 10. Contribution and release boundary

Contribute one independently testable increment: a fixture, counterexample, representation, index, qualification predicate, method component, plugin or verification experiment. Include reproduction instructions and remaining residuals. Avoid committing credentials, personal records or restricted datasets. Do not connect the laboratory to live order execution or external intervention systems without independent domain review, authorization and appropriate safeguards.

Start with the [Core Registry](../registry/CORE-CONCEPTS-AND-STRUCTURAL-ALGORITHMS.md), [Research Compass](../RESEARCH-COMPASS.md), [Open Residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) and [Relay Invitation](../RELAY-INVITATION.md). Proposed modules, empirical performance and cross-domain transfer remain open work in v0.1.0.

> Build the smallest verifiable intelligence responsibility. Preserve its qualification conditions. Let its residuals determine the next increment.
