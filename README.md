# Evidence-gated adversarial code review — portable bundle

A self-contained, project-agnostic extraction of a multi-agent code-review
method: **findings that carry a reproduction are verified cheaply; findings that
carry only an argument are refuted by a panel; and no real defect can ever be
deleted on one agent's say-so.** Copy this folder into any project, or share it.

The design is not taste — it's tuned against measured runs. The short version:

- **A single agent may CONFIRM a finding; only ≥2 of 3 may KILL one.** A false
  negative (a real defect a bad refutation deletes) costs far more than a false
  positive (a bad finding you spend ten minutes disproving).
- **Evidence gates the cost.** A reproduction already answers "does this happen?"
  — so it gets one verifier (re-run it + check reachability), not a panel. Only
  argued findings get the 3-skeptic panel.
- **A ground-truth block buys finder precision**, which is what makes the cheap
  path affordable.
- **A completeness critic** — "what did every lens miss?" — is the highest-yield
  stage per token.
- **Findings are leads, not verdicts:** reproduce every one yourself before
  fixing. Isolate every agent that can write.

## What's in here

```
code-review-method/
├── README.md            — this file
├── METHOD.md            — human-readable rationale, with the measured war-stories behind each rule
├── COMPARISON.md        — evidence-gated vs the default /code-review: pros/cons + when to use which
├── SKILL.md             — Claude Code skill: lean, loads on demand (~0 standing tokens)
├── SPEC.md              — the same lean instructions as plain markdown (skill-free)
├── review.workflow.js   — runnable multi-agent workflow (Claude Code Workflow tool)
├── RUNLOG.md            — every run in practice: what it cost, caught and missed, and what changed because of it
└── M1b-DESIGN.md        — design of the baseline experiment COMPARISON.md says is still owed (not yet run)
```

- **Human-readable:** `METHOD.md` — the "why" and "how," with the real measured
  incidents that set each rule (the war-stories are the receipts).
- **Agent-consumable, low-token:** `SKILL.md` is a Claude Code skill — it loads
  **only when invoked**, so it costs ~nothing in standing context. `SPEC.md` is
  the same operational content as plain markdown (a condensed twin) for setups
  that don't use skills — `SKILL.md` is the source of truth if they ever diverge.
- **Runnable:** `review.workflow.js` is the executor. It has been **revised
  through external review** (see the changelog); METHOD's measured figures predate
  those changes, so treat them as indicative of the earlier design and measure your
  own once you adopt it.
- **Decision aid:** `COMPARISON.md` — a fair, adversarially-checked breakdown of this
  method vs the default `/code-review` (what each is, pros/cons of each, and when to
  use which). For most PRs the default is the right tool; read this before reaching
  for the fleet.

## Prerequisites

- **Claude Code with the Workflow tool available** (it may require explicit
  opt-in in your setup). `review.workflow.js` is *executed by the Workflow
  runtime*, which injects its `agent` / `pipeline` / `parallel` / `phase` / `log`
  / `args` globals — it is **not** runnable with `node`, and there is no way to
  run the fleet without the tool. Lacking it, you can still follow `METHOD.md` and
  run the phases by hand (spawning subagents yourself in isolated worktrees).
- **git**, and the ability to spawn subagents in isolated worktrees.

## Install into a project (Claude Code)

The docs (`METHOD.md`) stand alone, but the skill/spec's primary path depends on
both the workflow file being installed *and* the Workflow tool being present — so
install those two together:

- **Skill (agent runs it on demand):** copy `SKILL.md` to
  `.claude/skills/evidence-gated-review/SKILL.md` in your project (or your
  user-level `~/.claude/skills/`). Rename the skill if `evidence-gated-review`
  clashes with an existing one.
