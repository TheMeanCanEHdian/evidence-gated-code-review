# Evidence-gated adversarial code review

A method for reviewing a diff or a body of work with a fleet of agents, tuned so
that **a false negative — a real defect deleted by a bad refutation — can never
happen on one agent's say-so**, while spending most of the budget where it
actually buys correctness. Each rule below carries the **measured incident** that
set it — almost every one is counter-intuitive, and the war-stories are the
receipts for why the intuitive alternative was the one the data rejected.

This document is the *reasoning*. The runnable form is `review.workflow.js`; the
lean form an agent loads is `SKILL.md` / `SPEC.md`. Read this before changing any
of them — the design is a response to measured behavior, not taste.

> **Evidence base.** The figures below come from 2 refutation panels (28 findings,
> 84 refuter votes) and 4 runs of the current design (30 findings) — small
> samples. Treat the *direction* as robust and the exact percentages as
> indicative; measure your own once you adopt it.

## When to use it

- Reviewing a non-trivial diff, a branch, or a feature before it lands.
- You want *correctness* findings (real, reachable defects), not style nits.
- You can afford a fleet of agents. For a two-line change, read it yourself.

Not for: formatting, lint, or "does it match the style guide" — those are
cheaper as tools.

**Match the effort to the change — don't reach for the fleet by reflex:**

| change | reach for |
|---|---|
| formatting / naming / types | lint, the type-checker, existing tests |
| a focused fix (tens of lines) | 2–3 lenses, or one high-effort reviewer agent |
| a feature / subsystem | the full fleet: 4–8 lenses + panel + critics |
| unfamiliar area, thin ground truth | the full fleet, and expect ~16–18% junk — let the panel work |

A full run spawns N high-effort finders + a verifier or 3-skeptic panel *per
finding* + 2–3 high-effort critics — budget on the order of **~120k tokens per
claim**. Start small (~2 lenses on a focused diff) and widen only if the change
warrants it.

---

## The shape

```
Preflight   1 cheap agent: prove the checkout reaches the code before spending a fleet
              ▼
Find        N lenses, isolated worktrees, high effort
              │  each finding declares evidence_kind: reproduced | measured | argued
              ▼
Adjudicate    ├── reproduced | measured ─▶ Verify   1 agent: re-run the repro + check reachability
              │                             │  reproduces AND reachable ──▶ CONFIRMED
              │                             │  otherwise ──▶ escalate ──────┐
              └── argued only ─────────────────────────────────────────────▶│
                                                                            ▼
                                                       Refute   3 diverse skeptics, ≥2 kills
              ▼
Critique    2–3 critics, different framings — "what did every lens miss?"
```

Every finding also carries an **exposure** label — who actually hits it, and how
(§7). It is not a box in this diagram because it decides nothing in it: it orders
the result.

---

## 1. Confirm cheaply, kill expensively — never let one agent delete a finding

> **A single agent may CONFIRM a finding. Only ≥2 of 3 may KILL one.**

> **Measured.** Across two full refutation panels — 28 findings, 84 refuter votes
> — the panel killed **nothing** and cost **72% of the budget**. 81 of 84 votes
> were "could not refute," *despite* the skeptics being told to default to
> refuting when uncertain; refuters cost **2.9× the finders** that produced the
> work they checked.
>
> That looks like an argument for a lighter gate — until you look at the split
> votes. **Three findings split 1-of-3, and in all three the lone dissenter was
> WRONG:** the finding was real and independently confirmed afterward. A
> single-refuter "refuted → dead" gate would therefore have deleted 3 of 28 real
> findings — an **11% false-negative rate, on a coin flip.**

The asymmetry underneath: **a false negative costs far more than a false
positive.** A bad finding that survives costs you ten minutes at your desk. A
real defect a bad refutation deletes is gone — it ships. So the cheap,
single-agent path may only ever *confirm*; a verifier that fails **escalates**,
it never kills. That is what makes the cheap path safe.

## 2. Evidence-gated adjudication — pay for what's actually open

