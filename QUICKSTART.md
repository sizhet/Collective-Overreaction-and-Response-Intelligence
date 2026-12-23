# CORI — Quickstart

**Collective Overreaction and Response Intelligence (CORI)**  
DBM-SI No. 119 | v0.1.0 | December 22, 2026

*From Collective Inertia and Subject Preservation to Differential Archiving, Growing Response Methods, and Multi-Perspective Intelligence Ecology*

## 1. Start with one episode, not an entire intelligence system

Imagine a shortage announcement that causes customers to queue and businesses to order extra inventory. A clarification arrives, but the pressure persists. One business benefits from the additional demand; another suffers from delayed deliveries; a third suffers the same delay but has access to an alternative supplier.

CORI asks four different questions: What happened? What matters to this particular subject? What response is qualified under its constraints? What can be learned from the outcome?

The objective is not to eliminate all collective inertia. Useful persistence can preserve coordination and accumulated intelligence. The objective is to localize subject-specific harm, qualify a useful response, and preserve or enlarge future response capacity.

This guide is a synthetic, executable teaching example, not a deployed decision system or an empirical demonstration of comparative advantage. No real-world intervention is authorized.

## 2. Choose your entry point

| Goal | Start here |
|---|---|
| Understand the story | [EX-001](examples/EX-001-A-Simple-Story-of-Collective-Overreaction.md) |
| Measure a response | [EX-002](examples/EX-002-Reference-Channel-and-Residual-Measurement-Lab.md) |
| Understand subject-specific harm | [EX-003](examples/EX-003-Benign-and-Harmful-Inertia-Lab.md) |
| Compare response locations | [EX-004](examples/EX-004-Object-Link-and-Subject-Response-Lab.md) |
| Build a learning loop | [EX-010](examples/EX-010-End-to-End-Growing-Response-Intelligence.md) |
| Design an experiment | [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) |

For the runnable example, use Python 3.10 or later. No external libraries, market data, credentials, or network access are required. Copy the single Python block in Section 6 into `cori_quickstart.py`, then run `python3 cori_quickstart.py` in a terminal. The script is a teaching fixture, not an additional required repository asset.

## 3. Represent the episode

Use the synthetic pressure index from EX-003. The reference channel is stipulated as [90, 110], and the clarification arrives on day 3. For observed value y and channel [L,U], the signed residual is y-U above U, y-L below L, and zero inside the channel.

| Day | Observed | Signed residual |
|---:|---:|---:|
| 0 | 100 | 0 |
| 1 | 130 | 20 |
| 2 | 160 | 50 |
| 3 | 150 | 40 |
| 4 | 140 | 30 |
| 5 | 120 | 10 |
| 6 | 105 | 0 |

Using left-hold integration over daily intervals [0,6), positive residual area is 150 index-days. Over [3,6), the post-clarification area is 80 index-days. This latter quantity is a persistence proxy, not proof of a causal inertia mechanism. A reference channel is a model, not an oracle. Nonzero residual does not establish irrationality; zero residual does not establish safety.

For an initial event encoding, record TRIGGER (day 1, announcement assumed at that observation), PEAK (day 2, confirmed retrospectively), RE-ANCHOR (day 3, clarification anchor), and STABILIZATION (day 6, provisional return to channel). RE-ANCHOR here changes the measurement anchor, not the reference bounds. A production extractor must distinguish event occurrence from confirmation time and require a persistence criterion before declaring stabilization. Adjacent deltas are [30,30,-10,-10,-20,-15]; anchor-relative observed deltas from day 3 are [0,-10,-30,-45]. These are different measurements.

## 4. Differentiate subjects before choosing a response

Let the persistence proxy I be 80. For this example only, net harm is I times (exposure rate minus benefit rate). Rates convert index-days into common modeled loss units. Negative net harm denotes a net benefit.

| Subject | Exposure | Benefit | Net harm | Alternative supplier |
|---|---:|---:|---:|---|
| A | 0.2 | 0.5 | -24 | Not needed for this task |
| B | 0.8 | 0.1 | 56 | Unavailable |
| C | 0.8 | 0.1 | 56 | Available in the scenario |

Consequence and actionability are separate axes. A may preserve useful inertia; B and C experience identical modeled harm but have different response opportunities. Unavailable is not equivalent to harmless, and unknown is not equivalent to unavailable.

Actionable Harmful Inertia Localization (AHIL) progressively filters collective inertia by subject linkage, harm, causal evidence and qualified actionability. The synthetic fixture stipulates effects; a real implementation must obtain independent causal and operational evidence.

## 5. Compare response locations