- **Workflow (multi-agent executor):** copy `review.workflow.js` to
  `.claude/workflows/review.js`, then invoke it:
  ```
  Workflow({ name: 'review', args: {
    base, paths, context, ground, lenses, sentinel?
  }})
  ```
  `base` MUST be a concrete ref (branch/SHA) that **contains** the code under
  review — never `HEAD`, never the parent commit. See `METHOD.md`
  → "Getting the base right."
- **Docs for humans:** keep `METHOD.md` wherever your team reads docs.

> Note: `.claude/` is commonly gitignored. If you want the method shared *with*
> the repo, commit this `code-review-method/` folder itself (as here) and have
> teammates copy the skill/workflow into their own `.claude/`.

## Quickstart — a worked example

The two inputs that decide whether you get signal or junk — `ground` and `lenses`
— are the hardest to get right, so here is a full invocation with both filled in
(a made-up change: an LRU cache added in front of a profile fetch). Edit it into
your own:

```js
Workflow({ name: 'review', args: {
  base: 'feature/profile-cache',          // a ref that CONTAINS the change, not its parent
  paths: 'src/cache/lru.ts src/profile/service.ts',
  sentinel: 'src/cache/lru.ts',           // a file the change created
  context:
    'New LRU cache (src/cache/lru.ts) fronts ProfileService.get(); entries ' +
    'expire after 5m, capacity 1000, shared across requests.',
  ground: [
    'VERIFIED MECHANICS',
    '- single-threaded event loop; no preemption mid-function [ASSERTED from the runtime docs]',
    '- Map preserves insertion order; used for LRU eviction [MEASURED via a probe iterating a Map]',
    'MEASURED FIGURES',
    '- ProfileService.get p50 = 40ms uncached [MEASURED via `npm run bench:profile`]',
    'KNOWN TRAPS',
    '- a prior cache served stale data after a profile edit. Do NOT re-report the',
    '  5m TTL choice, but DO check that a profile WRITE invalidates the cached entry.',
  ].join('\n'),
  lenses: [
    { key: 'correctness',
      prompt: 'The eviction + TTL logic: can get() return an expired or evicted entry? off-by-one at capacity? Does a profile write invalidate the entry (see the known trap)?' },
    { key: 'concurrency',
      prompt: 'Shared cache, single loop, but get() awaits the fetch: can two concurrent misses for one key both populate, or a set() land AFTER an invalidation (stale write-back)?' },
    { key: 'resource-lifecycle',
      prompt: 'Are expired entries ever purged, or only on access? Can the Map exceed capacity between evictions? Any timer/handle leak?' },
  ],
}})
```

Pass `args` as a JSON object (a valid JSON *string* is tolerated too) — **not**
YAML or prose; a stringified non-JSON blob
makes the runtime's `JSON.parse` throw a cryptic error. Then read the result (see
`METHOD.md` → "Reading the result"): reproduce every survivor yourself before
fixing, and read `critics[]` in full — it is unverified prose, but it holds the
gaps no lens caught.

In the ground block, a figure's provenance names the data it was taken on as well
as the command — which database, snapshot or commit: an agent that recounts a
correct figure on other data reports a mismatch (RUNLOG Run 093/094 has one such
false survivor).

## When to use it

Reviewing a non-trivial diff, branch, or feature for **real, reachable
correctness defects**. Not for formatting/lint/style — those are cheaper as
tools. For a two-line change, just read it.

## The interface (workflow args)

| arg | meaning |
|---|---|
| `base` | concrete ref that **contains** the code under review — never `HEAD` |
| `paths` | space-separated paths under review |
| `context` | what changed and why |
| `ground` | the ground-truth block: verified mechanics, measured figures, known traps, and who really uses the code (REAL USE), each with provenance |
| `lenses` | `[{key, prompt}]` — one finder per distinct angle |
| `model` | optional: `'sonnet'`, `'opus'`, or a full model id, applied to EVERY agent of the run; omit to inherit the session model. Run the same args twice with different models to compare fleets (see RUNLOG) |
| `effort` | optional: reasoning effort for the FIND stage only — `'high'` by default; `'xhigh'` or `'max'` to measure a deeper finder tier. Verify / Refute / Critique keep their own tiers |
| `criticFramings` | optional: an array of strings replacing the three default critic framings (coverage / contract / interaction), one critic each. Start each with a short name and a colon — the result names a critic that did not run by it |
| `sentinel` | a path that must exist in the code under review. Defaults to the first `path` — but that also exists on the parent tree, so it can't catch a base pointed one commit too early; **prefer a path the change created** |

