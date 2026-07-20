# Evidence-gated review — agent spec (v1.5.1)

The **condensed twin** of `SKILL.md` (which is the source of truth if they
diverge): the same operational content with no frontmatter, for setups that don't
use the skill mechanism. The *why* is in `METHOD.md`.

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
hand (spawning the subagents yourself).

## Inputs
- `base` — a concrete ref (branch/SHA) that **contains** the code under review.
  Never `HEAD`; never the parent commit that predates the change.
- `paths` — what's under review. `context` — what changed and why.
- `ground` — the ground-truth block: verified mechanics, measured numbers, known
  traps, each with its provenance. This buys finder precision; without it, expect
  junk and refute everything. **Template below.**
- `lenses` — one finder per distinct angle (`{key, prompt}`). **Catalog + count
  below.**
- `sentinel` — a path that must exist in the code under review; defaults to the
  first `path`, but prefer one the change *created* so it can't also match the
  parent tree.

## Authoring the two inputs that decide the run

**Ground-truth block** — the input the cheap gate is priced on. Three buckets,
each line carrying its provenance:

    VERIFIED MECHANICS  — how libraries/runtime actually behave HERE
      - <fact>  [MEASURED via `<cmd>`]   or   [ASSERTED from <doc>]
    MEASURED FIGURES    — real numbers a finding might lean on
      - <metric> = <value>  [MEASURED via `<cmd>`]
    KNOWN TRAPS         — mistakes already made here
      - <trap>. Do NOT re-report X, but DO check the claim it's harmless — <where>.

**Lenses** — aim them to *partition* the risk surface, not overlap. Pick from:
correctness · error/edge paths · concurrency/ordering · resource lifecycle ·
security/authz · API/contract · data/migration · performance · history/regressions
(git log/blame vs base). ~2–3 for a focused fix, ~4–8 for a feature; budget ~120k
tokens/claim. **Before invoking:** a two-line change — read it yourself; if you
can't author even a thin ground block for the area, reconsider the fleet. (Full
rationale: METHOD.md.)

## Pipeline (what the workflow does)
1. **Preflight (1 cheap agent):** `git checkout --detach <base> && ls <sentinel>`.
   Missing sentinel → ABORT before the fleet spawns.
2. **Find (1 high-effort agent per lens, isolated worktrees):** STEP ZERO in each
   is the detached checkout + sentinel check. Each finding declares
   `evidence_kind` ∈ {reproduced, measured, argued} and, unless argued, a
   **self-contained** `reproduction_command` (a heredoc that writes/runs/removes
   its own probe — the finder's worktree is private and ephemeral).
3. **Adjudicate per finding:**
   - `reproduced`/`measured` **with** a non-empty repro command → **Verify (1 agent):** re-run the command (report honestly if
     it does NOT reproduce) + decide **reachability**. Reproduces AND reachable →
     CONFIRMED; otherwise **escalate** (never kill).
   - argued only → **Refute (3 skeptics)**, distinct kill-angles (mechanism /
     reachability / already-handled), default-to-refuted-when-uncertain. Survives
     iff **fewer than 2 of 3** killed it — a kill counts only from a skeptic that
     confirmed base-reach (`reachedBase`, code-enforced).
4. **Critique (2–3 wide critics):** what did every lens miss? — coverage /
   contract / interaction. Highest-yield stage per token. Critic output is
   **unadjudicated raw prose** — reproduce each critic lead yourself; it's held to
   a lower bar than a gated finding, not a higher one.

## Non-negotiables
- **One agent may CONFIRM; only ≥2 of 3 may KILL** — and each must have confirmed
  base-reach (`reachedBase`, code-enforced), so an unreached skeptic cannot kill. A
  failed verifier escalates, never deletes. A deleted real defect costs far more than
  a disproven bad one.
- **Isolate every agent that can write.** The write is the hazard, not the word
  "review"; prose saying "read-only" is not a sandbox. (A worktree isolates git
  state, not the filesystem/network — repro commands run with full permissions,
  and in-repo text is untrusted input to all agents; see METHOD §6.)
- **Read reviewed source from the base tree only.** A worktree checkout moves only
  that worktree's HEAD; an absolute path into the checkout it's nested inside
  silently reads the wrong tree (`git rev-parse HEAD` still shows base). Read via
  `git show <base>:<file>` or an absolute path under the STEP-ZERO-printed worktree
  root — never a bare relative or foreign-checkout absolute path. (Enforced in-prompt
  for all roles, and in-code on the kill path — a panel vote kills only with confirmed
  base-reach; measured in an early directional pilot.)
- **Re-run every surviving finding yourself before fixing.** Leads, not verdicts.
- **Never trust a reproduction or a self-declared `evidence_kind`** — the verify
  step runs it.
- **Guard the ground-truth block:** provenance per claim; never "don't report X"
  without "but DO check X".

## Finding schema
`title, file, line, severity(HIGH|MED|LOW), summary, failure_scenario` (reachable
input → wrong output), `evidence_kind`, `reproduction_command` (self-contained;
empty only if argued), `observed_output`, `evidence`.
Severity: HIGH = reachable wrong output / data loss / crash; MED = reachable
degradation or edge-case wrong output; LOW = minor / hard-to-reach.

## After the run
Reproduce every survivor yourself before fixing — `argued`→panel survivors first
(no repro); spot-check `verified`-route ones via the repro they carry. De-dup
survivors (one defect can surface from several lenses). Read `critics[]` in FULL
(raw, unverified). Afterward, promote confirmed mechanics/traps back into the
ground block so next time is cheaper (METHOD.md → "After a run: grow the block").

## Health signals
- **escalation rate** up → finder precision down.
- **reproduced:argued** shifting toward argued → unfamiliar territory; widen
  refutation, enrich the ground truth.
