# Two code-review tools, compared

*A decision aid for choosing between the **default `/code-review`** (the installed claude-plugins-official command) and the **evidence-gated adversarial method** (this `code-review-method/` bundle). It is not a pitch for either — read the "When to use which" section and pick the cheapest tool that clears your bar. Either can be the right answer.*

## TL;DR

For the large majority of pull requests, the **default `/code-review`** is the right tool: zero-config, cheap, fast, PR-native, and tuned to surface only issues it is confident about. Reach for the **evidence-gated fleet** only when a change is subtle or data-dependent enough that a shallow pass would plausibly miss the bug, the blast radius makes a false negative expensive, and you can afford both the tokens (an order of magnitude more) and the up-front authoring it demands. The only comparative data is a single N=2 directional pilot whose cheap arm was a *stand-in*, not the real default — treat it as suggestive, not decisive.

---

## What each one is

**Default `/code-review`** — a zero-configuration command that reviews a GitHub **pull request** end to end and posts its verdict back as a PR comment via `gh`. You give it nothing but the PR. It is built for the PR workflow: Haiku agents handle eligibility (skip closed/draft/trivial/already-reviewed), list relevant `CLAUDE.md` paths, and summarize the change; then five fixed-angle Sonnet finders review; then a single Haiku scorer gates each issue on a 0–100 rubric, dropping anything under 80.

> **Lineage caveat — "the default" is not one thing.** This describes the *installed* `claude-plugins-official` command (verified against `commands/code-review.md`). Other versions differ: the `anthropics/claude-code` main `command.md` uses ~4 finders with a *doubled* CLAUDE.md-compliance angle and a **binary** validator instead of a 0–100 scorer; the plugins README mentions 5 finders. Verify against the version you actually have installed before relying on any specific detail below.

**Evidence-gated adversarial method** — a multi-agent workflow (driven by the Claude Code Workflow tool) that reviews **any base or body of work** — a branch, a feature, a historical commit — not only a PR. You author its inputs: a concrete `base` ref, `paths`, a `context` blurb, a **ground-truth block** (verified mechanics, measured figures, known traps), and custom **lenses** (one high-effort finder each). Its gate is *evidence* — a reproduction that gets re-run, or an adversarial skeptic panel — rather than a confidence score. It returns structured findings; it does not comment back on a PR.

---

## Side-by-side