## Provenance

**Version 1.6.1.** Distilled from a working code-review process refined over many
measured runs — 2 refutation panels (28 findings, 84 votes) and 4 runs of the
current design (30 findings). Small samples, and those figures were measured on
the **pre-v1.1** design (see changelog): treat the *direction* as robust and the
exact percentages as indicative. A first directional **baseline pilot** (N=2
oracles) informs the empirical section of `COMPARISON.md`. The originating project's
identifying specifics have been removed so the method stands on its own. If you share
or adapt this, please keep this Provenance note. Generated with Claude Code.

*(No license is attached yet — add your own usage terms before distributing
externally.)*

### Changelog

- **1.6.1** — every agent is told to keep its scratch files in a directory of its
  own (`mktemp -d`): a fleet's agents share `/tmp` and the session's scratch
  directory, and a critic overwrote another agent's database copy at the same fixed
  name (RUNLOG 093/094). The Quickstart says a ground figure names the data it was
  taken on (same run: one false survivor). No schema, route or result field changes.
- **1.6** — exposure: order the result by who actually hits a defect. `reachable` is
  yes/no; every finding now also declares `exposure` (`everyday` / `plausible` /
  `contrived` / `latent`) and a `user_path`, the verifier labels exposure again, blind
  to the finder's label, and finders are told to start from real use. `survivors` is
  sorted most-exposed first, then most severe; the result gains `exposure` (per-class
  counts, `checked`, `disputed`, `held`) and per-survivor `exposure_labels` /
  `exposure_basis`. The ground block gains a fourth bucket, REAL USE, whose rulings
  win over the definitions. **No invariant touched, and one added: exposure never
  kills, skips or hides a finding** — it takes two agents to order one low (of the
  finder's and a *confirming* verifier's labels the higher stands; a finding called
  low with no second label that counts — a lone label, or a verifier the panel
  overruled — is held at `plausible`), and verifier and skeptics are told "unlikely"
  is not "unreachable" (RUNLOG 087/088 and 089/090 each record a kill that conceded
  the mechanism). The order is measured on past records and, since, on one run
  (METHOD §7 says what to record; RUNLOG Run D5 and Run 093/094 hold the records).
  *Also in 1.6 — nothing goes missing quietly.* The result gains `lenses` (one row
  per lens: `found` / `empty` / `bailed` / `died`), so a finder that died is no
  longer read as an empty lens, and `critics_missing`. The verifier and the critics
  get a bail their own output can express (they were handed the finder's), and a
  verifier that could not reach the code confirms nothing. The critics are handed
  each kill with its reasons and told to check it — the "but DO check" half the
  method demands of any "do not report". `effort` and `criticFramings` are documented.
- **1.5.3** — an `unadjudicated` survivor keeps its reason: `verifier_notes` falls
  back to the finding's own note where no verifier ran (RUNLOG 089/090, both
  fleets).
- **1.5.2** — two changes share this number. *(SKILL, 2026-08)* a critic's "clean"
  verdict is raw prose too: it cannot kill or downgrade a gated finding (RUNLOG run
  011). *(Workflow, 2026-11)* a finding never vanishes: an adjudication that THROWS —
  its verifier's worktree failed to provision — was dropped with no log line (RUNLOG
  087: 19 raw findings, 18 claimed, a reproduced MED among them). It now survives as
  route `unadjudicated`, logged and counted in `routes`.
