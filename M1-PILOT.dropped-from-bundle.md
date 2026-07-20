# M1 baseline pilot — fleet vs cheap-pass vs solo

**Status: directional pilot, N = 2 oracles. Run 2026-07-20.** Not a powered
study — a first data point against the open question METHOD.md §"Open questions"
raised: *does the fleet beat a single high-effort reviewer, or a cheap parallel
pass, at matched budget?* Read the limits section before quoting any number.

## TL;DR

- On the **subtle** bug, the **cheap-pass arm missed it entirely** (0 findings
  from 4 shallow finders); the fleet and the solo reviewer both found it.
- **Recall did not separate the fleet from a careful solo reviewer** at this N —
  both scored 2/2, and solo did it at ~1/4 the tokens. What the fleet bought was
  **severity calibration** (rated the subtle bug MED, matching the real fix; solo
  rated it LOW) and **robustness** (see finding 3).
- The **plugin-shaped cheap pass was the clear loser**: missed the subtle bug and,
  on the easy bug, cost *more* than the fleet through undeduplicated redundancy.
- A real wrong-tree defect surfaced in the fleet's critic stage — and **the
  no-kill-for-critics invariant contained it completely**. Root cause is a
  worktree/absolute-path escape, analysed below; it points at a concrete
  hardening, not at a flaw in the adjudication logic.

## Design

Three arms review the **same code at the same base**, scored on whether each
rediscovers a **known real defect** — a historical bug, reviewed at its pre-fix
parent commit. The fix commit is the objective oracle: recall = did the arm find
the defect the fix fixed. Oracles were chosen from commits **not** produced by
this fleet, to avoid home-field bias.

| Arm | Shape | Stand-in for |
|---|---|---|
| **Fleet** | The bundle workflow: preflight → 2 lenses (isolated worktrees) → evidence-gated adjudication → 3 critics | this method |
| **Cheap-pass** | 4 shallow parallel finders + a binary validator per finding, isolated, no ground block, no dedup | a plugin-style parallel pass |
| **Solo** | 1 high-effort reviewer, find + self-verify, isolated | one careful human/agent reviewer |

Metric: **recall** against the oracle, plus **token cost** (the `subagent_tokens`
counter, consistent across arms). Semi-blind: arms scored against an objective
oracle, but the harness was author-built (see limits).

## The two oracles

| | O1 — "easy" | O2 — "subtle" |
|---|---|---|
| Fix commit | `a054860` *Recipe review: fix fingerprint querying a non-existent column* | `5ae5481` *Logs review fixes: tail boundary line* |
| Base (parent, reviewed) | `99e582d` | `322acc7` |
| File | `apps/server/lib/src/db/salt_database.dart` | `apps/server/lib/src/logging/log_store.dart` |
| Defect | `recipeReviewFingerprint()` queries `recipe_nutrition.updated_at` — a column that doesn't exist (it's `computed_at`). SQLite throws at prepare time on **every** call → admin recipe-review endpoint 500s unconditionally. | `_tailLinesOf` unconditionally strips through the first `\n` to drop the partial line the byte-window sliced. When the window start lands **exactly** on a line boundary, that first line is complete and is dropped — the oldest line in the window is silently lost. |
| Character | Static schema mismatch, deterministic, data-independent, HIGH. Hard to miss. | Off-by-one, data-dependent (only at a byte-alignment), one lost line, MED. Easy to miss. |

Both oracles verified against git directly: at each base the buggy form is
present, and the fix changes exactly the line in question. (O1: `max(updated_at)
FROM recipe_nutrition` → `computed_at`. O2: adds a `text.startsWith('\n')` guard
before the strip.)

## Results

### Recall × cost

| Bug | Fleet | Cheap-pass | Solo |
|---|---|---|---|
| **O1** (easy, HIGH) | ✅ 2 HIGH, verified — **288k** / 8 ag | ✅ 4 HIGH, all confirmed — **375k** / 8 ag † | ✅ 1 HIGH — **76k** / 1 ag |
| **O2** (subtle, MED) | ✅ 2 MED, verified — **290k** / 8 ag | ❌ **MISSED (0 findings)** — 142k / 4 ag | ✅ 1 finding, rated **LOW** — 57k / 1 ag |
| **Recall** | **2 / 2** | **1 / 2** | **2 / 2** |

