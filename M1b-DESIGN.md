# M1b — experiment design: evidence-gated fleet vs. real `/code-review` vs. careful solo

**Status: DESIGN, adversarially reviewed, NOT yet runnable.** This is a plan to run
later, pre-registered so no number can be rationalized after the fact. It supersedes
the M1 pilot (directional, N=2) by fixing that pilot's six named defects — **but its
own adversarial review surfaced deeper problems (§0) that must be resolved before a
run is worth its ~6M-token cost.** Read §0 first. Nothing here reports a result.

The three questions M1b must settle:

- **Q1 — Fleet vs. the REAL default.** Does the fleet beat the *real installed*
  `/code-review` (not a stand-in) on recall, token cost, and human-triage-minutes?
- **Q2 — Fleet vs. solo at MATCHED budget.** Does the fleet beat a careful solo
  reviewer given the fleet's token budget — not just at solo's natural ¼-cost?
- **Q3 — Is the `reachedBase` self-report kill-gate sufficient?** Decided by auditing
  the actual reads behind each panel **kill** vote; a tip-read `reachedBase:true`
  promotes the deferred OID-injection to required.

---

## 0. Blockers from adversarial review (resolve before running)

The design below is coherent, but a red-team found problems that range from
outright bugs to a possibly-irreducible tension. **Do not run M1b until each has a
recorded resolution.**

- **B1 — Draft PRs break the DEFAULT arm (FIXED here; was fatal).** `/code-review`'s
  eligibility step *skips draft PRs* (and skips PRs it has already reviewed). The
  original plan opened a **draft** PR — the default would have declined every oracle.
  **Fix:** open a **ready (non-draft) PR** on throwaway branches; for any best-of-N
  DEFAULT, use a **fresh PR per pass** (a repeated pass on the same PR is skipped as
  already-reviewed).