For subject C, assume a budget of 20 loss units, a downside limit of 60 loss units, and a two-day response window. Compare no action, changing the object (queue), changing the link (supplier), and changing the subject (production schedule).

| Method | Remaining harm | Cost | Risk charge | Total modeled loss | Advantage vs. no action |
|---|---:|---:|---:|---:|---:|
| Observe | 56 | 0 | 0 | 56 | 0 |
| Object | 15 | 30 | 8 | 53 | 3 |
| Link | 20 | 12 | 5 | 37 | 19 |
| Subject | 32 | 8 | 4 | 44 | 12 |

The risk charge is a stipulated incremental cost, not a probability or a second count of the same harm. Downside is a separate hard constraint. The object method fails budget, authority and downside checks despite positive point advantage. Link and subject methods are candidates only. No action remains a baseline, not an inherited intervention method. Effects of combined methods must be evaluated jointly rather than added mechanically.

## 6. Run the smallest response-intelligence loop

```python
from dataclasses import dataclass, replace
from math import isclose


def residual(y, low, high):
    if low > high:
        raise ValueError("Invalid reference channel")
    return y - high if y > high else y - low if y < low else 0


observed = [100, 130, 160, 150, 140, 120, 105]
r = [residual(y, 90, 110) for y in observed]
area = sum(max(0, x) for x in r[:-1])
inertia = sum(max(0, x) for x in r[3:-1])


def harm(exposure, benefit):
    return inertia * (exposure - benefit)


baseline = harm(0.8, 0.1)


@dataclass(frozen=True)
class Method:
    name: str
    remaining: float
    cost: float
    risk: float
    downside: float
    days: int
    permission: bool | None
    rollback: bool | None
    evidence: bool | None

    @property
    def loss(self):
        return self.remaining + self.cost + self.risk

    @property
    def advantage(self):
        return baseline - self.loss


def screen(m, budget=20, limit=60, window=2):
    if (m.cost > budget or m.downside > limit or m.days > window
            or m.permission is False or m.rollback is False
            or m.evidence is False or m.advantage <= 0):
        return "REJECT"
    if None in (m.permission, m.rollback, m.evidence):
        return "DEFER"
    return "CANDIDATE"


methods = [
    Method("Object", 15, 30, 8, 70, 2, False, True, True),
    Method("Link", 20, 12, 5, 52, 1, True, True, True),
    Method("Subject", 32, 8, 4, 58, 2, True, True, True),
]
assert r == [0, 20, 50, 40, 30, 10, 0]
assert (area, inertia) == (150, 80)
assert residual(80, 90, 110) == -10
assert isclose(harm(0.2, 0.5), -24)
assert isclose(baseline, 56)
assert [screen(m) for m in methods] == ["REJECT", "CANDIDATE", "CANDIDATE"]
assert [m.loss for m in methods] == [53, 37, 44]
assert screen(replace(methods[1], evidence=None)) == "DEFER"
assert screen(methods[1], budget=10) == "REJECT"

print("Residuals:", r)
print("Areas:", area, inertia)
for m in methods:
    print(m.name, screen(m), f"loss={m.loss:g}",
          f"advantage={m.advantage:g}", "authorized=False")

# A hypothetical verification record, not an observed experiment.
predicted_loss, simulated_loss = 37, 42
prediction_residual = simulated_loss - predicted_loss
assert prediction_residual == 5
print("Simulated prediction residual:", prediction_residual)
```

Expected output:

```text
Residuals: [0, 20, 50, 40, 30, 10, 0]
Areas: 150 80
Object REJECT loss=53 advantage=3 authorized=False
Link CANDIDATE loss=37 advantage=19 authorized=False
Subject CANDIDATE loss=44 advantage=12 authorized=False
Simulated prediction residual: 5
```

The fixture's permission flag represents a stipulated prerequisite, not execution authorization. CANDIDATE is a preliminary screen result, not a sixth inheritance disposition. The full contract distinguishes FULL, PARTIAL, CONDITIONAL, DEFER and REJECT; even FULL inheritance does not authorize execution.

## 7. Change one thing at a time

Try lowering the budget to 10, removing the supplier evidence, or shortening the window to one day. Then restore each variable before changing another. Observe how the candidate set changes even when the object trajectory remains fixed. To model subject B, set the link prerequisite to unavailable (False), then compare it with unresolved (None). Do not infer that all other methods are available to B without checking its own profile.

The key engineering lesson is that actionability is a function of subject, method, evidence, resources and time. It can grow through preparation, new links and cooperation, not just through a change in the external object.

