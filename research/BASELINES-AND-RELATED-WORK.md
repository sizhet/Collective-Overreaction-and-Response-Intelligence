# CORI — Baselines and Related Work

**Collective Overreaction and Response Intelligence** | v0.1.0 | 2026-12-22

**Status:** selective research positioning and proposed benchmark design; no comparative performance claim.

## 1. Purpose and comparison boundary

CORI investigates how a subject can recognize collective response, distinguish useful from harmful inertia, localize actionable harm, and grow qualified response methods even when the collective mechanism is incompletely understood. It is not a replacement for behavioral economics, causal inference, control theory, or established search algorithms. Its proposed contribution is the organization of these responsibilities into a subject-centric, evidence-qualified and evolving intelligence architecture.

Three comparisons must remain distinct: theoretical relationship, component-level algorithmic comparison, and end-to-end operational comparison. A conceptual difference is not evidence of superior performance. A successful component benchmark is not evidence of successful intervention. Related work may become a plugin, a baseline, or both.

## 2. External theoretical foundations

| Research family | Established contribution | CORI research relationship | Boundary |
|---|---|---|---|
| Behavioral decision theory [R1] | Descriptive models of choice under risk, including reference-dependent valuation | Candidate mechanisms for heterogeneous response thresholds | Individual choice does not by itself explain collective trajectories |
| Market overreaction [R2] | Historical tests of return reversal consistent with overreaction | Event-residual archives and perspective-specific response hypotheses | Reversal is not uniquely diagnostic of irrationality or future profitability |
| Reflexivity [R3] | Feedback between participants' perceptions and the conditions they influence | Endogenous Reference Residual and evolving reference channels | Causal feedback requires identification, not merely correlated curves |
| Path dependence [R4] | Increasing returns and historical dependence can sustain selected alternatives | MTE selection, inertia and threshold debt | MTE is a proposed SI construct, not a synonym for increasing returns |
| Bounded rationality [R5] | Decision-making under computational and informational limitations | Local viability and Mechanism-Incomplete Comparative Intelligence (MICI) | Satisficing and MICI are related but not identical |
| Supply-chain bullwhip [R6] | Order variability can amplify upstream through information and operational mechanisms | Inertia–Harm Trajectory Channels and subject-specific exposure | Amplification is not necessarily irrational or harmful to every subject |
| System dynamics [R7] | Feedback, stocks, flows and delays | Dynamic reference, harm accumulation and intervention windows | A fitted simulation does not establish causal identification |
| Causal inference [R8] | Explicit assumptions for intervention and counterfactual reasoning | Separate observational localization from intervention qualification | CORI cannot infer counterfactual harm solely from similarity |

De Bondt and Thaler's historical market study [R2] and Lee, Padmanabhan and Whang's supply-chain study [R6] provide particularly relevant starting points. The former reports evidence consistent with market overreaction in its historical sample; the latter identifies mechanisms of upstream order distortion. Neither establishes CORI's proposed cross-domain comparative advantage.

## 3. Representation and localization baselines

| ID | Baseline | Fair comparison |
|---|---|---|
| BL-01 | Fixed threshold and rolling z-score | Same observations, calibration period and alert budget |
| BL-02 | Point forecast residual | Same forecast family; compare with calibrated interval reference |
| BL-03 | Exact Euclidean nearest-neighbor scan | Same normalized vectors and distance function |
| BL-04 | Dynamic Time Warping (DTW) [R9] | Same query windows, warping constraints and preprocessing budget |
| BL-05 | Indexed nearest-neighbor search | Same target recall, memory and update workload |
| BL-06 | Event sequence matching without anchor geometry | Same VIP extraction and candidate archive |
| BL-07 | Isolation Forest [R10] or calibrated anomaly detector | Same training data and false-alert budget |

For H03, compare point and channel references using coverage, interval width, false alerts and missed harmful episodes. A wider channel is not automatically better. For H04, compare VIP sequence search, triggering-anchor framing and fine matching with exact search and tuned indexing. Report candidate recall after every stage, end-to-end latency, memory, preprocessing and maintenance cost. Exact search is the retrieval oracle only for its specified metric, not an oracle for semantic relevance or method applicability.