A refutation panel spends most of its tokens on one question: *does this actually
happen?* A finding that ships a reproduction has already answered it. Send it to
one verifier that does the two things the repro leaves open — **re-run it**
(never trust the claim) and **decide reachability** (can the input arrive?). A
finding that carries only an **argument** gets the full 3-angle panel. (The same
verifier also labels the finding's exposure — §7 — which decides nothing here.)

> **Measured cost, projected saving.** The panel cost is measured: ~84 refuters,
> 4.1M tokens. The *saving* is a projection — swap in ~28 verifiers on the same
> findings and it models to **~1.4M (~47% of review cost)** at an identical
> outcome, with the escalation path spending only where evidence is contested.
> What IS measured is the per-**claim** cost (the honest unit): an ungrounded
> panel ran ~190–230k tokens/claim; the evidence-gated design ran **~123k, flat
> across 2 and 4 lenses** — real efficiency that does not decay as the run widens.

> **A measurement lesson worth stealing.** An earlier write-up of this claimed a
> bigger speedup by comparing *whole-run* token totals across different review
> scopes; corrected to the per-claim unit the honest figure is ~1.6–1.9×. Compare
> per claim, not per run — the per-run comparison is exactly the error this
> method exists to catch.

> **Why you can't trust the repro.** The verify step earns its keep the first
> time you use it: in one run **every claimed reproduction command was
> unrunnable** — finders referenced probe files created in their own ephemeral,
> per-agent worktrees, invisible to everyone else. The measurements were right,
> but only a verify step re-deriving them independently would ever have caught
> the evidence-hygiene hole. (Fix: the schema now demands a *self-contained*
> command — a heredoc that writes, runs, and removes its own probe.)

## 3. The ground-truth block is load-bearing — and the single point of failure

The cheap path is priced on finder precision. Well-grounded finders stop
producing the speculation a panel exists to filter.

> **Measured.** Early phases ran with **no ground-truth block** and a **~17–18%
> junk rate**. Once every finder was handed verified library mechanics, measured
> figures, and a list of traps the codebase had already fallen into, the panel's
> **kill rate dropped to 0%** — the finders simply stopped producing junk. The
> ground-truth block is not decoration; it is what makes the cheap path
> affordable.

Which makes it the one input that, if wrong, corrupts everything: every finder
inherits the same error, so the findings are wrong *in the same direction* and no
refutation notices — the skeptics inherit it too. Two disciplines:

- **Provenance per claim.** State the command or source behind each fact. Mark
  MEASURED vs merely ASSERTED, and let finders challenge anything they lean on.
- **Never write "do not report X" without "but DO check X".**

> **Measured — the muzzle.** A block once said a widget's known limitation was
> "knowingly accepted… do NOT report it as a new discovery, **but DO check the
> author's claim that it is harmless**." The MED defect that run found was
> reachable *through that exact mechanism* — and the "but DO check" clause was the
> only reason it surfaced. It had been added by luck, not by rule. A block that
> tells finders what *not* to look at is a block that decides the findings.

(Suppressing whole *categories* — style, lint-catchable, out-of-scope-by-age — is
**not** a muzzle: the "not for style" boundary already does that, and the finder
RULES suppress those categories directly. A muzzle hides specific *content* a
finding might otherwise surface. Keep the two straight — the next reviewer will
check.)

### Authoring a ground-truth block

It cannot be overstated: this is the input the cheap gate is priced on, and the
one input with no default. A usable shape is four buckets, every line carrying
its provenance:

~~~
VERIFIED MECHANICS  — how the libraries/runtime actually behave HERE
  - <fact>  [MEASURED via `<command>`]     e.g. the UI framework emits no image
                                           load progress on web  [MEASURED via a probe render]
  - <fact>  [ASSERTED from <doc/source>]   e.g. the ORM batches writes per txn
                                           [ASSERTED from the ORM guide]
MEASURED FIGURES    — real numbers a finding might lean on
  - <metric> = <value>  [MEASURED via `<command>`]
KNOWN TRAPS         — mistakes this codebase has already made
  - <trap>. Do NOT re-report the known limitation X, but DO check the claim
    that it is harmless — <where it could still bite>.
REAL USE            — who uses this code, through what, on what data (§7)
  - <actor> does <action> through <surface>  [ASSERTED from <doc/source>]
                                           e.g. a member edits a record in the web
                                           form; an untrusted client calls the public API
  - real data: <what exists, how much>  [MEASURED via `<command>`]
  - ruling: <an edge this codebase keeps meeting, and its class>  [RULED by <who>, <date>]
                                           e.g. text nobody has typed yet: contrived
~~~

The REAL USE bucket is what every exposure label (§7) is judged against, so it
fails the way the rest of the block does: leave an actor or a surface out and
every agent calls that actor's bugs `contrived`, all in the same direction. List
who *does* use the code — including the untrusted ones — and never write "nobody
does X" without "but DO check". A `ruling` line settles an edge the definitions
leave open for *this* codebase, and wins over them — so it carries a name and a
date, not a provenance tag, and it is the first thing to re-read when the order
of a result looks wrong.

Rules of thumb: include a fact only if a finder's conclusion could turn on it;
keep per-lens specifics in the lens prompt, not here; when unsure whether a fact
is MEASURED, it is ASSERTED. A thin block is not neutral — it reopens the junk
rate the cheap gate cannot filter.

An existing `CLAUDE.md` (or equivalent house rules) is a starting **quarry** for
KNOWN TRAPS and mechanics — pull them in as **ASSERTED** (they are guidelines, not
measurements), and never as a content muzzle without the DO-check half. Do *not*
auto-ingest it into the workflow: unvetted guidelines entering the single point of
failure without provenance is the hazard this section is about.

> **The panel is not obsolete — your finders got more precise.** Ungrounded early
> phases killed ~16–18% of findings; a strong block dropped that to 0%. Read a 0%
> kill rate as "the finders stopped producing junk," not "drop the panel." With a
> thin block (new area, unfamiliar library) expect the ~17% junk rate and let the
> panel do its job.

### After a run: grow the block

The block is a **living artifact per codebase**, not a per-run input written from
scratch — it is how the method gets cheaper over time. After each run, promote:

- every verifier-confirmed mechanic → **VERIFIED MECHANICS** (with its command);
- every CONFIRMED defect's root cause → **KNOWN TRAPS**;
- every plausible-but-killed finding → a **"do not re-report X, but DO check…"**
  muzzle entry (always phrased *with* the check, never without it).

And the reverse flow: a CONFIRMED trap that is really a *convention* belongs in the
codebase's `CLAUDE.md` too, where every future Claude session — and the default
`/code-review` plugin — sees it for free.

## 4. The completeness critic is the highest-yield stage per token

Lenses are a lattice: they find what they're pointed at. The critic is the only
stage that asks what nobody looked for — so it runs **wide** (2–3 framings:
coverage, contract, interaction).

> **Measured.** The critic cost **3% of the budget** and found the single worst
> defect of the session: an input widget resolving Enter through its
> *display-filtered* suggestion list, so typing a prefix + Enter minted the exact
> junk near-duplicate the widget existed to prevent. **All eight finder lenses
> and 4.1M tokens of refutation missed it.** In another run the critics caught a
> **HIGH** — a character-count gate on a non-spanning row that let a 1,397-char
> multi-line input reach a rendering hang band — *live in a deployed build*, and
> introduced by the fix for the previous review's finding.

**Critic output is unadjudicated — the rawest leads of the run.** Unlike findings,
critic hits skip the verify/refute gate entirely: they come back as free-form
prose, unverified and unrated. That is deliberate — a schema would blunt "what did
everyone miss" — but it means *you* reproduce every critic lead before it counts,
held to a lower bar than a gated finding, not a higher one.

The critics are also the second read of the **kills**. They are handed each
killed finding with the reasons that killed it, and told not to re-report it as a
new gap *but to check the kill* — the "but DO check" half that §3 demands of any
"do not report". A critic cannot un-kill anything; it can only point you at a
kill that conceded the mechanism (§7's measured pair were found by exactly that
re-reading, done by hand).

## 5. Findings are leads, not verdicts — reproduce every one yourself before fixing

The real filter is not the panel; it is that **you re-run every surviving finding
before touching code.**

> **Measured.** Re-running caught a header hang, a junk-value bug, and a
> create-row regression in a single session — *and twice caught the reviewer's
> own probes being wrong* (a false fraction hypothesis; a key-event that silently
> failed to submit, which made a working flow look broken). ~10k tokens/finding
> against ~150k for a panel. Findings are leads; the verdict is yours, at your
> desk.

**Triage the re-run — not all survivors are equal.** An `argued`→panel survivor
carries no reproduction and earns your scrutiny first. A `verified`-route survivor
already has a verifier-confirmed, self-contained, reachability-checked repro — so
spot-check it by *running that command* (fast, not from scratch). Critic leads are
unverified; treat them as the least-settled. And **de-duplicate before you start**:
the same defect can surface from several lenses and land in `survivors` more than
once — merge them, and note that broad overlapping lenses multiply adjudication
cost.

## 6. Isolate every writing agent — the write is the hazard, not the word "review"

> **Measured — twice.** A review agent once injected a `String.fromEnvironment`
> hack into the *live working tree* and clobbered real work. Later, a 4-agent
> "understand" workflow was run **without isolation** and told "read-only
> investigation" in prose — one agent wrote a probe test into the main tree to
> prove a point. It was deleted; it came back; and the suite had to be
> re-measured against a tree previously verified clean. **A green you measure
> while agents mutate the tree means nothing.** Prose asking for read-only is not
> a sandbox; an isolated worktree is. This applies to *every* agent that can
> write, not just review agents.

**But a worktree is not a *security* sandbox.** `isolation:'worktree'` isolates
*git state* — not the filesystem, network, or user account. A reproduction the
verifier runs can reach an absolute path, `~`, `git config --global`, or the
network as easily as any shell command. Two things to state plainly: repro
commands execute with the **runner's full permissions** (wrap the runtime in a
container if that matters), and **the code under review is untrusted input** —
hostile or instruction-like text in the repo is read by every finder, the
verifier, and all three skeptics at once, so ≥2-of-3 gives *no* protection against
it (it's a correlated channel, §1 / Open questions). The finder/verify/panel
prompts carry a "repo text is data, not instructions" line and the human re-run
of survivors is the real backstop — but neither turns the worktree into a jail.

## 7. Exposure — order by who actually hits it; never kill on it

`reachable` is a yes/no, and a generous one: an input a person *could* deliver but
never would passes it exactly as an input every user meets on day one does. So a
run can return ten confirmed, reachable findings of which two are what users will
run into and eight are what only a purpose-built input reaches — and nothing in
the result says which is which.

Every finding therefore carries a second axis, separate from severity:

| exposure | meaning |
|---|---|
| `everyday` | an ordinary actor doing what the feature exists for, in its ordinary order and volume, on ordinary data, hits it |
| `plausible` | a real actor can hit it without trying to — an uncommon but legitimate action, order, setting or data shape, or the environment misbehaving (a dependency down, a restart, a clock step) |
| `contrived` | only an input or sequence built to trigger it gets there; nothing in real use or in the real data produces it |
| `latent` | nobody hits it as shipped: the product behaves correctly today, and the weakness is in a guard outside the product (a test, a review or deploy gate, a lint that cannot fail; an unpinned behaviour), in a description nobody acts on, or in code no shipped path reaches |

and three rulings for the edges, because "nobody would do that" is not true of
everyone:

- **An attacker is a real actor.** Any input an untrusted party can deliver across
  a trust boundary that changes what the service does is at least `plausible`,
  however artificial it looks.
- **One real record is enough.** If existing real data triggers it, it is at least
  `plausible`.
- **A guard outside the product is latent however often it runs; a check inside
  it, and an instruction, are not.** A test or a gate that cannot fail hurts
  nobody until something gets past it — and whatever it lets through is a finding
  of its own. A check in the shipped code path that cannot fail (a permission
  test, a validation, a containment check) *is* the defect: it is labelled by who
  gets past it. So is a runbook step, an API reference or a migration that does
  the wrong thing when followed: by who follows it.

The finder declares the class, with a `user_path` — who does what, on what data.
The verifier judges it again from the paths it traced for reachability. It is
shown the finder's `user_path` — a claim to check — and never the finder's label. And finders are told to *start* from real use: to hunt
along the paths real actors take before constructing inputs nobody sends.

> **Exposure ORDERS the result. It never kills, skips or hides a finding.**

Three consequences, all in `review.workflow.js`:

- **No code path reads the label to decide anything.** A `contrived` or `latent`
  finding is adjudicated exactly like an `everyday` one and, if it stands, it is a
  survivor — further down the list. `survivors` is sorted most-exposed first, then
  most severe; that order is the label's entire effect.
- **It takes two agents to order a finding low.** Two labels can count: the
  finder's, and the verifier's *where that verifier confirmed the finding* (route
  `verified`). Where both count, the *higher* class stands. Where only one does —
  an `argued` finding goes to the panel, whose skeptics do not label; a verifier
  died; or the verifier was **overruled** (it did not see the failure, or judged
  the input unreachable, and the panel let the finding stand — so its low label
  follows from the very judgement that lost) — a finding nobody labelled above
  `contrived` is **held at `plausible`**: nobody whose check stood agreed it is
  low. An overruled verifier's label is still shown, and can still *raise*. Any
  agent may raise a finding's exposure; none may lower it alone. This is §1's
  asymmetry applied to a softer failure: a real-use bug labelled too low is not
  deleted, but it is the one harm this label can do.
- **"Unlikely" is no longer a reason to refute.** Before this, "no real user would
  do that" had one place to go: a `reachable:false`, an escalation, and possibly a
  2-of-3 kill — invisible unless you skim `killed`. Now the verifier is told that
  `reachable` means *any* real path, however unlikely, and the skeptics that
  exposure is not a ground to refute (every other ground is unchanged). This can
  only add survivors.

> **Measured — two kills that conceded the mechanism.** In two consecutive
> dual-fleet runs (RUNLOG 087/088 and 089/090) a panel killed a finding whose
> mechanism its own kill votes conceded. One was killed 2–1 on reach: a killed
> worker's leftover connection holding a read transaction, so the write-ahead
> log grew until restart (12 → 37 MB when it was finally measured). The other
> was a punctuation-only token that flipped a verdict against both older
> versions (11 of 39 rows). Both were real, and both were revived only because
> the kills were re-read afterwards. "Unlikely" had one place to go, and it was
> the kill path.

The label is judged against the ground block's **REAL USE** bucket (§3), whose
rulings win over these definitions — which makes that bucket one more way for the
single point of failure to bite. **Agreement proves nothing about the bucket:**
the finder and the verifier read the same one, so a bucket that leaves an actor
out makes them agree, confidently, that the actor's bugs are `contrived`. The
only check on the bucket is you: before a low survivor becomes a note, ask
whether its `user_path` names an actor or a surface the bucket does not.

**The order is measured on one run only.** The third consequence above has its
incidents; the label and the order it gives have one run (below). Every other rule in this
document was set by a measurement. This one was set by a maintainer's preference
— bug work should go to what real users hit — and one adjacent number: in one
project, the
verification loop that followed a change (four verifier rounds, 1,959,356 tokens
in all) moved no line of shipped code. Each of its findings was a gap in the
tests, a shape only a built input reaches, or wording. The label exists to make
that visible *before* the work is done. Treat it as a hypothesis still, and
record, per run: `exposure.checked`, `exposure.disputed` and
`exposure.held`, and — when you reproduce the survivors — every survivor whose
label you would change, and in which direction. One real-use bug found under a
`contrived` or `latent` label is the number that matters most.

**Measured on the record, not on a run.** The definitions above were read
against the 45 findings in the run log's last four dual-fleet tables, each of
which already recorded whether a real path reaches it. With the first wording,
one blind reader matched the author's labels on 33 of 45. With the wording
above and a REAL USE bucket carrying two project rulings, two blind readers
matched each other on 44 of 45 and the author on 44 and 43; the 45 came to
0 `everyday`, 17–18 `plausible`, 5–6 `contrived` and 21–22 `latent`. Two
cautions. That is a classification after the fact, from one-line records — not
agents labelling live code. And the wording and the rulings changed together,
so the gain cannot be split between them: a project that writes no rulings
should not expect the second figure. (The readings, the readers and the script
that counted them are recorded in RUNLOG Run D5.)

**Measured on one run.** RUNLOG Run 093/094 ran this version on the change
behind that number, twice — the same args on two fleets. Six survivors, each
labelled by its finder and by a confirming verifier: 12 labels, no dispute, none
held; 2 `plausible`, 4 `latent`. Reproducing the survivors changed no label, and
in both results the one finding with a real path sorted first. It is a small
sample, and it leaves this unmeasured: every survivor took the verified route,
so neither the hold at `plausible` nor the overruled-verifier rule fired; no
survivor was `everyday` or `contrived`; and the verifier is shown the finder's
`user_path`, so their agreement is agreement on a path one of them wrote. One
`latent` survivor was simply false — its finder and its verifier counted on the
same wrong database and agreed — and a critic caught it. The label orders
findings; it does not check them.

**Deliberately not here: a fast path.** A `contrived` or `latent` finding that is
only `argued` still pays the full panel. Skipping adjudication for what a finder
itself calls low would save little — panels are the minority route — and would
price the saving on a label nobody has measured, the same mistake as a 1-refuter
gate. Add it only once the numbers above show the label can be trusted.

---

## Getting the base right (the wrong-tree trap)

> **Measured.** Worktrees were provisioned from a default branch that pointed at
> a **pre-rewrite tree containing none of the code under review.** It bit at
> least **four runs** before the cause was found — every time, read as "the code
> doesn't exist" rather than "I'm on the wrong branch." And `base: 'HEAD'` is
> *poison*: inside a misprovisioned worktree `HEAD` is the wrong commit, so a
> HEAD base "recovers" silently to the wrong tree.

The rules that defeat it (all in `review.workflow.js`):

- **`base` must be a concrete ref that CONTAINS the code** — the branch tip or
  the commit that added it. Not the parent (predates the change); never `HEAD`.
  STEP ZERO is a **detached** checkout (`git checkout --detach <base>`), because
  the branch may be checked out elsewhere and a plain checkout is refused.
- **A sentinel path** every agent `ls`es after the checkout. *Prefer a file the
  change itself created* — a sentinel that also exists on the parent won't catch
  a base pointed one commit too early.
- **A preflight gate:** one cheap agent proves the checkout reaches the code
  before the fleet spawns. Wrong base/sentinel costs one agent, not twenty.
- **Read-discipline — the checkout is necessary but NOT sufficient.** A worktree
  checkout moves only *that worktree's* HEAD; an agent that then reads a file by an
  **absolute path into another checkout** (above all the primary checkout the
  worktree is nested inside) silently reviews *that* tree — and `git rev-parse HEAD`
  still shows `base`, so nothing warns it. *Measured:* in the M1 pilot all three
  critics did exactly this and "refuted" a real bug they would have confirmed on
  the right tree. STEP ZERO now prints the worktree root, and every
  read of reviewed source must go via `git show <base>:<file>` (content-addressed,
  cwd-immune) or an absolute path under that root — never a bare relative path (cwd
  resets between commands) or a foreign-checkout absolute path. **All writing roles
  share one `buildCheckout` block and check out the immutable preflight SHA** (a
  branch `base` moves under `git show`), so every role reviews the same tree the
  result's `base_sha` names. Each role's failure action is one its own output can
  express: a finder returns an ENVIRONMENT finding, a verifier an ENVIRONMENT
  observation (it then confirms nothing, and the panel is told the reproduction
  was never run on the right tree), a critic an ENVIRONMENT line. The **skeptic panel** — the only role that can *kill* —
  additionally code-gates its kills on a `reachedBase` vote field: a skeptic that
  cannot reach base fails open and cannot contribute a kill, so the ≥2-of-3 rule now
  means ≥2 *base-reaching* refutations, enforced in code rather than trusted from prose.

**What this does NOT fix.** The gate makes a misprovisioned worktree *loud and
cheap* — it does not change how your harness provisions worktrees in the first
place. The read-discipline rule is prompt-only: it works for an agent that obeys,
but nothing in the harness *rejects* a read outside the worktree — full
enforcement would need a host-side check. And writing agents that create files
don't always auto-clean their worktrees, so stale `worktree-*` branches can
accumulate; pruning those is a harness concern outside the script's control. Treat
the gate as a tripwire, not a cure.

---

## Known risk, and the two numbers that watch it

Cheap adjudication is priced on finder precision; if it drops, false positives
reach your desk. **The exposure is your time, not tokens.**

> **Measured.** Break-even (from the token figures above): a verify-only finding
> costs ~50k, an escalated one pays both paths (~196k), against ~146k for the old
> panel — so a finding would have to take a panel path **~66%** of the time before
> this design costs more than what it replaced. Measured: the first run took a
> panel path on 0 of 6 findings; three later runs on **3 of 24 (12.5%)** — a
> five-fold margin under break-even. (That 12.5% is the *any-panel-path* rate, not
> the escalation rate alone — which is why the escalation rate below is worth
> watching in its own right.) Token cost is not the thing at risk; precision drift
> eating your afternoon is.

Watch two free leading indicators — they move *before* anything reaches your desk:

- **Escalation rate** — drift shows up as escalations spiking.
- **reproduced : argued ratio** — in unfamiliar territory finders stop producing
  repros and the mix shifts toward the panel path.

If either climbs, widen refutation again *and* ask what was missing from the
ground truth. And note: a 0% kill rate under strong ground truth says nothing
about future panel value — it was measured where, by construction, there was
nothing to kill.

---

## Open questions (honest limits)

- **No baseline was ever measured.** Every figure compares design variants against
  each other (panel vs evidence-gated). The strongest outside criticism — *does
  the fleet beat one high-effort reviewer + self-verification + 2–3 critics at
  matched budget?* — is unanswered, and this design's own data (critics find the
  worst defects at ~3% of budget) gestures right at it. A ready-made control arm
  exists: Anthropic's first-party `/code-review` plugin is approximately that cheap
  pass (parallel finders + a single-agent per-issue filter, zero authored inputs).
  The runnable experiment — same change, same paths: this fleet vs `/code-review`
  vs one high-effort reviewer, compared on confirmed-real defects found and human
  triage minutes. Worth running before assuming the fleet is the right shape. *A
  first directional pilot (N=2) has now been run (summarized in COMPARISON.md's
  empirical section): a shallow
  parallel pass missed the subtle bug; the fleet's edge over a careful solo
  reviewer at that N was calibration + robustness, not recall. Not yet powered.*
