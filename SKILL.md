---
name: evidence-gated-review
version: '1.6.1'
description: >-
  Evidence-gated adversarial code review: findings that carry a reproduction are
  verified (cheap), findings that carry only an argument are refuted by a panel.
  Use when reviewing a non-trivial diff, branch, or feature for real, reachable
  correctness defects (not style). Runs a fleet of agents; a single agent may
  confirm a finding but only ≥2 of 3 may kill one.
---

# Evidence-gated review

**Primary path: invoke the workflow.** Assemble the inputs below and call the
Workflow tool — do not run the phases yourself:

```js
Workflow({ name: 'review', args: { base, paths, context, ground, lenses, sentinel? } })
```

> Requires the Workflow tool (it may need opt-in) and the workflow file
> installed; it injects the runtime globals, so the script is not `node`-runnable.
> Pass `args` as a JSON object (a valid JSON *string* is tolerated too) — **not**
> YAML/prose (a non-JSON blob makes the runtime's `JSON.parse` throw).

The runtime executes `review.workflow.js`, and *the script* spawns and
orchestrates the finder / verifier / refuter / critic fleet. Your job is the
**inputs** (above all a strong `ground` block and well-aimed `lenses`) and then
acting on the returned findings. Don't read `review.workflow.js` to learn the
steps — it's a program the runtime runs, not a checklist.

The **Pipeline** below is what the workflow *does*: read it to understand the
shape, or — **only if your harness has no Workflow tool** — to run the phases by
hand (spawning the subagents yourself). Rationale: `METHOD.md`.

## Inputs
- `base` — a concrete ref (branch/SHA) that **contains** the code under review.
  Never `HEAD`; never the parent commit that predates the change.
- `paths` — what's under review. `context` — what changed and why.
- `ground` — the ground-truth block: verified mechanics, measured numbers, known
  traps, and who really uses the code (REAL USE), each with its provenance. This
  buys finder precision; without it, expect junk and refute everything.
  **Template below.**
- `lenses` — `[{key, prompt}]`, one finder per distinct angle. **Catalog + count
  below.**
- `sentinel` — a path that must exist in the code under review; defaults to the
  first `path`, but prefer one the change *created* so it can't also match the
  parent tree.
- Optional: `model` (one model for EVERY agent of the run), `effort` (the Find
  stage only; default `high`), `criticFramings` (an array of strings replacing
  the three critic framings).

## Authoring the two inputs that decide the run

**Ground-truth block** — the input the cheap gate is priced on. Four buckets,
each line carrying its provenance:

    VERIFIED MECHANICS  — how libraries/runtime actually behave HERE
      - <fact>  [MEASURED via `<cmd>`]   or   [ASSERTED from <doc>]
    MEASURED FIGURES    — real numbers a finding might lean on
      - <metric> = <value>  [MEASURED via `<cmd>`]
    KNOWN TRAPS         — mistakes already made here
      - <trap>. Do NOT re-report X, but DO check the claim it's harmless — <where>.
    REAL USE            — who uses this code, through what, on what data
      - <actor> does <action> through <surface>  [ASSERTED from <doc>]
      - real data: <what exists, how much>  [MEASURED via `<cmd>`]
      - ruling: <an edge this codebase keeps meeting, and its class>  [RULED by <who>, <date>]

REAL USE is what every exposure label is judged against, and its rulings win over
the definitions. List who *does* use the code — the untrusted ones too; never
"nobody does X" without "but DO check".

**Lenses** — aim them to *partition* the risk surface, not overlap. Pick from:
correctness · error/edge paths · concurrency/ordering · resource lifecycle ·
security/authz · API/contract · data/migration · performance · history/regressions
(git log/blame vs base). Aim them along real use first — at least one per surface
REAL USE names, phrased as what an actor does; a lens on tests, docs or tooling
returns mostly `latent` findings, so add one on purpose, not by default. ~2–3 for a focused fix, ~4–8 for a feature; budget ~120k
tokens/claim. **Before invoking:** a two-line change — read it yourself; if you
can't author even a thin ground block for the area, reconsider the fleet. (Full
rationale: METHOD.md.)

## Pipeline (what the workflow does)
1. **Preflight (1 cheap agent).** `git checkout --detach <base> && ls <sentinel>`.
   If the sentinel is missing, ABORT — the fleet would review the wrong tree.