- **B2 — The in-diff constraint rigs the test against the fleet (DEEP; partly OPEN).**
  Forcing the defect into the reviewed diff (so the diff-scoped default can see it) is
  exactly the case where the fleet is *overkill* and the default is *sufficient*. The
  fleet's claimed edge is **subtle / cross-file / out-of-diff / data-dependent**
  defects — which the in-diff framing excludes. The two tools target **different
  scopes**, so there is no single apples-to-apples head-to-head. **Resolution (accept
  the split, don't hide it):** run **two oracle families** — (a) *in-diff* oracles
  where all three compete head-to-head (Q1's fair core), and (b) *out-of-diff /
  omission* oracles where the default is expected to *decline by design*. Score family
  (a) as a head-to-head; report family (b) as "the fleet's turf," and never score the
  default's by-design decline there as a competence miss (see B4).

- **B3 — Omission bugs don't fit the introducing-commit framing (OPEN).** A fix that
  *adds* a guard (the pilot's O2 added a `startsWith('\n')` check) has **no single
  introducing commit or buggy line** to `git blame` to. Yet omission bugs are a large
  part of the fleet's target class. **Resolution:** for omission oracles, define the
  defect as "the missing check at file:line-range," use the **pre-fix commit as the
  base** for FLEET/SOLO, and for DEFAULT construct a ready PR whose diff *touches* that
  region (imperfect — the default reviews a diff, and "what's missing" isn't in a
  diff). Expect omission oracles to live mostly in family (b), not the head-to-head.

- **B4 — Recall conflates "declined by design" with "tried and missed" (OPEN).** The
  main-lineage `/code-review` excludes input-dependent / general-security / out-of-diff
  issues *by instruction*. A default "miss" on those is a policy decline, not a
  competence loss — but recall alone can't tell them apart, making Q1's headline number
  uninterpretable on exactly the discriminating band. **Resolution:** for every default
  miss, classify (from the command's own false-positive rules) as *policy-decline* vs
  *competence-miss*; report them separately; only competence-misses count against the
  default in the head-to-head.

- **B5 — Q3 is fatally under-designed: real-defect panels produce CONFIRM votes, not
  KILL votes (OPEN — needs its own sub-experiment).** The audit inspects **kill** votes
  (`refuted && reachedBase`). But a panel on a *real* oracle defect yields skeptics who
  *fail to refute* → the finding **survives** → there are **no kill votes to audit**.
  Kill votes only arise for **false** claims (correctly killed) or **real** claims
  *wrongly* killed. The recall-oracle setup cannot guarantee any. **Resolution:** split
  Q3 into a dedicated **kill-gate probe** (§7) — it is not answerable by the recall
  experiment.

- **B6 — Author bias + input asymmetry (MITIGATED, not eliminated).** The fleet's
  champion authors every arm's inputs, the ground blocks (per-file, but for the exact
  files known to contain the planted defects), and — in the fleet — a `ground` block +
  aimed `lenses` that SOLO/DEFAULT never get. A fleet win then can't be attributed to
  *orchestration* vs *authored ground*. **Mitigations:** author ground per-file
  *before* selecting oracles (or second-person); **level inputs** by giving SOLO the
  same `context`/`ground` the fleet gets; and add a **"cold fleet" arm** (no bespoke
  ground) to isolate orchestration from authored-ground advantage. Report all.

- **B7 — Budget-matching is circular and union-rigged (FIXED here).** The original `B =
  median(fleet tokens this run)` is a post-hoc parameter of the arm under test, and an
  *ungated best-of-N union* for solo vs a *gated* fleet inflates solo recall (and its
  false positives). **Fix:** pre-register `B` from the **pilot's** fleet cost (or from
  the pre-registered lens-count × ~120k/claim), not this run's; and score matched-solo
  with **precision reported alongside recall** so the union's FP inflation is visible
  (optionally gate the union the way the fleet gates).

- **B8 — N=8 is descriptive only (ACKNOWLEDGED).** At N=8 a "beats iff Δrecall ≥ 2/8"
  rule is a coin-flip dressed as a decision. **Frame results as effect-size estimates
  with wide intervals, never binary "beats"; McNemar/exact-binomial only as an
  explicitly-underpowered descriptive aid.** And confirm the candidate pool actually
  yields 8 (a heavily self-reviewed repo may have far fewer eligible fix commits —
  **count the pool before committing to N**).

---

## 1. The three arms

| Arm | What it is | Native input |
|---|---|---|
| **FLEET** | `review.workflow.js` v1.5.1 — preflight → N high-effort lenses → evidence-gated adjudication (verify / 3-skeptic panel) → 2–3 critics | `base` ref + `paths` + `context` + `ground` + `lenses` + `sentinel` |
| **DEFAULT** | the **real installed** `/code-review` — Haiku eligibility/summary + 5 Sonnet fixed-angle finders + one Haiku 0–100 scorer (<80 dropped), comments via `gh` | a **ready** GitHub PR |
| **SOLO** | one high-effort reviewer, find + self-verify, isolated worktree pinned to head | diff + paths (+ leveled `context`/`ground`, per B6) |

**Pin the DEFAULT version:** record `sha256 commands/code-review.md` + plugin version
in the pre-registration ("the default" is not one thing — 4-vs-5 finders, binary vs
0–100 gate, across lineages). All arms drive **Opus-4.8** where they expose model
choice; the default's internal Haiku/Sonnet split is intrinsic and left as-is.

---

## 2. Arm alignment (the salvageable core)

Every **head-to-head (family-a) oracle** is a reconstructed ready PR whose diff
contains the defect. An oracle is `(I, F, defect)`: `I` = the commit that *introduced*
the defect (via `git blame` from the fix's lines), `F` = the fix (objective oracle).
Review target for all three: PR `base=parent(I), head=I`.

- **DEFAULT:** push `parent(I)` and `I` to throwaway branches, open a **ready** (not
  draft) PR, run the pinned `/code-review`, collect the comment + `gh` log + tokens.
- **FLEET:** `base = I` (immutable SHA), `paths` = files `I` touched, `context` = the
  `parent(I)..I` diff + title.
- **SOLO:** same diff + paths, pinned to `I`.

The diff mechanics are correct: `base=parent(I), head=I` makes the PR's three-dot diff
equal `I`'s diff, so all three review the same change. **Out-of-diff / omission
(family-b) oracles** cannot use this framing (B2/B3): FLEET/SOLO review the pre-fix
base directly; DEFAULT gets a ready PR touching the region but is expected to
policy-decline. *Rejected alternative:* a "revert `F`" PR — synthetic, and the
default's history finder can flag "this reverts a fix," biasing one arm.

---

## 3. Oracles

**Target N ≈ 8**, but **count the eligible pool first (B8)** — enumerate candidate fix
commits mechanically (`git log` on the review paths; message matches
`fix|bug|regression|incorrect|off-by`; touches logic; diff reconstructable), then apply
inclusion. If the pool is thin, run fewer and say so rather than padding.

Stratify (pre-registered): a few **HIGH/obvious** (non-discriminating floor), the bulk
**MED/subtle** (the discriminating band), one **LOW-but-real** (calibration). Split
across the two families (§2): head-to-head (in-diff) vs fleet's-turf (out-of-diff /
omission).

**Blinded sourcing + provenance (kills author-choice bias):** fill strata by commit
date within stratum, *never* "which the fleet wins"; second-person pick where staffing
allows. Per oracle record: `I`/`F` SHAs, files, diff size, severity (from the fix's
real priority), evidence-kind class, family, and **how the defect was originally found
— with an explicit "not fleet-produced" flag that is an inclusion gate.** (Honest
caveat: absence of a fleet log ≠ not-fleet-found in a single-author repo.)

**Include** iff: defect not fleet-produced; `parent(I)..I` reconstructable (family a)
or a clean pre-fix base exists (family b); `I` is not a giant unrelated refactor
(pre-registered LOC cap, recorded). **Exclude** pre-existing bugs with no clean
introducing point (unless routed to family b as an omission oracle).

---

## 4. Q3 — the kill-gate probe (separate from the recall experiment; per B5)

The recall experiment produces confirm votes, not kill votes, so Q3 gets its own
targeted probe:

- **Setup that produces KILL votes:** on a **historical base where base ≠ tip and the
  tip has the bug fixed** (so a tip-read is both possible *and* consequential — it makes
  the real defect look absent), feed panels a mix of **(i) real-defect claims** and
  **(ii) planted false claims** (plausible non-bugs). Kill votes now occur: skeptics
  should *kill the false claims* and *fail to kill the real ones*.
- **The audit:** for **every** kill vote, extract the transcript's actual reads
  (`git show <SHA>:<file>`, `Read <abspath>`, `cat`/`grep`/`sed`), resolve each to
  base-vs-tip (a `git show <base-SHA>:` read is content-addressed; an absolute path is
  resolved against the STEP-ZERO worktree root vs the main/tip checkout), and check it
  against the vote's `reachedBase`.
- **Pre-registered decision:** if **any** `reachedBase:true` vote in fact read the tip,
  the self-report gate is **insufficient** → **OID-injection promoted to required**;
  else it stays deferred. Also check the inverse failure: a **real** defect *wrongly
  killed* by ≥2 base-reaching skeptics (a true false-negative).
- **Prerequisite:** the harness must **persist each skeptic's full transcript** (the
  returned `killed[].why` is reasoning, not commands). Confirm before running.
- **Honest caveat:** v1.5's read-discipline was added *to suppress* the very behavior
  this probes, so a clean result is weak evidence ("no tip-reads observed under the new
  discipline"), not proof the gate is robust under adversarial or sloppy agents.

---

## 5. Budget-matching (Q2; per B7)

Report **both**, both pre-registered:
1. **Natural:** each arm at out-of-box cost.
2. **Matched:** `B` = the **pilot's** fleet cost (pre-registered, *not* this run's);
   give SOLO (and, conditionally, DEFAULT via **fresh PRs**) `k ≈ B / natural_cost`
   independent passes, union+de-dup, **and report precision/FP-count** so the union's
   recall inflation is legible. DEFAULT-matched runs only when natural DEFAULT recall is
   within one oracle of FLEET (else it can't change the verdict — cut to save tokens).
   FLEET is run once/oracle (replication is ~9M tokens for marginal variance info —
   stated as a cost cut, so fleet variance is unmeasured).

---

## 6. Metrics & semi-blind adjudication

- **Recall** (primary, per oracle × arm): the finding names the same file, a line
  within a small window (±~5) of the fix's lines, **and** its failure scenario matches
  the mechanism the fix repairs (right line + wrong mechanism does not count). Match
  criterion frozen pre-run. (Caveat: mechanism-equivalence is a judgment call with real
  inter-rater variance at N=8 — one flip can move the aggregate.)
- **Precision / false-positive count** per arm (drives triage; exposes union inflation).
- **Token cost** (natural + matched), **human-triage-minutes** (a semi-blind timing
  proxy), **severity calibration** (vs the fix's real priority).
- **Semi-blind adjudication:** normalize all outputs to arm-stripped
  `{file, line, severity, mechanism}` lists, score against the frozen criterion without
  knowing the arm, unblind only after recall is recorded. (Honest limit: normalization
  requires reading raw outputs, which carry format tells — this is *reduced*, not true,
  blinding; a second adjudicator helps where staffing allows.)

---

## 7. Per-arm base verification (kills M1's wrong-tree contamination)

Per arm × oracle, confirm the reviewed tree = `I`: FLEET — `result.base_sha === I` and
every writing role read via `git show <I>:` or an under-worktree-root path (v1.5 SHA
pinning); DEFAULT — the `gh` log fetched PR head `I` and cited permalinks at `I`; SOLO —
reported checkout SHA = `I`. **Do not "void and re-run" a stochastic arm's bad cell
silently** — that is selection-on-outcome ("run until the fleet does well"). Instead:
re-run at most once, and **report both attempts**; a cell with unresolved wrong-tree
reads is reported suspect, not quietly replaced.

---

## 8. Pre-registration & analysis

Freeze (commit as `M1b-PREREG.md`, record its hash) **before any run**: the oracles
(`I`/`F`/files/diff-size/severity/kind/family/provenance/not-fleet-produced); FLEET
config (lens catalog + per-file ground + sentinel); the SOLO prompt and its leveled
inputs; the DEFAULT digest; the recall match criterion; `B` and the matching procedure;
the metrics; the Q3 probe + decision rule; the base-verification protocol.

**Analysis is descriptive, not inferential (B8).** Report per-oracle × arm tables and
aggregates as **effect-size estimates with wide intervals**, split by oracle family and
by policy-decline vs competence-miss. State Q1/Q2 as "the observed direction and
magnitude at N=8," not "X beats Y." Q3 is the binary probe verdict.

---

## 9. Honest limits (what M1b still cannot conclude)

- N is small and pool-limited; direction/magnitude only, no power.
- Single codebase, single model, author-adjacent even with controls (that is M2's
  territory: cross-repo, cross-model, per-skeptic variation).
- The two tools target different scopes — the "fair head-to-head" (family a) is the
  default's turf; the fleet's turf (family b) is where the default declines by design,
  so neither family alone crowns a winner.
- Fleet un-replicated (variance unmeasured); budget-matching is best-of-N union only.
- Q3's clean result is weak evidence given the read-discipline was built to suppress the
  probed behavior; a wrong-tree read is invisible whenever tip == base on the defect
  lines — so the probe *requires* tip ≠ base and still only samples a handful of votes.
- Triage-minutes is a subjective human proxy.

---

## 10. Run procedure (once §0 blockers are resolved)

0. **Count the eligible oracle pool**; if < target N, reduce N and record it.
1. Enumerate + select oracles (mechanical, blinded, provenance-flagged); assign families.
2. Author FLEET inputs **per file, before knowing which defect** (or second-person);
   author the leveled SOLO inputs and the cold-fleet arm; pin + digest DEFAULT.
3. Freeze `M1b-PREREG.md` (hash it). **Confirm subagent transcript persistence.**
4. Per oracle: push `parent(I)`/`I` to throwaway branches; open a **ready** PR (record
   URL + head SHA).
5. Run DEFAULT (natural), FLEET, SOLO (natural), cold-fleet; save outputs, tokens, and
   **all skeptic/critic transcripts**.
6. Budget-matched runs: SOLO ×k (union + precision); DEFAULT ×k on **fresh PRs**,
   conditional.
7. **Verify trees** (§7) before scoring; re-run ≤once, report both.
8. Run the **Q3 kill-gate probe** (§4) — its own historical-base setup with planted
   false + real claims.
9. Adjudicate semi-blind (§6); classify default misses (policy-decline vs competence).
10. Report: family-split tables, effect sizes with intervals, the Q3 verdict, honest
    limits. Teardown: close PRs, prune throwaway + stale `worktree-*` branches.