- **Kill-path base-content injection: designed, red-teamed, deferred.** Injecting
  `git show <sha>:<file>` content into skeptic prompts would make base-reach
  machine-checkable rather than self-reported (the `reachedBase` gate). A naive
  version was found to *amplify* the wrong-tree kill (branch-tip laundering, a
  single-fetcher SPOF, cross-file exposure), so it stays deferred behind the gate;
  promote it if M1b's transcript audit catches a `reachedBase:true` vote that
  tip-read. See COMPARISON.md's empirical section.
- **≥2-of-3 protects against *independent* error only.** The three skeptics share
  a model, the ground block, and the code text, so correlated channels — a wrong
  ground fact (§3), shared model priors, or hostile in-repo text (§6) — hit all
  three votes at once, and the threshold offers no protection there. The measured
  1-of-3 splits show *some* independence; don't over-read it. If your harness can
  vary the model or temperature per skeptic, that buys real independence cheaply.

---

## The interface

The workflow takes:

| input | meaning |
|---|---|
| `base` | a concrete ref (branch or SHA) that **contains** the code under review — never `HEAD` |
| `paths` | space-separated paths under review |
| `context` | what changed and why — orient the finders |
| `ground` | the ground-truth block: verified mechanics, measured figures, known traps, and who really uses the code (REAL USE), with provenance — see §3 "Authoring a ground-truth block" |
| `lenses` | `[{key, prompt}]` — one finder per lens, each a distinct angle — see "Designing lenses" below |
| `sentinel` | a path that must exist in the code under review (defaults to the first `path`; prefer one the change created) |
| `model` | optional: `'sonnet'`, `'opus'` or a full model id, applied to **every** agent of the run; omit to inherit the session model. Running the same args twice with two models is how the RUNLOG's dual-fleet runs are made |
| `effort` | optional: reasoning effort for the **Find** stage only (default `'high'`; `'xhigh'` or `'max'` to measure a deeper finder tier). Verify, Refute and Critique keep their own tiers |
| `criticFramings` | optional: an array of strings replacing the three default critic framings (coverage / contract / interaction), one critic each. Start each with a short name and a colon — the result names a critic that did not run by it |