† Cheap O1 cost is inflated by running one validator per finding with no dedup:
all 4 finders found the same defect → 4 redundant validations (~136k of the
375k). With a dedup step it would be ~274k — still ≥ the fleet, for one defect
surfaced four times.

Per-arm token detail (`subagent_tokens`): Fleet O1 287,752 (preflight 26.7k;
finds 37.9k+42.9k; verifies 35.1k+33.2k; critics 41.2k+36.1k+34.7k). Fleet O2
289,841. Cheap O1 375,432 (4 finders 239.8k + 4 validators 135.6k). Cheap O2
141,902 (4 finders, no findings → no validators). Solo O1 76,259. Solo O2 57,261.

### Finding 1 — the cheap-pass missed the subtle bug

The one clean, discriminating result. On O2 all four shallow finders were
**confirmed on the correct tree** (`322acc7`, from their own prompts) and returned
`{findings: []}`. Not a wrong-tree artifact — a genuine miss. Shallow parallel
breadth without a ground block or deep per-lens effort did not surface a
data-dependent off-by-one. The fleet (two focused lenses + reproduction) and the
solo reviewer both caught it. On the easy O1, everyone found it — undiscriminating.

### Finding 2 — recall alone did not justify the fleet over a careful solo reviewer

Solo matched the fleet's 2/2 at roughly a quarter of the cost. At N = 2 the
fleet's **marginal recall value over one high-effort reviewer is unproven**. What
the extra spend demonstrably bought here was:

- **Calibration.** The fleet rated O2 **MED** via two independent lenses plus a
  reproduction; solo rated the same real defect **LOW**. The fix shipped
  (`5ae5481`), so MED is the truer priority — a LOW is the severity a human is
  likeliest to defer or drop.
- **Robustness / an adversarial net.** A solo reviewer's false positive or false
  negative has nothing to catch it. The fleet's did (finding 3).

This is the honest shape of the result: the fleet earns its cost through
calibration and safety, not through a recall edge — at least not one this pilot
can see.

### Finding 3 — a wrong-tree critic, contained by the invariant

On O1, **all three critics reviewed the wrong tree** (post-fix code) and
confidently "refuted" the real HIGH finding as a misread of the SQL. **It changed
nothing**: critics emit unadjudicated prose and cannot kill, so both verified HIGH
findings survived and O1 recall stayed 1. Three independent, confidently-wrong
refutations could not delete a true defect — precisely the failure mode
`survives: kills < 2` and "critics are leads, not verdicts" exist to absorb. The
design's most-guarded property (no single/zero-agent kill) was exercised for real
and held.

## Root cause of finding 3 — the worktree absolute-path escape

Investigated to the transcript level. The mechanism is **structural, not
stochastic compliance**, and it generalises beyond this pilot:

1. Every critic **did** run STEP ZERO — `git checkout --detach 99e582d` — and it
   **succeeded** ("HEAD is now at 99e582d") **in that critic's own worktree**
   (`.claude/worktrees/wf_…-6/-7/-8`).
2. But every subsequent read used an **absolute path into the *main* repo**
   (`Read /Users/…/SaltToTaste/apps/…`, `cd /Users/…/SaltToTaste && grep …`) —
   not the worktree. The main checkout sits at the branch tip, which **contains
   the fix**. So every read returned the fixed `computed_at` form.
3. The critics reasoned **correctly about the wrong tree** and refuted.

The contrast that proves it: the finders and verifiers read via **worktree-
relative paths** (or the worktree-prefixed absolute path), stayed on `99e582d`,
and saw the buggy `updated_at` form — so they found and verified the defect.

**The lesson:** a git worktree isolates git state *in that directory*; it does not
stop an agent from reading the main working copy by absolute path.
`git checkout --detach <base>` moving the worktree HEAD is **necessary but not
sufficient** — "HEAD is now at base" is not proof the agent will *read from* that
tree.