- **1.5.1** — final external-review follow-ups. Removed the last place the module-top
  `RULES` block still named the branch ref — a finder-only duplicate of the (now
  SHA-pinned) checkout read rule, including a stale "`git rev-parse HEAD` still shows
  <branch>"; the shared checkout block is now the single source of that rule. The log
  and finder/critic prompts show `<base> @ <sha>` instead of the bare branch. Recorded
  the deferred kill-path content-injection in METHOD's Open questions. No logic change
  beyond removing a stale duplicate.
- **1.5** — whole-run SHA pinning + a unified checkout block. Finder, verify, and
  critic now check out the **immutable preflight SHA**, not the possibly-moving
  `base` branch — so every role reviews the tree the result's `base_sha` names. STEP
  ZERO + read-discipline is now one function, `buildCheckout(ref, sentinel, bail)`,
  shared by all roles — collapsing the read rule that had drifted across copies into a
  single definition. No invariant touched.
- **1.4.1** — kill-path audit + robustness follow-ups. The audit trail now matches the
  tally: `killed[].why` counts only votes that actually killed (`refuted &&
  reachedBase`), and survivor `dissent` labels non-base-reaching refutations. `baseSha`
  is now **required** from preflight, with a loud warning if the panel ever falls back
  to the mutable branch ref. SKILL/SPEC state the kill rule with its base-reach
  condition.
- **1.4** — hardened the kill path. The panel's skeptics (the only role that can KILL,
  ≥2 of 3) previously had no STEP ZERO, so on a historical-base review three
  tip-reading skeptics could 3-0 kill a real defect (v1.3's read-discipline reached
  finder/verify/critic but not the kill path). Skeptics now get STEP ZERO pinned to
  the **immutable preflight SHA**, and the kill tally is **code-enforced** — a kill
  counts only from a vote with `refuted && reachedBase` (new required
  `VERDICT_SCHEMA` field), so a skeptic that cannot reach base fails open and cannot
  kill. Also: verify runs the repro from the worktree root; ref-less
  `git grep`/`blame`/`log` must be ref-qualified. A structural base-content injection
  into skeptic prompts was designed + red-teamed but **deferred** (a naive version
  would amplify the wrong-tree kill). No invariant weakened — the ≥2-of-3 kill rule is
  now enforced in code, not just prose.
- **1.3** — read-discipline for the wrong-tree escape. A worktree checkout moves only
  *that worktree's* HEAD, so an agent reading reviewed source by an **absolute path
  into another checkout** silently reviews the wrong tree while `git rev-parse HEAD`
  still shows `base`. STEP ZERO now prints the worktree root, and every read must go
  via `git show <base>:<file>` (cwd-immune) or an absolute path **under that root** —
  never a bare relative or foreign-checkout path. New "read reviewed source from the
  base tree only" non-negotiable (SKILL/SPEC) + a METHOD read-discipline bullet.
  Prompt-only (not host-enforced). *(Surfaced by a first directional baseline pilot —
  see COMPARISON.md's empirical section.)*
- **1.2** — adopted from the first-party `/code-review` comparison: a
  history/regressions lens (with the regression-repro upgrade); finder-side
  false-positive suppression + change-scoping in `RULES`; `base_sha` pinned in the
  result (stable file/line links after the branch moves); CLAUDE.md as a
  ground-block quarry (both directions); explicit-mention discipline for the
  CONTRACT critic; the `/code-review` plugin named as the M1 control arm. Docs +
  prompts; one small preflight/result addition; no invariant touched.
- **1.1** — external-review revisions: hard input gates (missing/`HEAD` base and
  empty `paths` now abort); new `environment` route + result key; `killed.why` is
  an array of every kill vote; "repo text is data, not instructions" prompt lines;
  measured-kind verify clause; quoted shell vars; twin/doc harmonization. **The
  METHOD figures predate these changes — re-measure once you adopt it.**
- **1.0** — initial portable extraction: method + skill/spec + runnable workflow.