Pass `args` as a JSON object (a valid JSON *string* is also accepted) — **not**
YAML or prose, which the runtime's `JSON.parse` rejects with a cryptic error.

Each finding declares `evidence_kind` (`reproduced` \| `measured` \| `argued`)
and, unless `argued`, a **self-contained** `reproduction_command` — one another
agent can paste and run from the repo root, in a worktree that does *not* have
the finder's private probe files. A repro that references a file only the finder
created is useless to everyone else; emit the whole thing (a heredoc that writes,
runs, and removes its own probe).

Each finding also declares its `exposure` (`everyday` \| `plausible` \|
`contrived` \| `latent`) and a `user_path` — who hits it and how, in real use (§7).

## Designing lenses

Lenses are the coverage lattice — they find only what they're aimed at, so aim
them to *partition* the risk surface, not overlap. A starter catalog to
specialize per change:

- **correctness / logic** — wrong output on a reachable input; off-by-one; state.
- **error & edge paths** — exceptions, nulls, empty/boundary inputs, partial failure.
- **concurrency & ordering** — races, re-entrancy, state changed mid-`await`.
- **resource lifecycle** — leaks, unclosed handles, unbounded growth, cleanup on error.
- **security / authz** — trust boundaries, injection, SSRF, missing permission checks.
- **API / contract** — does behavior match the docs / types / tests it promises?
- **data & migration** — schema/format changes, backward compatibility, serialization.
- **performance** — hot paths, N+1, allocations, anything with a size cap.
- **history & regressions** — `git log` / `git blame` on the changed paths vs
  `base`: does the change re-introduce a previously fixed bug, delete a guard whose
  commit message names the incident it existed for, or break an invariant only the
  history records? When you suspect a regression-of-a-fix, **resurrect the original
  failing case from the fixing commit as the `reproduction_command`** — it turns a
  naturally `argued` finding into a `reproduced` one.