2. **Find (1 high-effort agent per lens, each in an isolated worktree).** Every
   agent's STEP ZERO is the same detached checkout + sentinel check. Each finding
   declares `evidence_kind` ∈ {reproduced, measured, argued} and, unless argued,
   a **self-contained** `reproduction_command` (a heredoc that writes/runs/removes
   its own probe — the finder's worktree is private and ephemeral). Finders
   **start from real use** — the paths real actors take, before inputs nobody
   sends — and each finding declares its `exposure` ∈ {everyday, plausible,
   contrived, latent} with a `user_path` (who does what, on what data).
3. **Adjudicate per finding:**
   - `reproduced`/`measured` **with** a non-empty repro command → **Verify (1 agent).** Re-run the
     command (report honestly if it does NOT reproduce) and decide **reachability**
     (can ANY real path deliver the input, however unlikely?). Reproduces AND
     reachable → **CONFIRMED**. Otherwise → **escalate** (do not kill). The
     verifier also labels **exposure** on its own; that label orders the result
     and decides nothing here.
   - `argued` only → **Refute (panel of 3 skeptics)**, each a different kill-angle
     (mechanism / reachability / already-handled). Default to refuted when
     uncertain — but never on exposure: "nobody would do that" is a label, not a
     refutation. Survives iff **fewer than 2 of 3** killed it — and a kill counts
     only from a skeptic that confirmed it reached the base tree (`reachedBase`,
     code-enforced in the tally).
4. **Critique (2–3 critics, wide, different framings).** "What did every lens
   miss?" — coverage (untested failure mode), contract (promises vs delivery),
   interaction (breakage outside the diff). Highest-yield stage per token. Critic
   output is **unadjudicated raw prose** — reproduce each critic lead yourself; it
   is held to a lower bar than a gated finding, not a higher one. That cuts both
   ways: a critic's "clean"/"not a bug" verdict is raw prose too — it cannot kill
   or downgrade a gated finding; resolve any critic-vs-finding contradiction
   against primary source yourself (RUNLOG run 011: a critic's confident CLEAN on
   an iPad share defect was disproven by the plugin's own source). Critics are
   also handed each **kill** with its reasons — to check, not to re-report.

## Non-negotiables
- **A single agent may CONFIRM; only ≥2 of 3 may KILL** — and each of those ≥2 must
  have confirmed it reached the base tree (`reachedBase`, code-enforced on the
  panel), so a skeptic that could not reach base cannot contribute a kill. A failed
  verifier escalates, it never deletes. (A deleted real defect costs far more than a
  disproven bad one.)
- **Exposure orders; it never kills.** Every finding is labelled `everyday` /
  `plausible` / `contrived` / `latent` — who actually hits it, and how. An
  attacker is a real actor, and one real record that triggers it is enough (both:
  at least `plausible`); a test or gate outside the product that cannot fail is
  `latent`, a check in the shipped code path is not. No step kills,
  skips or hides a finding on the label, and it takes two agents to order one
  low: of a finder's and a *confirming* verifier's labels the HIGHER stands, and
  a finding called low with no second label that counts — a lone label, or a
  verifier the panel overruled — is held at `plausible`. (METHOD §7.)
- **Isolate every agent that can write.** The write is the hazard, not the word
  "review"; prose saying "read-only" is not a sandbox. (A worktree isolates git
  state, not the filesystem/network — repro commands run with full permissions,
  and in-repo text is untrusted input to all agents; see METHOD §6.)
- **Read reviewed source from the base tree only.** The STEP ZERO checkout moves
  only that worktree's HEAD; an absolute path into another checkout (the one it is
  nested inside) silently reads the wrong tree, and `git rev-parse HEAD` won't warn
  you. Read via `git show <base>:<file>` (cwd-immune) or an absolute path under the
  worktree root STEP ZERO prints — never a bare relative path or a foreign-checkout
  absolute path. (Enforced in-prompt for all roles, and in-code on the kill path — a
  panel vote counts as a kill only with confirmed base-reach; measured in an early
  directional pilot.)
- **Re-run every surviving finding yourself before fixing.** Findings are leads,
  not verdicts.
- **Never trust a reproduction** — run it. **Never trust `evidence_kind`** — the
  verify step exists to check it.
- **Guard the ground-truth block:** provenance per claim; never write "don't
  report X" without "but DO check X" (a muzzle decides the findings).

## Finding schema (per finding)
`title, file, line, severity(HIGH|MED|LOW), summary, failure_scenario` (reachable
input → wrong output), `user_path` (who hits it and how, in real use),
`exposure(everyday|plausible|contrived|latent)`, `evidence_kind`, `reproduction_command`
(self-contained; empty only if argued), `observed_output`, `evidence`.
Severity: HIGH = reachable wrong output / data loss / crash; MED = reachable
degradation or edge-case wrong output; LOW = minor / hard-to-reach.
Exposure is a separate axis: everyday = an ordinary actor doing what the feature
exists for, in its ordinary order and volume; plausible = a real actor can hit
it without trying to (uncommon but legitimate, or the environment misbehaving);
contrived = only an input built to trigger it gets there; latent = nobody hits it
as shipped (the product is right today; a test or gate outside it, an unread
description or unreached code is weak — a check in the shipped code path that
cannot fail is labelled by who gets past it).

## After the run
`survivors` comes ordered most-exposed first, then most severe: work it from the
top (this order wins; it is not sorted by route, so within a class take the
panel-route survivors first yourself). Fix
`everyday` and `plausible` survivors; a `contrived` or `latent` one is a one-line
note unless you are told otherwise — but first read its `user_path` against the
REAL USE bucket and its labels (`exposure_labels`): if it names an actor or a
surface the bucket lacks, the bucket is wrong, not the finding. A real-use bug
labelled too low is the one harm this label can do.
Reproduce every survivor yourself before fixing — `unadjudicated` ones first
(their verifier or panel could not run: a raw finder claim nobody checked), then
`argued`→panel survivors (no repro); spot-check `verified`-route ones via the
repro they carry. De-dup survivors (one defect can surface from several lenses).
Check `lenses` and `critics_missing`: a lens that `died` or `bailed`, or a critic
that did not run, is a surface nobody reviewed — not an empty one; re-run it.
Skim `killed`, and re-read first any kill whose votes concede the mechanism.
Read `critics[]` in FULL (raw, unverified). Afterward, promote confirmed mechanics/traps back into the
ground block so next time is cheaper (METHOD.md → "After a run: grow the block").

## Health signals (watch for precision drift)
- **escalation rate** climbing → finder precision dropping.
- **reproduced:argued ratio** shifting toward argued → unfamiliar territory;
  widen refutation and enrich the ground-truth block.
- **exposure disagreement** (`exposure.disputed` of `exposure.checked`) high →
  finders and verifiers read the definitions or the REAL USE bucket differently;
  add a ruling to the bucket before trusting the order. LOW disagreement proves
  nothing: a bucket that leaves an actor out makes them agree.