Ablations: remove adjacent deltas, remove anchor-relative measures, disable dynamic filler, disable boundary compensation, and replace multi-perspective retrieval with a single perspective. Include shifted anchors, missing events, unequal sampling, neighboring-cell boundary cases and regime changes. Fit normalization only on information available at decision time.

## 4. Subject-centric response baselines

| ID | Baseline | Role |
|---|---|---|
| BL-08 | No action / observation only | Measures incremental value of response |
| BL-09 | Respond to every detected anomaly | Tests cost of indiscriminate response |
| BL-10 | Fixed harm threshold with subject exposure | Strong simple subject-aware comparator |
| BL-11 | Rule-based mitigation | Established domain-specific operational response |
| BL-12 | Constrained optimization / robust control | Strong comparator with explicit resources and uncertainty |
| BL-13 | Causal policy or intervention model | Compare only where identification assumptions are justified |

For H01, H05 and H06, give every policy the same information, permissions, action set, time horizon and resource limits. A mechanism-aware oracle in simulation may provide an upper reference but must not be presented as a deployable competitor. Evaluate object, link and subject interventions separately and in qualified combinations. A combined method must account for overlapping effects, dependencies and costs.

Let L0 and La denote subject loss under a common baseline and candidate action. Define modeled net advantage as E[L0 - La] - C(a) - R(a), where cost and additional risk penalty are not already included in loss and share a justified unit. Otherwise report a vector or Scoring Tree with Uncertainty. Hard rights, safety and authorization constraints cannot be traded for higher scores. Observational estimates must be labeled as such; counterfactual claims require a defensible design.

## 5. Method learning and inheritance baselines

Case-based reasoning (CBR) [R11] already organizes retrieval, reuse, revision and retention. Transfer learning [R12] addresses reuse across domains or tasks. These are substantive comparators, not merely historical precursors. CORI proposes explicit separation of episode similarity, method qualification, execution authorization and outcome verification, with versioned partial and conditional inheritance.

| ID | Baseline | Proposed test |
|---|---|---|
| BL-14 | Nearest-case reuse | False acceptance under similar curves but incompatible constraints |
| BL-15 | CBR with adaptation and revision | Compare lifecycle cost and successful reuse under equal evidence |
| BL-16 | Explicit rule-based eligibility | Compare with Two-Ways CCC, including exclusion evidence |
| BL-17 | Frozen method library | Compare with residual-driven generation over successive episodes |
| BL-18 | Independent domain implementation | Compare with GERML structural transfer |
| BL-19 | Shared infrastructure only | Isolate the additional contribution of structural method reuse |

H07 must measure false acceptance, false rejection, deferral, qualified coverage and review cost. Missing evidence is not negative evidence. H09 must measure integration effort, semantic defects, conformance tests and performance after transfer, not just lines of code. For growing methods, compare equal generation, execution and verification budgets; retain failed descendants and measure coverage of previously underserved habitats. Use held-out episodes and independent verification to avoid rewarding methods for fitting their own failure cases.

## 6. Financial intelligence baselines

H08 concerns perspective-specific comparative advantage, not a ranking of investors. The five FIMER perspectives are public-concept-inspired research seeds, not reconstructions of proprietary strategies.

| Perspective | Candidate comparator | Qualification focus |
|---|---|---|
| Intrinsic value | Transparent valuation rule and passive benchmark | Valuation uncertainty, holding horizon, liquidity |
| Reflexivity | Fixed-reference event model and feedback-aware model | Endogenous reference identification |
| Macro-cycle and risk | Static allocation and transparent regime-conditioned allocation | Regime uncertainty and exposure constraints |
| Statistical residual | Simple mean-reversion, momentum and regularized statistical model | Multiple testing, drift, execution costs |
| Portfolio and exposure | Buy-and-hold, periodic rebalancing and constrained allocation | Risk, turnover, capacity and mandate |