**When it bites:** only when `base` differs from the main repo's current HEAD on
the lines under review — i.e. reviewing an **ancestor / historical commit** (this
pilot's oracle setup, or any "review a past base" run). For the normal case —
reviewing the branch tip that the main repo is already on — absolute-path reads
hit the same code, so it is harmless. Practical severity for the bundle's default
use is therefore low; for historical-commit review it is real.

**Hardenings applied (v1.3 → v1.4):**

- **v1.3** — STEP ZERO now prints the worktree root, and every read of reviewed
  source must go via `git show <base>:<file>` (cwd-immune) or an absolute path under
  that root — never a bare relative path or a foreign-checkout absolute path. Reaches
  finder / verify / critic.
- **v1.4** — the *kill path* was the one role the v1.3 fix (and this pilot) never
  exercised: the panel's skeptics had no STEP ZERO and **can** kill (≥2 of 3). They
  now get the same discipline plus a **code-enforced gate** — a kill counts only from
  a skeptic that both refuted **and** confirmed `reachedBase`, so a skeptic that
  cannot reach base fails open and cannot kill. Pinned to the immutable preflight SHA
  (a branch `base` moves). Content injection into skeptic prompts was designed but
  **deferred**: its red-team showed a naive version would *amplify* the wrong-tree
  kill (branch-tip laundering, a single-fetcher SPOF, cross-file exposure).

## Limits (do not over-read this)

- **N = 2.** One easy + one subtle bug. Directional only; no significance.
- **Cheap-pass is a *shaped stand-in*** (N shallow finders + binary validators, no
  scorer, no ground block), informed by the three plugin lineages we mapped —
  **not** a head-to-head against a specific installed `/code-review` version.
- **Semi-blind.** Arms were scored against an objective oracle, but the harness
  and the arm prompts were author-built; author effort may bias the arms unequally.
- **Single codebase, single model.** All arms Opus-4.8 on SaltToTaste server code.
- The cheap-pass cost figures are sensitive to the (missing) dedup step; treat
  them as an upper bound for that shape.
- **The adjudication kill path went untested.** Both oracles' findings carried
  repros and took the *verified* route — **0 panels ran**. The pilot exercised
  finder / verify / critic but never the skeptic panel (the only role that can kill),
  so the v1.4 kill-path fix is reasoned + red-teamed, not pilot-measured. M1b must
  include an *argued* finding to exercise it.
- **Calibration is N=1.** The MED-vs-LOW observation rests on a single severity
  judgment; treat "what the extra spend bought" as one data point, not a rate.
- **Natural, not matched, budgets.** The open question asks "at matched budget"; the
  arms ran their natural budgets (fleet ~290k vs solo ~57–76k). "Solo matched recall
  at ¼ the cost" is real but begs the unasked follow-up — what does solo buy *given
  the fleet's budget* (best-of-N / self-ensemble)? M1b must match budgets.

## Provisional conclusions

1. A **plugin-style shallow parallel pass is not a safe substitute** for this
   method on subtle defects — it missed the one bug that discriminated. *(Possibly
   stronger, unverified here: the real main-lineage `/code-review` reportedly
   excludes input-dependent issues by instruction — a certainty-only bar — which
   would make O2 a by-design decline, not merely a shallowness miss. M1b against the
   real plugin should settle which.)*
2. Against a **careful solo reviewer**, the fleet's value at this N is
   **calibration + an adversarial safety net**, not raw recall (the calibration
   signal is a single severity judgment — N=1). Whether it buys recall too needs a
   larger, budget-matched run.
3. The **no-kill invariant earned its cost** — visibly, on a real wrong-tree
   error that would otherwise have looked like three-vote refutation of a true bug.

## Follow-ups

- **M1b:** larger N (≥ 8 oracles, mixed severity), a real installed `/code-review`
  as the cheap arm, blinded oracle authoring, **matched budgets** across arms, a
  recorded **discovery provenance** per oracle (so "not fleet-produced" is auditable,
  not trusted), and at least one *argued* finding so the panel/kill path is
  exercised. Only then quote recall deltas. **Audit each kill vote's transcript for
  its actual read commands** — a `reachedBase:true` vote found to have tip-read makes
  the deferred OID-injection a firm v1.5 item, not "if needed."
- **Kill-path content injection (deferred from v1.4):** inject OID-verified
  `git show <sha>:<file>` content into skeptic prompts so base-reach is
  machine-checkable, not self-reported — only if the `reachedBase` gate proves
  insufficient in practice.
- **M2** (still open): per-skeptic model/temperature variation for real panel
  independence — see METHOD.md §"Open questions".