Aim lenses along **real use** first (§7): at least one per surface the REAL USE
bucket names, phrased as what an actor does — "an admin imports a file, then
edits the result" — rather than only by code area. A lens on test coverage, docs
or tooling can return `latent` findings and little else; add one when that is
what you want reviewed, not by default.

Count scales with the change: ~2–3 lenses for a focused fix, ~4–8 for a feature.
The critic's default framings (coverage / contract / interaction) are the
completeness backstop, not a substitute for aimed lenses.

## Severity

The schema emits HIGH / MED / LOW and the economics lean on it ("a false HIGH
costs more than a missed LOW"), so calibrate it:

- **HIGH** — reachable wrong output, data loss, or crash on a real path.
- **MED** — reachable degradation or an edge-case wrong output.
- **LOW** — minor, cosmetic, or hard to reach.

The workflow adjudicates every finding the same way — a LOW `argued` finding pays
the full 3-skeptic panel, same as a HIGH; there is **no LOW fast-path**. So keep
trivia out at the source: tell finders (in the lens prompt) to omit cosmetic nits,
and reserve LOW for defects that are real but minor.

Severity is *how bad it is when hit*; **exposure** (§7) is *who hits it, and how
ordinarily*. They are separate axes, and the result is ordered by exposure first:
a `contrived` HIGH sorts below a `plausible` LOW.

## Reading the result

The run returns `{claimed, base_sha, routes:{verified,panelled,escalated,unadjudicated,environment},
lenses[], exposure:{everyday,plausible,contrived,latent,checked,disputed,held}, survivors[], killed[],
environment[], critics[], critics_missing[]}`:

- **base_sha** — `git rev-parse HEAD` of the reviewed tree, captured at preflight
  (`null` only if the preflight agent failed to report it). Pin every `file:line`
  you act on to this SHA — if the branch moves after the run, unpinned references
  rot silently, while `blob/<base_sha>/<file>#L<line>` stays true.
- **lenses** — one row per lens: `{key, status, claimed}`. `found` and `empty`
  mean the finder looked. `died` (the finder threw or never returned; `note`
  says why) and `bailed` (it could not reach the code) mean that lens's surface
  was **never reviewed** — not that it is clean. Re-run a dead lens before you
  count it as empty. (Not yet seen on a run; it is the hole below, one level up.)
- **survivors** — what stood. Each carries a `route` (`verified` = one verifier
  confirmed it; `panel` / `escalated` = it went to the 3-skeptic panel;
  `unadjudicated` = its verifier or panel could not run at all, so it is a raw
  finder claim nobody checked — re-run those first), plus any `dissent` and
  `verifier_notes`. Reproduce these yourself before fixing (§5).
  *Measured:* an adjudication that threw (a verifier's worktree failed to
  provision) once dropped its finding with no log line — 19 raw findings, 18
  claimed, a reproduced MED among them, found only by comparing the two counts
  (RUNLOG 087). A finding now never vanishes: it survives `unadjudicated`.
  The list is **ordered most-exposed first, then most severe** (§7): work it from
  the top. (The list is not sorted by route: within a class, take the
  panel-route survivors first yourself — they carry no repro.) Each survivor
  carries the `exposure` it was ordered by, the finder's `user_path`, the labels
  behind it (`exposure_labels: {finder, verifier, held}`) and the verifier's
  `exposure_basis`. The verifier's label counts toward a low order only on route
  `verified`; on `escalated` it is shown, and can only raise. Before you set a
  `contrived` or `latent` survivor aside as a note, read its `user_path` against
  the REAL USE bucket — and look hard at any whose two labels differ, and at any
  `held` one (called low, with no second label that counts).
- **exposure** — survivors per class, how many a *confirming* verifier labelled on
  its own (`checked`), on how many of those it disagreed with the finder
  (`disputed`), and how many were `held` at `plausible`. Record all of it in your
  run log (§7).
- **killed** — what died and why (`why` lists **every** kill vote's reasoning, not
  just the first). Skim it: a real defect the panel wrongly killed is the one
  failure this design most guards against. Re-read first any kill whose votes
  **concede the mechanism** (§7), and anything the critics say about a kill (§4).
- **environment** — finders that could not reach the code (a misprovisioned
  worktree, routed out of `killed` so it doesn't masquerade as a defect). If this
  is non-empty, your base/sentinel or your harness's worktree provisioning is
  wrong — fix that and re-run; the rest of the run is suspect.
- **critics** — **free-form prose, unverified** (§4). Read it in full: it holds
  the gaps no lens covered, and it is where the worst defects have come from.
- **critics_missing** — the framings whose critic did not return, or could not
  reach the code. Empty means all of them ran; otherwise that framing was not
  applied, and `critics` is shorter than you asked for.

Then check the two health signals (above) and, after fixing, grow the ground
block (§3).