Use total return, drawdown, turnover, tail loss, transaction costs and liquidity where appropriate. Risk-adjusted metrics are supplementary, not universal scores. A manager, a fund and an asset-management institution have different objectives and revenue structures. Do not compare their reported outcomes as if they were identical experiments. Use point-in-time constituents, delisted securities where available, publication lags, chronological splits and untouched final tests. Include both momentum and reversal comparators; do not presume every episode is an overreaction.

## 7. Collective intelligence baselines

| ID | Baseline | Comparison responsibility |
|---|---|---|
| BL-20 | Independent Brain Units | Benefit of cooperation relative to isolated work |
| BL-21 | Centralized dispatcher | Coordination efficiency and resilience |
| BL-22 | Homogeneous ensemble / majority vote | Diversity and independent evidence preservation |
| BL-23 | Fixed partner graph | Value of progressive handshaking and partner growth |
| BL-24 | Adaptive routing without method inheritance | Separate routing gains from collective learning |

For H10, match total compute, communication, tool access, data, wall-clock limits and verification budgets. Evaluate task quality, evidence diversity, coordination overhead, duplicated work, failures, recovery and learning across episodes. A consensus is not independent verification when its members share evidence or models. Caller-Side Mapping and Digital Handshaking must be evaluated for semantic fidelity and cost. Preserve dissent, provenance, local autonomy and revocable commitments. Governance experiments should use sandboxed agents, not unauthorized changes to real organizations.

## 8. Hypothesis-to-baseline matrix

| Hypothesis | Primary baseline IDs | Main endpoint |
|---|---|---|
| H01 MICI | BL-08, 10, 12, 13 | Qualified net subject benefit under incomplete mechanisms |
| H02 MTE and inertia | Random choice, utility maximization, satisficing and increasing-return simulations | Persistence, switching, threshold debt and recovery |
| H03 Reference channels | BL-01, 02, 07 | Calibrated detection and harm-sensitive errors |
| H04 Event-anchor localization | BL-03–06 | Recall at matched latency or cost |
| H05 Subject-centric localization | BL-08–11 | Total subject loss and missed harmful inertia |
| H06 Object–Link–Subject | BL-08, 11–13 | Qualified net benefit and constraint violations |
| H07 Conditional inheritance | BL-14–17 | False acceptance at matched qualified coverage |
| H08 Financial perspectives | Section 6 comparators | Local risk- and cost-aware outcome |
| H09 GERML transfer | BL-18, 19 | Transfer effort and correctness |
| H10 Collective learning | BL-20–24 | Verified output and learning per resource unit |

All hypotheses remain open. See [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md) and [CLAIMS-AND-EVIDENCE](CLAIMS-AND-EVIDENCE.md).

## 9. Internal SI research dependencies

| Family | Inherited research responsibility | CORI return contribution |
|---|---|---|
| RIMTE-SI | Rational/selection spaces; Minimal Threshold Evolution (MTE) | Measurable collective response and subject harm |
| MCPMA-2027 | VIP sequences, anchor framing, fine matching | Generalized Event-Residual Method Learning (GERML) |
| RDI / TCI | Directional residuals and trajectory channels | Inertia–harm trajectories and intervention windows |
| NCII / SISL | Conditional inheritance and secondary structures | Method qualification and boundary compensation experiments |
| MET / DGML-IFL / FIU | Method Evolution and Transfer (MET), failure-driven learning, recursive composition | Growing response methods and cooperative children |
| EFI / MCN-MLP | Evolutionary freedom and controlled proliferation | Method habitats and coverage residuals |
| DSMEI / BUSI | Cross-system calling, mapping and autonomous cooperation | Recursive organizational inertia and governance learning |
| SI-CARO | Comparative advantage research orientation | Explicit baseline and evidence contracts |

These are conceptual dependencies, not verified software dependencies. MTE and MET are distinct. Versioned repository identifiers and DOI links should be resolved during release preparation. The dependency map should distinguish inheritance, adaptation, mutual reinforcement and open relay.

## 10. Benchmark contract and reproducibility

Every run should record hypothesis ID, baseline ID and version, data provenance, decision-time cutoff, subject profile, perspective, reference version, action permissions, split strategy, random seed, tuning budget, resource budget, metric definition, uncertainty method, failure cases and artifact hashes. Freeze primary endpoints and minimum meaningful advantage before final evaluation. Report paired differences and uncertainty intervals; account for temporal dependence and multiple comparisons. Report guardrail violations separately from aggregate utility. An inconclusive result is not a successful result, and a failed baseline implementation is not evidence of superiority.

