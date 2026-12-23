# Refinema · Timothy 1 Beta — Project Plan

## 1. Overview

**Refinema** is an open-source label building **Timothy**, a model series targeting Olympiad in Informatics (OI). **Timothy 1 Beta** is the planned first public version codename.

**Current status:** Evaluation infrastructure and dataset construction phase. No model weights, no API, no benchmark results yet. This document describes what we are building, how we will validate it, and where we are today.

**Non-goals (for this phase):**
- No claim of IOI gold-medal-level performance
- No public model weights or API during Beta planning
- No leaderboard ranking published before contamination and reproducibility checks

---

## 2. Roadmap

### Step 1 — Curate high-quality problems and test data

**What we do:** Collect OI problems across algorithm domains and difficulty tiers, with complete test points and subtask scoring configurations.

**Dimensions:**
- **Domains:** simulation/enumeration, greedy, binary/ternary search, prefix sums/difference arrays, basic DP, knapsack, interval DP, tree DP, graph theory (shortest path, MST, topological sort, connectivity), tree structures (LCA, HLD), data structures (segment tree, Fenwick, DSU, monotonic stack/queue), number theory (gcd, modular arithmetic, sieving), strings (KMP, hashing), construction, search/pruning.
- **Difficulty:** four tiers (popularization / improvement / provincial selection / NOI), or by subtask structure: brute-force partial score, intended solution, complexity optimization.
- **Per problem:** test points, subtask score allocation, source and license metadata.

**Deliverables:**
- Layered evaluation set at the ~100-problem scale (expandable later)
- Test-point and subtask configuration per problem
- Data source and copyright documentation
- Contamination check report (prefer recent problems or equivalent rewrites)

**Acceptance criteria:**
- Every problem manually reviewed for statement clarity and test-point completeness
- Domain × difficulty coverage matrix with no empty core cells
- Contamination audit completed and documented

---

### Step 2 — Solicit open-source base models

**What we do:** Build a candidate list of open-weight models with solid reasoning foundations, covering different inference-cost tiers.

**Selection criteria:**
- Visible performance on competitive-programming-style evaluations
- Long reasoning chains / strong code reasoning
- At least 2–3 candidates: one medium-scale MoE, one small dense model
- Practical inference cost for repeated evaluation runs

**Deliverables:**
- Candidate base-model list with selection rationale
- Inference setup and cost estimate per candidate

**Acceptance criteria:**
- Candidate set spans at least two cost tiers
- Each candidate has a documented reason for inclusion

---

### Step 3 — Unified evaluation and base-model selection

**What we do:** Run all candidate models on the layered evaluation set under a unified protocol, and record fine-grained results.

**Recording per model per problem:**
- AC / WA / TLE / MLE status per test point
- Partial score obtained
- Failure type (algorithmic idea wrong, boundary condition missed, complexity exceeded, implementation detail error, recursion/iteration paradigm mismatch)

**Selection standard (primary → secondary):**
1. Layered partial-score performance across domains and difficulty tiers
2. Complementarity of failure modes across models
3. Overall ranking (secondary only)

**Deliverables:**
- Fine-grained per-model per-problem result records
- Comparison report answering: which base is strong in which subdomains, and whether failure modes are complementary

**Acceptance criteria:**
- Results reproducible with the published evaluation script
- Selection decision justified by the stated standard, not total score alone

---

### Step 4 — Improvement and optimization

**What we do:** Post-training and inference-time strategies targeted at OI-specific weaknesses.

**Planned directions (exploratory, no result commitments):**
- SFT cold start + GRPO reinforcement learning
- OI-specific data construction: official editorials + AC code pairs; failure-trajectory mining; subtask decomposition data
- Reward design: test-point pass ratio, subtask score, complexity compliance, recursion/iteration paradigm correctness
- Recursion-paradigm correction via targeted GRPO
- Multi-round inference framework: generate candidates → screen with partial test points → targeted revision

**Deliverables:**
- Post-training pipeline and OI-specific dataset
- Inference-time multi-round framework
- Reproducible improvement report on the self-built evaluation set

**Acceptance criteria:**
- Measurable, reproducible improvement on the layered evaluation set
- Gains verified not to come from contaminated problems
- Before/after failure-mode analysis documented

---

### Step 5 — Regression testing and public evaluation

**What we do:** Final regression testing, contamination re-check, and public benchmark evaluation before any release decision.

**Checklist:**
- Contamination audit re-run on the final evaluation set
- Evaluation script reproducibility verified from a clean environment
- Regression test across all difficulty tiers and domains
- Public benchmark protocol documented: run count, partial-score handling, contamination disclosure

**Deliverables:**
- Regression test report
- Reproducibility verification record
- Public evaluation protocol document

**Acceptance criteria:**
- Clean-environment reproduction succeeds
- Contamination and reproducibility checks pass before any public score is released

---

## 3. Evaluation Protocol

- **Run count:** multiple attempts per model per problem (e.g., 5–10), reporting pass@1 and average partial score
- **Scoring:** OI-style subtask partial scoring, not binary AC/WA
- **Failure taxonomy:** algorithmic idea, boundary condition, complexity, implementation detail, paradigm mismatch
- **Contamination:** prefer recent problems or equivalent rewrites; audit before any public claim
- **Reproducibility:** evaluation scripts and environment specs published alongside results

---

## 4. Contributing

We especially welcome:
- OI problems with complete test points and subtask configurations
- Editorials and AC code pairs
- Failure cases of base models on OI problems
- Test-point completeness reviews

---

## 5. Current Status

| Item | Status |
|---|---|
| Evaluation dimensions design | Done |
| Layered evaluation set (~100 problems) | In progress |
| Candidate base-model list | Planned |
| Unified evaluation run | Not started |
| Post-training pipeline | Not started |
| Model weights | None |
| Public benchmark results | None |

---

## 6. Boundaries and Expectations

- Timothy 1 Beta is a **planning codename**; no weights or API exist at this stage.
- We publish **what we are doing and how we validate it**, not performance promises.
- Any public score will be released only after contamination and reproducibility checks.
- OI community trust is built on reproducible evidence; this plan is structured around that principle.

---

*Refinema — Timothy 1 Beta Project Plan. This document will be updated as each step completes.*