| | **Default `/code-review`** | **Evidence-gated fleet** |
|---|---|---|
| **Subject** | A GitHub PR | Any concrete `base` ref / body of work |
| **Authored inputs** | None (just the PR) | `base`, `paths`, `context`, `ground`, `lenses`, `sentinel` |
| **Orchestration** | Haiku: eligibility, CLAUDE.md paths, change summary | Cheap preflight agent proves the checkout reaches the code |
| **Finders** | 5 parallel Sonnet, **fixed angles**: CLAUDE.md adherence · shallow bug scan (changes only) · git blame/history · prior-PR comments · code-comment compliance | **N high-effort** finders, one per **authored lens**, each in an isolated worktree with a STEP ZERO checkout + read-discipline |
| **Per-issue gate** | **One Haiku scorer**, 0–100 rubric; issues **< 80 dropped** (double-checks CLAUDE.md-flagged issues). Five independent finders feed the pipeline, so a genuine issue can surface from several angles and get multiple scoring attempts | Reproduced/measured → **1 verifier re-runs it** + checks reachability; argued → **3-skeptic panel**, dies only on **≥2 of 3** kills (a single agent may confirm, never kill; skeptics pinned to base SHA, a kill counts only from a base-reaching vote) |
| **Completeness pass** | None | 2–3 wide **critics** ("what did every lens miss?"), returned as raw unadjudicated prose (cannot kill) |
| **Build / typecheck** | No (explicitly assumes CI does it) | No — but reproduction commands actually execute (worktree-isolated, runner's full permissions) |
| **Scope** | Bugs + CLAUDE.md; **general** security-hardening / coverage / quality excluded unless CLAUDE.md requires; out-of-diff lines excluded | Aimed by lenses — can include security/authz, concurrency, data-migration, regression-of-a-fix, performance |
| **Output** | Posts a PR comment via `gh`, link-cited | Structured `{survivors, killed, environment, critics, base_sha}`; **no** PR comment-back |
| **Cost** | Cheap — Haiku orchestration + scoring, 5 Sonnet finders | Heavy — **~288–290k tokens/run** in the M1 pilot; budgets ~120k/claim by design |
| **Setup** | Zero-config, works out of the box | Needs the Workflow tool, worktree isolation, and authored ground + lenses; without the tool you run phases by hand |

---

## Default `/code-review` — pros and cons

**Strengths (do not understate these):**
- **Zero configuration.** Point it at a PR; no ground block, no lenses, no base ref to author. Nothing to get wrong.
- **Cheap and fast.** Haiku does eligibility, CLAUDE.md lookup, change summary, and per-issue scoring; only the 5 finders are Sonnet. This is the whole point — affordable enough to run on *every* PR.
- **PR-native.** Fetches the PR and comments back through `gh` with correctly-formatted permalink citations. A finished workflow, not a set of findings you have to route somewhere.
- **Purpose-built PR context.** Four of its five finders are context-rich — CLAUDE.md adherence, git history, prior-PR comments, code-comment compliance — exactly the context a PR reviewer wants, and it comes for free. (Only the dedicated bug-scan finder is deliberately shallow.)
- **High precision on obvious issues.** The 80-point drop threshold plus an explicit false-positive list (pre-existing issues, linter/typechecker-catchable, out-of-diff lines, lint-silenced, likely-intentional, general quality/coverage/security unless CLAUDE.md) keeps noise low. It errs toward silence.
- **Sufficient for the common case.** Most PRs are not subtle. For a straightforward change, a shallow diff scan plus CLAUDE.md compliance and history context catches what matters.

**Costs / limits (do not hide these):**
- **The bug-scan finder is shallow by design.** Finder #2 is explicitly told to scan only the changes, avoid extra context, and focus on "large bugs" while skipping nitpicks. That is a deliberate precision/recall trade — it can miss subtle, data-dependent, or cross-file defects. (The other four finders are not shallow.)
- **A single cheap scorer gates each issue.** One Haiku agent scores each issue 0–100, and anything under 80 is dropped. There is no ≥2-of-3 safety on the *gate itself*: a real finding that scores low is deleted on one agent's say-so. Five independent finders and the CLAUDE.md double-check soften this in practice, but the drop decision per issue is still single-agent.
- **No ground truth or custom lenses.** You cannot aim it at a specific risk, hand it verified library mechanics, or warn it about a trap the codebase already fell into.
- **Narrower scope.** *General* security-hardening, coverage, and quality issues are on the false-positive list unless a CLAUDE.md demands them — though a genuinely exploitable "large bug" can still surface via the bug-scan finder and clear the scorer.
- **PR-bound.** No PR, no review. It cannot review a branch tip you haven't opened as a PR, a historical commit, or an arbitrary body of work.
- **Does not build or typecheck.** It assumes CI runs those separately.
- **Version drift.** As noted above, "the default" varies by lineage; even the gate shape (0–100 scorer vs binary validator) is not stable across versions.

---

## Evidence-gated fleet — pros and cons

**Strengths (real depth advantages):**
- **Depth on subtle, data-dependent defects.** High-effort finders per lens plus reproduction surfaced an off-by-one that only triggers at an exact byte-alignment (M1 O2) — the kind of bug a shallow diff scan is built to skip. (Caveat: a careful *solo* reviewer also caught this one, at ~1/4 the cost — see the empirical section. The fleet's demonstrated unique add at that N was calibration and robustness, not the catch itself.)
- **Reproduction-backed findings.** A finding that ships a repro gets that repro **re-run** by an independent verifier (which never trusts the claimed repro); it arrives with evidence, not just an assertion.
- **No-single-agent-kill safety.** By design, only ≥2 of 3 base-reaching skeptics can delete a finding; a false negative (a real defect deleted by a bad refutation) is meant to be near-impossible on one agent's word. Note the honest caveat: this ≥2-of-3 skeptic-kill path is **reasoned and red-teamed, not yet exercised** — in the M1 pilot 0 panels ran. What the pilot *did* demonstrate is the separate, structural property that **critics cannot kill at all**: three critics confidently mis-refuted a real HIGH finding and it changed nothing.
- **Aimable.** The ground-truth block and custom lenses let you point it at exactly the risk surface you care about and feed it verified mechanics so finders stop speculating. In small early runs (2 panels / 4 runs) a strong ground block dropped the panel's kill rate toward 0% — a directional signal that finders produced less junk, not a precision guarantee (by construction there was little to kill).
- **Any base / body of work.** Branch tip, an old SHA, or a feature before it lands — not only a PR.
- **A completeness critic.** In the measured runs the highest-yield stage per token — it surfaced the single worst defect of a session that all lenses missed (~3% of budget).

**Costs / limits (do not hide these):**
- **Far more expensive.** ~288–290k tokens per run in the M1 pilot vs ~57–76k for a careful solo reviewer on the same bug; budgets ~120k tokens per claim. **Overkill for routine PRs** — the method's own guidance says to read a two-line change yourself and use 2–3 lenses (not the fleet) for a focused fix.
- **Requires authored inputs.** Without a strong ground block and well-aimed lenses, the method's own docs say to "expect junk" and refute everything — the cheap verify path is *priced on* the finder precision the ground block buys. This is real authoring effort and the single point of failure: a wrong ground fact corrupts every finder in the same direction, and no refutation notices.
- **More infrastructure.** Needs the Workflow tool (may require opt-in) and git worktree isolation. Lacking the tool, you run the phases by hand.
- **More complex, more ways to misconfigure.** The wrong-`base` trap bit multiple runs before the cause was found. Its defenses — preflight sentinel checks, STEP ZERO detached checkouts, SHA pinning, read-discipline — are largely **post-pilot, prompt-only tripwires** added *after* the trap silently sent all three critics to the wrong tree in the pilot; the method itself calls read-discipline "a tripwire, not a cure" (nothing in the harness rejects an out-of-worktree read), and the kill-path version of the fix is unexercised.
- **Worktree isolation is not a security sandbox.** Reproduction commands run with the runner's full permissions, and code under review is untrusted input read by every agent — ≥2-of-3 gives no protection against hostile in-repo text (a correlated channel).
- **No PR integration.** It returns structured findings; wiring them into a PR is on you.

---

## When to use which

Match the tool to the change and the stakes. The choice is not binary — "read it yourself" and "2–3 lenses" sit between the extremes.

| Situation | Reach for |
|---|---|
| A routine PR, well-understood change | **Default `/code-review`** — cheap, fast, PR-native, high precision |
| You want findings posted back on the PR automatically | **Default** — it comments via `gh`; the method does not |
| A two-line change, or formatting/naming/types | **Neither** — read it yourself; lint + typechecker are cheaper |
| A focused fix (tens of lines) where correctness matters | The method with **2–3 lenses**, or one high-effort reviewer |
| A feature/subsystem, or subtle/data-dependent/concurrency logic where a shallow pass would plausibly miss the bug | **Evidence-gated fleet** — full fleet (4–8 lenses + panel + critics) |
| High blast radius — data loss, an internet-facing endpoint, a migration — where a *false negative* is expensive | **Evidence-gated fleet** |
| Reviewing a branch tip, a historical commit, or a non-PR body of work | **Evidence-gated fleet** — the default only reviews PRs |
| Security / concurrency / migration risk not covered by CLAUDE.md | **Evidence-gated fleet** — aim a lens; the default excludes these by default |
| You cannot author even a thin ground block for the area | Reconsider the fleet — its cheap gate is priced on finder precision you'd be unable to supply |

A reasonable pattern: run the **default** on every PR and reserve the **method** for the changes where a missed subtle defect is expensive. For most changes the default is not a compromise — it is the better-calibrated tool for the job. Do not reach past it by reflex.

---

## The empirical caveat (read this before quoting any number)

The only comparative data is a single directional pilot (N=2), and it is weaker than it looks:

- **N = 2.** One easy HIGH (schema mismatch), one subtle MED (byte-alignment off-by-one). Directional only — no statistical significance.
- **The "cheap-pass" arm was a *plugin-shaped stand-in***, **not** the real `/code-review`: 4 shallow finders + a binary validator, no ground block, no dedup. It was informed by the plugin lineages but is not a head-to-head against any installed version. Note too that the real main-lineage `/code-review` reportedly excludes input-dependent issues *by instruction* — so on the subtle bug it might record a **by-design decline**, not a competence miss. Which one is untested.
- **Budgets were natural, not matched.** The fleet ran ~288–290k; solo ran ~57–76k. The open question — does the fleet beat a careful solo reviewer *at matched budget*? — is unanswered.
- **The kill path was never exercised.** Both oracle findings carried repros and took the verified route; **0 panels ran.** The ≥2-of-3 skeptic-kill machinery is reasoned and red-teamed, not pilot-measured.
- **What the pilot actually showed:** on the subtle bug the shallow stand-in missed it entirely (0 findings), while the fleet *and a careful solo reviewer* both caught it — solo at ~1/4 the tokens. At N=2 the fleet's edge over solo was **calibration** (rated the subtle bug MED, matching the shipped fix; solo rated it LOW — a single severity judgment, N=1) and **robustness** (the no-kill invariant absorbed three wrong-tree critic refutations), **not recall**.

Also note: the method's headline figures (junk rate without ground, ~0% kill rate with it, cost projections) come from **early phases and small samples (2 panels, 4 runs)** — treat the *direction* as robust and the exact percentages as indicative, and measure your own once you adopt either tool.

The experiment that would settle this — **M1b** — is not yet run: a real installed `/code-review` as the cheap arm, ≥8 mixed-severity oracles, matched budgets, blinded oracle authoring, and at least one *argued* finding to exercise the panel. Until then, there is **no evidence the fleet beats the default on the common case**, and some evidence that a careful solo reviewer matches the fleet's recall far more cheaply. Read the pilot as a first, honest, underpowered look — not proof.

---

## Bottom line

Use the **default `/code-review`** for cheap, fast, high-precision PR reviews of routine changes — for most PRs it is the correct choice, not a compromise; reach for the **evidence-gated fleet** when a missed subtle defect is expensive enough to justify authoring a ground block and paying an order of magnitude more tokens — and treat the single N=2, stand-in-armed pilot as directional, not decisive.