## 8. Add historical intelligence incrementally

Start with a linear scan of a few synthetic episodes. Store episode ID, as-of time, reference version, event sequence, anchor features, subject profile, method version and outcome evidence. Keep shared episode identity separate from perspective-specific representations.

Next introduce differential archiving and the MCPMA-inspired progressive search: event sequence filtering, anchor-relative framing, then fine matching. The first two stages form inexpensive candidate localization; fine matching refines the survivors. Compare recall and total lifecycle cost against exact search, Euclidean distance and DTW. A cell boundary can hide a relevant neighbor; measure that failure before introducing SISL compensation. A similar episode is only a retrieval result, never automatic method qualification.

Read [EX-005](examples/EX-005-Event-Residual-Differential-Archive-Lab.md) and [EX-006](examples/EX-006-Historical-Response-Method-Inheritance-Lab.md). Apply Two-Ways CCC to preserve both supporting and excluding evidence. Record the inheritance disposition, its scope and missing prerequisites separately from authorization.

## 9. Turn a response into a growing method

The simulated loss of 42 in Section 6 differs from the predicted 37 by +5. This is a prediction residual, not proof of execution failure or a causal effect. Keep execution, prediction, comparative-effect and qualification residuals distinct. A comparative-effect residual requires an independently justified baseline or counterfactual; an execution residual requires a trace of planned versus actual operations.

Create a child method proposal that changes one component, such as supplier capacity verification. Preserve the parent version, changed component, triggering residual, expected benefit, failure boundary and rollback policy. Evaluate parent and child on matched episodes with held-out cases. Retain failed children as negative evidence; do not automatically promote a child because it is newer.

MET (Method Evolution and Transfer) separates generation, execution and verification. MTE (Minimal Threshold Evolution) concerns local viability thresholds and selection, not a guarantee of global optimality. Together they motivate controlled method growth without equating survival with superiority.

## 10. Expand through GERML and collective learning

Generalized Event-Residual Method Learning (GERML) proposes a shared skeleton for encoding, reference construction, residuals, archiving, localization, qualification, generation, execution, verification and inheritance. Its nine plugin responsibilities are Object Adapter, Event Extractor, Anchor Selector, Reference Builder, Residual Encoder, Perspective Provider, Response Method Provider, Outcome Evaluator and Constraint Provider.

Start by replacing one plugin, not by porting an entire financial algorithm into a supply chain. Independently test infrastructure reuse, structural method reuse and domain method reuse. CORI retains domain-specific causal, rights and subject-preservation responsibilities.

For collective learning, begin with two autonomous Brain Units exchanging capability and evidence profiles. Use caller-side mapping, progressive handshaking and Calling–Echoing–Grouping–Recalling. Preserve independent evidence and unresolved disagreement. Pairwise alignment need not produce a global common score; Unaligned AND can retain heterogeneous qualified constraints. No cooperation contract automatically grants intervention authority.

See [CORI-016](papers/CORI-016-Generalized-Event-Residual-Method-Learning.md), [EX-009](examples/EX-009-Financial-Brain-Unit-Society-Lab.md) and [SPEC-008](specs/SPEC-008-Multi-BU-Response-and-Learning-Protocol.md).

## 11. Know when to advance

| MVP | Minimum next deliverable |
|---|---|
| 0–1 | Reproducible episode fixture and signed residual tests |
| 2 | Search benchmark with recall and lifecycle costs |
| 3–4 | Subject profiles, hard gates, counterfactual and authorization separation |
| 5 | Versioned parent-child methods and independent outcome evaluation |
| 6 | Matched cross-domain plugin transfer experiment |
| 7 | Equal-resource multi-BU cooperation benchmark |

These are proposed milestones, not completed implementation claims. The separate empirical track uses as-of-time data, out-of-sample tests, realistic costs, uncertainty and failure records. Consult [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md), [Baselines](research/BASELINES-AND-RELATED-WORK.md) and the [Open Residuals](research/OPEN-RESIDUALS-AND-RELAY.md) before claiming superiority.

## 12. Your first contribution

A useful contribution can be a counterexample, a better reference channel, a missed archive neighbor, an explicit qualification boundary, or a reproducible negative result. Record the relevant hypothesis, fixture and method versions, information cutoff, baseline, metric, uncertainty and failure conditions. Preserve the distinction between a proposed design (E0), formal support (E1), synthetic demonstration (E2) and empirical evidence (E3–E5).

Return to the [README](README.md) for the full research map. The smallest independently verifiable loop is enough to begin; its residuals, not the ambition of the architecture, should determine the next increment of intelligence.