Example proposed record (not a completed run):

```json
{"hypothesis_id":"H04","baseline_id":"BL-04","candidate":"CORI-three-stage-localization","dataset":"synthetic-anchor-shift-v1","status":"planned","primary_metric":"recall_at_matched_latency","decision_time_policy":"as-of","seed":42,"results":null,"execution_authorized":false}
```

## 11. Validation priorities and open residuals

P0: establish calibrated reference comparisons, exact retrieval ground truth, subject-aware simple policies, causal qualification boundaries and fair inheritance tests. P0: implement the smallest GERML skeleton with two object plugins and measure transfer cost against independent implementations. P1: examine heterogeneous selection mechanisms, financial perspective robustness and multi-BU cooperation under equal budgets. Extend the baseline set whenever a stronger relevant comparator is identified. Negative results should update claims and qualification boundaries rather than disappear from the archive.

The first release is a research specification. No external work cited here validates CORI itself. No benchmark result is reported in this document. The related-work selection is representative rather than systematic or exhaustive.

## 12. Selected bibliography

- [R1] Kahneman, D., & Tversky, A. (1979). Prospect Theory: An Analysis of Decision under Risk. *Econometrica*, 47(2), 263–291. https://doi.org/10.2307/1914185
- [R2] De Bondt, W. F. M., & Thaler, R. (1985). Does the Stock Market Overreact? *Journal of Finance*, 40(3), 793–805. https://doi.org/10.1111/j.1540-6261.1985.tb05004.x
- [R3] Soros, G. (1987). *The Alchemy of Finance*. Simon & Schuster.
- [R4] Arthur, W. B. (1989). Competing Technologies, Increasing Returns, and Lock-In by Historical Events. *Economic Journal*, 99(394), 116–131. https://doi.org/10.2307/2234208
- [R5] Simon, H. A. (1955). A Behavioral Model of Rational Choice. *Quarterly Journal of Economics*, 69(1), 99–118. https://doi.org/10.2307/1884852
- [R6] Lee, H. L., Padmanabhan, V., & Whang, S. (1997). Information Distortion in a Supply Chain: The Bullwhip Effect. *Management Science*, 43(4), 546–558. https://doi.org/10.1287/mnsc.43.4.546
- [R7] Sterman, J. D. (2000). *Business Dynamics: Systems Thinking and Modeling for a Complex World*. Irwin/McGraw-Hill.
- [R8] Pearl, J. (2009). *Causality: Models, Reasoning, and Inference*, 2nd ed. Cambridge University Press.
- [R9] Sakoe, H., & Chiba, S. (1978). Dynamic Programming Algorithm Optimization for Spoken Word Recognition. *IEEE Transactions on Acoustics, Speech, and Signal Processing*, 26(1), 43–49. https://doi.org/10.1109/TASSP.1978.1163055
- [R10] Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation Forest. *IEEE International Conference on Data Mining*, 413–422. https://doi.org/10.1109/ICDM.2008.17
- [R11] Aamodt, A., & Plaza, E. (1994). Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches. *AI Communications*, 7(1), 39–59. https://doi.org/10.3233/AIC-1994-7104
- [R12] Pan, S. J., & Yang, Q. (2010). A Survey on Transfer Learning. *IEEE Transactions on Knowledge and Data Engineering*, 22(10), 1345–1359. https://doi.org/10.1109/TKDE.2009.191

R1, R2 and R6 were checked against accessible online paper or publisher material during preparation. Other entries are established bibliographic starting points requiring release-time verification; the document does not claim a full-text review of them.

## 13. Research relay

Continue with [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md), [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md), and the [Core Concepts and Structural Algorithms](../registry/CORE-CONCEPTS-AND-STRUCTURAL-ALGORITHMS.md). Preserve the baseline registry as an evolving research asset.

**Inherit mature intelligence, compare at matched responsibilities, and let independently verified residuals drive the next generation of methods.**
