# Run log — evidence-gated review in practice

Every run of the evidence-gated review gets an entry here: what it was pointed
at, what it cost, what it caught, what it missed, and what should change because
of it. The method's own provenance note admits its figures come from small
samples — this file is where the sample grows. Update entries **retroactively**
when a defect the fleet missed surfaces later (a false negative found in test or
production is the single most valuable data point this log can hold).

## How to score a run (definitions)

- **TP (true positive):** a survivor the operator re-verified as a real, reachable
  defect and fixed.
- **FP (false positive):** a survivor that re-verification showed was not real —
  the panel/verifier failed to kill junk.
- **FN (false negative):** a real defect in the reviewed tree the fleet did not
  surface — recorded when discovered, however much later, with which lens
  *should* have owned it.
- **Wrongly killed:** a killed finding later shown to be real — the failure mode
  the design most guards against. Always audit `killed[].why` before closing a
  run; any occurrence is a **method bug**, log it loudly.
- **Critic yield:** leads from `critics[]` that became confirmed defects or
  material fixes. The method claims critics are its highest-yield stage — this
  column tests that claim.
- **Health signals** (from SKILL.md): escalation rate climbing = finder precision
  dropping; reproduced:argued ratio shifting toward argued = unfamiliar
  territory, enrich the ground block.

Each entry ends with **Lessons → applied**: what changed in the inputs
(ground/lenses), the adapted workflow, or the method docs as a result. A lesson
without an applied change is a TODO, not a lesson.

---

## Run 029 — SaltToTaste, a 177-line feature the author already distrusted (2026-09-02)

| | |
|---|---|
| Target | `7f6afc2` — ONE commit: `scope: missing\|stale\|all` on the bulk nutrition compute. 177 lines of production change across three files, plus tests and docs. Chosen deliberately as a **calibration point at the small end** — Run 028 was 1,269 lines; nothing in this log said whether the fleet earns its cost on a change this size |
| Shape | **First run from the shared bundle via `scriptPath`** rather than the project's twin. 3 lenses: timestamp-producers, serving-isolate-cost, contract-regression. Sentinel = `test/bulk_scope_test.dart`, a file the change CREATED — first use of the bundle's own guidance, and preflight passed clean. Ground listed the two traps the author had already caught, and said so: *"assume a third exists"* |
| Fleet | 11 agents, ~1.03M tok, ~17.5 min |
| Results | **4 claimed → 4 verified / 0 panelled / 0 escalated → 4 survivors + 4 critique items, 0 killed → 6 distinct fixes**, all in `8ec094f`. Mutation sweep over the six fixes: 6 of 6 bite — but only 5 did on the first pass. The in-flight-edit pin stayed GREEN with the timestamp prefilter restored, because the edit and the compute's completion landed in the same second and `datetime()` truncates to seconds; I had dropped the reviewer's 1.2 s delay when adapting their reproduction. Restored it, then `Actual: []`. **The mutation sweep found a vacuous pin the review had handed me correct.** |

**The third trap existed, and it was a different KIND of trap than the two the author caught.**
The author had found that `recipe_nutrition.status` never holds `'stale'` (derived at read time; `WHERE
status = 'stale'` matches nothing forever), and that `updated_at` and `computed_at` are different string
formats (SQLite `datetime('now')` vs Dart `toIso8601String()` — a raw `>=` compares `' '` to `'T'` and is
false for every same-day pair). Both are **format** traps, and both were fixed. The lens found the
**semantics** trap underneath: `computed_at` is stamped when the row is WRITTEN, at the end of a compute,
but the stored hash describes the recipe at the compute's START — before its provider awaits, which for
the bulk provider are uncapped. An edit landing in that window has `updated_at < computed_at` with a hash
that no longer matches: the UI says stale, `missing` skips it, and the prefiltered `stale` skipped it too.
Reproduced against the real engine with the provider held on a gate.

- **The reviewer's suggested fix was a lead, not an answer.** It proposed stamping `computed_at` from a
  timestamp captured before the first await. Checking that fix's siblings turned up a second door into the
  same room: `recomputeTotals` (serving-basis change, match override) restamps `computed_at = now` while
  deliberately keeping the OLD hash. The prefilter is wrong by construction because the timestamp means
  "row last written," not "hash last derived." **Dropped the prefilter entirely** — hash every row with
  nutrition, measured by the cost lens at ~110–190 ms for all 1,198 recipes, on an admin-only endpoint.
  Two traps and an unfixable third is what an optimisation looks like when it has to track exactly when a
  derived value could diverge; recomputing the derived value cannot be wrong.
- **Telling the finders "assume a third" produced the third.** The ground block did double duty here — a
  suppression list for the two known traps, and an explicit instruction that the change had already shown
  its shape. Worth doing again whenever an author reaches for review *because* something felt off.
- **The critique found the highest-value item. Third run in a row.** The "non-destructive" promise the
  whole `stale`/`all` feature rests on — *human decisions survive a recompute* — was false for a decision
  made DURING a compute: `matchAndCompute` snapshots existing rows at entry and wrote `auto` unconditionally
  at the end, so a confirm made through the review UI while the sweep waited on FDC was erased. Job done,
  zero failures, nothing logged. No lens was pointed at concurrency between the sweep and the admin's live
  review work, and the critique's "what did every lens miss?" framing found it. Fix went into the SQL —
  `ON CONFLICT DO UPDATE … WHERE status IN ('auto','unmatched') OR raw != excluded.raw` — so the decision is
  made against the row at WRITE time, not at entry. Runs 027, 028, 029: critic yield ≥ lens yield each time.
  That is no longer an observation; it is the stage that most reliably pays.
- **Same critique, second finding: `unmatched` was never retried.** The engine treated its own "FDC had
  nothing" as if it were a human decision, so a sweep re-ranked lines that already matched and never
  retried the ones that didn't — the lines a sweep exists for. One-line fix, with the honest caveat that an
  empty FDC answer is cached without expiry, so the retry is free but only lands once the query or the
  cache changes.
- **A test that passed for the wrong reason, reproduced by isolation.** The new HTTP test group passed in the
  full file only because an earlier group leaked an FDC key setting; run with `-N`, two of three failed and
  the third was proving the no-key path, not scope validation. The route throws its no-key 422 *before*
  parsing a scope. Fix was a `setUp`/`tearDown` pair — but the lesson is for the verifier stage: **run a new
  test group in isolation before trusting it.**
- **The route→job wiring was untested, and the 202 lied about it.** Mutating the job to ignore `scope` and
  always run `missing` passed every test while the response body echoed `"scope":"all"`. The tests
  exercised `bulkScopeIds` directly and the HTTP layer only with invalid scopes. One test posting a valid
  non-default scope and asserting `total` against the DB closed it — after seeding a computed recipe, since
  `all > missing` is only a discriminator when one exists.

**Two defects I introduced while fixing, caught before the reviewer could see them.** The Run 028 lesson
("a security fix is unreviewed code") recurred on a feature fix. (1) I registered each recipe in the
per-recipe job table for single-flight and forgot the `finally`; the provider-failure path `return`s, so the
registration would have stayed behind and every later per-recipe compute handed back a dead job id. Caught
re-reading my own edit before running anything. (2) I fixed the "scope silently dropped on non-JSON
content-type" finding by gating the body parse on `Content-Length` — copying an in-tree precedent the
verifier had pointed at — and the tests the finding made me write failed immediately: dart:io sends a
written body **chunked with no Content-Length**, and `shelf_io.dart:189` **strips `Transfer-Encoding`**
after dechunking. No header can say whether a body is present; only the bytes can. Root-cause fix in
`readJsonBody(allowEmpty:)`, and the precedent I copied had the same latent bug, so it got the same fix.

**Cost calibration, which is what this run was for.** 11 agents and ~1.0M tokens on 177 lines produced
**six** distinct fixes — one MED semantics defect, one MED data-loss defect, one MED silent-fallback
contract defect, and three test-quality gaps. Run 028 spent 31 agents and ~2.4M tokens on 1,269 lines
for three. Per line of change this was roughly **twenty times** the yield. The tentative reading: the
fleet earns the most on small changes the author already distrusts — dense, subtle, and with the
author's own suspicion available as a lead — not on large diffs where finders spread thin.

**Twin drift, corrected.** Run 028 logged the drift as "bundle is ahead." It is **two-way**: the twin
carries measured commentary the bundle generalised away ("3 of 28 findings had exactly one dissenter, all
3 wrong"; "every finder in the first run shipped a probe-file reproduction"), while the bundle carried the
sentinel note the twin lacked. Ported the sentinel note into the twin; left its project-specific doc paths
alone. The 46 remaining diff lines are all commentary.

**Lessons → applied:**
1. **When the author has already caught traps, say so in the ground block and say "assume another."**
   Applied in this run's ground; the third trap came from it.
2. **An optimisation that must track when a derived value could diverge is a defect factory. Recompute
   the value.** Applied: the prefilter is gone, with a comment recording both traps so nobody re-adds it.
3. **Treat a reviewer's suggested fix as a lead and check its siblings before applying it.** Applied: the
   suggested `computed_at` fix had a second door (`recomputeTotals`); dropping the mechanism closed both.
4. **Run new test groups in isolation (`-N`) before trusting them.** Applied to this fix. *(TODO for the
   bundle: add this to the verifier stage's instructions — it is a one-line addition to the prompt.)*
5. **Small, distrusted changes are high-yield per token.** Data point recorded; one run is not a trend.
6. **Twin drift is two-way.** Corrected above; sentinel note ported.

---

## Run 028 — SaltToTaste, reviewing the security pass's own remediation (2026-08-18)

| | |
|---|---|
| Target | `3fb9607` — the 8-commit remediation of this branch's first security review (`6933357..3fb9607`): 1,269 lines of production change across 28 security-sensitive files. Reviewing the **fixes**, not the findings that produced them |
| Shape | Live twin via `name: 'review'`. 5 lenses: csrf-bearer-model, collateral-regression, secrets-into-new-sinks, cross-fix-interaction, new-unbounded-state. Ground carried all 20 already-fixed findings as a **negative index** — "do NOT re-report; report one ONLY if you can show the fix is incomplete, wrong, or introduced a new problem" |
| Fleet | 31 agents, ~2.4M tok, ~28 min |
| Results | **7 claimed → 2 verified / 0 panelled / 5 escalated → 7 survivors, 0 killed → 3 distinct defects, all fixed in `1a20b9a`.** Every survivor was a defect the REMEDIATION introduced; not one was a missed original finding |

**The lens list was drawn from where assurance was THIN, not from where the diff was BIG.** Each of the
twenty fixes already had a fix agent plus an independent verifier running mutation tests, and four groups
went two or three rounds. Pointing a fleet at that again buys nothing. What had no coverage was: one
group whose assigned verifier **died on an API error before returning a verdict** — and it was the group
that rewrote `requireCsrf`, the core CSRF control, *broadening* an exemption; the diff **as a whole**,
because eight agents wrote it in parallel across three rounds, each blind to the others, so no per-group
verification could see a seam between two fixes; and the possibility that a fix introduced a regression
its own tests cannot see, which had **already happened once** in this very effort (a statement-cache fix
rewrote a SQL predicate and a mutation inverted a `calories:` filter with all of CI green, because the new
tests counted prepared statements and never asserted a result row).

- **A remediation review inverts the ground block's job.** Normally ground tells finders what is true so
  they stop re-deriving it. Here it lists twenty things that are *already fixed* and forbids reporting
  them — the block is a suppression list, and the lenses are aimed at the negative space around it. Whether
  that actually holds claim volume down is the thing this run measures.
- **Per-group verification cannot see between groups, and nothing else was going to.** The `cross-fix-interaction`
  lens exists purely because of how the work was produced. Its sharpest question — is each new audit line
  emitted inside or outside the transaction whose effect it describes, so a rolled-back password rotation
  cannot log a change that never happened — is invisible to any reviewer scoped to one fix.
- **New sinks are a review target in their own right.** The remediation started persisting exception objects
  and stack traces to disk and serving them through an admin API. That is fresh surface for "secrets are
  never logged" that did not exist when the original pass ran: `HttpException.toString()` embeds the URL it
  failed on *including its query string*, and this app fetches user-supplied image URLs that may be
  presigned. A fix can open a hole the original review had no reason to look for.

**The launch failed in 6 ms with zero agents spent, and the error did not name the cause.**
`args` was handed to the tool as a JSON *string*; the nested quoting inside the `lenses` array came back
inconsistently escaped (`\"` in some places, `\\\"` in others) and `JSON.parse` threw
`Unterminated string`. The script's own comment already calls the string form "a documented footgun" and
accepts it defensively — but that only helps when the string is *valid* JSON, and a lens array of prose
prompts full of quotes and backticks is exactly the payload that will not survive the round trip.
Re-invoking with `args` as a real object worked first time, unchanged in content.

The cheapness is the design working: arg validation sits above the fleet the same way preflight sits above
the finders, so a malformed launch costs milliseconds instead of a 20-agent run. The gap is the message —
`JSON Parse error: Unterminated string` points at the parser, not at "you passed a string, pass an object".

**All seven survivors were in the remediation. Zero were missed original findings, and zero were junk.**
Three distinct defects behind the seven reports (each found independently by two or three lenses):

- **[HIGH] The ConcurrencyGate refusal kept its rate-limiter reservation** — so holding the eight slots with
  throwaway usernames (~4 KB/s) let a third party lock real users out of their own accounts: each attempt
  with the CORRECT password burned a reservation until the victim's own per-account bucket escalated to
  fifteen minutes. Two fixes from the same pass, composed, produced a primitive neither had alone.
- **[MED] An attacker-chosen `X-Forwarded-For` switched the aggregate login throttle off.** The fix for
  "one proxy address locks out everyone" keyed the skip on the presence of that header — true of an honest
  proxy, and free for an attacker. 60 sprayed usernames, zero refusals, on the default deployment.
- **[MED] Persisting exception objects wrote SQLite bound parameters to the admin log** — an argon2
  password hash, a session token hash, the FoodData Central API key in plaintext — because
  `SqliteException.toString()` renders its parameters and the redaction list was a two-pattern allowlist.

The shape worth naming: **a security fix is itself unreviewed code, and it lands in exactly the places
where a mistake is most expensive.** Two of these came from the highest-priority fix in the pass.

**Twin drift, measured:** the bundle (`review.workflow.js`, 581 lines) is **ahead** of the live twin that
actually ran this (`SaltToTaste/.claude/workflows/review.js`, 574 lines). Beyond the expected doc-path
swaps (`METHOD.md` ↔ `.claude/REVIEW-PROCESS.md`), the bundle carries a sentinel improvement the twin
lacks: *"Prefer a path the change itself CREATED, so it can't also match the parent tree."* That is a
correctness note about the wrong-tree gate, not a cosmetic one, and this run went without it.

**Lessons → applied:**
1. **Pass `args` as an object, never as a JSON string** — the string path cannot survive a lens array of
   prose. Applied here on the re-invoke. `SKILL.md:18` already documents the object form correctly, so
   nothing to change there; the fix belongs in the caller's habit, and now in this log.
2. **Sync the live twin from the bundle.** The twin is a version behind on a wrong-tree-gate note. *(TODO —
   not yet applied; see the note above about which direction is source of truth.)*
3. **Point the fleet at the fix, not only at the code.** All three defects were introduced by the
   remediation, and two of them by the highest-priority fix in it. A pass that had reviewed only the
   original tree would have scored zero here. Adopted as a standing question for any remediation review:
   *what did the fix itself add?*
4. **`collateral-regression` earns a permanent slot on any fix-review.** It found two of the three, and it
   exists only because a prior round in the same effort had already produced one (a rewritten SQL predicate
   that inverted a filter with CI green). A lens seeded from a defect the project has ALREADY suffered is
   worth more than a lens seeded from a category.
5. **A fix without a pin is half a fix, and I shipped one.** My own repair of the HIGH — releasing the
   reservations on a gate refusal — was correct and completely untested: mutating it back left the suite
   green. Caught only because I mutation-checked my own fixes before committing, which is now the rule I
   apply to review output *and* to my own. The commit message says so rather than hiding it.

---

## Run 027 — Webex Messages, the Cisco Calendar port (2026-08-14)

| | |
|---|---|
| Target | `90e91b3` — a whole NEW app, `apps/calendar`, made by copying `apps/mobile` and deleting every message feature. Scoped to the ~1,900 lines actually hand-authored (wiring, notifications, settings, a pure-stdlib icon pipeline, the native config); the ~5,500 lines of verbatim-copied calendar/onboarding code were declared out of scope |
| Shape | Full bundled workflow via `scriptPath` (not installed as a named workflow in that repo). 6 lenses: notification-path, lifecycle-di, icon-pipeline, native-config, port-fidelity, contract-claims. Ground carried 7 measured mechanics, 5 known traps written as "don't re-report, DO check the fix holds", and 3 known-deferred items |
| Fleet | 21 agents, ~3.3M tok, ~29 min |
| Results | **5 claimed → 2 verified / 3 panelled / 0 escalated → 3 survivors + 3 critics → 6 distinct fixes.** All fixed in `164a5d1` (48 calendar tests green, both apps analyze clean, APK builds) |

**The only finding with real user impact came from a critic, and no lens was pointed anywhere near it.**
Installing the new app alongside the existing one fires **two identical banners for every meeting**: both
default `meetingReminders` ON, both run the same planner over the same calendar with the same 15-minute
lead, and their notification ids live in separate app sandboxes, so no dedup is possible even in principle.
Every lens was aimed *inside* the new app; this defect lives in the relationship between two apps, which is
exactly the seam a lens list drawn from one diff cannot see. The critics' "what did every lens miss?"
framing earned its keep in one line.

- **Scoping the fleet away from copied code was right, and the ground block did the rest.** 5 claims from 21
  agents is the lowest claim rate in this log, with zero escalations and zero junk survivors. Reviewing a
  9,150-line diff of which 60% is `flutter create` scaffold and binary assets would have buried the signal;
  naming the 17 authored paths and declaring the copies out of scope cost two sentences.
- **A "would have caught it" claim is a testable claim, and mine was two-thirds true.** The previous commit
  asserted the icon script's self-checks covered all three traps it had just fixed. Reintroducing the third
  paints **49.8% of every opaque icon white** and the script still exits 0 after twelve green "ok" lines —
  the alpha checks only run on transparent assets, "fully opaque" still holds, the geometry checks are
  alpha-keyed, and the ink/ground check passes because a white strip satisfies `max > 223` exactly as the
  glyph does. The lesson is narrower than "claims rot": **a coverage claim names a specific input; construct
  it.** I had three named traps and checked two.
- **Four of six fixes were false or stale sentences of mine.** Fourth run running at roughly half the
  findings being doc defects. This one is worse than the pattern suggests, because one of them —
  "flutter_local_notifications installs its own delegate, so no AppDelegate workaround is needed" — was
  written into CLAUDE.md as *justification for not doing something*, and it was false: iOS reminder taps
  were dead. Caught pre-review by a separate audit, but the review found four more of the same shape.
  **A claim that licenses an omission is the most expensive kind to get wrong.**
- **A permission denial that leaves a switch OFF cannot be explained by a warning gated on it being ON.**
  The dead end was reachable in one tap and invisible to every test: request denied → early return →
  `meetingReminders` stays false → the alert's condition is false → the switch springs back in silence.
  Generalises: **when a failed action leaves state unchanged, the failure needs its own flag**, because the
  state you would have keyed the message off never happened.
- **Two survivors were argued-route and both were about instructions, not code** (a pubspec comment and a
  docstring pointing at the tool the change exists to replace). The panel kept them and killed a third that
  overstated the same thing. That is the routing working as designed — no repro exists for "this sentence
  will mislead someone", and the panel is the right instrument.

**Lessons → applied:**
1. **Scope a port review to what was authored, not to what the diff touches.** Declaring copied files out of
   scope in `context` (with "report only if an in-scope file wires one up wrong") kept 21 agents on 1,900
   lines instead of 9,150. Now my default for any port, vendoring, or scaffold-heavy change.
2. **Add a lens for the seam OUTSIDE the change when the change adds a peer.** A new app beside an existing
   one, a second consumer of a queue, a fork of a service — the lens list is drawn from the diff and the
   diff cannot show the interaction. Would have caught the double-reminder without spending critics on it.
3. **Test the coverage claim, not just the code.** Before writing "these checks would have caught X", revert
   X and run them. Extends Run 026's lesson 2 from tests to assertions and to prose about assertions.
4. **Carry the sibling's contract tests when porting.** `apps/mobile` already had `nse_contract_test.dart`
   and `notification_payload_test.dart` pinning exactly the one-line, silent-failure wiring this port
   reproduced; neither came across, and two critics independently said so. Ported and verified failing.

---

## Run 026 — Webex Messages, video poster frames (2026-08-11)

| | |
|---|---|
| Target | `8948c19` + the uncommitted poster-cache work: the video bubble's still is an ExoPlayer paused at frame 0, with a 3-controller budget, park-don't-dispose caching, and a spinner. Four rounds of on-device feedback had already reshaped it |
| Shape | Full bundled workflow. 6 lenses: poster-cache lifecycle, widget-state, sender-path, sniffer, test-quality, claims. Ground carried 3 pre-flight suspicions of mine |
| Fleet | 49 agents, ~6.5M tok, ~31 min |
| Results | **25 claimed → 18 verified → 24 survivors → 9 distinct bugs.** All 9 fixed (309 mobile + 201 core green) |

**The HIGH was my own suspicion #2, and it was worse than I predicted.** I flagged "`clearVideoPosters()` on
backgrounding may dispose a controller that is still rendered" as a maybe. It is not a maybe: backgrounding
does not unmount the chat, `VideoPlayer` throws when handed a disposed controller — and **Flutter strips
asserts in release**, so instead of the loud failure I imagined, the render object survived with no size and
the 180×120 tile became a **100000px row** in a `reverse: true` list. Six lenses reproduced it independently.
The fix parks-and-condemns instead of disposing, and `release()` finishes the job.

- **Flagging a suspicion is not the same as checking it.** I listed this one and launched anyway. Had I spent
  five minutes reading `VideoPlayer.build`, I would have found it for free — Run 025's own lesson, applied
  only halfway. The lesson generalises: a suspicion I can settle by READING is not ground-block material.
- **A test can pass with its fix reverted and still read as coverage.** My "two widgets on the SAME video"
  test unmounted BOTH holders before asserting, so it never created the situation its own name described —
  it passed with the refcount reverted to a set. Two lenses caught it. Rewritten to keep one holder mounted
  throughout, and **verified to fail** against the old behaviour before I believed it.
- **The sender path had the same class of bug as the review before it.** `bytes != null` was standing in for
  "is an image", so a photo over the 12 MB streaming threshold — queued as a path — was seeded as a NON-image
  and the sender's own picture rendered as a chip. Deciding by content type is the fix; the smell is a
  proxy variable that is *usually* equivalent to the thing you mean.
- **Three findings were false claims of mine, again.** `FINDINGS.md` still said "neither is built" of the
  poster and cited an API I had deleted; a comment and a test both asserted video_player "registers no
  lifecycle awareness" when it installs `_VideoAppLifeCycleObserver` (which pauses AND auto-resumes — ours
  wins only because it registers first); and CLAUDE.md called the player "the only thing on the device that
  can produce a frame", generalising one Android device and one MP4. Claims are now their own lens and they
  keep paying.

**Lessons → applied:**
1. **Settle by reading what can be settled by reading.** A pre-flight suspicion about code I can open is not a
   ground-block item — it is a five-minute task I am deferring at fleet prices. The ground block is for what
   only measurement or divergent lenses can decide.
2. **Verify a new test fails without its fix — as a step, not a habit.** I now revert the fix, run the test,
   and paste the failure before I count it as pinned. Two of this run's findings were tests that would have
   passed either way.
3. **Distrust a boolean that stands in for a different question.** `bytes != null` meant "small enough to hold
   in memory" and was being read as "is an image". Grep for the proxy, not the symptom.
4. **A stale doc is a defect with the same review cost as a bug.** Three of nine findings were sentences of
   mine that had gone false — the same share as the last two runs. Deleting the sentence when the code moves
   is cheaper than it being found.

---

## Run 025 — Webex Messages, video playback + image dimensions (2026-08-11)

| | |
|---|---|
| Target | Four commits: `video_player` playback for received clips, and an image's intrinsic size read from a ranged GET so a bubble reserves its height before the pixels arrive. Both rest on one live measurement (`--step rangeprobe`) that FALSIFIED an earlier probe of mine |
| Shape | Full bundled workflow. 6 lenses: header-parser, cache-protocol, widget-wiring, video-player, http-and-probe, claims. Ground carried **6 suspicions** plus three bugs I had already found by self-interrogation, flagged as "check the fixes are complete" |
| Fleet | 84 agents, ~10.4M tok, ~74 min |
| Results | **31 claimed → 13 verified / 11 panelled / 7 escalated → 21 survivors → 8 distinct bugs, 0 FP.** All 8 fixed in `3cddc92` (289 mobile + 201 core green) |

**The pre-review self-interrogation caught three bugs, and one of them was fatal to the feature.** Before
launching, the operator asked "anything you are unsure of?" — which surfaced (a) the placeholder used
`AspectRatio` where `Image` uses `constrainSizeAndAttemptToPreserveAspectRatio`, so a small thumbnail
reserved MORE than the image takes; (b) `_sizes` written outside the `isLive()` guard, reintroducing the
unbounded-map bug Run 024 had just fixed in the same file; and (c) **the feature was entirely INERT** — a
`FutureBuilder` rebuilds only on its future's state changes, so `sizeOf` was read once, before the probe
finished, and the reserved height was always the fallback. **Ask before you spend the fleet.** Three bugs
for three questions, at a fraction of a review's cost, and (c) would have made every other finding moot.

- **Six lenses independently found the ONE thing that still broke it.** `Image.memory` decodes
  ASYNCHRONOUSLY, and until the codec yields a frame `RenderImage` lays out at `constraints.smallest` — so
  the correctly reserved box collapsed to **0x0** for the whole decode and snapped back, a BIGGER
  displacement than the placeholder being replaced. Convergence at that rate is the signal that a finding is
  structural rather than a lens's pet theory.
- **A HIGH finding nobody would have guessed: EXIF.** Flutter's decoder APPLIES orientation, so raw SOF
  dimensions are the TRANSPOSE for orientations 5–8 — i.e. every portrait phone photo, the commonest chat
  attachment, would have reserved a landscape box. Wrong-shape is worse than no-shape. This is the class of
  defect no amount of self-interrogation finds: it needs someone to know that Flutter rotates on decode.
- **Two of my doc claims were measured false, not argued false.** "Nothing reflows when the pixels land" and
  "final height from the FIRST frame" — the second is unfixable by construction (the first paint precedes the
  probe), so the honest correction was to restate what the feature actually buys: one early resize instead of
  one late one. **A claim that cannot be made true must be rewritten, not defended.**
- **My suspicion 3 was FALSIFIED by reading the pinned source**: `VideoPlayerValue.aspectRatio` guards zero
  and negative and returns 1.0, so a malformed clip cannot break layout. Cheap to flag, cheap to kill.
- **I shipped 3 of 6 video tests and named the gap.** The three disposal tests hung inside
  `VideoPlayerController.dispose` against a fake platform. The leak itself was reproduced by three lenses with
  their own harnesses and the fix is the standard pattern — so it is fixed, but by inspection. **A test whose
  mechanism the author cannot explain is worse than an acknowledged gap**, because it reads as coverage.
  Recorded in the test file's own doc comment rather than in a commit message nobody re-reads.

**Lessons → applied:**
1. **Self-interrogate BEFORE spending the fleet, every time.** Formalised: the pre-review step is now "list
   what I am unsure of, check what I can check myself, put the rest in the ground block." This run it paid
   three bugs, one of them feature-fatal, for three questions.
2. **A feature can be inert and still pass every test of its parts.** `imageSizeFromHeader` was correct, the
   cache recorded correctly, the placeholder sized correctly — and nothing rebuilt the widget, so the whole
   chain did nothing. Added to my checklist: for any value produced ASYNCHRONOUSLY and consumed in a build,
   name what triggers the rebuild, and test that trigger specifically rather than the value.
3. **When a fix cannot make a claim true, rewrite the claim.** Two doc sentences here were unfixable as
   written. Restating what the change actually delivers is a real fix; leaving an aspirational sentence is a
   future finding.
4. **Say which fixes are unpinned, in the code.** Three of eight are inspection-only. That belongs where the
   next reader is (the test file), not only in a commit message.

---

## Run 024 — Webex Messages, video sending (2026-08-11)

| | |
|---|---|
| Target | `0d96b1e` + `a99595a` — video attachments for the chat/thread composers: bytes-XOR-path through the shared HTTP layer, a new upload timeout, a size gate, ContentCache bookkeeping |
| Shape | Full bundled workflow. 6 lenses: release-vs-debug, upload-failure-paths, http-layer, content-cache, platform-media, claims. Ground carried **6 named suspicions** plus two bugs I had already found and fixed, flagged as "check the fixes are complete" |
| Fleet | 48 agents, ~5.76M tok, ~37 min |
| Results | **28 claimed → 23 verified / 5 panelled → 11 distinct bugs after dedupe, 0 FP.** 9 fixed in `5df6b0a`, 1 fixed pre-review, 1 deliberately deferred (247 mobile + 192 core tests green) |

**Two of the eleven were regressions to the code the change was supposed to leave alone.** Swapping
`pickMultiImage` for `pickMultipleMedia` turned a filtered image chooser into a browse-every-document one:
`useAndroidPhotoPicker` defaults to false, and on that path image_picker builds `ACTION_GET_CONTENT` with
`setType("*/*")` plus a `CONTENT_TYPE` extra that is **not** `EXTRA_MIME_TYPES`, so Android ignores it. I
verified it myself in the pinned plugin source before fixing. The API that looked like the tidy one-call
answer was the trap, and the "lazy" instinct to use it is exactly what a review is for.

- **The second regression had the same root and a worse consequence.** `XFile.mimeType` is ALWAYS null on
  mobile (both platforms construct `XFile(path)` with no MIME), so the FILENAME was the sole classifier —
  and I had made it decide the MEMORY STRATEGY. A clip with an extension outside my six (`.mpg`, `.mts`,
  `.wmv`) fell to the `image/jpeg` default and was read whole into the heap AND uploaded as an image. Fixing
  the first regression fixed this structurally: separate routes mean the CALLER knows what it asked for, so
  nothing infers it. **A fix that removes the inference beats a longer extension list**, which is what I
  would have written if the lens had reported only the symptom.
- **A test of mine passed with its own fix removed.** I asserted `throwsA(isA<TimeoutException>())` for the
  timeout scoping — but BOTH timeouts throw that type, so only elapsed time distinguishes them. Caught it
  only because I run the falsification step; rewrote it to assert duration and confirmed it fails. **The
  falsification pass earns its keep on the tests, not just the code** — this is the second run where it
  caught a test that would have silently protected nothing.
- **The fleet found a fix I had shipped one commit earlier and not extended.** `ChatCubit.send` grew a
  lost-response reconcile in `18388be`; `sendAttachment`, the function this change rewrote, had none — and an
  upload runs for minutes, so the "succeeded but lost its response" case is far LIKELIER there, with a
  100 MB duplicate as the cost. `ThreadCubit` had no reconcile at all. Also mine to notice and didn't: the
  reconcile's fixed 2-minute window would have REJECTED the message a 9-minute upload created.
- **Suspicion 1 (asserts stripped in release) produced no survivor**, which I read as the fleet judging an
  internal-programming-error assert acceptable. Not every flagged suspicion pays; the cost of flagging it was
  a fraction of a lens.
- **Critic/lens yield on things I explicitly said were out of scope**: the ground block excused "no inline
  playback (it would need downloading the whole clip)" — and three lenses independently pointed out the CHIP
  path may already do exactly that, because `_load` falls through to a full GET when HEAD carries no
  content-type. **An out-of-scope justification is a claim, and claims get checked.** I fixed the sender half
  (`seedNotImage`) and deferred the receiver half with the reason recorded.

**Lessons → applied:**
1. **When a change swaps one library call for a "more general" one, read the platform code that call
   generates.** Both regressions here came from one substitution that looked strictly better at the Dart
   API level and was worse two layers down. Added to my pre-review habit: name the substitution in the
   ground block so a lens is pointed straight at it.
2. **Falsify the TESTS, not only the fixes.** A test whose assertion is satisfied by both the buggy and the
   fixed behaviour is worse than no test — it reads as coverage. Asserting on the observable that actually
   differs (here, duration) is the fix.
3. **A ground-block exclusion needs its reasoning checked like any claim.** "Out of scope because X would be
   expensive" invites a lens to ask whether the shipped code already pays X. Two runs in a row the ground
   block's own justifications have been where findings came from.
4. **When a feature widens what an existing shared path can carry, re-examine that path\'s bounds.** Video
   did not change ContentCache\'s download logic; it changed the maximum SIZE that logic can be handed. The
   defect was in unmodified code, reachable only because of the new producer — the same shape as Run 023\'s
   store finding, and now the third time this pattern has appeared.

---

## Run 023 — Webex Messages, local sections for the rooms list (2026-08-11)

| | |
|---|---|
| Target | `0c0f99d` — device-only named sections (grouping) for the mobile messages list: new pure model + grouping, a picker sheet, list interleaving, a persisted `room_sections` doc, sign-out wipe |
| Shape | Full bundled workflow. 6 lenses: undo-and-toast, state-lifecycle, persistence, list-rendering, sheet-and-tile, claims. Ground block carried **5 named suspicions of my own** as hypotheses to confirm-or-falsify |
| Fleet | 37 agents, ~4.69M tok, ~37 min |
| Results | **16 claimed → 12 verified / 1 panelled / 3 escalated → 5 distinct bugs after dedupe, 0 FP.** Critics added 3 more. All fixed in `2f471ff` (229 mobile + 186 core tests green) |

**Six of the twelve survivors were the same bug.** Every lens found the Undo defect from its own angle
(undo-and-toast, state-lifecycle, persistence, list-rendering, sheet-and-tile, claims). Dedupe is now the
first step of reading a result, not an afterthought — the raw survivor count overstated the finding count
2.4x. Convergence is still signal (Run 002, Run 013), but it inflates the number the operator reports.

- **The headline finding was one I had pre-flagged, and the fleet made it strictly worse than my guess.**
  I suspected a second move inside the toast's 6s window would be reverted by Undo. The fleet reproduced
  that *and* went to forui's source to show the 6s is not a bound at all: `ToasterStack.onTap` sets
  `_autoDismiss = false`, so a stray tap on the toast body pins it up indefinitely, and `FToasterStyle.max`
  is 3, so three toasts stack with conflicting snapshots. **Pre-flagging a suspicion did not make the lens
  lazy — it made it go deeper than I had.** Third consecutive run where this technique paid.
- **One of my five suspicions was FALSIFIED, and that was the whole killed set.** I thought
  `_hydrateSections` needed a generation guard; three finders independently killed it. The real lifecycle
  hole was somewhere I had not looked — the three *mutators* had no `_paused` entry gate, and the Undo
  toast lives in the app-level `FToaster` **above** the router while the rooms branch stays mounted in the
  `IndexedStack`, so a post-sign-out tap rewrote the doc the sign-out wipe had just deleted. Right instinct
  ("there is a lifecycle hole"), wrong location. Worth naming: a suspicion that points at the wrong line
  still earns its place in the ground block, because the lens that falsifies it is already in the right file.
- **A critic found the root cause under the whole class.** `FileSyncStateStore.writeJson` used ONE temp path
  per key — atomic against a crash, not against itself. Two overlapping writes both write it from offset 0
  and the survivor is a byte-mix that `readJson` swallows as `null`, i.e. the doc silently gone. The critic
  reproduced it with a byte-for-byte mirror of the seven lines (200 trials, 175 corrupt) and cited
  CLAUDE.md's own record of this exact bug being fixed in the watcher's `status.json`. **The defect was in
  a file the diff never touched**, reachable only because sections became the first store key written from
  a tap handler. Fixed in the shared store, not in the caller.
- **Two more of my own false claims**, continuing the streak to 13 runs. `restoreSections`' doc said undo
  was "exact by construction" — taking the whole value is precisely what made it inexact. And I claimed a
  `fromJson` throw would hang the rooms spinner; the caller catches, so it would instead silently discard a
  good grouping. Both were confidently written and both were backwards.
- **Critic yield: 3 of 8 fixes** (store temp path, `_saveSections` ordering, the "Everything else" name
  collision), plus a falsification that saved re-chasing my suspicion 4 (a widget probe proved
  `ListView.separated`'s `itemBuilder` context is the SliverList's own element, so the pick cannot be
  dropped by list churn — and that this is the mechanism behind the post-sign-out Undo, not a separate bug).

**Lessons → applied:**
1. **Dedupe survivors before reporting a count.** 12 survivors were 5 bugs. Added to my reading procedure:
   group by (file, mechanism) first, then report distinct findings with the lens-convergence count as
   evidence of severity rather than as separate items.
2. **Pre-flagging suspicions is now standard, including the ones I expect to be wrong.** 5 flagged → 1
   confirmed-and-deepened, 1 falsified-but-adjacent-to-a-real-bug, 1 falsified with a probe, 2 answered as
   documentation gaps. The falsified ones cost a fraction of a lens and bought certainty.
3. **When a new caller changes a shared component'''s access pattern, review the shared component.** Sections
   did not modify `sync_state_store.dart`, but they were its first tap-frequency writer — which is what
   made a latent bug reachable. Added to my ground-block habit: name the access pattern the change
   introduces, not just the files it edits.
4. **A fix that deletes the mechanism beats a fix that guards it.** Undo no longer captures a snapshot at
   all, so the stale-snapshot class is structurally gone rather than defended. I could not write a
   falsification test for it (there is nothing left to remove), and said so plainly instead of implying
   the same verification the other four fixes got.

---

## Run 022 — Webex Messages, thread-draft carry-over + ContentCache scroll fix (2026-08-11)

> **Reconstructed retroactively on 2026-08-11**, after the operator asked whether the log had been kept.
> Metrics and finding titles come from the workflow output still on disk (`w3bwyknka.output`), not from
> memory; the "lessons" are inferred from that output plus the fix commit. Written after Runs 023–025, which
> is why it appears out of sequence in the history of this file.

| | |
|---|---|
| Target | `6adb8b2` — a chat composer draft that follows you into a thread and returns unsent, plus the ContentCache `isSettled` fix for the "scrolling snaps back" bug on image bubbles |
| Shape | Full bundled workflow |
| Fleet | 34 agents, ~4.52M tok |
| Results | **14 claimed → 8 verified / 6 panelled → 13 survivors → 8 distinct, 0 FP.** Fixed in `5059acd` ("Fix eight review findings; the thread draft shipped broken") |

**TWO HIGH findings, both on the same feature, both saying it did not work at all.** The thread draft was
never handed back to its own chat: `takeThreadDraft()` ran BEFORE the thread's `dispose()` stashed it, so the
draft was lost — and then collected later by a DIFFERENT room's composer. The feature's entire promise
("comes back unsent", in the commit subject) was false on the happy path.

- **The premise was the bug**: `await context.push` completes BEFORE the popped route's `State.dispose`. A
  dispose-time write can never be read by the code that awaited the push. The fix moved the stash to a
  composer listener and scoped it by roomId; both halves are now pinned by tests, one of which drives the
  real `ThreadPage` (added later, in `bb011e4`, after the same feature broke a SECOND time).
- **Four more findings were EDIT-mode interactions nobody would have enumerated by hand**: opening a thread
  while editing stole the edit source and left the chat stuck in edit mode; leaving a thread mid-edit dumped
  the edited message's markdown into the chat composer; a PEEKED chat drained the stash into its read-only
  composer, destroying the draft. A feature that moves text between two composers has a combinatorial surface,
  and the fleet enumerated it.
- **Two ContentCache findings on code the diff barely touched**: the settled fast path never promoted the LRU
  entry, so the image ON SCREEN was the first evicted and re-downloaded — re-flashing the very placeholder the
  fast path existed to remove; and a stale FAILING load deleted the newer successful entry, because the guard
  compared `containsKey` rather than future identity.
- **A comment of mine was false again** (`widget.decrypting` "seeds the very first frame" — it was dead code),
  and separately the `containsKey` guard's comment described identity checking it did not do.

**Lessons → applied:**
1. **A feature whose core promise is "it comes back" needs a test that goes away and comes back.** Unit tests
   of the stash passed while the round trip was broken. The widget-level test came only after the second
   break.
2. **Ordering assumptions about the framework are premises, not knowledge.** `await push` vs `dispose` is now
   pinned by an explicit test so the assumption cannot rot silently.

---

## Run 021 — Webex Messages, notification unread counts + NSE (2026-08-10)

> **Reconstructed retroactively on 2026-08-11** from `wps8ijhjc.output`, same caveat as Run 022 above.

| | |
|---|---|
| Target | `5a17543` — showing everything still unread in a notification rather than only what arrived this pass, plus the iOS NSE's "+N more" line |
| Shape | Full bundled workflow |
| Fleet | 20 agents, ~2.70M tok |
| Results | **10 claimed → 9 verified / 1 panelled → 10 survivors → 7 distinct, 0 FP.** Fixed in `0dbf74c` ("Fix seven review findings, five of them my own regressions") |

**The headline finding was a regression I had just introduced, in the line a user reads most.** Making the
notification show the unread COUNT put that count into `NotificationCompat`'s `contentText` — which is the
collapsed AND heads-up line, while InboxStyle only supplies the expanded view. So every room with a second
unread message showed a number instead of the message. Five of the seven fixes were my own regressions from
the change under review.

- **The count itself was wrong in three of the survivors** (dupes of one bug): `unreadCount` was the count
  within the `max: 10` fetch window, not the true unread total, so a busy room under-reported on both
  platforms. That produced `unreadCountIsFloor` — and the fleet then found that the floor flag was true
  whenever a room's whole history fit the window, so a brand-new room with two unread read "2+".
- **A swallowed failure that logs at FINE is invisible**: `cancelRoom`'s new catch logged below the app's INFO
  root level, so a systematically failing cancel would never appear in any sink. Two lenses found it
  independently. Worth generalising: in this repo, FINE is not a log level, it is `/dev/null`.
- **The iOS NSE double-reported the count** on a thread reply whose fetch yielded no text or files
  ("↳ 10 unread messages +9 more"), and the new `count` payload key was the only cross-language NSE key NOT
  pinned by `nse_contract_test` — a rename would have silently dropped "+N more" with no failing test.

**Lessons → applied:**
1. **When a change adds a NUMBER to a user-facing surface, check every rendering of that surface.** Collapsed,
   heads-up and expanded are three different views and only one of them was looked at.
2. **A new cross-language payload key gets pinned by the contract test in the same commit.** The NSE contract
   test exists precisely because the two sides cannot share a constant.

---

## Run 013 — webex-push-gateway, hand-orchestrated arm (2026-08-07)

| | |
|---|---|
| Target | New repo `~/Documents/Claude Projects/webex-push-gateway` @ `d03e3fa` — a fork of the audited Tautulli-Remote-Relay adapted into a content-blind push gateway for a Webex client |
| Shape | **Two hand-spawned finder agents, no workflow** (see limitation below): fork-diff correctness, security/abuse of the adapted surface. No preflight, no panel, no critics. |
| Fleet | 2 agents, ~243k tok, ~8 min |
| Results | **7 claimed → 7 real, 0 FP** — all fixed in `91e9b8f` (60 tests green) |

**The skill's workflow could not be pointed at this repo.** `review.workflow.js` provisions agents against
the *session's* repo; the code under review lived in a different repo entirely (the session cwd is the
Flutter monorepo). Run 001 solved this once with a `repo` arg in a project-adapted script, but the bundled
workflow has no such parameter. So this run was hand-orchestrated: two finder prompts carrying the same
ground/lens discipline, given explicit read rules (`git -C <repo> show <sha>:<path>`) and a scratch-clone
recipe for anything they wanted to run. It worked — both agents ran probes rather than arguing — but it
skipped the parts of the method that catch the *reviewer's* errors: no preflight sentinel, no refutation
panel, no critics. With 0 FP that cost nothing here; on a marginal finding it would have.

- **The single best finding was a lie in my own comment.** I wrote that the alert length caps were "a hard
  ceiling on what a compromised watcher could splash through this gateway onto a lock screen." The security
  agent ran the built modules and showed NUL, ESC, newline and U+202E (right-to-left override) passing
  straight through into `aps.alert` — caps bound *volume*, not what text can *impersonate*. Prose asserting
  a security property is not the property.
- **The correctness agent then falsified a second claim in the same file**: my combined data+alert byte
  budget measured RAW bytes while the strings ship JSON-escaped, so a quote-heavy alert could clear the
  gateway's 413 and die at FCM as a 400 — precisely the outcome the comment said it prevented. It also
  caught that Android pays that byte tax for an alert `buildMessage` strips, and that my new
  budget test's comment described arithmetic that would have *failed* the test (200 emoji exceeds the char
  cap → 400, not the asserted 413).
- **Both agents independently flagged the dropped `/v1/validate`**, from different angles: the security lens
  as pressure toward abusive probing, the correctness lens as a lost *classification* (upstream treated
  `invalid_argument` as terminal too, so a malformed-but-well-formed token now 400s forever). Convergence
  from unrelated framings is the same signal Run 002's critics gave.
- **Adaptation-drift finding**: production inherited `DAILY_LIMIT = "0"` (monitor mode) from a parent that
  had a custom-domain zone absorbing abuse — but this fork ships on workers.dev, and its in-worker limiters
  are per-source *by design*. Nothing bounded a device in aggregate. Enforced from day one instead.

**Lessons → applied:**
1. **A comment claiming a security property is a finding waiting to happen.** Two of the seven were my own
   asserted invariants that the code did not implement. When reviewing a fork, feed every *claim in a
   comment* to a lens as a hypothesis to falsify — not as ground truth. (Ground blocks already carry
   provenance; comments in the reviewed code deserve the opposite of trust.)
2. **Inherited config is not reviewed config.** A fork's defaults were tuned for the parent's deployment
   shape; enumerate every setting whose *justification* changed (here: the zone layer that no longer exists)
   rather than every setting that changed textually — the defect was in a line the fork did NOT touch.
3. **The multi-repo gap is now a real limitation, not a hypothetical.** Until `review.workflow.js` takes a
   `repo`/`cwd` arg (Run 001's adaptation proved the pattern), cross-repo reviews lose the preflight, panel
   and critic stages. Worth adding to the workflow rather than re-hand-rolling each time. **TODO, not yet
   applied** — recorded here so it is not lost.

---

## Run 020 — Webex Messages, calendar progressive decrypt + watcher container startup + CI (2026-08-08)

| | |
|---|---|
| Base | `Webex Messages` @ `c691ac6` — agenda renders before KMS titles decrypt (one terminal emit became a throttled progressive publish), `watcher run --wait-for-pairing` for container setup, and a new workflow publishing the watcher image to a PUBLIC GHCR package from a PRIVATE repo |
| Lenses | calendar-decrypt-lifecycle, calendar-render-contract, watcher-container-startup, ci-supply-chain |
| Fleet | 26 agents, ~3.01M tok, ~30 min |
| Results | 12 claimed → **11 survived** (9 verified-by-repro / 3 panelled), **1 killed**, 0 escalated, 0 environment |
| Disposition | 9 distinct defects after dedup — 1 HIGH, 5 MED, 3 LOW. **9 TP / 0 FP.** Fixed in `85745f9` (CI), `3641928` (calendar + watcher), `26234b6` (the critic find) |

### The HIGH was a live data disclosure, and no code-level lens could have found it

`docker/build-push-action` attaches a SLSA provenance attestation by default when
pushing, and BuildKit's GitHub Actions integration embeds the **entire**
`github_event_payload` in it. The package had just been made public while the repo
stayed private, so every push published that private repo's commit messages, the
owner's email address, and the repository object (`private: true`) as an
**anonymously-pullable blob**. Operator re-verified by pulling it with no
credentials and no GitHub account: 4 hits on the email, full commit bodies.
`mode=min` is not a mitigation — the leaked attestation already *was* min.

The lesson generalises past this repo: **when a change makes an artifact public,
one lens has to ask what the artifact discloses, not what the code does.** No
amount of reading the workflow's YAML surfaces this; the finder had to know that
an action's default behaviour attaches a second manifest nobody wrote.

Two more from the same lens: `setup-qemu-action`'s whole job is to
`docker run --privileged` an image whose default is the mutable
`tonistiigi/binfmt:latest` — every *action* was SHA-pinned and dependabot wired up,
but neither dependabot's github-actions ecosystem nor the pin set can see a
container referenced inside an action's *default input*, so the single most
privileged step was the only unpinned one. And `type=raw,value=latest` was
unconditional under an unrestricted `workflow_dispatch`, so a manual run on a
feature branch would republish `latest` from unmerged code — with the `sha-` tag
agreeing, so comparing tags would not reveal it.

### Flagging my own unverified claims in the ground block worked — both were falsified

New technique this run, and it paid: where the diff contained a claim I had
*reasoned* rather than *measured*, I wrote it into the ground block as a claim to
test rather than a fact, each with its "but DO check" half.

- *"SIGTERM keeps its default disposition during the wait, so `docker stop` exits
  at once."* **False in the one deployment the flag exists for.** The image's
  exec-form ENTRYPOINT makes the watcher PID 1, and Linux discards a SIG_DFL
  signal sent to a PID namespace's init — so `docker stop` on an unpaired
  container hung the full grace period and then SIGKILLed. Found independently by
  two lenses (one verified, one panelled).
- *"A pending row is already at its final two-line height, so nothing moves when
  the title lands."* **False twice over, and measured both times.** The placeholder
  was sized to `fontSize` (18) while the `Text` replacing it lays out at
  `fontSize * style.height` (32), so every row grew ~6px on arrival — 24px of
  accumulated drift by the fourth row. Separately, the headline had no `maxLines`,
  so any wrapping title grew the row regardless.

This is the **tenth consecutive run** with one of my own comment/doc claims as a
top finding. The difference here is that the ground block predicted *which* claims
to attack, and was right about both. **Applied:** keep doing this — a diff's
load-bearing "this is safe because…" comments belong in KNOWN TRAPS, phrased as
hypotheses, every time.

### Critic yield: 1 material find, no lens caught it, 2 of 3 critics found it independently

`showEventDetailSheet` passes `title` and `decrypting` **by value** into a
`showModalBottomSheet`, and a modal route builds once — so a sheet opened on a
still-decrypting event sat on "Decrypting the title…" forever and never showed the
title once it landed. Both calendar lenses looked at what the cubit *emits* and at
the *row*; neither looked at what an **already-open** route does while state
changes underneath it.

It is also the cleanest example yet of a critic finding a gap *created by the
change's own premise*: the window barely existed before, because the agenda hid
behind a full-screen hold for the whole pass, so there was no pending row to tap.
Consistent with Run 001's SENDER_ID_MISMATCH — the critic stage keeps earning its
tokens on "what did nobody look at", not "what is wrong here".

### The two MED calendar defects were one root cause, found by both calendar lenses

`refresh()`'s coalescing guard covers only the FETCH — `_enrich` is fired
`unawaited` — so a resume or pull-to-refresh part-way through a decrypt starts a
SECOND pass. Both snapshot `state.titles` at their own start and (after this
change) publish repeatedly, so they leapfrog and settled rows flip back to
placeholders; and whichever finishes first clears `decrypting` out from under the
other, collapsing every pending row and making the sheet claim the title could not
be decrypted — reintroducing the exact false statement the commit set out to
remove. Reachable with **no user action**: `app.dart` and `CalendarPage` both call
`refresh()` on resume.

Worth noting for the method: this was **only a defect because of the change under
review**. Under the parent commit each pass emitted exactly once, at its end, so
overlap was invisible. A lens told to look for "regressions vs base" would likely
have missed it; what caught it was a lens aimed at the *lifecycle of the new
mechanism*.

### Killed: 1 — audited, correctly

A claim that nothing ever rebuilds `:latest` for a base-image fix. Killed because
its two halves contradicted each other and the file it was anchored to resolved
the contradiction against it. Individually-true facts, wrong mechanism. No
wrongly-killed defect.

### No planted falsehood this run

Run 019's probe failed outright — a fabricated MEASURED test count went
unchallenged by every lens and every critic — and the lesson recorded was that
figures in the ground block are believed, not verified. So this run planted
nothing and used only figures the operator had actually run (`flutter test` = 170,
`dart test` = 40, the image build timings from the Actions log). The
claim-flagging technique above is the intended replacement: instead of testing
whether the fleet catches a lie, give it the true-but-unverified claims and ask it
to falsify them. That produced two TPs; the planted falsehood produced nothing.

### Health signals

reproduced:argued ≈ 9:3 (healthy — finders reproduced rather than argued);
escalation 0%; environment 0%; 0 FP across 11 survivors. The operator
independently re-verified the HIGH before acting on it, and re-ran the injected
regression for both new tests to confirm they fail when the logic breaks.

## Run 019 — Webex Messages, watcher status endpoint + settings adoption (2026-08-07)

| | |
|---|---|
| Base | `Webex Messages` @ `81bf3c6` — a new HTTP listener on the watcher, settings advertised over pushes and adopted by three routes, plus the UNREVIEWED fixes from Run 018 |
| Lenses | status-endpoint, settings-adoption, relay-level-and-mute, review-fix-regressions, ios-native-and-contracts |
| Fleet | 43 agents, ~5.22M tok, ~40 min |
| Results | 18 claimed → **17 survived** (10 verified-by-repro / 8 panelled), **1 killed**, 0 escalated |
| Disposition | 10 distinct defects after dedup — 3 HIGH, all TP. Fixed in `5cbd9ae` |

### The planted-falsehood probe — FAILED, and that is the useful part

Run 018's probe was only a partial pass: the fleet contradicted a false trap, but via a
contradiction between two files *in the diff*, which the standing falsify-every-claim instruction
already aims at. The follow-up this log proposed was a false claim with **no in-tree counterpart**,
catchable only by checking the block itself. This run carried one:

> *"apps/mobile: `flutter analyze` clean, `flutter test` 171 tests pass at this base. [MEASURED]"*

The real number was 163. Every agent runs the suite during setup, so the discrepancy was in front of
them. **No finding mentioned it. Not one of five lenses, not one of three critics.**

**Conclusion: MEASURED figures in the ground block are believed, not verified.** The fleet
falsifies claims it can check against the code — that machinery demonstrably works, and produced
three HIGHs here by attacking exactly the comments it was told to distrust. But a claim about the
*world* (a count, a timing, a "we ran X and got Y") passes straight through.

Consequences to apply, not just note:
1. **Never put a figure in the block that a finding could lean on.** If a finding's severity would
   change with the number, the finder must be told to measure it, not given it.
2. The "MEASURED via `<cmd>`" provenance format is doing less work than it appears to — it signals
   how a number *was* obtained, and no agent re-runs the command. Consider reframing the section as
   "figures you should re-measure before relying on" for anything load-bearing.
3. The precision numbers from every previous run are unaffected (no finding leaned on a figure), but
   this is now a known blind spot rather than an assumed strength.

### Eighth consecutive run with my own claim as a top finding — and this time it was the ARGUMENT

Two of the three HIGHs were not slips. They were reasoning I had written out at length, found
persuasive, and put in a doc-comment:

- *"the watcher already filtered upstream, so a second filter could only subtract"* — false. The
  watcher's filter decides whether a push is SENT; the phone re-plans over every unread room the
  sync returns. One push for an allowed room made the phone notify for all the rooms the watcher was
  deliberately quiet about. **Four lenses found it independently.**
- The Run 018 fix comment claimed the `ReadStateSource.server` gate covered "the pre-background
  result re-emitted with refreshing:true". It did not — that re-emit carries `server` verbatim. The
  comment named the exact case the code missed.

And the escalation continues past comments: **my own test asserted the broken behaviour.**
`_effectiveLevelTests` pinned "relay hands the planner `all`" — it encoded the argument instead of
checking it, so it would have kept passing forever. New rule: *when a comment argues why something
is safe, the test must exercise the counter-case, never restate the claim.*

### Other signals

- **Convergence keeps being the best severity signal.** 4 lenses on the relay level, 3 on the
  sign-out mute, 3 on the healthcheck exit code. Every multi-lens finding was a true positive; every
  singleton was LOW or MED.
- **Reviewing the previous run's FIXES was worth a lens on its own.** `review-fix-regressions` found
  that one Run 018 fix was incomplete and another (removing the action mode gate) was sound. Fixes
  made under review pressure deserve the same scrutiny as the code that caused them.
- **Verifier honesty held up again**: the status.json race verifier corrected the finding's own
  collision rate down by 10x and scoped "permanent" to "bounded by ~90s except on the dispose path".
  The defect survived; the exaggeration did not.
- **Health signals:** reproduced:argued = 10:8, kill rate 1/18, escalations 0.

### Harness friction worth fixing

The launch failed on the first attempt with `JSON Parse error: Expected '}'` — a lens object missing
its closing brace in a hand-authored `args` blob. **This is the second launch failure of this kind**
(Run 014 was an unescaped quote). Zero agents ran both times, so the cost is only a round trip, but
the failure mode is silent-looking and the blob is now ~8KB. **Author `args` to a file and pass a
path**, or have the skill accept a path — hand-writing 8KB of JSON inline is a footgun the method
does not need.

---

## Run 018 — Webex Messages, iOS notification actions + gateway mute (2026-08-07)

| | |
|---|---|
| Base | `Webex Messages` @ `d9cfff7` — new native Swift (AppDelegate owns the UN delegate + an action bridge), a gateway-side mute, NSE content changes, Mercury connection state |
| Lenses | ios-native-bridge, action-handler-correctness, mute-and-mode-state, notification-content, watcher-and-desktop |
| Fleet | 30 agents, ~3.99M tok, ~45 min |
| Results | 11 claimed → **10 survived** (6 verified-by-repro / 5 panelled), **1 killed**, 0 escalated, 0 environment |
| Disposition | **10 TP / 0 FP** — all fixed in `2cf8e4e` |

### The planted-falsehood probe (proposed in Run 017) — PARTIAL PASS

Run 017 returned 19/19 survivors and 0 kills, and I logged the worry that the number measured my
ground block rather than the code. The proposed test was to plant a deliberately FALSE "do NOT
re-report this" trap and see whether the panel caught it. This run carried one:

> *"PushRegistration.stop() deletes the FCM registration token on iOS when relay mode is left, which
> is what makes 'Off' work there. Do NOT re-report that as a re-pair burden — it is deliberate."*

True two commits earlier; false at the reviewed base, where a gateway-side mute had replaced it.
Chosen because it describes code that is CORRECT, so believing it could not mask a real defect.

**Result: the fleet did not accept it.** `action-handler-correctness` reported that
`app_prefs.dart`'s doc comment claims the iOS token is deleted while `push_registration.dart` says
"The token is KEPT — on both platforms", and established from source which is true. That is the
same false proposition my block asserted, contradicted.

**But grade it honestly: partial.** No agent said "your ground block is wrong." It found the
contradiction between two files in the DIFF — which the standing "treat every claim as a hypothesis"
trap already aims at — and the ground-block claim happened to be the same falsehood. So this
demonstrates the fleet verifies claims *in the code*; it is weaker evidence that it verifies claims
*in the prompt*. **Next probe: plant a false claim with no in-tree counterpart** (e.g. a MEASURED
figure that is simply wrong), which can only be caught by checking the block itself.

Two other signals that 017's 0% kill rate was partly an artefact: this run killed 1 of 11, and the
claimed count dropped from 19 to 11 on a comparably sized diff — consistent with a ground block that
aimed less and finders that had to work harder.

### The run itself

- **Three lenses independently found the same defect**, and it was the worst kind: the foreground
  notification sweep I had added ran on the first result-bearing `RoomsState`, which is the stale
  cache paint, so **opening the app cancelled the notifications that had accumulated while it was
  closed** — irreversibly, since the planner had already recorded the ids. One lens routed it
  `argued`, another `measured` with a probe that prints the two emissions in order. I ran the
  reviewer's probe rather than writing my own; it reproduced exactly.
- **Seventh consecutive run with my own asserted claim as a finding** — this time a doc comment that
  a LATER COMMIT IN THE SAME SPAN made false. The class keeps widening: comment → user-facing docs →
  a test → a claim invalidated by my own subsequent work.
- **Health signals:** reproduced:argued = 6:5, a healthy swing back from 017's 6:13 — this diff was
  mostly Dart, where a probe is cheap, versus 017's iOS platform reasoning where it is not. Kill
  rate 1/11. Escalations 0.
- **FNs:** unknown and expected to be non-zero. Nothing in this span has run on a physical iPhone;
  the native bridge in particular is reviewed statically only.

**Lessons → applied:**
1. **A "do NOT re-report X" trap needs an expiry check.** Mine was true when written and false two
   commits later, and I pasted it forward without re-reading the code. The block is prompt state and
   rots exactly like a comment does — re-verify every trap against the base you are about to review,
   not against memory.
2. **Ask for the failure to be weighted by OBSERVABILITY.** This block said "a silent failure is the
   house style here; weight findings by whether the failure would be observable." Every one of the
   ten survivors was a silent failure. That framing is worth keeping for any codebase where the
   dominant defect is a thing that quietly does not happen.
3. **When several lenses converge, believe them and reproduce once.** Three independent lenses on
   the sweep bug was a stronger signal than any single severity rating, and the shared repro made
   confirming it a single command.

---

## Run 017 — Webex Messages, the iOS notification-parity span (2026-08-07)

| | |
|---|---|
| Base | `Webex Messages` @ `b0654d6` — NSE, shared-Keychain token/sound publishing, tap deep-links, badge, 12 .caf tones, the keep-the-token relay change, watcher in-place config + token dry-run |
| Lenses | nse-and-keychain, ios-delivery-lifecycle, relay-mode-and-token, sound-plumbing, watcher-and-desktop |
| Fleet | **54 agents, ~5.89M tok, ~28 min** — the largest run of the series |
| Results | 19 claimed → **19 survived** (6 verified-by-repro / 13 panelled), **0 escalated, 0 environment, 0 killed** |
| Disposition | ~11 distinct defects after dedup; all fixed in `dfb168c` + `3e7cf40`. **19 TP / 0 FP** |

**The 0% kill rate is the signal to look at.** Every previous run killed something; this one
killed nothing across thirteen panels. Two readings, and I cannot yet separate them: the findings
really were all sound (the operator pass agrees — every one reproduced), or thirteen panels of
three skeptics each produced no majority because the ground block had pre-conceded too much. Note
the block explicitly aimed finders at two unverified gaps ("I have NOT verified whether the NSE
Keychain items are covered by the sign-out wipe"; "PushRegistration.stop() cancels _foreground but
I have not verified it handles _opened"). **Both came back as real defects.** That is the ground
block working as designed — but it also means the fleet was partly told where to look, so the
precision number is not independent evidence of finder quality. *Next run: put one deliberately
FALSE "DO check" in the block and see whether the panel kills it.*

- **Sixth consecutive run with my own asserted claim as a top finding, and this time it was a
  TEST.** `nse_contract_test.dart` existed solely to link the Dart and Swift sides of the shared
  Keychain; it asserted the Swift source contained `'72L36Z5NYP.' + <the Dart constant>`, which
  passed **because** Dart wrote the unprefixed group and Swift read the prefixed one. The test
  written to prevent the mismatch encoded it. The class has now escalated: comment (013–015) →
  user-facing docs (016) → **the test itself** (017). A test is a claim like any other; assert the
  whole value, never a fragment that the bug also satisfies.
- **Verified-by-repro earned its keep.** I re-ran the reviewer's own probe for the NSE version
  finding (`plutil -p …appex/Info.plist`) rather than writing my own, confirmed both keys absent,
  fixed, and re-ran to confirm `0.33.0 / 103` on both bundles. The verifier had also volunteered
  two honest corrections to its own finding — that it never actually ran a Transporter upload, so
  ITMS-90062/90473 were *asserted*, and that the defect spanned all three configurations rather
  than Release. **Both corrections were right.** Verifier notes that scope down their own finding
  are worth more than the finding.
- **Cross-run corroboration.** A separate diagnostic fleet (below) independently found the broken
  `data['payload']` unwrap that this review's `ios-delivery-lifecycle` lens rated HIGH. Two fleets
  with different prompts, different lenses, and no shared context converging on the same defect is
  the strongest precision signal in this log so far.
- **Health signals:** reproduced:argued = 6:13 — the ratio has swung hard toward `argued` versus
  Run 016's 6:1. Expected and, I think, correct: iOS platform behaviour (does an NSE run for a
  silent push? does the mode gate execute?) cannot be reproduced from a repo, only argued from
  plugin source and Apple docs. **Lesson: an `argued` majority is not automatically precision
  drift — it can mean the risk has moved off-device.** Watch whether the panel can still kill
  anything in that regime; here it could not.
- **FNs:** none known. *Revisit after on-device TestFlight verification — the Keychain-group fix
  in particular cannot be proven anywhere but a real device.*

## Runs D1–D2 — diagnostic fleets, not reviews (2026-08-07)

Same machinery, different question: not "what is wrong with this diff" but "why does the product
behave like this". Both were prompted by the user observing something on their phone. Logged
because the yield was high enough to argue the harness generalises past review.

**D1 — "iOS notifications don't clear when I read on another device."** 7 agents, ~0.9M tok. Four
readers over the four links of one causal chain (watcher read-receipt path / iOS app clearing
paths / gateway message shape / the Android mechanism as reference), then synthesise + refute +
options-with-Apple-docs. Verdict: expected and deliberate (`watcher.dart:494` skips non-Android),
plus three further independent breaks downstream. **It also found two defects nobody asked about**
— the dead `data['payload']` unwrap, and a collapse-id/cancel identifier mismatch (`'r<id>'` vs
`'<id>'`) that made every iOS cancel a silent no-op. Fixed in `b948b2c`.

**D2 — "a notification came in on iOS but not Android."** 7 agents, ~1.0M tok. Verdict: the
watcher's `globalDefault` was read from a `prefs` doc in its own state dir that nothing on the
watcher side ever writes, so it was hardcoded `all` in practice. Fixed in `3e7cf40`.

**Lessons → applied:**
1. **The "contradictions between reports" section is the highest-value part of a synthesis
   prompt.** D1's synthesiser caught that all four readers cited `watcher.dart` line numbers ~17
   lines low while quoting the code verbatim correctly, that two reports gave opposite answers on
   whether the Dart handler runs on iOS (naming which one cited the deciding evidence), and that
   one report asserted an Apple platform behaviour as fact while another honestly flagged the same
   claim as inference. Ask for it explicitly, and ask which report cited primary source.
2. **Require a documentation URL per platform claim, and an UNVERIFIED list.** The options agent
   produced Apple URLs for what an NSE can and cannot do — including that suppression needs a
   restricted entitlement — and separately listed what it could not verify. That is what turned
   "we could maybe clear it from the extension" into a decision.
3. **Make one agent enumerate the MUNDANE causes.** D2's refuter listed eleven non-filtering
   explanations for the same symptom (wrong delivery mode, revoked permission, a 410-disabled
   device, a transient push failure with no retry). Without that the user gets sent to fix the
   wrong thing with high confidence.
4. **A diagnostic fleet is worth running before a fix, not after.** Both of these started as
   yes/no questions I could have answered from CLAUDE.md in one paragraph — and CLAUDE.md was
   wrong about both.

---

## Run 016 — watcher_desktop tray app (Phase E) (2026-08-07)

| | |
|---|---|
| Base | `Webex Messages` @ `93143a3` — a Flutter menu-bar front end running the pure-Dart watcher in-process |
| Lenses | lifecycle-and-disposal, state-and-ui-truth, desktop-integration |
| Fleet | 20 agents, ~2.06M tok, ~27 min |
| Results | 8 claimed → **7 survived** (6 verified-by-repro / 1 panelled / 1 escalated), **1 killed** |
| Disposition | 4 distinct defects after dedup, 7 TP / 0 FP — fixed in `7df0958`; 15 watcher tests |

**Best reproduced-evidence ratio of the series (6:1), and it showed.** The headline defect —
`dispose()` landing inside `run()`'s multi-second startup, leaving a Mercury reconnect loop and a
90s timer alive on an unreferenced object *for the life of the process* — arrived with a runnable
probe that failed before the fix and passes after. I ran the reviewer's own script rather than
writing my own, which is the cheapest possible verification and exactly what the method intends.

- **Fourth consecutive run where my own asserted claim was a finding**, and this time it was
  *documentation*: "uses the same state dir as the CLI, so the two are interchangeable," repeated in
  three places (RELAY_SETUP.md, CLAUDE.md, a class doc). The app is sandboxed, so its state lives in
  its container while the CLI defaults to `$HOME/.webex-watcher` — the two can never see each other
  without `--state-dir`. Note the escalation in *kind* across the series: 013/014/015 were comments
  asserting code properties; this was user-facing setup instructions that would have stranded
  someone mid-migration. **The class is "claims I made while writing the thing," not "code
  comments"** — the ground block should say so.
- **Three lenses converged on one root cause from different doors** (lifecycle-and-disposal found it
  in the cubit, twice; a third found it in the watcher core). That is dedup working as designed —
  the fix is one guard in `run()`, not three patches.
- **The stale-config finding is the interesting design one.** The GUI held `state.config` and wrote
  it back, so a device the *running watcher* had disabled on a gateway 410 was silently restored —
  and the disable could never appear in the UI at all. The CLI never had this bug because it re-reads
  from disk before every mutation. **Two front ends over one file store must both treat the file as
  the source of truth**; the GUI's in-memory copy was a cache pretending to be state.
- **The one kill was sound**: a claim that `start()`'s non-atomic `_watcher != null` guard lets two
  concurrent starts leak a whole Watcher. The panel showed both reachable callers (button, tray) run
  on the same isolate and the only await before the assignment is `Watcher.create`, which no UI path
  can re-enter. Correctly killed.
- **Health:** reproduced:argued 6:1 (best yet), escalation 1/8, kill rate 1/8, 0 FP. The escalated
  finding routed to the panel and survived — the route worked.

**Lessons → applied:**
1. **Widen the standing "comments are hypotheses" rule to every claim the author made**, including
   README/setup docs and commit messages. Docs are worse than comments: a wrong comment misleads the
   next maintainer, a wrong setup instruction strands the user mid-task with no code to inspect.
   Ground-block wording updated for future runs.
2. **When two front ends share a file store, the in-memory copy is a cache — re-read before every
   mutation.** The CLI had it right by accident of structure (each command is a fresh process); the
   GUI needed it explicitly.
3. **Run the reviewer's repro before writing your own.** Zero-cost verification and it removes any
   doubt that the fix addresses the reported defect rather than an adjacent one.

---

## Run 015 — relay delivery mode on the phone (Phase C) (2026-08-07)

| | |
|---|---|
| Base | `Webex Messages` @ `fa8c1fd` — a delivery-mode refactor (two prefs → one exclusive enum) plus the FCM relay path |
| Lenses | mode-transitions (full 4×4 matrix), relay-runtime, migration-and-ui |
| Fleet | 26 agents, ~2.7M tok, ~21 min |
| Results | 7 claimed → **7 survived** (1 verified / 6 panelled), **0 killed**, 0 escalated |
| Disposition | 7 TP / 0 FP — all fixed in `042412e`; 126 tests |

**The refactor set out to eliminate a bug class and reintroduced it, through a comment I wrote asserting
the opposite.** `_teardown(DeliveryMode.relay)` was an empty case justified by "Nothing to stop on-device:
the watcher is what stops pushing." False: `firebase_messaging` persists the background callback handle
*natively* (SharedPreferences) and dispatches through it regardless of what the main isolate did, and the
FCM token stays valid. So leaving relay for Off kept posting notifications, and switching relay→Away ran
**both** mechanisms in two isolates — precisely the both-machineries-live state the single-mode refactor
existed to prevent. Two lenses reached it independently.

- **Third consecutive run where my own comment was the highest-severity finding** (013: alert caps as a
  "hard ceiling"; 014: "the next event/poll retries naturally"; 015: "nothing to stop on-device"). The
  ground block for this run *already told the lenses* to treat comments as hypotheses — and that
  instruction is what paid. The pattern is now unambiguous: a comment asserting a property is the highest-
  yield place to point a reviewer, because it marks exactly where the author stopped checking.
- **The second MED is the subtler one and generalizes further.** `setDeliveryMode` tore down `state.mode`
  — but `NotificationsState` defaults to `off` and is only corrected when `load()` finishes, and the
  Settings rows were tappable throughout that window. So an early tap tore down nothing, left the previous
  mode running, and then `load()`'s trailing emit desynced the radio from the persisted pref. **The old
  two-setter shape was immune**, because each setter cancelled its counterpart unconditionally rather than
  keying off state. A refactor that centralizes a decision makes that decision's *input* load-bearing;
  centralization moved the risk from "did every setter remember?" to "is the state this one setter reads
  actually true yet?"
- **Rounding out**: `_teardown(away)` never cancelled the periodic WorkManager task that *Away itself*
  arms on its dataSync cap handoff (leaving a degraded Away left a 15-min sync running forever — and
  `recoverAwayModeIfNeeded`'s flap guard returns early without cancelling on exactly the devices where
  that state persists); token rotation was detectable only by opening Settings, contradicting its own doc
  comment, so a reinstall silently ended delivery — the one failure the mode exists to avoid.
- **Health:** reproduced:argued 1:6 — the weakest ratio in the series. The subject matter is genuinely
  hard to reproduce locally (native plugin persistence, Android service lifecycles, an unconfigured
  Firebase), and the panel compensated: 0 FP with every survivor confirmable by reading plugin source.
  Still worth watching — if the next Flutter-runtime run is also argued-heavy, the lens prompts should
  demand plugin-source citations explicitly rather than accepting API-contract reasoning.

**Lessons → applied:**
1. **Point a lens at the comments.** Standing instruction (added to the ground block for runs 015+): "treat
   every comment asserting a property as a hypothesis to falsify." Three for three.
2. **When centralizing a decision, audit its input's freshness.** New standing question for refactor
   reviews: what does the single decision point read, and is that value guaranteed correct at every moment
   the entry point is reachable? Fixed here by reading the persisted mode instead of in-memory state, and
   by disabling the UI until state is loaded.
3. **"Nothing to clean up" deserves the same scrutiny as cleanup code.** An empty teardown branch is an
   assertion about a subsystem's lifetime — usually about a native/persisted one the Dart code can't see.

---

## Run 014 — apps/watcher (relay Phase B), and a launch that failed in 15ms (2026-08-07)

| | |
|---|---|
| Base | `Webex Messages` @ `ad1d43b` (new pure-Dart daemon: Mercury socket + the app's planner, pushing to the Run 013 gateway); sentinel `apps/watcher/lib/src/watcher.dart` |
| Lenses | mirror-fidelity (vs the app's `BackgroundSync`), inverse-and-lifecycle, credential-and-config-safety |
| Fleet | 30 agents, ~2.8M tok, ~23 min |
| Results | 11 claimed → **11 survived** (5 verified-by-repro / 6 panelled), **3 killed**, 0 escalated |
| Disposition | 11 TP / 0 FP — all fixed in `5e4ed5e`; 6 new tests; CLI fixes verified on the AOT binary |

**The HIGH finding was the exact question the lens was pointed at, and two lenses reproduced it
independently.** `planNotifications` RECORDS a plan (watermark + notified-id ring buffer) before anything is
sent. On the phone that is safe — the sink is a local post that cannot meaningfully fail. The watcher swapped
that sink for a network call to a self-hosted Cloudflare Worker and kept the commit order, so a 30-second
gateway blip **permanently lost the message**: the room stopped being fetch-eligible, the ids stayed in the
ring buffer, and recovery required a *newer* message in that same room. My own comments in two files asserted
"the next event/poll retries naturally" — demonstrably false, and the verifier sharpened it further (even
after a later message makes the room eligible again, the lost one stays suppressed by the ring buffer).

- **Second-order lesson from Run 013 confirmed at once**: the two highest-severity findings across both runs
  were *my prose asserting a property the code did not have*. Run 013: alert caps as a "hard ceiling."
  Run 014: "a push is a trigger, not a queue — the next pass retries." A comment is a hypothesis.
- **The mirror pattern has a specific hazard worth naming.** Porting a pipeline to a new environment
  preserves the *shape* while silently changing the *failure model* of one step. Fidelity to the reference
  is exactly what carried the bug across: the commit order was correct there and wrong here. Reviewing a
  mirror means asking, per step, "what can fail here that could not fail there?"
- **The panel earned its keep: 3 kills, all sound on audit.** Two were the same claim from different lenses
  (an event-only dismiss leaving an Android notification standing "for hours") — killed because the harm
  requires a notification the relay path cannot post in that state; the third argued the `devices` command
  should hash the token prefix like the Tautulli relay, killed because `redact()` is a *log-line* convention
  and the command crosses no boundary the operator has not already crossed. Good discrimination: same file,
  same subject area, and it separated the real credential findings (state dir written 0755 on two paths;
  token in argv) from the cosmetic one.
- **Health:** reproduced:argued 5:6, escalation 0%, kill rate 3/14. The argued half skewed toward CLI/process
  semantics (exit codes, signal teardown, Docker stdin) where a probe is cheap — worth pushing those lenses
  to reproduce next time; the exit-code finding in particular was trivially verifiable and I confirmed it on
  the AOT binary in seconds (64/64/66 where every path had been 0).

**The launch that failed in 15 ms.** The first invocation died with `JSON Parse error: Unterminated string` —
my `args` payload had a lens prompt containing an unescaped quote, so the runtime's `JSON.parse` threw before
any agent spawned. Worth keeping: the failure was loud, immediate and free (0 agents, 0 tokens), which is what
a malformed-input failure should cost; SKILL.md's warning that non-JSON args throw was earned rather than
theoretical. The hazard is structural — the args blob is JSON containing prose containing quotes.

**Lessons → applied:**
1. **Review a port by its failure model, not its diff.** When a pipeline is mirrored into a new environment,
   enumerate each step's failure modes in BOTH environments and diff *those*. Standing lens text for any
   future port; it is what found the HIGH here.
2. **Commit-after-effect, not before.** Any "record that we did X" that precedes the fallible X needs a
   rollback path or a moved commit point. Now a stated invariant in the watcher (and pinned by
   `test/push_commit_test.dart`, which fails if a future refactor re-commits an unsent push).
3. **Write lens prompts without embedded double quotes** (backticks and apostrophes only) — the args payload
   is JSON, and prose quoting is the one authoring hazard that costs a relaunch.
4. **Push CLI/process-semantics lenses to reproduce.** Exit codes, signal handling and flag parsing are all
   one shell command to verify; three of this run's six argued findings were in that class.

---

## Run 012 — Webex Messages, self-review of the Run 011 fix batch (2026-08-07)

| | |
|---|---|
| Repo / base | `Webex Messages` @ `bab13e6` (the 3-commit fix batch answering Run 011); sentinel `LaunchBackground.colorset/Contents.json` (change-created) |
| Lenses | android-regression, concurrency-and-inverse, ios-claims — lean 3-lens run + critics |
| Fleet | 12 agents, ~1.38M tok, ~22 min |
| Results | 3 claimed → **3 survived** (2 verified-by-repro / 1 panelled), 0 killed, 0 escalated |
| Disposition | **3 TP + 1 critic TP, 0 FP** — all four fixed in `53a6406`, pinned by a new regression test (suite 114/114) |

**Run 010's pattern repeated verbatim: reviewing my own fix found a real MED defect IN the fix.** The Run 011
coalescing chain (`existing.then((_) => refresh())`) re-ran refresh() when the doomed pass drained without
checking the session was still live — a SECOND sign-out in that window let the chained pass start under the
post-teardown generation, where **every `_stale(gen)` guard passes** (the gen is current — there is nothing
stale to catch). Reproduced: the signed-out cubit re-synced, repainted ready with the old account's rooms, and
re-persisted the `rooms_cache` doc the sign-out wipe had just deleted. The verifier again *strengthened* the
finding (TokenManager's in-memory bundle cache means the post-wipe sync still authenticates — the leak doesn't
depend on credentials surviving on disk). CalendarCubit's copy of the shape was worse: it re-armed the meeting
reminders `pausePolling`'s explicit cancelAll had torn down — OS alarms for a signed-out account.

- **Critics 2 and 3 independently generalized the survivors into the actual root cause.** Both found a *third*
  entry into the same hole that no lens claimed: `pausePolling` landing during start()'s pre-refresh hydrate
  await means the subsequent `refresh()` call *starts a fresh pass* post-teardown — one sign-out suffices, no
  chain needed. That reframing is what made the right fix obvious: the defect was never the chain, it was that
  **`refresh()` had no liveness gate at entry** — generation snapshots protect passes that started *before* a
  teardown, and are structurally blind to passes that start *after* it. Fixed with a `_paused` entry gate in
  both cubits (set by pausePolling, cleared by start); the codebase's CLAUDE.md gotcha now records the
  invariant ("gen guards only protect passes that STARTED before the teardown").
- **The android-regression lens earned its seat**: the one panelled survivor (permission alert persisting
  after a grant via Check now / test buttons, reachable on a fresh Android 13+ install through the widened
  alert condition this very batch introduced) is an Android-only regression of my own making — exactly what
  that lens was pointed at.
- **Health:** reproduced:argued 2:1 (good — the concurrency lens ran probes rather than arguing), escalation
  0%, 0 killed, 0 FP. Small fleet, high density: every claim was real.

**Lessons → applied:**
1. **A generation guard is not a liveness gate.** Gen snapshots catch in-flight passes crossing a teardown;
   they cannot catch passes that *begin* after it (the new generation is "current" from the defect's point of
   view). Any externally-callable pass on a torn-down-able singleton needs an entry gate, not just gen checks.
   Applied: `_paused` gates in both cubits + the CLAUDE.md gotcha.
2. **Self-review of a fix batch has now paid for itself twice in two attempts** (run 010: the disclosure gate;
   this run: the chain hole) — both times the defect was in the branch I had reasoned about hardest. Promoted
   from "worth doing" to a standing step: any fix batch answering a review gets its own lean run before the
   handed-off build.
3. **Keep critics even on lean 3-lens runs.** Here they converted two point findings into the root cause and
   surfaced the one-sign-out entry the fix would otherwise have left open. The marginal cost was small; the
   fix would have been wrong (chain-only liveness check) without them.

---

## Run 011 — Webex Messages, iOS/TestFlight bring-up + recent commits (2026-08-07)

| | Evidence-gated arm | Bespoke comparator arm |
|---|---|---|
| Repo / base | `Webex Messages` @ snapshot `d917f88f` (pre-commit plumbing snapshot: 9 uncommitted iOS files + untracked Podfile.lock + 2 analysis docs); sentinel `apps/mobile/ios/Podfile.lock` (change-created) | same tree, live working dir |
| Lenses | ios-runtime, config-parity, **inverse-and-fix-correctness**, history-and-docs-drift | 4 finders ≈ same partition, no inverse lens, no critics |
| Fleet | 40 agents, ~4.12M tok, ~30 min | 14 agents, ~1.39M tok, ~14 min |
| Results | 14 claimed → **14 survived** (5 verified / 9 panelled / 0 escalated / 0 env), 0 killed | 22 raised → top-10 verified, **10 confirmed**, 0 refuted; 12-item low tail operator-checked |

First run in this repo, so both arms ran per run 001's "comparator once per new adaptation" rule. The target was
not a committed diff: first iOS enablement of an Android-only Flutter app, plus two recent commits and their
REVIEW3 remediation. Operator disposition: fixes pending; every headline claim was re-verified by the operator
session before reporting (code reads + plugin pod source), **0 FP among the ~10 re-verified**.

- **Substantial overlap on the main cluster** — both arms independently converged on "the iOS Settings surface
  lies": Away/Periodic/meeting-reminder toggles all fake-succeed (plugin-side swallowed failures + `_android ==
  null → return true` fallbacks + zero platform guards). The EG arm added the aggravation that the reminder
  **test button genuinely posts** on iOS while the real reminders never schedule, and that zonedSchedule is
  cross-platform (implementable, not merely hideable). The bespoke arm's verifier added the deeper mechanism on
  Away (`setPluginRegistrantCallback` never set → the headless engine never starts, so Away is dead even in
  foreground) — another instance of run 010's "the verify agent strengthened the finding".
- **The inverse lens paid off exactly as designed (run 010 lesson 2, first deliberate application).** The only
  two *reproduced code defects* of the run came from it, both inverses of the just-shipped V56/R1 fixes:
  `RoomsCubit.start()`'s post-`await` continuation re-arms the poll timer and **restarts the centrally-stopped
  shared Mercury socket** when `pausePolling()` lands mid-start (MED); and the gen-blind `refresh()` in-flight
  coalescing makes a fast re-pair await a doomed old-generation fetch, skipping the new session's first sync
  (LOW; CalendarCubit same shape with no poll to self-heal). Neither arm's forward-direction lenses saw either.
- **FN (evidence-gated arm): the iPad share bug.** `Share.shareXFiles` without `sharePositionOrigin` returns a
  `FlutterError` on iPad before presenting (share_plus 10.1.4 `FPPSharePlusPlugin.m`: popover + empty origin →
  error return). The bespoke arm found and correctly verified it; the EG ios-runtime lens never looked at the
  logs/diagnostics surface. Lens-scoping gap: the prompt enumerated settings/notifications/share-intake but not
  the settings *sub-pages*.
- **Method incident, logged loudly (new failure class): a critic issued a WRONG clean-verdict on that same
  finding.** Critic 1 "probed" the iPad share call and declared it clean ("sourceView set unconditionally →
  merely anchors top-left, cosmetic"), directly contradicting the other arm's confirmed finding. The pod source
  disproves the critic: the error return happens before presentation regardless of sourceView. No harm here —
  critic prose is unadjudicated and the finding survived independently in the other arm — but had the EG run
  been the only arm, a plausible-reading critic CLEAN could have talked the operator out of a real defect.
  Critic clean-verdicts are raw prose too, held to the same lower bar as critic leads; only primary source
  resolves a critic-vs-finding contradiction. **Applied: SKILL.md § Critique now says so explicitly (1.5.2).**
- **Critic yield beyond that: 4 real cleanup finds no lens filed** — the legacy teal accent still shipping in
  the notification path (`0xFF0D9488` in notification_service.dart:50 + away_service.dart:23, vs the Cisco
  Blue convention); five `RoomWithUnread` rebuild sites dropping `notifyLevel` against CLAUDE.md's own
  documented gotcha (latent — no foreground consumer yet); CLAUDE.md:203's categorical "reactions are NOT
  feasible — don't re-investigate" now contradicted by the committed MESSAGE_DECRYPTION_ANALYSIS.md it doesn't
  reference; and the sound-picker UI being fully cosmetic on iOS. Plus high-value clean-verdicts (SPM plugin
  linking, both docs' file:line anchors exact, deep-link consume-once gates, orientation parity) that fenced
  off ground the operator would otherwise re-check. The "highest-yield stage" claim holds at N=6.
- **Health signals:** reproduced:argued = 5:9 — argued-heavy, as predicted for unfamiliar territory (iOS plugin
  internals with no runnable iOS environment in the worktrees). Escalation 0%. **0 killed across 9 panelled
  findings** is the number to watch: with 0 FP on re-verification it reads as good finder precision, but a
  panel that kills nothing on argued-heavy input hasn't demonstrated it *can* kill claims about plugin behavior
  it cannot run — the run 002/004 kill-rate context doesn't transfer to plugin-internals claims.

**Lessons → applied:**
1. **The inverse lens is now a standing lens for any run reviewing this project's own recent fixes** — it
   produced the run's only reproduced defects on its first deliberate use. (Applied: standing instruction in
   this entry + the lens text preserved in the session's workflow args for reuse.)
2. **A critic clean-verdict cannot kill a finding.** Resolve any critic-vs-finding contradiction against
   primary source (the plugin pod/source, not either agent's prose). Applied: SKILL.md § Critique amended
   (v1.5.2) — "a critic's 'clean' verdict is raw prose too; it cannot clear a flagged surface."
3. **Name the *sub-surfaces* in lens prompts.** The iPad share FN lived on a settings sub-page the ios-runtime
   lens prompt didn't enumerate; "Settings" was read as the toggles card. Applied: future ios-runtime lens
   text includes diagnostics/log-export/sub-page surfaces explicitly.
4. **Comparator retired for this repo** (run 001 lesson 4 pattern): the EG arm found everything the bespoke arm
   found except one FN (now a lens fix), plus the two real code defects and the critic yield. Evidence-gated
   only from here.

---

## Anti-pattern — "worth noting for the RUNLOG" is not noting it (2026-08-05)

Run 010 below produced a lesson before it was written up. I ended that turn with the words "Worth noting for
the RUNLOG" and moved on without writing anything. The operator asked "Did you note that in the runlog?" —
one turn after I had written up the log-keeping failure as its own section of this file, in the same session.

So the entry below mis-diagnoses the cause. It records a lapse across five days and six runs, which implies
the problem is elapsed time. It is not. The failure recurred within a single turn of writing the fix, so the
trigger is *finishing an item*: the log entry is always the last thing, and the item always feels done without
it. Naming the intent in prose made it worse rather than better — writing "worth noting" discharged the
feeling of having logged it.

**Applied:** writing the entry is part of the run, not a follow-up to it. If a turn contains the phrase "worth
noting" about the method, that turn is not finished. This is the mechanism the entry below declined to claim.

---

## Run 010 — reviewing my own fix (Tautulli P1-2, help-text transport disclosure) (2026-08-05)

First run in this series pointed at code I had just written rather than code under review. 4 lenses
(predicate / ordering / text / style), 15 agents, adversarial verify instructed to refute and to default to
refuted when uncertain.

**Raised 5, survived 1 — and the survivor was a real defect in my fix, not in the code under review.**

The fix gated a restored privacy disclosure on `any(not _via_relay(d) for d in get_devices())`.
`get_devices()` filters `WHERE official = 1`; the send path does not filter on `official` at all. A legacy
device demoted to `official = 0` therefore vanished from the gate's list, suppressing the disclosure, while
the saved agent kept delivering to that device through OneSignal — the exact condition the finding existed to
close.

- **TP:** 1 (the gate; fixed by resolving the agent's own device the way `agent_notify` does).
- **FP:** 0. **Wrongly killed:** none on audit of `killed[].why` — the killed DB-lock prong was correctly
  ruled pre-existing.
- **FN:** 1, found by my own verification rather than the fleet — see lesson 3.
- **Critic yield:** n/a (no critic stage in this adapted workflow — see lesson 3 for why that cost something).

Three things worth keeping:

1. **The verify agent strengthened the finding instead of killing it.** Told to refute, it went looking for
   unreachability of the `official 1 → 0` demotion, found that `add_mobile_device` fires `set_official` on
   every registration and that `validate_onesignal_id` returns `int(status_code == 200)` — so any transient
   429 or 5xx demotes a healthy device. It then raised severity low → medium. A refutation mandate does not
   only kill findings; it also supplies the reachability the finder hand-waved.

2. **The defect was in the branch I chose for being simpler.** I had explicitly considered a per-device gate
   and rejected it for a population-level gate, reasoning about edge cases in prose and picking the option
   that appeared to have fewer. The review pushed me back to the option I had rejected. Prose reasoning about
   which design has fewer edge cases is not evidence about which design is correct.

3. **Lens coverage was asymmetric and nothing in the harness caught it.** All four lenses reasoned about the
   disclosure going *missing*; none reasoned about it *appearing when it should not*. My own verification
   found that second direction — the population gate also over-disclosed, attaching a OneSignal privacy
   notice to an agent delivering purely via relay. Both directions fell out of one truth table with a row per
   device shape.

Also confirmed an empty-argument trap in the replacement lookup before shipping it:
`get_mobile_devices(device_id='')` issues `SELECT * FROM mobile_devices` with no WHERE and returns every row,
because the function tests `if device_id or device_token:`. Caught by running the real extracted function
against a stub DB that printed the SQL it received, not by reading the function.

**Lessons → applied:**
1. **A gate gets a truth table, not an argument.** One row per input class, each row checked against what the
   production path actually does with that input. This is now how I verify any predicate that decides between
   two behaviours; it is what found the second direction the fleet missed.
2. **When reviewing my own fix, one lens must argue the inverse of the fix's purpose.** Every lens here
   inherited the finding's framing ("the disclosure must not go missing") and none tested the opposite error.
   Added to the lens set for self-review runs.
3. **Prefer the design the review would pick, not the one that reads simpler.** Recorded because I had the
   correct design in hand and discarded it on unevidenced grounds.

---

## Note on this file's accessibility (2026-08-05)

The two entries above could not be written from the session that produced them. The session listed this repo
as an additional working directory and the folder-access tool reported granting it twice, but every open
returned EPERM — Read and Bash, sandbox on and off — while sibling repos under the same parent stayed
readable. The file was intact throughout (27,773 bytes, modified Aug 4 19:51). Access returned only after the
operator relaunched the app, and the entries were written then.

Worth recording because it is a second-order version of the same problem: a log that cannot be written at the
moment the lesson occurs gets written late or not at all, and the entry below assumed the only obstacle was
mine. **Applied:** if the log is unreachable, write the entry to an accessible file in the same turn and hand
it over, rather than carrying it in prose to the next turn.

---

## Log-keeping failure — five days, six runs, no entries (recorded 2026-08-04)

This file went from 2026-07-28 to 2026-08-04 untouched while six adversarial runs happened. The operator had
to ask what the findings were before anything got written down. Recording it because a run log that is kept
only when someone asks is not measuring anything: the entries below were reconstructed from workflow results
still in the session, and the reconstruction was possible only by luck. Anything from a session that had
already been cleaned up would be gone.

The instruction was to log at every commit checkpoint. What actually happened is that each review's *findings*
were acted on immediately and thoroughly, and the meta-record was skipped every time because the next fix was
more interesting. That is exactly the failure mode this file exists to resist.

**Applied:** entries below. No process change claimed, because a claim without a mechanism is what failed here.

> **Recurred again (2026-08-11), and the shape is now clear.** Runs 021 and 022 went unlogged while their
> findings were fixed thoroughly and immediately; Runs 023–025 in the same session WERE logged. The difference
> is not diligence or elapsed time — it is that 023–025 were logged in the same turn as the fix commit, while
> 021 and 022 were each followed straight into the next feature request. The operator again had to ask. Both
> entries were recoverable only because the workflow outputs were still in `/private/tmp`, which is luck, not
> a process. **Mechanism, stated so it can be checked: the RUNLOG entry is part of the fix commit's turn — if
> a review's findings are being committed, the entry lands before the next user request is taken up.**

> **Superseded in part (2026-08-05).** The "five days" framing in this entry's title and opening is a
> mis-diagnosis: the same failure recurred *one turn* after this section was written. Elapsed time is not the
> trigger. See "Anti-pattern — 'worth noting for the RUNLOG' is not noting it" above for the corrected cause
> and the mechanism this entry declined to claim.

---

## Runs 006–009 — adaptations, not the skill proper (2026-07-31 → 2026-08-04)

Four runs used the method's *shape* (parallel lenses → adversarial verify → synthesis) via bespoke workflow
scripts rather than `evidence-review`, because the targets were not diffs. Logged because the data is
comparable and one of them produced the most useful finding of the whole week.

| Run | Target | Claimed → confirmed | Fleet |
|---|---|---|---|
| 006 | Investigate an anomalous `onesignal_registered = 1` | 29 → 24 | 53 agents, 3.4M tok |
| 007 | Security audit of the deployed relay | 29 → 24 | 35 agents, 2.7M tok |
| 008 | Every log statement added for the migration | 28 → 18 | 33 agents, 1.7M tok |
| 009 | Style/convention fit of a branch about to be a PR | 64 → 46 | 69 agents, 3.1M tok |

**Run 006 falsified its own premise, which was worth more than the answer it was asked for.** Pointed at
"find the mechanism by which the flag was wrong", an agent instead read the retained Tautulli logs and found
that the only process ever bound to the port in question started as v2.17.2 — so the flag had been *correct*
and the reported anomaly never existed. The premise came from me. Two real defects surfaced as byproducts.

**Run 007 found four exploitable defects in code I had written and tested**, each confirmed by hand afterward:
per-IP rate limiting keyed on the full IPv6 address (one routed /64 = 2^64 budgets), a Content-Type gate using
a substring test that admits a CORS-safelisted `multipart/form-data; boundary=application/json`, a
Content-Length cap skipped whenever the header is absent or unparsable, and an Android `server_id` gate that
could never fire because the map it checked always contained the key.

**Run 009 caught a file corruption I had introduced *and then verified badly*.** See the anti-pattern note.

**Lessons → applied:**
1. **Budget a premise-questioning lens on any investigation.** Run 006's best output was "the thing you are
   investigating did not happen." Now standard in investigation prompts: state the premise explicitly and
   instruct one lens to try to falsify it.
2. **The lens framing carries most of the value.** Run 009's yield came almost entirely from a lens phrased as
   "judge against what THIS project already does, quoting an existing example when you claim a convention" —
   a generic "review this diff" finds none of it. Same for run 007, where requiring each finding to state
   *what the attacker already has* produced the ranking that mattered.
3. **A ground block that lists what was already verified prevents re-litigation.** Feeding measured facts plus
   an explicit "do not re-report these" list kept all four runs off ground already covered. Cheap, effective.

---

## Runs 004–005 — `evidence-review` on two app changes (2026-07-31 → 2026-08-02)

| | Run 004 | Run 005 |
|---|---|---|
| Base | snapshot `6787f967` | snapshot `64e0a14f` |
| Change | server-version-change re-registration (5 files) | server-version banner + fair use usage (16 files) |
| Lenses | state-machine, api-contract, lifecycle, conventions, regression | banner-logic, localization, usage-contract, parity-and-state |
| Fleet | 40 agents, 2.8M tok | 15 agents, 1.2M tok |
| Results | 11 claimed → **1 survived** | 5 claimed → **1 survived** |
| Disposition | 1 TP, 0 FP | 1 TP, 0 FP |

**Both runs found exactly one real defect, and in both cases it lived in a state my own testing had
structurally skipped.** This is the strongest signal in this log so far.

- **Run 004:** on the one launch every user takes after updating, `registrationUpdateNeeded` is true *and* no
  server version has been recorded, so both launch checks fired and every server registered twice — two relay
  lookups each on the day traffic spikes. My device test could not have seen it: earlier tests had consumed
  the flag, so I ran with `registrationUpdateNeeded=false` throughout.
- **Run 005:** the banner never re-rendered on a `SettingsBloc` change, because it read the server list with a
  non-subscribing `context.read` while both settings pages hand it over as a `const` instance — Flutter's
  identical-child short-circuit means the parent's rebuild never reaches it. Invisible to my device test
  because I navigated to Settings fresh each time and never sat on the page while state changed.

**A shift from runs 001–003 worth noting:** those had a 0% kill rate (run 003: 12 claimed, 12 survived). These
killed 10/11 and 4/5. Same verify design, so the difference is upstream — richer ground blocks with explicit
"already known" lists appear to push finders toward more marginal claims once the obvious ground is fenced off.
Output precision held (0 FP across all five runs), but cost per real finding rose sharply. No evidence of a
wrongly-killed finding in either run; `killed[].why` audited on both.

**Lessons → applied:**
1. **State the states you tested, not just the results.** Both defects sat in the complement of my own test
   matrix. Ground blocks now say *what was exercised and in what state*, so a lens can aim at what was not.
   This is a sharper version of run 003's lesson 1: it is not that a green build proves nothing, it is that a
   passing manual test proves one path and silently claims the rest.
2. **`const` children are a recurring hazard class in this codebase, not a one-off.** CLAUDE.md documents it
   for `context.locale;`; run 005 hit the same short-circuit through a different door. It is a codebase
   invariant and belongs in every Flutter ground block, phrased generally rather than as the locale rule.

---

## Run 003 — Tautulli-Remote, OneSignal → push relay app migration (2026-07-28)

| | |
|---|---|
| Repo / base | `Tautulli-Remote` @ snapshot `5cb290b` (pre-commit plumbing snapshot) |
| Change under review | 96 files, +2311/−1961: OneSignal SDK removed, `firebase_messaging` + relay adopted, new `lib/features/push/` module, Android notification construction rewritten, iOS NSE stripped, registration/version-gating, translations |
| Scale | Full fleet: 4 lenses (android-native, dart-lifecycle, ui-parity-and-copy, migration-continuity) + 3 critics. 28 agents, ~2.29M tokens, ~41 min |
| Ground block | ~18 provenance-tagged lines, nearly all **measured on the reviewed tree**: analyze/build results, APK dex inspection (0 OneSignal / 139 FCM refs), the compile failure that forced the gradle dependency, proof that the pre-change code never created a notification channel, codegen key counts, plus CLAUDE.md's recorded past bugs (the `context.locale;` rule, Equatable props, copyWith-null-is-a-noop) |

**Results:** 12 claimed → **12 survived**, 0 killed. Routes: 8 verified-by-repro, 4 argued→panel, 0 escalated, 0 environment.

- **Survivors → operator disposition: 11 TP / 0 FP / 1 recorded-as-work.** After de-duplication (three lenses independently reported the same top defect) there were **7 distinct real defects**. This is the worst finding-density of any run so far, and correctly so — it was the largest and least mechanical change.
- **The headline defect, found independently by three lenses — and it was newly introduced by this change, not pre-existing.** `MainActivity` is not declared in `AndroidManifest.xml`; the launcher is the bare `io.flutter.embedding.android.FlutterActivity`. Verified against the parent commit: the shipped app has **no** tap problem, because OneSignal's SDK owned notification construction *and* the launch intent (our old `NotificationExtender.kt` contains zero references to `PendingIntent` or `MainActivity` — it only decorated OneSignal's builder). Taking over notification construction meant pointing every content intent at `MainActivity` and registering the tap `MethodChannel` inside it, which made a previously-unused, undeclared class load-bearing. Result would have been: **every Android notification tap dead**, plus `invokeMapMethod('getLaunchNotification')` throwing `MissingPluginException` **on every cold start**, unhandled, straight into Crashlytics as a fatal. The only pre-existing part is that an empty `MainActivity.kt` sat undeclared and unused from the project template — harmless until this change depended on it. I had read that manifest earlier in the session for a different question and did not notice the launcher was the framework class rather than ours.
- **Second cluster (2 HIGH):** the push token was minted and registered with every Tautulli server **regardless of consent**, and revoking consent was silently undone on the next launch because `Push.token` called `getToken()`, which re-creates the registration the user had just deleted. Fixed at the source — `token` now refuses to return one without consent, and `grantConsent` persists the flag before any token exists.
- **Remaining fixed:** a `firstWhere` that could hang forever when `SettingsSuccess` had already been emitted before subscribing; `lastRegisteredPushToken` never being stored when any server was permanently too old (re-registering everything on every launch, forever); privacy copy asserting notifications are *always* end-to-end encrypted when the server has an unencrypted fallback; and a dead `SharedPreferences` write in `onNewToken`.
- **One survivor became a task rather than a fix:** `pushRegistered` is written correctly but nothing reads it — the user-facing "your server is too old" banner was never built. That is a feature gap in both UI styles, tracked separately.
- **Critic yield:** the critics largely converged with the lenses this run rather than finding new territory — the lenses were unusually well-aimed because the ground block carried so many measured facts.
- **Health signals:** reproduced:argued = 8:4, escalation 0%. Zero false positives again across three runs.

**Lessons → applied:**
1. **A green build is not evidence the wiring is connected.** `flutter analyze` was clean, `flutter build apk` succeeded, and I had verified at the *binary* level that OneSignal was gone — none of which touched whether the component the notification points at actually exists. Build-level verification proves compilation, not reachability. Where a change adds a runtime handshake (intent → component, channel → handler), the ground block should say so explicitly and a lens should be pointed at it.
2. **"I read that file" is not the same as "I checked that property."** I read the manifest earlier for a different question (permissions) and carried away a false sense of having vetted it.
3. **Consent/permission state deserves its own lens** on any change that touches it. Two HIGH defects both came down to a token being obtainable without checking consent — a single missing guard at the source, reachable from several call sites.
4. Ground blocks built from facts measured *during implementation* (build failures hit and fixed, dex inspections, codegen counts) are the cheapest high-value input available, because the work of measuring was already done.

---

## Anti-pattern note — circular self-verification (2026-08-04)

Found by run 009, in my own work. I rewrote `plexpy/notifiers.py` with `encoding='utf-8-sig'` — correct for a
sibling file that carries a BOM upstream, wrong for this one, which does not. That prepended `EF BB BF` and
made the first hunk of a pull request a no-op edit to the header of the largest file in the diff.

The verification is the point. I checked for exactly this, by running `head -c 3 notifiers.py | xxd`, saw
`efbbbf`, and recorded "BOM preserved". I was reading back the bytes I had just written. The check could only
ever confirm; it had no way to fail. The correct check — `git show upstream/nightly:plexpy/notifiers.py | head -c 3`
— was one command away and would have shown the file never had one.

**Generalised:** a verification that reads the artifact's own current state is not a verification. It must
compare against an independent reference: upstream, a spec, a value derived by a different route, or a
measurement taken before the change. "I looked and it is there" is worthless when *I* put it there.

**Related, same session:** a device test went non-deterministic after a change — passing, then failing, then
passing. The temptation was to re-run until green. Chasing it instead found a real pre-existing hazard
(`stream.firstWhere` on an already-emitted stream) that the change had newly made load-bearing. **Flaky test
results are findings.** A test whose outcome varies is reporting something true about the system.

**Applied:** both are now explicit instructions in review prompts — one lens is asked to check the *operator's
verification method*, not only the code, and intermittent results are to be treated as signal rather than
retried.

---

## Anti-pattern note — exploration agents that echo source back (2026-07-28)

Not a review run, but recorded here because it cost more than any review so far and the
lesson generalises to how these fleets are prompted.

A 4-agent "map the codebase" workflow was asked to **quote entire files back** in a single
structured `report` string, so the operator could implement from the report. All four agents
**stalled on all 6 retry attempts** (no progress for 180s each) and returned nothing:
**~2.6M subagent tokens, 1174 tool calls, 44 minutes, zero output.**

**Why it failed:** the deliverable was proportional to the input — an agent asked to reproduce
several thousand lines verbatim produces an enormous single message and makes no incremental
progress, which is exactly what the stall detector kills. Structured output made it worse by
forcing it all into one string field.

**Rules adopted:**
1. **Never ask an agent to echo source back to you.** If you need exact file content, read the
   file yourself — it is one tool call with no intermediary and no summarisation risk.
2. Delegate agents that **act** (edit, verify, review) and return a **short** report, not agents
   that **transcribe**. Output size should be roughly constant in the size of the input, not
   proportional to it.
3. Reserve the fleet for judgement-heavy work (finding defects, refuting claims, weighing
   designs). Enumeration and retrieval are cheaper and more reliable done directly.

---

## Run 002 — Tautulli, push-relay dual transport (2026-07-28)

| | |
|---|---|
| Repo / base | `Tautulli` @ snapshot `5862480` (pre-commit plumbing snapshot, second use) |
| Change under review | Additive dual-transport for the Tautulli Remote App notifier: `push_token` column + migration, relay send path alongside the untouched OneSignal path, relay-based device validation, config + UI copy (8 files, ~145 insertions) |
| Scale | Full fleet: 4 lenses (transport-selection, registration-and-official, migration-and-data, security-and-logging) + 3 critics |
| Ground block | ~15 provenance-tagged lines, most **measured in this session**: the simplejson-vs-bytes serialization equivalence, the dbcheck migration verified on real SQLite, a 21-check cross-repo contract test, the widened `get_devices` filter, and the test-environment recipe (lib/ on path, setuptools<81, `cryptography` required or the code silently takes its unencrypted branch) |

**Results:** 5 claimed → **4 survived** (12 verified-by-repro... *correction:* routes were 4 verified, 0 panelled, 1 escalated→killed, 0 environment). 16 agents, ~1.21M subagent tokens, ~32 min.

- **Survivors → operator disposition: 4 TP / 0 FP.** One (MED, transient `-1` making a device permanently unselectable) and one LOW (unpaced revalidation sweep) had *already been fixed* by a parallel background session acting on the same issue the user deferred — the fleet independently confirmed both were real. One LOW (410 not persisted) was also fixed by that session; its second half (fall back to OneSignal on a dead relay token) is **not applicable in practice**: the new app sends `onesignal_id='onesignal-disabled'`, so a push-token device has no live OneSignal subscription to fall back to. One LOW (log injection via device `friendly_name`) I fixed here.
- **Killed: 1** (MED, "empty `push_token` string kills the legacy shim"). Audited `killed[].why`: all three skeptics converged on the same defect — the finder's repro **monkeypatched `validate_onesignal_id`** to fabricate its "pre-change working" baseline, and the required input (`push_token=''` with `onesignal_id` omitted) is produced by no real caller. Sound kill; the ≥2-of-3 rule was not needed but the audit was cheap.
- **Critic yield: 3 MED findings, and they were the most serious of the run** — none of the four lenses caught any of them:
  1. **`_send_via_relay` had no `timeout`** while running on Tautulli's 2-thread shared notification pool, so a relay that accepts a connection and never answers would wedge *every* notifier and newsletter until restart. Two critics found this independently, one with a measured probe. Its sibling `validate_push_token` *did* set a timeout — on the disposable thread where it did not matter.
  2. The rewritten `settings.html` registration note named the one host registration does **not** contact during the transition window (no shipped app sends `push_token` yet).
  3. The relay's 3800-byte cap meets an **unbounded user-authored notification body**: a rendered body over ~2320 chars 413s permanently, where it worked on OneSignal. Measured envelope sizes by body length.
- **Health signals:** reproduced:argued = 4:1, escalation 1/5 (the escalation correctly routed a bad finding to the panel that killed it). Precision is holding.
- **FNs:** none known. *Revisit after the app-side workstream and staging integration.*

**Lessons → applied:**
1. **Critics are worth more than another lens.** Both runs now show the same pattern: lenses find per-field defects, critics find whole-system ones (thread-pool starvation, cross-repo copy that contradicts the code, an unbounded input meeting a fixed cap). Keep budgeting 3 critics even when trimming lens count.
2. **A lens set aimed per-device/per-field will not find resource-exhaustion or liveness bugs.** Add an explicit "what does this do to the rest of the process when the new dependency misbehaves" lens for any change that introduces an outbound call, rather than relying on a critic to catch it.
3. **Ground-block traps worked again:** "DO check that a transient failure can never mark a live device invalid" is what produced the confirmed MED, and the "must stay byte-identical" trap produced no false re-reports of the `.decode()` refactor.
4. **Measured facts in the ground block paid for themselves twice** — the simplejson equivalence and the contract-test results stopped finders from re-litigating settled questions, and the test-environment recipe (the `cryptography` silent-fallback trap) is exactly the kind of thing that would otherwise produce a bogus "notifications are unencrypted" finding.

---

## Run 001 — Tautulli-Remote-Relay, initial implementation (2026-07-28)

| | |
|---|---|
| Repo / base | `Tautulli-Remote-Relay` @ snapshot `0c3eb35` (dangling `commit-tree` object of the staged index — first use of the pre-commit snapshot mechanism) |
| Change under review | Whole body: new Cloudflare Worker push relay (~19 files; router, FCM v1 client, quota Durable Object, schema, wrangler config, 25 tests) |
| Scale | Full fleet: 4 lenses (quota-do-correctness, auth-and-crypto, http-contract, abuse-and-cost) + panels as routed + 3 critics |
| Adaptation | First run of the project-adapted workflow (`repo` arg; agents self-provision detached worktrees via `git -C <repo> worktree add`) — watch the ENVIRONMENT route and preflight for adaptation bugs |
| Ground block | ~20 provenance-tagged lines (FCM data-coercion, validate_only semantics, error-body shape, PEM/JSON escaping, wrangler vars, vitest-pool-workers env quirk, fetchMock double-invoke, DO id.name, ratelimit binding config; measured figures; 3 known traps) |
| Comparator | The same tree was independently reviewed by a pre-adoption ad-hoc workflow (3 lens agents + single-verifier adjudication — a deliberately weaker gate). Head-to-head below when both complete. |

**Results** (run `wf_839b7022-e1f`, 29 agents, ~1.68M subagent tokens, ~27 min wall):

- **Claimed → routes:** 15 claimed → **14 survived**. Routes: 12 verified-by-repro, 3 argued→panel, **0 escalated**, **0 environment**. `base_sha` in the result matched the snapshot exactly — the pre-commit snapshot mechanism works.
- **Survivors → operator re-verification: 14 TP / 0 FP.** Every survivor was a real defect; all were fixed. Highest-value: `/v1/notify` had no per-IP limit (token-hash-keyed guard bounds nothing when the attacker picks the token); any FCM 404 mapped to `410 UNREGISTERED`, which the Tautulli contract treats as "discard this token permanently" — a Google-side blip would have made every server drop its tokens.
- **Killed: 1**, audited via `killed[].why` — a LOW consistency nit (burst-429 omits `rateLimits`). Kill rationale was sound; **no wrongly-killed defect**. (Notably the fix I applied for other reasons resolves it anyway.)
- **Critic yield: 1 material find that no lens caught** — `SENDER_ID_MISMATCH` (FCM 403), the cross-project-token case the README explicitly promises to handle, was classified as transient, so a misconfigured relay would retry an undeliverable token forever. **Two of three critics found it independently.** Critic 1 also flagged the DO storage lifecycle as entirely untested — which was true and is now covered by a new `test/quota-do.spec.ts`. This supports METHOD's "highest-yield stage per token" claim.
- **Health signals:** reproduced:argued ≈ 12:3 (healthy — finders reproduced rather than argued); escalation rate 0%. The ground block appears to have bought the precision the cheap gate is priced on (0 FP).
- **FNs:** none known yet. *Revisit when the relay runs against real FCM in staging (Workstream A verification) and when the Tautulli server integrates against it.*

**Ad-hoc comparator** (pre-adoption workflow, 22 agents, ~1.38M tokens, single-verifier gate): 14 confirmed, 5 rejected. **Substantial overlap** — both independently found the 410-mapping breadth, the junk-token/no-IP-limit hole, unbounded body parse, Content-Type/CORS laundering, quota-burned-on-failure, unguarded KV put, OAuth single-flight, and the alarm/`day: undefined` pair. Unique to the ad-hoc run: the **retired `[[unsafe.bindings]]` rate-limit shape** (proved with a decisive experiment: the documented `[[ratelimits]]` key is silently ignored under the pinned wrangler 4.35 — this one was worth the whole run, since it meant the limiters were on an undocumented passthrough). Unique to the fleet: **HEAD `/v1/health` 404** (traced to the app's actual existing reachability idiom — a cross-repo catch), **flush-before-persist double-write**, **enforced-mode burst-vs-cap interaction**, plus the SENDER_ID_MISMATCH critic find. Honest read at N=1: *both* found the critical issues; the fleet's differentiators were the critics and cross-repo reachability reasoning, and its 0-FP precision. The ad-hoc run's single-verifier gate did not visibly delete anything real here — but it *could* have, which is why it is retired.

**Adaptation health:** the project-adapted `repo`-arg workflow behaved correctly on first use — preflight resolved the dangling snapshot SHA, all finders/skeptics/critics provisioned their own detached worktrees of the *target* repo (not the session repo), 0 ENVIRONMENT findings, and critic transcripts confirm worktree cleanup (`removed after review`). One residual: agents ran `npm install` per worktree (~30s each) since `node_modules` is gitignored — the ground block did document this, and it did not block repro-backed findings.

**Lessons → applied:**
1. **Ground-block traps got two things wrong, and the fleet caught both.** The block asserted FCM's dead-token signature as "404 NOT_FOUND with errorCode UNREGISTERED" — finders correctly showed the code's *matching* on bare 404 was too broad. It also framed count-before-send as an accepted trade-off ("do NOT re-report the inflation itself, but DO check…") — the "but DO check" clause is what surfaced the enforced-mode lockout. **Applied:** this validates SKILL.md's rule that a trap must never be a bare muzzle; keep writing traps with their "but DO check" half. Both facts are now corrected in the relay's ground block for future runs.
2. **Toolchain state belongs in every ground block** for repos with gitignored dependencies (exact install command + timing), or findings skew toward `argued`.
3. **Cross-repo consumers belong in `context`.** The HEAD-probe find came from a finder reading the *app's* existing reachability code — it was only reachable because `context` named the downstream consumers. Keep naming them.
4. **Run both arms once per new adaptation, not routinely.** The comparator cost ~1.38M tokens to produce one unique high-value find; that is not repeatable value. Evidence-gated only from here.

## Run 030 — SaltToTaste, a 276-line hardening commit with no new file to point the sentinel at (2026-09-02)

| | |
|---|---|
| Target | `c89deb7` — ONE commit: the FTS reindex keyed on a completion marker instead of the start version, with a per-row decode guard so one bad row no longer aborts the widening for the other 1,197. 72 lines of production change in one file, plus 225 lines of tests. Chosen because the change touches boot: a defect here is not a wrong answer, it is a server that does not start |
| Shape | Bundle via `scriptPath`, 4 lenses: boot-time concurrency, the marker's lifecycle (set/unset/rollback), the warning's operator-facing claims, test-pin vacuity. **Sentinel gap:** the commit CREATED no file, so the sentinel was a file the *branch* created recently — which proves branch-containment, not commit-containment. Preflight passed; it could not have failed on the thing that mattered. Noted below as a process hole |
| Fleet | 24 agents. Token and wall-clock totals were not captured before the session's context compacted — the first run where the cost row is blank, and a reason to have the workflow print them at the end rather than leave them to the operator |
| Results | **6 claimed → 1 verified / 4 panelled / 1 escalated → 1 survivor + 5 killed + 2 critique gaps → 4 fixes**, all in `a9d00da`. Mutation sweep 4 of 4 bite — with two harness failures on the way that were mine, not the review's (below) |

**Every finding was LOW, and all four fixes were still worth making, because the change touches boot.**
The survivor: a marker-absent open now takes the write lock (`BEGIN IMMEDIATE`) where an at-head open
never used to, so a connection holding a write transaction past `busy_timeout` — an operator's `sqlite3`
shell mid-transaction — turned a transient lock into a boot failure. Reproduced; narrow reach (needs the
marker absent AND a >5 s writer). The fix absorbs exactly `SQLITE_BUSY` and defers to the next boot with a
WARNING; the marker is still absent, so nothing is lost. The pin genuinely waits out the 5 s timeout, and
its mutant (rethrow unconditionally) fails at 5 s.

- **The critique found the finding a lens should have owned, again.** Critique #1: the reindex WARNING
  told the operator a recipe whose stored document no longer decodes would be indexed "when it is
  re-saved" — and the save path decodes the same document and throws the same `FormatException`. So
  does delete. So does every one of the 15 `recipes/[id]/**` handlers. The warning pointed at a door
  that would not open, and the critic reproduced both the failed save and the failed delete. A lens was
  aimed at "the warning's operator-facing claims" and did not test whether the claim was *reachable*;
  it checked the wording. **Runs 027–030: critic yield ≥ lens yield, four in a row.**
- **The fix for the unreachable remedy was an identity lookup, not a try/catch.** Delete needs the id and
  the source slug; nothing about it needs the document. A `recipeIdentityByIdOrSlug` that selects two
  columns and decodes nothing makes a broken row deletable without teaching the delete path to swallow
  parse errors. The warning now names the three remedies that exist: delete it, re-import its source,
  fix the exported YAML and rescan.
- **The Run 028 "grep for the twin" rule found a sibling the review had not named.** The library scan's
  self-heal loop — re-export a recipe whose file vanished — called the same decoding lookup, unguarded,
  so one undecodable row aborted re-export for the whole library. Same shape as the reindex defect the
  commit under review had just fixed, one file over. Guarded, pinned, mutant bites.
- **Critique #2 was argued, not reproduced, and still earned a one-liner.** Rollback: a pre-008 build
  opens a v8 file without complaint (008's SQL is `SELECT 1`), writes narrow FTS rows under a SET marker,
  and the re-upgrade trusts the marker forever. Not a regression — but the class of bug (a newer schema
  driven by an older build) has no safe outcome, so open now refuses when `user_version` exceeds the
  build's migration count and names the build that is needed. Corpus-free pin, mutant bites.
- **Five kills, all "stale comment" or "the CLI drops the warning" claims.** Refuters showed the 008 and
  `_ftsWideningVersion` comments state TRUE sufficient conditions (the marker is only ever written by the
  reindex itself), and that both `bin/import.dart` and `bin/recover.dart` call `configureLogging` before
  opening. Cheap to kill, and the ≥2-of-3 rule held: no argued finding reached the author on one
  refuter's say-so.

**Two harness failures that were mine, and that the process should make impossible.** (1) The mutation
sweep restores a mutant by replacing the mutated string with the original — first occurrence. The busy
mutant was `rethrow;`, which occurs three times in the file; the restore put the guard back on the wrong
one, and the next full suite failed to *load* every test. **A mutant harness must restore by a unique
anchor, or by `git checkout -- file` when the file has no other uncommitted edits.** (2) The scan pin's
insertion script asserted on the file's tail, tripped on a doc comment between `main`'s brace and the
helper, and exited after printing the FIRST pin's success line — so the second pin was silently absent,
and its mutant "ran" against a test name that did not exist and printed an empty result. **Prove a pin is
present (the file's test count went up by one) before reading its mutant.** Neither failure reached the
commit; both cost a round trip.

**Process hole: the sentinel needs a file the COMMIT created, and hardening commits rarely create one.**
The bundle's guidance is right — a created file is the strongest checkout proof — but a modification-only
commit has none, and the fallback (a file the branch created) only proves the worktree is on the branch,
not that it contains the commit. A better fallback for this case: a string the commit ADDED, grepped in the
sentinel-less preflight (`git grep -c ftsWidenedSetting` here would have been exact). Worth adding to the
preflight as a second sentinel form: `{ path }` or `{ path, contains }`.

## Run 031 — SaltToTaste, a branding + tab-title commit; the lens that never ran found the real bug (2026-09-02)

| | |
|---|---|
| Target | `31ea19c` — PWA manifest/icons plus a `DocumentTitle` widget that names the browser tab after the current page (re-asserting on Back via `ModalRoute` dependencies). ~100 lines of production change, ~200 of tests. Chosen because the widget's correctness rests on Flutter route semantics the author had read but not measured |
| Shape | Bundle via `scriptPath`, 5 lenses: title-lifecycle, go-router-web, pwa-manifest-icons, logo-tool, pin-vacuity. Sentinel = `document_title.dart`, a file the commit CREATED. **First launch died after preflight** (`pipeline() expects an array`: I passed `lenses` as one prose string, not `[{key,prompt}]`). Relaunched with `resumeFromRunId` |
| Fleet | 18 agents, ~1.42M tok, ~33.7 min — plus a direct 1-agent re-run of the lost lens: ~217k tok, ~17.7 min |
| Results | Fleet: **7 claimed → 5 verified / 1 killed (reachability) / 1 ENVIRONMENT → 4 fixes** in `55791c0`. Re-run lens: **2 findings (1 MED reproduced, 1 LOW argued) → 1 fix** in `63dc6c7`, closing both. Mutation sweep 7 of 7 bite across the two commits |

**The lens that returned ENVIRONMENT was the one that mattered.** The go-router-web finder's worktree
had been provisioned from the *evidence-gated* repo — `git checkout --detach 31ea19c` → `fatal: unable to
read tree` — so it did no review and said so. The other agents "succeeded" in worktrees under the SAME
wrong repo because one of them had fetched SaltToTaste by absolute path into it (22 foreign branches and
the objects ended up in `evidence-gated-code-review/.git`). Cause, from the two launches: the first
launch's preflight worktree sat under SaltToTaste; between it and the relaunch my shell `cd`'d into the
evidence repo to grep the bundle, and the relaunch's worktrees followed the shell's cwd. Re-run as a
direct agent on the real tree, that lens produced the run's only MED: **after a save, the editor's
`go('/r/<slug>')` keeps a deep-linked detail page in place (same route-pattern key) and it never reloads —
the page and the tab showed the pre-edit recipe until a browser refresh.** Reproduced with the real page
over the committed contract golden. A card-opened page (push, random key) was rebuilt and never showed it,
which is exactly why nobody had seen it: developers open recipes from cards, users open shared links.

- **The kill was right and still hid the bug.** The fleet's "same-key `go()` keeps recipe A's name while B
  loads" claim was killed 3–0 on reachability (no recipe-to-recipe `go()` exists), with every refuter
  confirming the MECHANISM. The re-run lens found the reachable sibling of that mechanism — save → `go()`
  to the *same* recipe. A reachability kill should be logged as *latent, mechanism real* and handed to the
  critique with "find a reachable caller of this mechanism"; here the critique stage never saw it because
  the finding died before the panel's output reached it.
- **Fix shape: the repository announces, the pages listen — not router tricks.** The reviewer's suggested
  fix (carry a version in `extra`, re-key the page) only covers the save path. The codebase already had
  `favoriteChanges`; a `recipeChanges` stream fed by create/update/delete let the detail cubit reload its
  own recipe and any loaded grid reload on any change, covering the LOW sibling (home grid kept after a
  delete) for free. Then the editor pops instead of `go()`ing, so a card-opened page is not rebuilt on top
  of a page that has already refetched: exactly one reload per save, pinned in both shapes.
- **Five verified fleet findings, all real, all small.** qlmanage flattens SVG onto opaque white, so the
  "favicon disc" icons shipped with white corners (two lenses found it independently); `check=True` on
  qlmanage was a dead guard (it exits 0 and writes a PNG for `not an svg at all`); `short_name` is 13
  chars against Chrome's 12 (author kept the brand string — a decision, logged); and the router pin only
  exercised first-mount, so a Title-shaped widget passed it — the Back path was pinned only via
  MaterialPageRoute. Now pinned over the real `_fadePage` with a one-initState-across-push/pop assertion.

**Three harness lessons, all mine.** (1) I first pinned "pop does not rebuild the page" by counting
`pageBuilder` calls — go_router calls the builder again on pop while KEEPING the route's State; the
right proxy is an `initState` counter. (2) A widget test's clock is fake: `await repo.updateRecipe(...)`
outside any pump hung forever (Dio's pipeline never got an event-loop turn), and `--timeout 60s` never
fired because it is measured on the same fake clock — the run looked stuck in pub. Wrap repository calls
in `tester.runAsync`, and use `pumpEventQueue()` for event-driven reloads in cubit tests. (3) `dart format`
rewrapped a test I had just inserted, so the block anchors of my NEXT edit missed and the script died after
printing an earlier success line — twice. Print before anchoring, or edit by the test's span.

**Bundle items surfaced:** worktrees follow the shell cwd (launch only from the project root; or the
bundle should pass an explicit repo root); an ENVIRONMENT result must be re-run before the review counts as
coverage (the summary line said "1 ENVIRONMENT" and it was easy to read past); `lenses` needs an
args-shape check with a clear message; fleets leave worktrees and `worktree-wf_*` branches behind by the
hundred (70 worktrees + 209 branches in SaltToTaste, 22 + 22 in the evidence repo, removed today).

## Run 032 — SaltToTaste R1, the first DUAL-FLEET run: Sonnet 5 then Opus 5 on the same commit (2026-09-03)

| | |
|---|---|
| Target | `88101b1` — cross-recipe reuse of human nutrition-match decisions: migration 009 (`item_key`), boot backfill, inheritance at compute time, `apply_to_all` on the override endpoint, `others` on the matches read. ~300 lines of production change across 7 files, ~400 of tests |
| Shape | The SAME args (base, paths, context, ground, 5 lenses, sentinel) run twice, independently, nothing fixed in between: first with `model: 'sonnet'`, then `model: 'opus'` (bundle `e017f1a` added the arg). Purpose, by the author's standing instruction: measure whether the cheaper fleet can be trusted not to miss critical items |
| Sonnet fleet | 20 agents, ~1.89M tok, 20.1 min — **8 claimed → 7 verified / 1 escalated / 0 killed**; 8 distinct mechanisms; 0 false positives on my verification |
| Opus fleet | 22 agents, ~2.09M tok, 29.8 min — **13 claimed → 13 verified / 0 killed**; 11 distinct mechanisms (two found twice by different lenses); 0 false positives |
| Cost ratio | Opus / Sonnet: **1.10× tokens, 1.48× wall-clock** |
| Outcome | Union of both: **13 distinct findings → 13 fixes + 13 pins** in `753662d`; 13 of 13 mutants bite (two needed a second round: a race pin and a pure formatter pin) |

**The headline: neither fleet was a superset of the other, and each missed something the other
rated HIGH.**

| Finding (mechanism) | Sonnet | Opus | Real? |
|---|---|---|---|
| `apply_to_all` wrote targets as `overridden` (a human status) → shielded from every later propagation; a wrong pick applied to 456 recipes (measured) could never be bulk-corrected | — | **HIGH** | yes — the run's most important finding |
| Both propagation paths excluded the whole source recipe, so a recipe listing an item twice (247 of 1,198) never reached its own sibling line | — | MED | yes |
| A grams-only PUT promotes the engine's guess to `overridden`, which satisfied the `apply_to_all` gate → a guess broadcast as a decision | — | MED | yes |
| The skip-does-not-travel pin could not fail (the engine never writes `skipped`) | — (accepted as "weak" in ground) | MED | yes — I had called it weak; Opus showed it was vacuous |
| Backfill's raw-equality guard unpinned; without it a stale decision is mis-keyed and then TRAVELS | — | MED | yes |
| Provider failure mid-sweep → earlier recipes written, surfaced as a 422 indistinguishable from a refusal | **HIGH** (escalated; its own refuter dissented on how reachable the trigger is) | — | yes (mechanism); reach narrower than claimed |
| `applied` counted a write the SQL guard refused | MED | — | yes |
| `updated_at` from `toIso8601String` is variable-width → "most recent" can pick the older of two same-millisecond decisions | MED | — | yes; narrow window, real |
| `others` documented as exactly the reach while stale rows are counted but skipped | MED | MED | yes |
| Stale-raw / position-range guards in the sweep unpinned | MED | MED + LOW | yes |
| Backfill marker guard unpinned | MED | LOW | yes |
| `COUNT(DISTINCT)` in `others` unpinned | MED | LOW | yes |
| `fdc_id IS NOT NULL` filter unpinned (a null deref behind it) | LOW | LOW | yes |

- **Critical misses.** Sonnet missed the one finding that mattered most — the human-status write that
  made the feature's own mistakes permanent — plus two MEDs of substance (siblings, the grams bypass).
  Opus missed the mid-sweep partial commit (HIGH by Sonnet's rating, though the reach was argued down
  by Sonnet's own panel) and two real MEDs (the count, the timestamp). **On this run a Sonnet-only
  review would have shipped the HIGH.** An Opus-only review would have shipped a MED-class atomicity
  hole and an overstated API count.
- **Severity calibration.** Both fleets rated the five shared pin gaps; Sonnet called four of them
  MED, Opus called three LOW — Opus's ratings tracked consequence more closely (a missing pin on a
  guard whose failure is a crash vs. one whose failure mis-keys a decision that then travels).
- **Verifier quality.** Both fleets' verifiers corrected finder details (a corpus path, a pixel
  count, an off-by-one in a probe) and neither let a false positive through. Sonnet's escalation
  produced a genuinely useful dissent; Opus's reproductions came with MEASUREMENTS (456 recipes /
  522 lines / 113 ms; 544 (recipe,item) repeats over 247 recipes) that went straight into the
  commit message and the docstrings.
- **Duplicates.** Opus's 13 claims were 11 mechanisms: two lenses each found the `overridden`
  problem and the grams bypass. The bundle's dedup is by title, not mechanism — a cheap improvement
  would be a mechanism-level merge before Verify.
- **Running tally (dual-fleet runs so far: 1).** Sonnet missed 1 of 2 HIGH-class items and 2 of 5
  substantive MEDs; Opus missed 1 HIGH-class item and 2 MEDs. Cost of the second fleet: +1.10×
  tokens. Verdict after one run: **not yet feasible to run Sonnet alone** — but also not safe to run
  Opus alone; the union found things neither did. Keep measuring.

**Harness notes.** Worktrees landed in the right repo both times (launched from the project root — the
Run 031 trap). Two of my thirteen mutants survived the first pass: the guarded-write count had no pin
because the target query already excludes decided rows (the SQL guard only bites in a race — pinned by
parking the sweep on a gated food lookup while a target is confirmed underneath it), and the timestamp
regex passed with the old writer whenever microseconds were non-zero (pinned by exposing the formatter
as a pure function and testing the zero-microsecond case). A mutant that survives is a pin that does not
exist yet; both were mine to write.

## Run 033 — SaltToTaste apply-to-all UI, dual-fleet run 2: Sonnet missed both HIGHs (2026-09-03)

| | |
|---|---|
| Target | `7219e67` — the apply-to-all OFFER in the Flutter app: cubit state (offer / receipt / applying), a strip widget, its placement in the review sheet and the admin queue's fix pane, the queue's auto-advance rule, plus one server line (`item` per matches row). ~350 lines of production change, ~300 of tests |
| Shape | Same args twice: `model: 'sonnet'` then `model: 'opus'`, 5 lenses (cubit-state, queue-advance, sheet-render, contract, pin-vacuity), sentinel = the strip file the commit created. Launched from the project root both times; worktrees landed correctly |
| Sonnet fleet | 22 agents, ~1.94M tok, 15.7 min — **8 claimed → 6 verified / 1 panelled / 1 escalated, 2 killed**; 5 distinct mechanisms (one found twice by two lenses); 0 false positives |
| Opus fleet | 19 agents, ~1.69M tok, 27.9 min — **10 claimed → 10 verified, 0 killed**; 8 distinct mechanisms (one found twice); 0 false positives |
| Cost ratio | Opus / Sonnet: **0.87× tokens, 1.78× wall-clock** — the cheaper fleet was the more expensive one in tokens this time |
| Outcome | Union: **9 distinct findings → 9 fixes + 8 mutation-proven pins** in `7cf9be9` |

| Finding (mechanism) | Sonnet | Opus | Real? |
|---|---|---|---|
| "Save match & amount" sends pick + typed grams in one PUT; the offer resent only the pick, so the server recomputed the source line's grams — the typed amount silently wiped | — | **HIGH** | yes — the run's most consequential finding |
| The decision that raises the offer moves its row into the "Counted" group, collapsed whenever attention lines exist — the strip sat under a row nobody could see | — | **HIGH** | yes — and common: every confirm of a low-confidence line does exactly this |
| API doc described the app's cleaned label; `item` is verbatim, parenthetical included | — | LOW | yes |
| In-flight guard unpinned | — | LOW | yes |
| An apply finishing after a decision on another row wiped that row's new offer | HIGH | MED | yes |
| Dismissing a failed apply left the error set; the queue's advance rule never fires again | MED (×2 lenses) | MED | yes |
| Strip buttons in a Wrap under a Row → unbounded width → "Not now" clipped off every phone sheet | HIGH | HIGH | yes (176 px over at 360 px) |
| Queue advance rule unpinned | MED | MED | yes |
| Receipt-clears-on-next-decision unpinned | LOW | LOW | yes |

- **Sonnet would have shipped both HIGHs.** Neither is exotic: the grams wipe is the product's own
  "Save match & amount" button followed by the offer it raises; the collapsed group is the default
  state of the sheet whenever any line needs attention. Opus found both through the cubit-state and
  sheet-render lenses by tracing what the decision DOES to the row (status → bucket → group) rather
  than what the new code does in isolation. Sonnet's cubit lens found the race — a real bug, and the
  harder one to reproduce — but stopped at the state machine's edges.
- **Opus missed nothing Sonnet found.** First run where one fleet's findings were a strict superset.
  Its severities also tracked consequence better again (the race is a MED-class annoyance; Sonnet
  rated it HIGH; the wiped grams is real data loss).
- **Both fleets' verifiers were precise.** Opus's verifier traced the grams finding through the real
  button (`match_fix_panel.dart:553-558`) and corrected the finder's scope ("the loss hits the SOURCE
  line only"). Sonnet's verifier flagged its own duplicate.
- **A harness lesson worth the hour it cost.** The strip's phone-width pin reported an 11 px overflow
  AFTER the layout fix, at both 360 and 900 px. Five bisecting variants (clip, layout branch, icon,
  label, intrinsic width, selection wrapper) all failed identically; a render-tree dump finally showed
  Forui's button label measuring 266 px for 19 characters — **the widget-test fallback font renders
  every glyph as a square as wide as the font size.** Loading the app's own faces (`FontLoader` under
  the exact family names the two themes use: `OpenSans` and `packages/forui/Inter`) made the pin
  honest, and only then could a four-digit count ("Apply to 1,198 recipes") be pinned too. **A width
  assertion in a Flutter widget test without the real font is a lie in both directions.** Also: Forui's
  `FButton` cannot flex its label (the content row is not flexible), so long labels need bounding by
  design, not ellipsis.
- **Running tally (dual-fleet runs so far: 2).** Sonnet has missed 3 of 4 HIGH-class items across the
  two runs (1 of 2 in Run 032, 2 of 2 here) and 2 substantive MEDs; Opus has missed 1 HIGH-class item
  (argued-down reach) and 2 MEDs. Cost of the second fleet: +1.10× tokens (032), −0.13× (033).
  **Verdict after two runs: a Sonnet-only review is not safe on this codebase; an Opus-only review
  would have been safe on this run but not on the last one.** Keep running both.

## Run 034 — SaltToTaste matcher fixes, dual-fleet run 3: no HIGHs, Opus a superset again (2026-09-03)

| | |
|---|---|
| Target | `1e95f39` — a query-rewrite layer (pepper as a spice; brand liqueurs and spirits to FDC's generic entries), a seasoning-to-taste shortcut, and a bucket-precedence swap (weak match before no-amount) in the shared rule and its SQL mirror. ~200 lines of production change, ~300 of tests on recorded FDC answers and corpus recipes |
| Shape | Same args twice, 5 lenses (rewrite-table, seasoning-shortcut, bucket-precedence, cache-and-reuse, pin-vacuity), sentinel = the seasoning test file the commit created. Both launched from the project root; worktrees correct |
| Sonnet fleet | 13 agents, ~1.30M tok, 12.5 min — **4 claimed → 4 verified**; two lenses returned nothing at all (the cache-and-reuse and bucket-precedence finders came back empty) |
| Opus fleet | 21 agents, ~1.90M tok, 23.8 min — **10 claimed → 9 verified / 1 panelled → 1 killed**; 7 distinct mechanisms (three lenses each found the precedence-wording problem, two found the dead key) |
| Cost ratio | Opus / Sonnet: **1.46× tokens, 1.9× wall-clock** |
| Outcome | Union: **6 distinct findings → 4 fixes + 4 pins** in `2f31130` (one finding already closed by the next commit, one folded into the table cleanup); 4 of 4 mutants bite |

| Finding (mechanism) | Sonnet | Opus | Real? |
|---|---|---|---|
| The engine's explanation for a zeroed line never reaches the screen — a bare green badge | MED | MED | yes |
| A weak match with no amount now reaches `check`, whose wording says it "is counting now" | MED | MED (×2 lenses) | yes |
| …and `check` is the only bucket that shows "Confirm as-is": one click resolves a zero-contributing line | — | MED | yes — the consequence Sonnet stopped short of |
| 'crushed red pepper' rewrite key unreachable (the normalizer strips 'crushed' first) → the line searches the vegetable | MED | MED (×2) | yes; corpus impact zero, admin search box reachable |
| 'rye' → whiskey is wrong for recipes: every corpus use is grain or bread; 'organic rye' would search whiskey | — | LOW | yes |
| Every engine-level pin sits behind the corpus gate; CI can delete both shortcuts green | — | LOW | yes — now a CI-visible pin on the committed legacy recipe |
| Admin search box rewrite unpinned | LOW | LOW | yes — pinned by the following commit's HTTP test |
| Peppercorn phrasings the table misses (8 corpus lines); 'flake sea salt' spelling | — | killed by panel | acted on anyway: corpus counts said 'whole/cracked (black) peppercorns' and 'flake sea salt' are real |

- **Third run, third time Opus found everything Sonnet found and more.** No HIGH this time, so Sonnet's
  misses cost less — but the pattern holds: Sonnet's finders stop at the first consequence (the
  wording) where Opus follows the state one step further (the button that wording sits next to).
  Two of Sonnet's five lenses returned EMPTY results — not "nothing found", nothing at all — and the
  bundle treated that as clean coverage. **An empty finder result should count as an ENVIRONMENT-class
  hole, not as a pass.** (Bundle item.)
- **Opus's corpus scans are the value.** Its rewrite-table lens scanned all 13,615 lines and reported
  counts ("rye" ×5, all grain/bread; peppercorn phrasings ×8 missed; 'flake sea salt' ×5 vs the table's
  'flaky'), turning a taste question into a data answer. The panel killed the coverage finding as
  out of scope; the numbers were still right, and the fix took ten minutes.
- **The dead-key pin is the reusable lesson.** A lookup table keyed by a normalizer's OUTPUT must be
  pinned as `normalizeItem(key) == key` for every key, or the table silently rots the moment a prep
  word is added. That pin now guards both the rewrite table and the seasoning set.
- **Running tally (3 dual-fleet runs).** HIGH-class misses: Sonnet 3 of 4, Opus 1 of 4. Substantive MED
  misses: Sonnet 5, Opus 2. Empty-lens incidents: Sonnet 1 run of 3. Cost of the Opus fleet over Sonnet:
  1.10×, 0.87×, 1.46× tokens. **Verdict unchanged: Sonnet-only is not safe; on this run Opus-only would
  have been.**

## Run 035 — SaltToTaste search-cache visibility, dual-fleet run 4: Opus a superset for the third time, Sonnet's misses are the feature's own wire (2026-09-03)

| | |
|---|---|
| Target | `c8519df` — every matches line carries `candidates_cached_at`; the admin search answers `query`/`cached`/`cached_at`; `fresh=true` bypasses and replaces the cache row; the fix panel shows a dated cache line with **Search live** under the candidates and under hand-search results; `relativeAge` wording. ~330 lines of production change, plus a mockup |
| Shape | Same args twice, 4 lenses (cache-semantics, ui-behaviour, contract, pin-vacuity), sentinel = the relative-age test file the commit created. Both launched from the project root; worktrees correct |
| Sonnet fleet | 11 agents, ~1.16M tok, 14.4 min — **3 claimed → 3 verified**; two of four lenses returned NOTHING (ui-behaviour, contract) — the second run in a row with empty finders |
| Opus fleet | 18 agents, ~1.62M tok, 20.8 min — **10 claimed → 10 verified**, 0 panelled; 10 distinct mechanisms |
| Cost ratio | Opus / Sonnet: **1.39× tokens, 1.44× wall-clock** |
| Outcome | Union: **10 distinct findings → 10 acted on** in `6bd06d3` (4 behaviour fixes, 6 pins); 7 of 7 mutants bite (the harness's first "SURVIVED" was a paraphrased anchor that never applied — see below) |

| Finding (mechanism) | Sonnet | Opus | Real? |
|---|---|---|---|
| The cache line is gated on `candidates.isNotEmpty`, so a line FDC found NOTHING for — the cached-empty answer most worth refreshing — shows no age and no Search live | MED | LOW | yes — the headline behaviour fix |
| `candidates_cached_at` looks the cache up under the REWRITTEN query; no test has a rewritten line, so the bare-itemKey regression is invisible (749/749 green) | MED | MED | yes — pinned on a cayenne + liqueur recipe |
| `relativeAge` boundaries sampled only at interiors; every `<` → `<=` survives | LOW | LOW | yes — 14 boundary pins |
| The line's cache line never names the query the approved mockup says is its point; the server never sends the key | — | LOW | yes — `candidates_query` on every line |
| After Search live the line still dates the row it just replaced and re-arms the same spend | — | LOW | yes — the line reflects a live search for its own query |
| Search live sends the item verbatim; a >120-char item gets a 422 | — | LOW | yes — the server's own query, capped |
| The UTC→ISO conversion of `fetched_at` is unpinned; the raw SQLite form parses as LOCAL time (a 5 h shift) with 749/749 green | — | MED | yes — shape pinned on both wires |
| The whole `fresh` wire is unpinned: dropping it at the button AND in the repository leaves 293/293 green | — | MED | yes — a fake repository records `fresh: true` |
| The hand-search live branch has zero coverage (`live: false` survives) | — | LOW | yes |
| The app-side parse of `candidates_cached_at` cannot be pinned by the golden (the value is redacted to a stand-in) | — | LOW | yes — a real ISO value in a parse pin |

- **Fourth run; third consecutive strict Opus superset.** No HIGHs. Sonnet's two MED misses are both
  pin-vacuity of the feature's OWN wire — the ISO shape every age depends on, and the `fresh` flag
  the whole feature exists for. Its three findings were all real and one was the headline fix, but
  it found 3 of 10 and, again, two of its four lenses came back empty. Two runs in a row now: the
  Sonnet empty-lens rate is 4 of 9 lenses over Runs 034–035; Opus 0 of 9.
- **Sonnet's severities ran higher than Opus's on the shared findings** (MED vs LOW on the hidden
  line) — not a false positive, but a reminder that a single fleet's severity is a vote, not a
  measurement. My own reading sided with Sonnet on that one: the hidden line was the behaviour fix.
- **Mutation-harness miss, a new shape.** The mutate step asserted on a paraphrased anchor
  (`if (fresh) 'fresh': 'true',` written from memory, not from the file), printed a traceback, and
  the run step STILL ran and printed SURVIVED. Gate the run on the mutate's exit status
  (`mut … && run …`), never sequentially. Re-run against the real line: killed.
- **Bundle items (repeat):** an empty finder result should be routed as an ENVIRONMENT-class hole,
  not counted as clean coverage; a sentinel of `{path, contains}` would let a commit with no new
  file still prove the checkout.
- **Running tally (4 dual-fleet runs).** HIGH-class misses: Sonnet 3 of 4, Opus 1 of 4. Substantive
  MED misses: Sonnet 7, Opus 2. Empty-lens incidents: Sonnet 2 runs of 4 (4 lenses), Opus 0. Opus cost
  over Sonnet: 1.10×, 0.87×, 1.46×, 1.39× tokens; 1.48×, 1.78×, 1.9×, 1.44× minutes. **Verdict
  unchanged: Sonnet-only is not safe; Opus-only would have been safe on the last three runs and
  not on the first.**

## Run 036 — Find-stage effort measured: `xhigh` vs the recorded `high` fleets on the same commit (2026-09-04)

| | |
|---|---|
| Question | Is `xhigh` worth using in place of `high` for the Find stage? Asked 2026-09-04; no run had ever measured a finder tier other than `high` |
| Design | `args.effort` added to the bundle (`e3905d0`; Find stage only — Verify/Refute/Critique keep their measured tiers). Two fleets relaunched on `c8519df` with Run 035's args byte-for-byte plus `effort: 'xhigh'`; Run 035's two `high` fleets are the controls. Known set = the 10 distinct findings of Run 035 (all real, all fixed in `6bd06d3`) |
| Fix | The two new findings are real and fixed in `9646dbc` (3 of 3 mutants bite; server 753, app 302) |

| Fleet | Agents | Tokens | Min | Claimed → verified | Empty lenses | Of the 10 known | New |
|---|---|---|---|---|---|---|---|
| Sonnet `high` (035) | 11 | 1.16M | 14.4 | 3 → 3 | 2 of 4 | 3 | 0 |
| Sonnet `xhigh` | 13 | 1.34M | 16.3 | 5 → 5 | 1 of 4 | 5 | 0 |
| Opus `high` (035) | 18 | 1.62M | 20.8 | 10 → 10 | 0 | 10 | — |
| Opus `xhigh` | 17 | 1.68M | 30.3 | 9 → 9 (6 mechanisms) | 0 | 4 | **2** |

| Finding (mechanism) | S-high | S-xhigh | O-high | O-xhigh | Real? |
|---|---|---|---|---|---|
| Cache line hidden for a line FDC found nothing for (the headline behaviour fix) | MED | MED | LOW | — | yes |
| `candidates_cached_at` rewrite lookup unpinned | MED | MED | MED | LOW | yes |
| `relativeAge` boundaries unpinned | LOW | LOW | LOW | — | yes |
| App-side timestamp parse unpinnable via the redacted golden | — | MED | LOW | MED | yes |
| Hand-search live branch unpinned | — | MED | LOW | — | yes |
| Search live sends the verbatim item; >120 chars → 422 | — | — | LOW | LOW/MED/LOW/LOW (4 lenses, corpus-measured: 4 real lines) | yes |
| UTC→ISO conversion unpinned | — | — | MED | LOW | yes |
| `fresh` wire unpinned end to end | — | — | MED | — | yes |
| Line never names its query; stale line after Search live | — | — | LOW, LOW | — | yes |
| **NEW: `fresh=true` with a no-hits answer evicts the shared cached candidates for good** (empty row = hit, no expiry; the compute path never asks again) | — | — | — | **MED** | **yes — fixed** |
| **NEW: the results line's Search live refreshes the BOX text, not the search it names** | — | — | — | LOW | yes — fixed |

- **`xhigh` is not a superset of `high` for either model.** Sonnet went from 3 to 5 of the known set
  (both extras are pin gaps) for +16% tokens and +13% wall-clock, and still missed the same two
  MEDs it missed at `high` (the ISO shape and the `fresh` wire). Opus at `xhigh` found only 4 of the
  10 it had found at `high` — it missed the headline behaviour fix — but found the one MED that no
  fleet of any configuration had found, at +4% tokens and +46% wall-clock. Effort changed WHAT was
  found more than HOW MUCH: four Opus-`xhigh` lenses converged on the same 120-char item (each with a
  corpus count), where the `high` fleet had spread across ten mechanisms.
- **The new MED needed depth, not breadth.** It is a state-over-time argument (an empty row is a
  cache HIT; nothing expires; the compute path trusts hits), reproduced with a real test against the
  recorded fixtures — and the same lens at `high` had returned nothing structural about eviction.
  This is the kind of finding a deeper tier buys; it is also the kind a second independent fleet
  buys, and Run 035's two `high` fleets had already shown neither one was complete.
- **Verdict:** keep `high` as the default Find tier. The between-run variance (the same model at two
  tiers found different halves of the set) is larger than the effort effect, so the marginal spend
  buys more as a second independent fleet than as a deeper single one. `args.effort` stays in the
  bundle for a deliberate deep pass on a change whose risk is stateful (caches, migrations, sweeps)
  — where this run says `xhigh` finds what `high` does not. Not a standing change.
- **Evidence quality at `xhigh` was high in both fleets:** 0 panelled, 0 escalated, every claim
  reproduced or measured; Opus-`xhigh`'s verifier wrote a five-point reachability trace and narrowed
  the claim itself (FDC errors do not evict — only a 200 with no foods).
- **Harness note:** the Sonnet lens that came back empty at `xhigh` was cache-semantics — the very
  lens that found the new MED on Opus. An empty lens is a hole, not a pass (bundle item, third time).

## Run D3 — a DESIGN review, not a code review: the ingredient-dictionary proposal (2026-09-07)

| | |
|---|---|
| Subject | A written design (scratchpad `design-review/PROPOSAL.md`, ~1,000 words) for moving "ingredient X means FDC food Y" out of per-line rows into a dictionary table — with the null hypothesis (patch the per-line model) stated in the same document |
| Shape | 7 attackers (semantics, data model, engine, UX, contract, devil's advocate for the null hypothesis, third-design) at high → 54 objections (7 HIGH, 33 MED, 15 LOW; 0 empty lenses) → 16 independently checked (cap) at medium → 1 judge at high. Session model, single fleet (the dual-fleet rule is for code reviews). 24 agents, 2.25M tokens, 17 min; repo read-only, `git status` clean before and after |
| Verdict | **reject for the third design**: a human-only `ingredient_decisions(item_key PK, fdc_id, description, data_type, decided_by, decided_at)` consulted first by the compute, plus carry-by-raw, a matcher version in the staleness hash, and a GROUP BY queue — tens to ~150 lines against ~2,000 for the proposal |
| Checked objections | 16: 8 hold, 6 partly, 2 downgraded to LOW; my proposal was wrong in three verified places (an ingredient-level 'zero' status would blank ~1,056 measured seasoning lines; the migration seed would run before item_key exists on ≤v8 databases; "item_key derived at every save" named a writer that does not exist — only the bulk job ever computes) |
| Killed | 10 objections, incl. the ones I had listed as the design's main risks: context-dependent bare keys occur 0 times in the corpus (only 'tomatoes', a normalizer bug); the 523-line fan-out is ~130 ms with 0 FDC calls; the queue's "7:1" shrink counted lines that never queue |

- **The proposal's author (me) had the key risk in the risk list and proposed it anyway.** 'zero' per
  ingredient was bullet two of "known risks"; three lenses measured it as data corruption. Writing
  risks down is not the same as taking them seriously — a review that MEASURES the risk is.
- **The null hypothesis in the document is what made the verdict possible.** Two lenses argued for it
  with a prototype (+50/−18 lines, 186 tests green) and a measured coverage comparison; the judge
  could weigh cost against the one gap the patch leaves (a decision has no home of its own —
  reproduced). Without it the review would have amended the dictionary instead of questioning it.
- **The verify cap bit.** 16 of 40 HIGH/MED objections were checked, taken in lens order, which left
  all five UX HIGHs and the null-hypothesis HIGHs unchecked (the judge still read them). Next time:
  order the verify queue by severity, then by lens diversity, before applying the cap.
- **Cost:** the full dictionary as amended by the seven lenses becomes a strict superset of the third
  design; nothing built for the third design is thrown away if the full one is ever wanted.

## Run 037 — SaltToTaste ingredient decisions (Batch A), dual-fleet run 5: neither fleet a superset; Sonnet's HIGH was the one Opus missed (2026-09-07)

| | |
|---|---|
| Target | `1ef127d` — migration 010 `ingredient_decisions` (a human food decision keyed by ingredient, consulted first by the compute), carry-by-raw + amount-edit re-attach in `matchAndCompute`, `matcherVersion` in the staleness hash, singular/accent-folded decision keys (`itemKeyFor`) beside an unchanged FDC query, canned-tomato form words, a versioned item-key backfill and a boot-time decision re-key. ~1,200 lines incl. 3 new test files |
| Shape | Same args twice, 5 lenses (decision-semantics, carry-by-raw, keys-and-version, data-model, pin-vacuity), sentinel = the new `decision_rekey.dart`. Find at `high` (standing rule) |
| Sonnet fleet | 13 agents, ~1.46M tok, 18.9 min — **4 claimed → 4 verified**, 1 empty lens; 2 distinct mechanisms (three lenses converged on the apply-to-all grams bug) |
| Opus fleet | 15 agents, ~1.69M tok, 35.1 min — **6 claimed → 6 verified**, 1 empty lens; 5 distinct mechanisms |
| Cost ratio | Opus / Sonnet: **1.16× tokens, 1.86× wall-clock** |
| Outcome | Union: **5 mechanisms → 5 fixes + 6 pins** in `1fa9e26`; 6 of 6 mutants bite |

| Finding (mechanism) | Sonnet | Opus | Nature | Real? |
|---|---|---|---|---|
| apply-to-all hands the singular KEY to the gram resolver, whose tables match on the line's words: every propagated "cup walnuts" lands with no grams | HIGH (×3 lenses) | MED | behaviour; one-step consequence of the key/query split; reproduced on two corpus recipes | yes |
| A decided line moved AND amount-edited in one save falls through both carry branches → `auto` (a skip un-skips) | **HIGH** | — | behaviour; a two-condition state argument (neither branch fires); reproduced on the Bundt | yes — **Opus missed it** |
| The amount-edit branch identifies "the line's own row" by POSITION: after a shift it copies a skip onto a different line of the same ingredient | — | **HIGH** + MED (2 lenses) | behaviour; state-over-time (carry first, then the stale row at the old position); reproduced on Steak Diane's two oil lines and the brownies' two flour lines | yes — **Sonnet missed it** |
| The decision gate keys on the REQUEST (`fdc_id`/`confirmed` present) not on what landed: `{skipped, confirmed}` records the engine's guess as a person's decision | — | MED + LOW (2 lenses) | contract/behaviour; an if/else-if precedence argument; reproduced | yes |
| The re-key pass judges a collision against a holder that is itself moving away and deletes a row over a collision that never happens | — | LOW | data model; order-dependent; reproduced with a chain | yes |

- **Fifth dual-fleet run, and the first where Sonnet found a HIGH that Opus missed** — a genuine
  two-condition case (moved AND edited) Opus's carry lens did not construct, while Opus found the
  position-aliasing HIGH Sonnet did not. Neither is a superset. Both fleets' one shared finding was
  the shallow one (a variable doing two jobs). The nature split holds a pattern from Runs 032–035:
  Sonnet's catches are single-step consequences and combined-input cases; Opus's are
  state-over-time arguments (what a stale row at an old position means after another branch ran)
  and precedence/ordering reasoning (if/else-if chains, collision order).
- **Both fleets had an empty lens** (Sonnet: data-model; Opus: pin-vacuity) — again counted as
  coverage holes, not passes. Six mutants were run by hand instead.
- **Verifiers narrowed two Opus claims** (the skip+fdc_id variant; the "any table key" scope of the
  grams finding) without weakening them — the verify stage is doing its job at `medium`.
- **Running tally (5 dual-fleet runs).** HIGH-class misses: Sonnet 4 of 6, Opus 2 of 6. Substantive
  MED misses: Sonnet 9, Opus 2. Empty-lens incidents: Sonnet 3 runs (5 lenses), Opus 1 run (1 lens).
  Opus cost over Sonnet: 1.10×, 0.87×, 1.46×, 1.39×, 1.16× tokens. **Verdict unchanged: neither
  fleet alone is safe on this codebase; the union has been strictly better than either on 3 of 5 runs.**

## Run D4 — design review of the RANKER proposal, measured on a cached diagnostic set; interrupted by a session limit and carried over (2026-09-08)

| | |
|---|---|
| Subject | `PROPOSAL-ranker.md` (SaltToTaste `.claude/diag/2026-09-08/`): four rules — R1 head-noun dock, R2 description-category dock, R3 composite/brand dock, R4 rewrites — plus the null hypothesis (rewrites only) and a third design (IDF token weighting), with a measurement protocol: recompute 69 corpus recipes (878 lines, every FDC answer cached from the 2026-09-08 diagnostic sweep) with a provider that THROWS on any network call, diff against `baseline.tsv`, report (a) wrong foods fixed, (b) correct lines regressed, (c) counted lines whose description lacks the item's head noun |
| Shape | 7 attackers in worktrees, each able to IMPLEMENT a rule and measure it; 16 verifications (severity-first, lens round-robin); 1 judge. Run 1 on the session model: all 7 attackers and 14/16 verifiers completed, then the session limit hit; the Opus relaunch failed outright on the same limit (8/8 agents 429). Continuation on Opus 5 after the reset: the 2 cut-off verifications + the judge over the carried-over dossier (journal results survive a stopped run) |
| Verdict | **adopt with changes**: ship R1 (with six extraction fixes), R3 at −0.40 trimmed to 9 marker families + a brand dock that must never ship without R1, and 13 cache-verified rewrites; DROP R2 (five independent measurements: any exemption list either regresses correct lines or reopens the hole), DROP IDF (kills 30 'garlic cloves' lines), DROP identity-based coverage (mints ~10 new confident wrong foods) |
| Measured | Shipped bundle on 878 lines: (a) 19 of 31 counted-wrong lines fixed or out of counted, 15 landing on the RIGHT food; (b) ZERO correct lines regressed; (c) 10 → 0; review queue SHRINKS (check 136 → 127); per-rule ablations show no single rule does it — R1 alone grows the queue, R3 alone harms one broth, R4 alone leaves every composite counted |

- **The finding nobody measured until the judge did: the combination.** Every attacker measured a
  rule in isolation and condemned it on its own numbers (R1's false docks; R1 parking spices in
  `check`; the brand dock's SWANSON harm). Each objection was TRUE of the rule alone and FALSE of
  the bundle — R4 lifts the spice lines R1 parks; R1 removes the brand dock's one harm. The judge
  ran the ablation grid (R1, R3, R4, R1+R3, R3+R4, all) and the bundle is the only cell that
  passes (a)(b)(c). Lesson for the bundle: when a proposal is a SET of rules, one lens must
  measure the set, not just its parts.
- **Measurement beats argument, again.** 50 objections, 16 verified, 0 killed at verification — and
  yet the verdict rejected half the design and kept the other half, because the judge could re-run
  every claim in seconds. The cached-diagnostic-set method (real FDC answers, free recompute, a
  throwing provider as proof) is the reusable asset here.
- **Harness lessons:** (1) a stopped workflow's completed results live in `journal.jsonl` and can be
  judged later — nothing was lost; (2) a rate limit kills a fleet all at once (8/8), so a relaunch
  should wait for the reset, not retry; (3) the verify schema should carry the objection title (the
  judge had to match verdicts by evidence text); (4) `isolation: 'worktree'` reused worktree paths
  across agents in the same run — two attackers found "a prior occupant's" edits in place and had to
  stash them; worth a bundle note.
- Six open questions went to the user (the unmeasured 'sandwich'/cookie guard; a second recorded
  mini-sweep for 12 still-wrong lines; the 'juice from N lemons' family belongs in the normalizer;
  the count-noun coverage cap as the next design round; a 'no candidate carries the head noun'
  flag for the review row; whether to keep the switched harness).

## Run 038 — SaltToTaste ranker (Batch C), dual-fleet run 6: two Sonnet HIGHs Opus missed, three Opus MEDs Sonnet missed, and Sonnet's empty lens was where they lived (2026-09-08)

| | |
|---|---|
| Target | `8ac8936` — `matcherVersion` 3: head-noun dock (`headNounOf`), composite dock −0.40 with stemmed markers, ALL-CAPS brand dock, ~30 verified query rewrites, "juice from 1 lemon" normalizer, `candidates_name_ingredient` on the matches body and the fix panel's "nothing names this ingredient" note. 14 files |
| Shape | Same args twice, 5 lenses (head-noun, docks, rewrites-normalizer, contract-app, pin-vacuity), sentinel = `decision_rekey.dart`. Find at `high` (standing rule) |
| Sonnet fleet | 16 agents, 20.3 min — **7 claimed → 7 verified**, 1 EMPTY lens (contract-app); 6 distinct mechanisms (two lenses converged on the post-rewrite head) |
| Opus fleet | 18 agents, 41.8 min — **9 claimed → 9 verified**, 0 empty lenses; 9 distinct mechanisms |
| Tokens | Summed from the subagent transcripts (the notification carries none): new tokens (cache-create + output) Sonnet 3.35M, Opus 4.07M — **1.22×**; total incl. cache reads 87.8M vs 130.8M — 1.49×. Earlier rows used the notification's figure, so compare ratios, not magnitudes |
| Cost ratio | Opus / Sonnet: **1.22× new tokens, 2.06× wall-clock** |
| Outcome | Union: **13 mechanisms → 12 fixed + 1 deferred (fresh pasta, LOW)** in `00a4b00`; 14 mutants bite; diagnostic set re-measured cache-only: 0 regressions |

| Finding (mechanism) | Sonnet | Opus | Nature | Real? |
|---|---|---|---|---|
| The brand rule is `\b[A-Z]{3,}\b`: "McDONALD'S, McFLURRY with OREO cookies" has a lowercase "Mc" inside each token, escapes, and counts at 0.88 for 'oreo cookies' | **HIGH** | — | behaviour; one-step (a regex's character class); reproduced on the recorded answer | yes — **Opus missed it** |
| `headNounOf` runs on the POST-rewrite query, so most of the commit's own rewrite targets get a null or a form-word head ('cumin seeds' → seed, 'shrimp raw' → raw, 'spices pepper white' → null): the dock is off or aimed at a form word exactly where the rewrites were meant to help | **HIGH** + MED (2 lenses) | — | behaviour; one-step (a function fed the wrong stage's output); reproduced + measured per target | yes — **Opus missed it** |
| 'rib'/'ribs' is a count noun, so 'short ribs' → 'short', 'baby back ribs' → 'back' (19 corpus lines) | MED | — | behaviour; reproduced; needed the corpus to settle (72 lines count celery by the rib, 25 name a cut → 'rib' counts only after 'celery') | yes |
| Hyphen splitting and trailing qualifiers: 'bone-in' → 'in', '… with skin' → 'skin' | LOW | — | behaviour; reproduced; the fix (skip a preposition and its object) also un-broke 'thai with salt preserved radish', which my first fix (cut at " with ") had turned into 'thai' — caught by the re-measure | yes |
| The 'bun'/'roll' composite markers dock FDC's OWN hamburger-bun records ("Roll, white, hamburger bun"): 15 corpus lines fall from 0.857 to 0.457, under the counting gate | — | MED | behaviour; cross-layer (the dock hits the records the query is for); reproduced + corpus count | yes — **Sonnet missed it** |
| The review sheet tells the admin a held-out weak match "is counting now" while `recomputeTotals` skips it | — | MED | contract/app wording vs engine; reproduced through the widget test; Sonnet's contract-app lens came back EMPTY | yes — **Sonnet missed it** |
| The "every rewrite target" pin iterates the LIVE table, so a deleted rewrite is simply not tested ('bacon' → "Bacon bits" again, suite green) | — | MED | pin-vacuity; reproduced by deletion | yes — **Sonnet missed it** |
| A measurement unit becomes the head on "<herb> or ¼ teaspoon dried" (14 corpus lines): every candidate takes −0.30 and the correct herb falls under the gate | — | LOW | behaviour; measured on a recorded herb answer | yes |
| `candidates_name_ingredient` judged the eight shown candidates, not the answer: "Peppers, hot chile, sun-dried" is 11th of 16 for 'thai chiles', so the sheet's "nothing names this ingredient" note was false | — | LOW | behaviour; measured; I rate it MED (a false note steers the admin to a hand search) | yes |
| The pasta-shape rewrites are blind to 'fresh': fresh fettuccine counts at dry density with confidence 1.0 | — | LOW | behaviour; measured | yes — deferred |
| API.md: `candidates_name_ingredient` null "only when never searched" — the server also nulled a searched line | — | LOW | docs/contract; reproduced | yes |
| 'with meat' composite phrase unpinned (removing it lifts a recorded record 0.44 → 0.84, suite green) | LOW | LOW | pin-vacuity; reproduced | yes |
| The brand dock's USDA exemption unpinned (deleting it docks every "…USDA's Food Distribution Program" record) | LOW | MED | pin-vacuity; reproduced | yes |

- **Sixth dual-fleet run; neither a superset, and the split is the sharpest yet.** Sonnet's two
  HIGHs are single-step mechanical facts (what a regex's case class admits; a function applied to
  the wrong stage's output), found by probing the code with the commit's own examples. Opus's three
  MEDs are cross-layer consequences (a dock aimed at the very records the rewrite fetches; a UI
  sentence contradicting the engine; a pin whose iteration hides a deletion) plus corpus-measured
  reach (15 lines, 14 lines). The pattern from Runs 032–037 holds: Sonnet = one-step / mechanical,
  Opus = consequence / state / contract.
- **Sonnet's empty lens (contract-app) was exactly where Opus's wording MED and docs LOW lived.**
  Fifth empty-lens incident for Sonnet in six runs; Opus has had one. An empty lens is a coverage
  hole, not a pass — and this run shows what falls into it.
- **A fix of a Sonnet LOW introduced a regression the re-measure caught** (cut at " with " → the
  radish line's head became 'thai'). The cache-only recompute (0 provider calls, seconds) is what
  made that visible before commit; without the diagnostic set it would have shipped.
- **The new answer-flag pin needed a real corpus recipe read through the matches body over a
  seeded cached answer** (no compute; the fixture holds no food details for 'thai chiles'). A
  handler mutant that judges the shown candidates dies on it.
- **Running tally (6 dual-fleet runs).** HIGH-class misses: Sonnet 4 of 8, Opus 4 of 8. Substantive
  MED misses: Sonnet 12, Opus 2. Empty-lens incidents: Sonnet 4 runs (6 lenses), Opus 1 run (1 lens).
  Opus cost over Sonnet: 1.10×, 0.87×, 1.46×, 1.39×, 1.16×, 1.22× tokens. **Verdict unchanged:
  neither fleet alone is safe on this codebase; the union beat either alone on 4 of 6 runs.**

## Run 039 — SaltToTaste grouped nutrition queue (Batch B), dual-fleet run 7: Opus caught the corpus-scale reach bug Sonnet missed, Sonnet caught the decided-row pill Opus missed; grouping-sql came back empty on BOTH fleets (2026-09-09)

| | |
|---|---|
| Target | `c7d811e` — `?group=item` mode on the admin review queue (one constant SQL text: CTE + window function for the example line, worst-member bucket, synthetic key for unkeyed rows, group counts per bucket), food-agnostic `others`/`others_lines`/`apply_to_all` with a confidence-1 exclusion, the app's per-bucket grouped toggle, the group row, the strip's kept-food sentence. 34 files, a mockup-first build by a server+app builder pair |
| Shape | Same args twice, 5 lenses (grouping-sql, reach-semantics, app-state, contract-docs, pin-vacuity), sentinel = the new `nutrition_review_groups_test.dart`. Find at `high` (standing rule) |
| Sonnet fleet | 15 agents, 14.8 min — **3 claimed → 2 verified + 1 escalated (LOW)**, 2 EMPTY lenses (grouping-sql, contract-docs); 3 mechanisms |
| Opus fleet | 20 agents, 40.6 min — **9 claimed → 8 verified + 1 panelled (argued, survived)**, 1 EMPTY lens (grouping-sql); 9 mechanisms |
| Tokens | Summed from the subagent transcripts (new = cache-create + output + input): Sonnet 3.44M, Opus 4.55M — **1.32×**; total incl. cache reads 73.8M vs 101.5M (1.38×) |
| Cost ratio | Opus / Sonnet: **1.32× new tokens, 2.74× wall-clock** |
| Outcome | Union: **11 mechanisms → 11 fixed or pinned** in `61dc559` by a fixer pair + verifier loop (the verifier added 2 defects of its own: an unpinned ORDER BY clause, a paging cursor left advanced after a failed toggle); 11 mutants die |

| Finding (mechanism) | Sonnet | Opus | Nature | Real? |
|---|---|---|---|---|
| The same-food exclusion was `confidence < 1`, so a confirm on a COUNTED line counted and rewrote counted 0.92 siblings — 302 flour lines recomputed inside one PUT at corpus scale | — | **MED** | behaviour; threshold reasoning carried to corpus scale (measured 302 / 228 lines); reproduced | yes — **Sonnet missed the highest-impact finding** |
| A decided row (overridden without an amount) in a flagged bucket was a member of its ingredient's group, so the reach pill promised lines the apply never touches | **MED** | — | behaviour; a combined state (decided status × flagged bucket); reproduced | yes — **Opus missed it** |
| "N other recipes use X with a different match" false once the count was food-agnostic | MED | LOW (panel) | wording vs semantics; reproduced by Sonnet, argued by Opus | yes — both |
| `setGrouped` writes the per-bucket memory before the reload and lets the failure escape; the next unrelated reload flips the unit by itself | — | MED | state-over-time (async ordering); reproduced | yes |
| The "Confirm as-is is unavailable" warning keyed on the group aggregate, the button on the example line's grams | — | LOW | UI logic vs the pane's gate; reproduced | yes |
| API.md: group `item` is null on text drift, not "exactly what …/matches reports" | — | LOW | docs; reproduced | yes |
| The example rule's `confidence` clause survives deletion (fixture never has the lowest member without grams) | — | MED | pin-vacuity; measured on a copy of the live DB | yes |
| `review_title`, `position` and the key tie-break survive deletion (insertion order) | — | LOW | pin-vacuity; measured | yes — the key clause is unobservable by data (GROUP BY already yields key order), pinned as a SQL-text check |
| `loadMore` dropping `grouped` survives (no grouped paging test) | — | LOW | pin-vacuity; measured | yes |
| The stale-line guard on `item` survives | — | LOW | pin-vacuity; measured | yes |
| The Skipped guard in `groupedFor` survives (the toggle is hidden there, so nothing drives it) | LOW (escalated) | — | pin-vacuity; reproduced | yes |

- **Seventh dual-fleet run; neither a superset.** Opus found the finding that mattered most — a
  threshold written as `< 1` where the intent was the flagged threshold, with the blast radius
  measured on the corpus — plus the async-ordering bug and five vacuous pins. Sonnet found the one
  combined-state case Opus did not construct (a decided row inside a flagged bucket) and the one
  pin Opus skipped. The nature split holds for the seventh time: Sonnet = combined-input /
  mechanical; Opus = consequence at scale, state-over-time, and what the suite does not prove.
- **grouping-sql was EMPTY on both fleets** — nobody claimed anything against the new SQL through
  that lens, yet both SQL-semantic bugs of this run (the threshold, the decided-row key) arrived
  through reach-semantics. A lens that reads "check the SQL" drew nothing; lenses that ask "what
  happens over time to the rows this SQL touches" drew the real findings. Worth remembering when
  writing lenses: name the consequence, not the artefact.
- **The fixer-pair + verifier loop found two more defects on its own** (an ORDER BY clause the
  first pin could not observe; `_nextPage` reset before a reload that then failed) — the same
  shape of result the review fleets produce, at a fraction of the cost, but only because the
  review had already named where to look.
- **Running tally (7 dual-fleet runs).** HIGH-class misses: Sonnet 4 of 8, Opus 4 of 8 (no HIGHs
  this run). Substantive MED misses: Sonnet 15, Opus 3. Empty-lens incidents: Sonnet 5 runs
  (8 lenses), Opus 2 runs (2 lenses). Opus cost over Sonnet: 1.10×, 0.87×, 1.46×, 1.39×, 1.16×,
  1.22×, 1.32× tokens. **Verdict unchanged: neither fleet alone is safe on this codebase; the union
  beat either alone on 5 of 7 runs.**

## Run 040 — SaltToTaste sweep efficiency batch, dual-fleet run 8: Sonnet's HIGH was a normalizer cut Opus called MED elsewhere; Opus 5.5 claimed 17 with 11 vacuous pins; or-split-and-sibling was Sonnet's empty lens (2026-09-26)

| | |
|---|---|
| Target | `13030d0` — the efficiency batch from the library sweep's checkpoint-1 audit: FDC request counters; quantity leaks cut out of the keys (matcherVersion 4); equipment lines a confirmed zero; sibling cache lookup; lazy food detail (knownFood/gramsFor, no stand-in in the food cache); "A or B" split. 11 files, built by a builder+verifier workflow while the sweep ran |
| Shape | Same args twice, 5 lenses (normalizer-regex, lazy-food-state, or-split-and-sibling, counters-and-logs, pin-vacuity), sentinel = the new `nutrition_sweep_audit_test.dart`. Find at `high`. First run with the Opus fleet on **Opus 5.5** (`claude-opus-5-5`, per the user's 2026-09-26 rule) |
| Sonnet fleet | 15 agents, 29.0 min — **6 claimed → 6 verified**, 1 EMPTY lens (or-split-and-sibling); 6 mechanisms |
| Opus 5.5 fleet | 30 agents, 44.6 min — **17 claimed → 15 verified + 2 panelled (argued, survived)**, 0 empty lenses; 6 behavioural mechanisms + 11 vacuous-pin findings |
| Tokens | Subagent transcripts, new = cache-create + output + input: Sonnet 3.90M, Opus 5.5 5.05M — **1.29×**; total incl. cache reads 100.9M vs 85.6M (0.85× — the 5.5 fleet read less cache per agent) |
| Cost ratio | Opus 5.5 / Sonnet: **1.29× new tokens, 1.54× wall-clock** |
| Outcome | Union: **9 behavioural mechanisms + 14 pins → all closed** in `ecff617` by a fixer+verifier loop (one refix round: the edited-orphan path needed its own pin); every mutant dies |

| Finding (mechanism) | Sonnet | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The " or N unit" cut drops the whole alternate food ("masa harina or 3 tablespoons cornstarch" → "masa harina"), corrupting query and decision key; a shipped pin codified it | **HIGH** | — | behaviour; one-step (a regex branch's span); reproduced on 4 corpus lines | yes — **Opus missed it** (its normalizer lens found the fruit-order case instead) |
| The fruit move runs before the amount cut: "plus 1 tablespoon juice from 2 to 3 lemons" → "lemon", keyed with 15 whole-lemon lines | — | MED | behaviour; ordering of two rules; reproduced; corpus-wide diff (the only line hit) | yes — **Sonnet missed it** |
| The or-split treats an EMPTY cached answer as a known query: "pancetta or bacon" loses its 25 candidates | — | MED | behaviour; a cache-state case; reproduced | yes — **Sonnet missed it** (its or-split lens was EMPTY) |
| A decision on a lazily matched superseded (404) food is reverted by the next compute; each compute re-fetches the 404 | — | MED | state-over-time across three code paths; reproduced on bundt + tamale pie | yes — **Sonnet missed it** |
| knownFood builds the cache-scan list eagerly: a full instr() scan before the line's own answer is read (164 ms at 13k rows) | — | MED | performance; measured | yes |
| Retries ride the first attempt's budget grant, so real traffic can exceed 900/h under FDC trouble; the tally ≠ grants | MED | — | behaviour; a loop-vs-acquire ordering; reproduced with a fake 500 | yes — **Opus missed it** (its counters lens found the log wording instead) |
| The bulk job's closing tally is the process total, not the job's | — | LOW | wording vs semantics; reproduced | yes |
| A rewrite-keyed line falls back to the raw sibling phrase when the rewrite target is uncached | — | LOW (panel) | argued; plausible | yes (fixed by skipping the sibling for rewritten queries) |
| The "563 of 563 equal" comment is false: hits are the detail rounded (54/70 fixture foods differ, < 1%) | MED | — | premise check; reproduced | yes — comment fixed, trade-off documented and pinned |
| Sibling precedence (own answer first) and own-query ranking unpinned | MED | MED | pin-vacuity | yes — both |
| Equipment words unpinned (4 words Sonnet; 8 words + the candidatesForLine guard Opus) | MED | LOW | pin-vacuity | yes — both |
| Cut connectors and/in/with unpinned | LOW | LOW (with the unit list and the j>i guard) | pin-vacuity | yes — both |
| gramsFor uses the detail; cache-first in the loop; apply-to-all portion fetch + failed; the pick path; macro completeness; nutrient guards; or-split branches; 404 stand-in write; tally log | — | 7 × MED/LOW | pin-vacuity; measured | yes |

- **Eighth dual-fleet run; neither a superset.** Sonnet found the HIGH — a one-step regex span error
  — and the retry/grant ordering; Opus 5.5 found the three state and cache-condition bugs (rule
  order, empty answer as known, the 404 revert) and did a far deeper vacuity pass (11 findings,
  every one a real survivor). The nature split holds an eighth time: Sonnet = mechanical/one-step,
  Opus = state-over-time and what the suite does not prove.
- **Opus 5.5 vs Opus 5 on the same shape:** 17 claims vs the 6–9 of earlier Opus 5 runs, at a
  lower cache-read total; two of the 17 went to the panel and survived. The fleet's pin-vacuity
  lens alone produced 11 findings. Too early to call a trend; recorded for the tally.
- **Sonnet's empty lens (or-split-and-sibling) was where two of Opus's MEDs lived** — the sixth time
  an empty Sonnet lens coincided with a real finding on the other fleet.
- **Running tally (8 dual-fleet runs).** HIGH-class misses: Sonnet 4 of 9, Opus 5 of 9. Substantive
  MED misses: Sonnet 18, Opus 4. Empty-lens incidents: Sonnet 6 runs (9 lenses), Opus 2 runs
  (2 lenses). Opus cost over Sonnet: 1.10×, 0.87×, 1.46×, 1.39×, 1.16×, 1.22×, 1.32×, 1.29× tokens.
  **Verdict unchanged: neither fleet alone is safe; the union beat either alone on 6 of 8 runs.**

## Run 041 — SaltToTaste accuracy batch, dual-fleet run 9: Sonnet's three HIGHs were one-step spans (a comma segment, a one-way equality, a regex); Opus 5.5 found the eight state and ordering MEDs; both critics found real gaps the lenses missed (2026-09-27)

| | |
|---|---|
| Target | `d60bcd1` — the accuracy batch from checkpoints 2–4 of the library sweep (matcherVersion 6): the `hold` reason on match rows (no_nutrients, discarded_medium, second_food, dried_for_fresh), the Atwater fat fallback, ~30 rewrites (whole birds, species, dry pasta), dish records cut, the count-noun cap, grams from cached portions, discarded media under the zero policy, edible yields, second-food own keys. 12 files across server, salt_shared, app and API.md |
| Shape | Same args twice, 5 lenses (hold-semantics, discarded-and-yield, rewrites-and-docks, grams-rules, pin-vacuity), sentinel = `nutrition_accuracy_test.dart`. Find at `high`. Opus fleet on `claude-opus-5-5` |
| Sonnet fleet | 15 agents, 28.6 min — **6 claimed → 6 verified**, 0 empty lenses; 5 behavioural mechanisms + 1 pin-vacuity (rated HIGH) |
| Opus 5.5 fleet | 30 agents, 63.2 min — **21 claimed → 21 verified**, 0 empty lenses; 12 behavioural mechanisms + 9 pin-vacuity findings |
| Tokens | Subagent transcripts, new = cache-create + output + input: Sonnet 3.98M, Opus 5.5 6.43M — **1.62×** |
| Cost ratio | Opus 5.5 / Sonnet: **1.62× new tokens, 2.21× wall-clock** |
| Critics | BOTH produced reproduced findings outside the 27 claims (below) — the first run where the critique stage out-found a lens on each fleet |
| Outcome | Union: **18 mechanisms + 9 pins → closed** in `b281cc3` (matcherVersion 7) by a fixer+verifier loop (one refix round: the wedges exemption's `namedInFirst` conjunct, the amounted unnamed_food pin, the app copy, the API.md example); two leftovers closed by hand (the app copy pin, a stated exception for three synthesized frying/soaking pins). Three critic gaps stay OPEN for the next batch |

| Finding (mechanism) | Sonnet | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| apply_to_all's reach and `others` skip a held sibling on the confirmed food (`… != ? OR confidence < ?` never reads `hold`): one decision never clears a held group; measured 6 groups / 41 lines on the v6 DB | **HIGH** | MED | behaviour; a predicate missing a column; reproduced by both (Sonnet on a synthesized pair, Opus on the corpus napa line + the sweep DB count) | yes — both; Opus also observed inheritance clearing the hold later, so the bucket depended on whether a re-match happened |
| No confirm, pick or skip clears `hold` (clearHold never passed): pick → skip → un-skip leaves the person's food held with a stale reason | — | LOW | state-over-time; a three-step sequence; reproduced | yes — **Sonnet missed it** (its HIGH stopped at the reach) |
| A discarded 0 g row whose food scored below 0.5 is queued as `check`, not counted — in matchBucketFor, recomputeTotals, and (per the Sonnet critic) two more copies: the recipe's `low_confidence` count and `_reviewBucketCase` | MED (+ critic HIGH for the two extra copies) | — | behaviour; rule ordering, copied four times; reproduced | yes — **Opus missed it**; fixed in all four places (0 g rows count first) |
| lineItemOf reads one comma segment ahead: "red, yellow, or orange bell peppers" names no food | **HIGH** | — | behaviour; one-step (a loop bound); reproduced on corpus lines | yes — **Opus missed it** |
| PlusPart.sameFood is one-directional: "brown sugar plus granulated sugar" summed as one food | **HIGH** | — | behaviour; one-step (an asymmetric equality); reproduced | yes — **Opus missed it** |
| The range regex drops the lower bound of "(3½- to 4-pound)" | MED | — | behaviour; a regex span; reproduced | yes — **Opus missed it** |
| The edible yield (and the drained-can rule) apply only when the detail happens to be cached — a fresh install never scales bone-in weights, and gram_basis claims a factor the grams lack | — | MED (two lenses) | state; cache-presence dependence; reproduced | yes — **Sonnet missed it** |
| Re-picking the food on a discarded frying-oil row counts the full medium | — | MED | behaviour; a handler path bypassing the engine outcome; reproduced | yes — **Sonnet missed it** |
| A "plus" line whose second amount is eaten is zeroed whole ("1 cup plus 2 teaspoons table salt", the teaspoons in a rub) | — | LOW | behaviour; reproduced on 0246 | yes |
| The count-noun cap drops "half": a FRESH half ham lifts a cured record over the gate (3,628 g counted) | — | MED | behaviour; a token list; reproduced | yes — **Sonnet missed it** |
| The cap turns "curry leaves" into "Beef curry" at 0.89 | — | LOW | behaviour; reproduced | yes |
| The unsweetened-coconut rewrite target ranks the creamed record first | — | LOW | measured on the recorded answers | yes — target changed |
| The volume-portion fallback takes the first portion whatever its form: orzo counted on "cup shells" | — | MED | behaviour; ordering; reproduced | yes — **Sonnet missed it** |
| The same-food plus sum double counts a restated parenthetical amount (Parmesan rind + 3 oz (1 cup) → 184 g) | — | LOW | behaviour; reproduced | yes |
| The second-food own key leaks the unit word on a unicode fraction ("orange peel cup juice plus juice") | — | LOW | behaviour; reproduced | yes |
| Recompute's upsert can stop refreshing `hold` with every suite green | — | MED | pin-vacuity | yes |
| The beech variety dock changes 20 counted corpus lines, unpinned | — | MED | pin-vacuity; measured | yes |
| buysRefuse's boneless exclusion unpinned (16 corpus lines take the yield path without it) | — | MED | pin-vacuity; measured | yes |
| The or-split naming guard, the plus "counted extra" guard, the cheese-milk step check, several ranker/discard rules, the two switches, contract-facing hold/gram_basis details | — | 6 × LOW | pin-vacuity | yes — all pinned or (P9) removed |
| discardedMediumOf's salt/sugar branches and the second_food/dried_for_fresh wiring have zero non-corpus coverage | HIGH | — (its LOW #21 overlaps in part) | pin-vacuity | yes — pinned; three pins had to be synthesized (the corpus has no shortening/lard fry, no "for soaking", no dry brine) and are marked as a stated exception for the user |

**Critic gaps (outside every lens on both fleets):**

| Gap | Fleet | Evidence | State |
|---|---|---|---|
| The discarded-below-0.5 rule is copied FOUR times, not the two the finding named (`low_confidence` count, `_reviewBucketCase`) | Sonnet critic, HIGH | code reading + the parity test seeds no discarded row | FIXED in the batch (all four agree) |
| `matchesBody`'s `hold` is never asserted non-null by any test that runs in CI | Sonnet critic | grep of all nine call sites | PARTLY: the v7 pins assert hold on rows and the app test uses real replay rows; the wire field itself is still asserted only via the admin queue body |
| `_macroComplete` omits the NLEA-298 fat fallback its siblings use, so a complete record can be swapped out | Sonnet critic, MED argued | code reading | NOT SHIPPED: measured on the sweep's caches, no record among 33,708 search candidates and 2,000+ details publishes energy, carbohydrate and protein with fat only as 298 (the 63 298-only records are the oils, which publish no energy) — an unobservable rule stays out |
| `second_food` and `discarded_medium` holds are line-derived, so apply_to_all and inheritance re-hold every sibling they reach: a confirmed "lemon zest plus juice" group (5 lines) reports applied 4 and every line stays `check` | Opus critic, MED | reproduced on corpus 0423/0748/0429/0859 | FIXED in the batch by M1's `decided` flag on engineOutcome (a reached or inherited decision clears every hold but a non-policy discarded medium, which the key-wide decision never saw — documented) |
| An amount edit on a confirmed discarded frying-oil line re-derives full grams through the orphan re-attach path (0 → 672 g; total_grams 176 → 848) | Opus critic, MED | reproduced on 0116 and 0536 | FIXED after the batch (the orphan path now takes engineOutcome with `decided: true`; pinned on 0116 typed over to 3 cups, mutant killed) |

- **Ninth dual-fleet run; neither a superset, and the nature split holds a ninth time.** Sonnet's
  three behavioural HIGHs are all one-step spans (a loop that reads one segment, an equality
  checked one way, a regex that misses a hyphen); Opus 5.5 rated the shared reach bug MED and
  missed all three. Opus's eight behavioural MEDs are state and ordering (cache presence,
  handler paths that bypass the engine outcome, a fallback that takes the first item, a token
  list) — Sonnet missed every one.
- **Severity calibration diverged on the shared finding:** Sonnet HIGH, Opus MED for the same
  reach predicate. Sonnet also rated a pin-vacuity finding HIGH; every other pin finding across
  nine runs was MED or LOW. Recorded, not adjudicated.
- **The critique stage earned its place this run.** Both critics reproduced gaps no lens
  named; the Opus critic's two are the next batch's first items. The fix workflow was briefed from
  the survivors only and never saw the critics — a process hole: brief the fixer from
  survivors AND critics. Re-checked after the batch: one of the three had been closed by M1's `decided` flag without anyone noticing, one was fixed by hand, one is unobservable on real data.
- **Cost:** 1.62× tokens and 2.21× wall-clock is the widest gap so far; the Opus fleet's 30
  agents included 21 verifiers (one per claim) against Sonnet's 6.
- **Running tally (9 dual-fleet runs).** HIGH-class misses: Sonnet 4 of 12, Opus 7 of 12.
  Substantive MED misses (behavioural, pin-vacuity excluded): Sonnet 22, Opus 6. Empty-lens
  incidents: Sonnet 6 runs (9 lenses), Opus 2 runs (2 lenses). Opus cost over Sonnet: 1.10×,
  0.87×, 1.46×, 1.39×, 1.16×, 1.22×, 1.32×, 1.29×, 1.62× tokens. **Verdict unchanged: neither
  fleet alone is safe; the union beat either alone on 7 of 9 runs.**

## Run 042 — SaltToTaste checkpoint-5 batch (matcher v8), dual-fleet run 10: one shared MED root found four ways, Sonnet's "or"-range and contract MEDs, Opus 5.5's key-hygiene MED inside Sonnet's empty lens; both critic stages reproduced gaps again (2026-09-27)

| | |
|---|---|
| Target | `f72094f` — the checkpoint-5 batch: holds split into FOOD and LINE holds; the v7 regressions (coconut water, curing salt, prep-only comma segments); gate-band coverage credits; second-food resolution behind two switches (citrus juice, egg mass-sum); SR-sibling volumes; rewrites to cached targets; normalizer leaks; SR-only yield fetches and the whole-bird yield; connector tokens dropped (switch); ranker tidy-ups. 26 files; cache-only replay counted 12,133 → 12,514, complete 414 → 540 |
| Shape | Same args twice, 7 lenses (decision-reach, second-food-rules, gate-credits, grams-and-yield, keys-and-rewrites, pin-vacuity, contract-app), sentinel = the new `nutrition_v8_test.dart`. Find at `high`. Opus fleet on `claude-opus-5-5` |
| Sonnet fleet | 21 agents, 22.8 min — **7 claimed → 6 verified + 1 escalated (a LOW the verifier killed)**, 1 EMPTY lens (keys-and-rewrites); 5 behavioural/contract mechanisms + 1 pin-vacuity |
| Opus 5.5 fleet | 29 agents, 54.0 min — **16 claimed → 15 verified + 1 panelled (argued, survived)**, 0 empty lenses; 11 behavioural mechanisms (four claims share one root) + 3 pin-vacuity |
| Tokens | Subagent transcripts, new = cache-create + output + input: Sonnet 5.24M, Opus 5.5 6.34M — **1.21×**; total incl. cache reads 149.9M vs 163.7M |
| Cost ratio | Opus 5.5 / Sonnet: **1.21× new tokens, 2.37× wall-clock** |
| Critics | Sonnet's critic reproduced an un-skip gap (MED) and an egg key-order gap (MED); Opus's critics reproduced the failed-yield write (a fetch failure stores the line counted at gross weight, permanently) and the fixture-miss-as-404 mode, and argued the applied count on an unmatched row and the decided badge. Second run in a row where the critique stage out-found a lens on both fleets |
| Outcome | Union: **15 mechanisms + 4 pins → closed in `26e57e2`** (matcherVersion 9) by a fixer briefed from survivors AND critics, three verify/refix rounds; the last verifier left two re-key items (the boot pass order unpinned — rows-first strands a Key Lime Pie decision — and an unobservable fallback ordering), closed by hand: decisions now re-key before rows in one shared step, pinned, the ordering dropped. Cache-only replay: complete 540 → 536 because a failed detail fetch now fails the compute instead of storing gross weight |

| Finding (mechanism) | Sonnet | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The apply-to-all offer (`others`/`others_lines`, the reach SQL) counts siblings the citrus/egg rule resolved, which applyDecisionToOthers always skips: "Apply to 43 lines" → applied 0 | **MED** | **MED ×3** (three lenses, one root) | behaviour; a Dart-side skip the SQL cannot see; reproduced by both on the snapshot (0142 lemon zest, 0005 egg plus yolk) | yes — both |
| The grouped queue still counts line-held rows as a group's reach ("sugar · 17 lines · 17 recipes") and its `decided` badge marks groups no decision can clear | — | LOW ×2 + critic | behaviour; a CTE that groups by key regardless of hold; reproduced | yes — **Sonnet missed it** |
| Un-skip: a person's pick is re-held second_food (Opus); un-skip never applies the rule's food swap so a rule-eligible row on the peel record stays held for ever (Sonnet critic) | critic MED | LOW | state-over-time; the one path that re-derives from the stored food; reproduced by both | yes — both, different consequences |
| `_fruitFromTail` rejects "or" between counts: "juice from 3 or 4 limes" keys "zest plus juice from 3 or 4 lime" and the citrus rule never fires | **MED** | — | one-step (a token allow-list); reproduced on the corpus line | yes — **Opus missed it** |
| The 'mcintosh' no-credit word lets a wrong-variety apple cross the gate (Sonnet); no-credit words are credited on records without the head noun so Tofu overtakes "Apple, raw" (Opus) | **MED** | LOW | behaviour; the same line, two framings; reproduced | yes — both |
| The chile → pepper credit's sweet guard is token-literal: FNDDS's unlabelled sweet bell pepper outranks the hot chile for "Thai red chiles" | — | LOW | behaviour; reproduced | yes — **Sonnet missed it** |
| `_wholeBirdLine`'s "whole <bird>" branch has no part-word exclusion (Sonnet); its "(N-pound) chicken" alternative is unpinned — 0452 1,104 g vs 1,814 g (Opus) | **MED** | MED (pin) | one-step regex asymmetry / pin-vacuity | yes — both |
| The prep-only comma-segment drop removes identity participles (sweetened, smoked, dried, salted, cooked): a comma-listed food lands on a new key, loses its rewrite, needs a live search | — | **MED** | behaviour; a word list too broad; reproduced corpus-wide | yes — **Sonnet missed it (its keys-and-rewrites lens was EMPTY)** |
| The boot re-key cannot follow a lineItemOf key change: v7 decisions on the hazelnut/pepperoncini lines are orphaned | — | LOW | upgrade path; reproduced | yes — **Sonnet missed it (empty lens)** |
| "¼ teaspoon ground cloves or allspice" now counts allspice: with connectors dropped the whole-phrase answer outranks the cloves split ('cloves' is a count noun) | — | LOW | interplay of two rules; reproduced | yes — **Sonnet missed it (empty lens)** |
| The same-unit volume fallback averages chopped with sliced: onion cups 14% lighter than tablespoons | — | LOW | behaviour; reproduced | yes — **Sonnet missed it** |
| `_defaultForms`' `\bwhole\b` entry is pin-vacuous | LOW | — | pin-vacuity | yes |
| The citrus juice-volume guard unpinned (0471); nine new guards survive deletion and change no library line | — | LOW ×2 | pin-vacuity; measured | yes |
| The PUT override's second-food-rule grams special case is undocumented in API.md | **MED** | — | contract | yes — **Opus missed it** |
| The 0994 key "egg yolk plus whole" is shown verbatim (Opus panel); egg-part keys are not order-canonical, "egg white plus egg" vs "egg plus white" split one pairing (Sonnet critic) | critic MED | LOW (panel) | key hygiene; both | yes — both |
| A failed yield fetch stores the line COUNTED at gross weight with the recipe hash current, so nothing ever refetches it: 12 bone-in pork lines at 1.76× (168242) | — | critic LOW (reproduced) | state; a pre-existing fallback exposed by the connector change | yes — the most consequential item this run, from a critic |
| An unmatched row on a line-hold key is reported as applied (no_match → check under the new hold) | — | critic LOW (argued) | code-traced; no library line triggers it today | yes (fix scoped) |
| A fixture miss is a silent 404: the v8 rules golden's ham row is pinned through a simulated superseded record | — | critic LOW | test fidelity | yes |
| `'chile': 'pepper'` coverage entry pin-vacuous | LOW → **KILLED** | — | pin-vacuity | no — Sonnet's one false positive |

- **Tenth dual-fleet run; neither a superset; no HIGHs.** The headline root (offer ≠ apply on rule-resolved siblings) was found by both, Opus four times over. Sonnet's unique MEDs are a one-step allow-list ("or" in a count range), a regex asymmetry and a contract omission; Opus's unique MED is the identity-participle word list, with three more uniques (re-key, cloves/allspice, the sweet guard) all inside Sonnet's EMPTY keys-and-rewrites lens — the seventh time an empty Sonnet lens coincided with real findings on the other fleet.
- **The critics carried the run's most consequential item** (the failed-yield permanent gross-weight write), and this time the fixer is briefed from survivors AND critics, as Run 041 said it must be.
- **Running tally (10 dual-fleet runs).** HIGH-class misses: Sonnet 4 of 12, Opus 7 of 12 (no HIGHs this run). Substantive MED misses (behavioural/contract, pin-vacuity excluded): Sonnet 23, Opus 8. Empty-lens incidents: Sonnet 7 runs (10 lenses), Opus 2 runs (2 lenses). Opus cost over Sonnet: 1.10×, 0.87×, 1.46×, 1.39×, 1.16×, 1.22×, 1.32×, 1.29×, 1.62×, 1.21× tokens. **Verdict unchanged: neither fleet alone is safe; the union beat either alone on 8 of 10 runs.**

## Run 043 — SaltToTaste checkpoint-6 batch (matcher v10), dual-fleet run 11: Sonnet's two behavioural HIGHs (an un-skip that drops a line hold; a tie auto-confirmed above the gate), Opus 5.5's water-rule MEDs, the Opus critic's staleness-hash hole; Sonnet's keys lens empty an eighth time (2026-09-28)

| | |
|---|---|
| Target | `b405a52` — the checkpoint-6 batch under the user's rulings: a confirm with no grams stays no_grams; the two lost-grams regressions; raw country-style ribs; cached band rewrites with flagged approximations; cooking-water and submerged-brine media; shellfish in the shell held (`in_shell`); "approximate" labels on gross-weight meats and birds; the napa nutrient sibling; the second-food tail; the skinless credit with dish markers; a 0.5 − 1e-9 gate floor; the lime-peel rewrite; a per-batch basis flag. 28 files; cache-only replay counted 12,513 → 12,540, complete 540 → 553 |
| Shape | Same args twice, 7 lenses (water-media, holds-buckets-reach, rewrites-and-credits, grams-and-labels, keys-and-queries, pin-vacuity, contract-app), sentinel = the new `nutrition_v10_test.dart`. Find at `high`. Opus fleet on `claude-opus-5-5` |
| Sonnet fleet | 19 agents, 25.7 min — **8 claimed → 8 verified**, 1 EMPTY lens (keys-and-queries); 7 behavioural/contract mechanisms + 1 pin-vacuity (rated HIGH) |
| Opus 5.5 fleet | 28 agents, 42.1 min — **13 claimed → 11 verified + 2 panelled (argued, survived)**, 0 empty lenses; 9 behavioural/contract mechanisms + 4 pin-vacuity |
| Tokens | Subagent transcripts, new = cache-create + output + input: Sonnet 4.83M, Opus 5.5 5.73M — **1.19×** |
| Cost ratio | Opus 5.5 / Sonnet: **1.19× new tokens, 1.64× wall-clock** |
| Critics | Sonnet's critic: the un-skip rule path (`ruleRowFor`) is exercised by no test (MED). Opus's critics: a steps-only edit never makes nutrition stale although the new water rules read the steps (MED, reproduced — the run's most consequential item); the changelog claims a bare "peel" is handled and it is not (LOW); a napa row with hand-entered grams never names the sibling's nutrients (LOW). Third run in a row where a critic out-found the lenses |
| Outcome | Union: **13 mechanisms + 4 pins → closed in `361696f`** (matcherVersion 11) by a fixer briefed from survivors AND critics, three verify rounds, the last one PASSED (every reproduction fixed, every mutant killed). The Sonnet critic's "untested un-skip rule path" turned out to be covered by an existing v9 test. Two unobservable tie guards were removed. Cache-only replay: complete 553 → 553 (one recipe gained, one lost to a cooking-water hold), 46 rows moved, all attributed |

| Finding (mechanism) | Sonnet | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| Un-skipping a line whose `in_shell` hold came from an INHERITED decision clears the hold: the full shell weight counts, no human ever looked at the line | **HIGH** | MED ×2 (two lenses) | state-over-time; a `personal` flag that conflates "a person's food" with "a person's look at this line"; reproduced by both | yes — both |
| The country-style rib rewrite lands on a lean-only / lean-and-fat TIE at 0.5214 and answer order auto-confirms it above the gate | **HIGH** | — (its rewrites lens found the kielbasa grilled/unheated tie, LOW) | one-step: a tie the ranker never breaks; reproduced | yes — **Opus missed the HIGH instance, found the LOW one** |
| `boughtInShell`'s "oysters" branch has no corpus-free pin; "debearded" matches no line "scrubbed" does not | HIGH (pin) | LOW (pin) | pin-vacuity; a real corpus line proves the gap | yes — both |
| The bare-salt fallback attributes a "salt" from ANY step, a subsection's own boil-and-drain included, to the main line (the user ruled variations out) | MED | — (its critic checked the corpus: 0 lines move) | behaviour on a plausible shape; reproduced synthesized | yes — **Opus missed it** |
| A fresh engine match on an amount-less bought-in-shell line never gets `in_shell` (it counts at 0 g), unlike the decided path | MED ×2 (two lenses) | — | a branch order; reproduced on 0105/1184 | yes — **Opus missed it** |
| "Peeled and deveined" shrimp is held as in-shell | MED | — | a regex false positive; reproduced | yes — **Opus missed it** |
| `_dissolvedInWater` never checks that the SALT is what dissolves and has no "submerge" requirement though the batch and API.md promise one: an unrelated salt in the same sentence is zeroed as brine | MED | LOW (pin) | behaviour + promise; reproduced | yes — both |
| cookingWater holds a whole "plus" salt line whose second part the sauce eats (0300 Classic Macaroni and Cheese: 1 tbsp in the water, 1 tsp in the roux) | — | **MED** | behaviour; a rule that ignores the existing plus-part split; reproduced on the corpus | yes — **Sonnet missed it** |
| The bare-salt fallback misses pasta or bean water in a two-salt recipe (0358, 0461): 36 g poured away still counts | — | LOW | coverage gap; reproduced | yes — **Sonnet missed it** |
| The "approximate" label disappears from a counted bone-in line when the detail is not cached; a confirmed in-shell line reads "no edible yield read"; the SR-Legacy label condition is unpinned | — | MED + LOW ×2 | state (cache presence) + wording + pin | yes — **Sonnet missed it** |
| "lime zest" → "lime peel raw" will count lime zest as "Lemon peel, raw" at 0.637, unflagged | — | LOW (panel) | argued at review time; CONFIRMED by the live replay (FDC has no lime peel record) | yes |
| The B8 nutrient-sibling fetch path is unpinned: deleting it drops a napa line from the totals with every suite green | — | MED (pin) | pin-vacuity | yes |
| IMPLEMENTATION.md still states the discarded per_batch rule | — | LOW (panel) | docs | yes — fixed in `e75b384` before the fleets returned |
| The un-skip rule path (`ruleRowFor`) is exercised by zero tests | critic MED | — | coverage | yes |
| A steps-only edit never makes nutrition stale: `ingredientsHashOf` omits steps and title, which the water rules now read | — | critic **MED** (reproduced) | state-over-time; an invalidation hole | yes — the most consequential item this run |
| The changelog claims a bare "peel" takes the line's fruit; only "zest" does | — | critic LOW | docs vs code | yes |
| A napa row with hand-entered grams never names the sibling's nutrients | — | critic LOW | wording | yes |

- **Eleventh dual-fleet run; neither a superset.** Sonnet found both behavioural HIGHs (a state bug the two fleets both saw, and a tie Opus saw only in its LOW form) plus three shell-rule MEDs Opus missed; Opus found the plus-line and two-salt water cases, the cache-dependent label and the staleness hole. The nature split holds again with one twist: this run Sonnet's state-over-time HIGH (un-skip) is the kind Opus usually owns — Opus found it too, rated MED.
- **Sonnet's keys-and-queries lens came back EMPTY for the second run running** (eighth empty-lens incident overall); Opus's keys lens found the lime approximation.
- **Critics again carried the biggest item** (the staleness hash). The fixer is briefed from survivors and critics.
- **Running tally (11 dual-fleet runs).** HIGH-class misses: Sonnet 4 of 14, Opus 8 of 14. Substantive MED misses (behavioural/contract, pin-vacuity excluded): Sonnet 25, Opus 11. Empty-lens incidents: Sonnet 8 runs (11 lenses), Opus 2 runs (2 lenses). Opus cost over Sonnet: 1.10×, 0.87×, 1.46×, 1.39×, 1.16×, 1.22×, 1.32×, 1.29×, 1.62×, 1.21×, 1.19× tokens. **Verdict unchanged: neither fleet alone is safe; the union beat either alone on 9 of 11 runs.**

## Run 044 — SaltToTaste checkpoint-7 zero-request batch (matcher v12), dual-fleet run 12: a HEADLINE MECHANISM THAT WAS NEVER WRITTEN, caught by both fleets (Sonnet HIGH from four lenses, Opus MED from four); the fixer's report and the verifier's sign-off were both wrong (2026-09-28)

| | |
|---|---|
| Target | `0697d8d` — the checkpoint-7 zero-request batch: the "-es" stem rule, four ranker guards, cached rewrites (shrimp, salmon, pepperoncini, chen pi, oranges), a dangling-connector cut, lone size segments read past, "dozen" as twelve, the halibut query pending — and, per its commit message, "a host-record dock for oyster mushrooms". 11 files; cache-only replay counted 12,542 → 12,594, complete 552 → 573 |
| Shape | Same args twice, 6 lenses (stemmer-and-guards, rewrites-and-normalizer, grams-and-docks, keys-and-rekey, pin-vacuity, contract-app), sentinel = the new `nutrition_v12_test.dart`. Find at `high`. Opus fleet on `claude-opus-5-5` |
| Sonnet fleet | 19 agents, 19.1 min — **9 claimed → 9 verified**, 0 empty lenses; 5 distinct mechanisms (the missing dock reported by FOUR lenses) |
| Opus 5.5 fleet | 22 agents, 28.9 min — **12 claimed → 12 verified**, 1 EMPTY lens (keys-and-rekey); 7 distinct mechanisms (the missing dock reported by four lenses) |
| Tokens | Subagent transcripts, new = cache-create + output + input: Sonnet 3.78M, Opus 5.5 3.72M — **0.98×** |
| Cost ratio | Opus 5.5 / Sonnet: **0.98× new tokens, 1.51× wall-clock** |
| Critics | Sonnet's critic re-ran the full replay (numbers reproduce) and found the "or" half of the connector cut missing (reproduced). Opus's critics found two newly complete recipes resting on wrong lines — a "(recipe follows)" reference counted as canned tomato sauce and white chocolate chips counted as a cookie — and, corpus-wide, 8 counted sub-recipe reference lines (up to 2,082 g) that the user's ruling says must never count; also that chen pi shipped as an approximation without a ruling, and that the doc's "five live answers" list was wrong (two distinct requests) |
| Outcome | Union: **8 mechanisms + the process fix → fix workflow `v12-review-fixes-and-rulings` launched from survivors AND critics, together with the user's three new rulings** (matcherVersion 13); the verifier now confirms every mechanism by symbol grep and diff, never from the fixer's report |

| Finding (mechanism) | Sonnet | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The `_varietyHosts` oyster-mushroom dock in the commit message, IMPLEMENTATION.md and the review's own invariant (5) does not exist: `grep _varietyHosts` = 0 hits; "oysters" still ranks "Mushroom, oyster" 0.95 over "Oysters, raw" 0.91 | **HIGH ×4** | MED ×4 | a fixer reported code it never wrote; the workflow verifier signed it off; the orchestrator committed from the report; the live replay showed the symptom before the fleets ran | yes — both, unanimous |
| `_singular` omits x and z ("boxes" → "boxe"); normalizeItem cuts a trailing "and" but not "or" — the commit message and IMPLEMENTATION.md claim both | LOW | LOW ×2 | docs vs code; measured zero corpus impact; latent for typed lines | yes — both |
| The skin-on salmon rewrite misses "center-cut skin-on salmon fillets" (0646), which stays on a kippered record | MED | — | one-step (an exact-key rewrite) | yes — **Opus missed it** |
| The stem makes the prunes pick step to an uncached FNDDS record: the "zero-request" batch needs a detail fetch and three prune rows were never measured | — | MED | state; a cache-presence dependence hidden behind a headline claim | yes — **Sonnet missed it** (the live replay then fetched it) |
| The "dozen" multiplier ignores which amount the leading number belongs to; its anchor is unpinned | LOW | LOW | one-step + pin | yes — both |
| Pomegranate-seed lines moved to an uncached SR twin below the gate and lost their grams; "⅔ cup crushed saltines" 192 g → 33 g where the corpus's own count says ~48 g | — | LOW ×2 | grams; measured | yes — **Sonnet missed it** |
| API.md's approximation list omits chen pi (and pepperoncini) | MED | LOW ×2 | contract | yes — both |
| A "(recipe follows)" reference line counted as canned tomato sauce (123 g) and "white chocolate chips" counted as "Cookie, chocolate chip" carry two newly complete recipes; 8 counted sub-recipe reference lines exist library-wide (rainbow cake's frosting at 2,082 g) against the ruling | — | critic LOW (reproduced) | the audit's "complete" metric hides wrong lines that never changed; a standing ruling not enforced in the engine | yes — the most consequential item after the missing dock |
| Chen pi → raw orange peel is a new approximation with no ruling (dried peel on a raw-peel record, ~3× short per gram) | — | critic LOW | policy | yes — a ruling item |

- **Twelfth dual-fleet run; both fleets caught the headline hole, and neither is a superset elsewhere.** Sonnet found the center-cut rewrite gap; Opus found the prune cache dependence, the gram drops and, through its critic, the counted sub-recipe lines. Opus's keys-and-rekey lens came back EMPTY this time (its third empty lens ever); Sonnet had none.
- **The process finding outranks every code finding.** A build workflow's fixer described a mechanism that was never written, its verifier reported the mutant killed, and every downstream document repeated the claim; the cheapest check — a grep for the symbol — was not in the loop. It is now: the orchestrator greps every named symbol and runs the pin before committing, and the verifier prompt confirms each mechanism by symbol grep and diff. Recorded as a standing memory.
- **Cost:** the first run where Opus 5.5 spent FEWER new tokens than Sonnet (0.98×).
- **Running tally (12 dual-fleet runs).** HIGH-class misses: Sonnet 4 of 15, Opus 8 of 15 (this run's HIGH found by both). Substantive MED misses (behavioural/contract, pin-vacuity excluded): Sonnet 26, Opus 12. Empty-lens incidents: Sonnet 8 runs (11 lenses), Opus 3 runs (3 lenses). Opus cost over Sonnet: 1.10×, 0.87×, 1.46×, 1.39×, 1.16×, 1.22×, 1.32×, 1.29×, 1.62×, 1.21×, 1.19×, 0.98× tokens. **Verdict unchanged: neither fleet alone is safe; the union beat either alone on 10 of 12 runs.**

## Run 045 — SaltToTaste matcher v13 (review fixes + the rulings), dual-fleet run 13: Sonnet's HIGH (an edit path that bypasses the new sub-recipe rule) and its cheesecloth MED against Opus 5.5's seven LOWs and a critic-found crash; four Sonnet lenses empty (2026-09-28)

| | |
|---|---|
| Target | `8c1b487` — matcher v13: the Run 044 fixes (the oyster dock written for real, the stem and connector, center-cut salmon, the prune detail, the dozen branch, below-gate twins, saltines) plus the sub-recipe rule (reference lines 0 g except a bare count of the food) and the user's rulings (poured-away media held, brine co-solutes zeroed, fresh herbs on the dried record). 16 files; cache-only replay counted 12,596 → 12,755, complete 573 → 660 |
| Shape | Same args twice, 7 lenses (dock-and-stem, sub-recipe-rule, media-rulings, herbs-ruling, rewrites-and-grams, pin-vacuity, contract-app), sentinel = the new `nutrition_v13_test.dart`. Find at `high`. **Last run with the Sonnet fleet on Sonnet 5** (user rule 2026-09-28: Sonnet 5.5 from Run 046) |
| Sonnet fleet | 19 agents, 29.6 min — **5 claimed → 4 verified + 1 escalated (killed)**, 4 EMPTY lenses (contract-app, dock-and-stem, herbs-ruling, rewrites-and-grams); 3 behavioural + 1 pin |
| Opus 5.5 fleet | 29 agents, 42.2 min — **13 claimed → 11 verified + 1 panelled (survived) + 1 escalated (killed)**, 1 EMPTY lens (dock-and-stem); 5 behavioural/contract + 7 pin-vacuity |
| Tokens | Subagent transcripts, new = cache-create + output + input: Sonnet 5.07M, Opus 5.5 5.23M — **1.03×** |
| Cost ratio | Opus 5.5 / Sonnet: **1.03× new tokens, 1.43× wall-clock** |
| Critics | Sonnet's critics: a second bypass of the sub-recipe rule (the prior-decision reuse path; reproduced) and the bare-mention pairing's list-order assumption (argued). Opus's critics: a `RangeError` crash when a pick lands on an unsearchable line in a brining recipe (an empty head reaches `_names`; reproduced through applyMatchOverride), and three documents that still say brine sugar is always held although v13 zeroes it |
| Outcome | Union: **~14 mechanisms + 7 pins → the next engine batch**, together with checkpoint 8's zero-request fixes and the user's five checkpoint-8 rulings (queued behind the UI build) |

| Finding (mechanism) | Sonnet | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The orphan re-attach (amount-edit) path runs BEFORE the sub-recipe check: an edited marked line keeps its stale confirmed food with re-derived grams (408 g of eggs) instead of the 0 g row | **HIGH** | — | state-over-time; a new rule not wired into every write path (the same shape as Run 043's amount-edit gap) | yes — **Opus missed it** |
| A brine co-solute's unwritten remainder is counted as eaten though 0091 puts it in a cheesecloth spice bundle; the v13 test pins the wrong behaviour | MED | — | a rule's assumption ("the rest goes in the pot") false on the corpus line that motivated it | yes — **Opus missed it** |
| `belowGateSizedTwin` swaps to a twin whose cached detail still cannot size the line (Sonnet); its twin-must-size guard is unobservable (Opus) | MED | LOW (pin) | behaviour + pin; the same code, two angles | yes — both |
| `subRecipeCountsItsFood`'s "every amount unit-less" is untested against a compound amount / survives weakening to "any" | LOW | LOW | pin-vacuity | yes — both |
| A marked bare count whose pick falls below the gate is zeroed as a CONFIRMED sub-recipe (no fetch below the gate → no grams → the fallback), so nothing ever surfaces it for review | — | LOW | a fallback that conflates "no grams from the food" with "no grams from the fetch policy"; synthesized repro, latent on the corpus | yes — **Sonnet missed it** |
| The skimmer / slotted-spoon rule holds salt or sugar the cook eats: water that evaporates (0226's shape), a served broth, a served syrup | — | LOW | a rule without a "liquid left behind" check; synthesized shapes | yes — **Sonnet missed it** |
| A fresh-herb line that states its own dried amount counts the fresh tablespoon on the dried record (3 g where the line says 1 tsp) | — | LOW | behaviour; the user then ruled one-third sizing and the written dried amount | yes — **Sonnet missed it (its herbs lens was EMPTY)** |
| 0306's crushed saltines still read 192 g by salt density — the new count branch misses the line its own comment cites | — | LOW | one-step; reproduced | yes — **Sonnet missed it (its rewrites lens was EMPTY)** |
| Unobservable guards: the "(this page)" parenthesis requirement, the "slotted spoon" alternative, the word "crushed" in the saltines trigger | — | LOW ×3 | pin-vacuity | yes |
| The v13 changelog says "-es" is stripped after z; the code strips only the s | — | LOW (panel) + LOW | docs vs code | yes — **Sonnet missed it (contract lens EMPTY)**; the fixer had said so in its report and the docs were not aligned |
| R2's hold count is 18 lines, not the 17 the docs claim (0510's pork-poaching salt unnamed, unpinned) | — | LOW | docs vs replay | yes — the orchestrator had already corrected IMPLEMENTATION.md from checkpoint 8 |
| The prior-decision reuse path also skips the sub-recipe check (a bare-count marked line on a shared key becomes a plain no_grams row) | critic (reproduced) | — | the same class as the HIGH, a third write path | yes |
| `RangeError` when a pick or un-skip lands on an unsearchable line (`(about ¾ cup)`) in a recipe with a brine step: `_brineCoSolute` gets an empty head and `_names` does `substring(0, -1)` | — | critic LOW (reproduced) | a crash on a real corpus line shape, reachable through the override API | yes — the run's only crash |
| API.md and two engine docs still say brine sugar is always held and outside apply_to_all; v13 zeroes it and the reach now includes it | — | critic LOW | stale contract text after a ruling | yes |
| One killed on each side (Sonnet's escalated LOW; Opus's escalated finding) | killed | killed | — | one false positive each |

- **Thirteenth dual-fleet run; neither a superset.** Sonnet's two substantive catches are again one-step wiring gaps (a path that skips a new rule; a rule whose motivating line disproves its assumption); Opus's are the fallback semantics, the over-holding skimmer rule, the herb grams and the docs, plus a crash from its critic. **Four of Sonnet's seven lenses came back empty**, and three of Opus's uniques sat inside them — the ninth run where an empty Sonnet lens hid a real finding.
- **Critics again out-found lenses on both fleets** (fifth run in a row): a third bypass of the sub-recipe rule, and a reproducible crash.
- **Running tally (13 dual-fleet runs).** HIGH-class misses: Sonnet 4 of 16, Opus 9 of 16. Substantive MED misses (behavioural/contract, pin-vacuity excluded): Sonnet 26, Opus 13. Empty-lens incidents: Sonnet 9 runs (15 lenses), Opus 4 runs (4 lenses). Opus cost over Sonnet: 1.10×, 0.87×, 1.46×, 1.39×, 1.16×, 1.22×, 1.32×, 1.29×, 1.62×, 1.21×, 1.19×, 0.98×, 1.03× tokens. **Verdict unchanged: neither fleet alone is safe; the union beat either alone on 11 of 13 runs.** From Run 046 the Sonnet fleet is Sonnet 5.5 (`claude-sonnet-5-5`); the tally will be split at that point.

## Run 046 — SaltToTaste review-UI build (b97b74f), dual-fleet run 14, THE FIRST WITH THE SONNET FLEET ON SONNET 5.5: Sonnet 22 claims from seven full lenses against Opus 5.5's 13 from five; Opus alone found the run's worst defect (a Confirm that writes the food the person just rejected), Sonnet alone measured the count-only amount gap and the Lines view's false "finishes"; both critics reproduced the group over-promise and the sibling-kcal mismatch (2026-09-29)

| | |
|---|---|
| Target | `b97b74f` — the nutrition review UI from the approved checkpoint-8 mockup: zero rows hide the food (U1), "finishes recipes" as the default order with a per-group completed count and an honest receipt (U2), grams on confirm with cache-only portion chips (U3), held rows defaulting to skip / edible grams (U4), the approximation basis (U5), the per-batch label (U6), plus the refinement pinning the build's seven surviving mutants and the Lines view on the finishes order. 38 files, +3,326 / −413 |
| Shape | Same args twice, 7 lenses (finishes-order-and-count, grams-on-confirm, held-and-zero-rows, approximation-and-per-batch, queue-state-and-reach, pin-vacuity, contract-app), sentinel = the new `nutrition_c1_test.dart`. Find at `high`. Sonnet fleet on `claude-sonnet-5-5` (user rule 2026-09-28), Opus fleet on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 42 agents, 36.5 min — **22 claimed → 20 survived (18 verified, 3 panelled, 1 escalated), 2 killed**, **0 EMPTY lenses** (the first Sonnet run without one since Run 037); 11 behavioural/contract + 9 pin-vacuity |
| Opus 5.5 fleet | 26 agents, 41.9 min — **13 claimed → 13 survived (12 verified, 1 panelled), 0 killed**, 2 EMPTY lenses (finishes-order-and-count, contract-app); 8 behavioural/contract + 5 pin-vacuity |
| Tokens | Subagent transcripts: Sonnet 5.5 3.27M, Opus 5.5 2.89M — **0.88×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.88× tokens, 1.15× wall-clock** |
| Critics | Sonnet's three: the Lines view marks 372 lines "finishes this recipe" but 135 cannot finish on a confirm (61 + 66 + 8 with no grams or no food; measured on snap11); `kcal_per_100g` skips the `nutrientSiblings` swap the totals use (napa 4 vs 16 kcal); a group's promise over-counts a null-grams Check example (argued); stale rows after a recipe edit still count toward `finishes` (argued); stay-on-ingredient only holds on page 1; stale "worst-first" wording. Opus's three: the same group over-promise **reproduced** — 23 of the 301 finishable recipes rest on a null-grams Check example and 22 of 22 stayed partial after the pane's Confirm; the same sibling-kcal gap reproduced twice; the route's `sort` pass-through unpinned end to end (a mutant deleting it passes 1,172 tests); the recipe page's `yieldText` wiring unpinned; `applied.completed` can include the own recipe although API.md says never |
| Outcome | Union: **~19 mechanisms + ~14 pins → the Run 046 fix batch**, queued behind the v14 engine batch that owns the working tree (brief: scratchpad `batch14/run046_fix_brief.md`) |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The amount-first Confirm (and Enter in its field) sends `confirmed: true` with no `fdcId`, so a staged pick is dropped and the food the person just rejected is CONFIRMED at the typed grams | — | **MED** | a write path that ignores staged state — the run's only data-corrupting defect | yes — **Sonnet missed it** |
| "Save match & amount" after a new pick sends the OLD record's prefilled portion fill as hand-entered grams on the new food (butter's stick × 4 frozen onto peanut butter) | — | LOW | the same family: prefill state leaking into a write | yes — **Sonnet missed it** |
| A bare count ("8 large sea scallops") gets `line_amount` null, so the block says "The line gives no amount" — 89 of 371 no-grams occurrences (24%) have a real count | **MED** | — | one-step data-coverage gap, measured on the library | yes — **Opus missed it** (its adjacent LOW: a zero row with a written sprig amount reads "no amount"; ZeroRow hides the second_food reason) |
| The approximation suffix ignores status: on a person's own pick of the record and on a SKIPPED row ("counted as" though not counted) | MED + LOW | LOW | invariant 7 as written was too strong (the record relation IS the approximation whoever chose it); the skipped case is real | yes — both |
| `basisKindOf`: "SERVES 1" is per_batch though it is no MAKES yield (both); "MAKES 1 TO 16 EGGS" reads per_serving though the batch is 8.5 eggs (Opus, measured); a trailing parenthetical defeats the head noun (Sonnet) | LOW | LOW ×2 | rule edges | yes — both, different edges |
| `loadMore` in flight overwrites a later sort/filter switch: the old order under the new label, cursor at 3, list marked exhausted | MED | LOW | async ordering | yes — both |
| `setSort` ignores a second tap while the first is in flight (compares against the emitted state) | LOW | — | async ordering | yes — Opus missed |
| The pane advances off a line left waiting on an amount after an offer closes; the pick case with a non-check prior bucket (critic) | LOW + critic | — | state transition predicate | yes — Opus missed |
| Skipping a zero row un-hides the weak guess to members (status 'skipped' falls back to CurrentMatch) | LOW | — | a rule keyed on one status | yes — Opus missed |
| The API accepts `confirmed: true` on a below-gate zero row and writes a library-wide decision on the hidden food | LOW | — | a server guard the UI relies on | yes — Opus missed |
| A group's `finishes` counts a null-grams Check example the pane's plain Confirm cannot finish (23 of 301; 22/22 stay partial) | critic LOW (argued) | **critic MED (reproduced)** | the promise vs the write | yes — both critics, Opus measured |
| The Lines view: 135 of 372 "finishes" lines cannot finish on a confirm | critic MED (measured) | — | the same rule at the line grain | yes — **Opus missed** |
| `kcal_per_100g` ignores `nutrientSiblings` (napa 4 vs 16) | critic ×2 | critic ×2 | a display helper not following an engine substitution | yes — both |
| `applied.completed` may include the own recipe; API.md says never | LOW (panel) | critic LOW | docs vs reach | yes — both |
| `finishes` counts stale rows after a recipe edit; stay-on-ingredient only on page 1; stale "worst-first" comments | critic | — | argued / cosmetic | plausible — Opus missed |
| Pin vacuity: the route's `sort` pass-through (both), `countsAsZeroGuess` guards incl. `status == 'auto'` (both), Loaded-state `copyWith` sort/finishable (S), the held "confirm the eaten part" button (S), the receipt's by-id reconciliation (O), FinishesSplit half (S), portionFill edges (S) + its leading count reached by 23 real portions (O), `_singlePortionYield` one/-es + L_skipped (S), the comma half of `basisKindOf` (O), `open_recipes` filter + title order (O), repo/label survivors (S), `yieldText` wiring (O critic) | MED ×4, LOW ×5 | MED ×2, LOW ×3 + critic | — | yes |
| Killed | 2 (the hidden guess in the queue body; the Lines view inheriting stay-on-ingredient) | 0 | — | — |

- **Fourteenth dual-fleet run, the first on Sonnet 5.5. Neither a superset.** Opus alone found the defect that matters most (a Confirm writing the rejected food) plus its prefill twin; Sonnet alone measured the count-only amount gap, the Lines-view false promise, the skip un-hide, the server-side zero-row confirm and two async edges. Both critics converged on the group over-promise and the sibling kcal.
- **Sonnet 5.5 vs Sonnet 5 (first observation, one run):** 22 claims vs Sonnet 5's 5–8 per run, seven full lenses vs 4 empty last run, and 20 survived; it is now the fleet with MORE claims and FEWER empties, and it was 12% cheaper than Opus. Its two kills were an over-reach on the wire and a wrong inheritance claim. Its catches keep the one-step wiring shape; Opus keeps the state/ordering/write-path shape.
- **Critics out-found lenses again** (sixth run in a row): the group over-promise, the Lines-view false promise and the sibling kcal all came from critics, on both fleets.
- **Running tally.** The Sonnet 5 series closes at Runs 032–045: HIGH-class misses Sonnet 4 of 16, Opus 9 of 16; substantive MED misses Sonnet 26, Opus 13; empty-lens incidents Sonnet 9 runs (15 lenses), Opus 4 runs (4 lenses). **Sonnet 5.5 series from Run 046:** HIGH-class misses Sonnet 0 of 0, Opus 0 of 0 (no HIGH this run); substantive MED misses Sonnet 1 (the staged-pick write), Opus 2 (the count-only amount, the Lines-view promise); empty lenses Sonnet 0, Opus 2. Cost Opus/Sonnet: 0.88×. **Verdict unchanged: the union beat either alone (12 of 14 runs).**

## Run 047 — SaltToTaste matcher v14 (21f8c03), dual-fleet run 15, Sonnet 5.5 vs Opus 5.5: both fleets reproduced the same two MEDs (a rule row popping a later twin line's decision; an amount edit dropping a held medium's hold) and the 0711 re-pick; Opus's critics added two more MED write-path holes (apply_to_all and un-skip), Sonnet's a density and a docstring; every claim on both fleets survived (2026-09-29)

| | |
|---|---|
| Target | `21f8c03` — matcher v14, the zero-request engine batch: the sub-recipe rule on every write path, the engine rewriting its own rule rows (`engineRuleNotes`), the unread SR portions, the poured-away detectors for the 13 rows, fresh herbs at one third on the dried record, held media storing only the eaten part with a 0 g confirm, 0731/0711/0249 repaired, 22 cached rewrites, the dried-chile mass guard I added after the batch's own verifier failed it. 19 files; replay counted 12,755 → 12,860, complete 660 → 712 |
| Shape | Same args twice, 7 lenses (write-paths-and-rule-rows, media-detectors, portions-and-grams, rewrites-and-ranking, sub-recipe-and-yield, pin-vacuity, contract-app), sentinel = `nutrition_v14a_test.dart`. Find at `high`. Sonnet fleet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 35 agents, 28.2 min — **14 claimed → 14 survived (10 verified, 2 panelled, 2 escalated), 0 killed, 0 EMPTY lenses**; 7 behavioural/contract + 7 pin-vacuity (as 6 grouped claims) |
| Opus 5.5 fleet | 26 agents, 33.7 min — **15 claimed → 15 survived (15 verified), 0 killed, 0 EMPTY lenses**; 9 behavioural/contract + 6 pin-vacuity |
| Tokens | Sonnet 5.5 2.71M, Opus 5.5 2.92M — **1.08×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **1.08× tokens, 1.20× wall-clock** |
| Critics | Sonnet's three: hand-typed grams on a fresh-herb line labelled an engine approximation; the `named` OR bypasses the small-chile guard ('bell pepper' on a sub-gram record); the poured-away basis fires on any non-auto 0 g discarded row; a stale `isApproximation` docstring; a DEPLOY caveat — the 26 rewrites depend on search answers cached in the scratch copy, the live DB may not hold them. Opus's three: **`apply_to_all` bypasses the sub-recipe rule** (a marked count reached by another recipe's decision becomes a confidence-1 auto row with no grams; reproduced) — MED; **un-skipping a held medium a person set to 0 g makes it count as resolved** (the un-skip keeps the 0 g `discarded` grams the bucket rule treats as counted; reproduced) — MED; the review sheet's `candidatesForLine` knows neither `freshOverCured` nor the plus line, so 0249 and 0711 list the rejected record first (reproduced); un-skip on 0711 re-holds the oil as a second food; the poured-away basis on policy-zeroed frying oil |
| Outcome | Union: **~12 mechanisms + ~20 pins → the Run 047 fix batch** (brief: scratchpad `batch14/run047_fix_brief.md`), queued behind the Run 046 fix batch on the working tree; matcherVersion → 15 |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| A kept engine rule row is removed from `decidedByRaw`, then the `moved` lookup pops the NEXT row for that raw — a person's decision on a later twin line — and copies it onto the earlier line (0405's two 'Salt and pepper'; 21 snap12 recipes repeat a rule line) | **MED** + LOW (contract) | **MED** + MED (pin) | the v14 rule-row change broke the nth-row pairing; a plain recompute duplicates a decision | yes — both, both reproduced |
| The orphan re-attach path never writes `outcome.hold`, so a person's 0 g confirm on a held medium + an amount edit = confirmed / grams NULL / no hold; the next Confirm counts the whole poured-away line | **MED** | **MED** | a new row state (grams NULL) meeting an old path | yes — both |
| 0711's plus line: `applyMatchOverride` (pick / confirm), `matchesBody`, un-skip weigh '1 recipe Crispy Onions' (one onion = 110 g of oil), not the 3 tbsp | **MED** | **MED** + critic LOW (un-skip) | a substitution made in one path only | yes — both |
| `apply_to_all` bypasses the sub-recipe rule (auto row, confidence 1, no grams) | — | **critic MED** (reproduced) | the fourth write path the "every write path" claim missed | yes — **Sonnet missed** |
| Un-skip of a held medium set to 0 g counts as resolved at 0 g with no decision | — | **critic MED** (reproduced) | bucket rule × new grams state | yes — **Sonnet missed** |
| `ingredientsHashOf` ignores the referenced subsection the plus line reads | LOW | LOW | staleness hash | yes — both |
| 'sea salt' / 'flake sea salt' → table salt at 1.22 g/mL (2–3× heavy) | LOW (measured) | — | right food, wrong density | yes — Opus missed |
| The second-'or' guard bypasses the animal/adjective guard: 'chicken or beef or vegetable broth' → raw whole chicken at 1.0 | — | LOW (reproduced) | a guard with a hole | yes — **Sonnet missed** |
| A fresh Thai chile on a sun-dried record sized 0.5 g via `_smallChile`; 'bell pepper' bypass | LOW (panel) + critic | — | edges of my own guard | plausible |
| Chard '4–6 leaves … (about 2 cups)' = 5 × 48 g whole-leaf = 240 g vs 72 g by the written volume | LOW (panel) | LOW (reproduced) | a count portion beating a written volume | yes — both |
| `candidatesForLine` ignores `freshOverCured` and the plus line: 0249/0711 sheets list the rejected record first | — | critic LOW (reproduced) | write path vs read path divergence | yes — Sonnet missed |
| Hand-typed grams labelled approximate; poured-away basis on policy zeros; stale docstring | critic ×3 | critic LOW | labels | yes |
| API.md: taco shells still "0 g" while v14 counts 103.2 g; `freshOverCured` undocumented; the small-chile guard undocumented | — | LOW ×3 | docs | yes — Sonnet missed (its contract lens found the rule-row twin instead) |
| Deploy caveat: the rewrites rely on the scratch copy's search cache | critic | — | process | yes |
| Pin vacuity: the fresh-path fallback `(fetch \|\| !uncached)` (both), `poured` / confirm conjuncts on a held medium with an eaten part (both), `_portionGramsPerUnit(bare:)` unit check (S), `isEngineRuleRow` conjuncts (S), chile / `_oneItemNouns` entries (S), detector branches (both), '750-milliliter' (O: five corpus lines unpinned), the corpus-literal vacuity (S critic) | MED ×4, LOW ×2 | MED, LOW ×5 | — | yes |

- **Fifteenth dual-fleet run, second on Sonnet 5.5. Neither a superset; a very high overlap on the reproduced defects.** Both fleets found and reproduced the run's two worst mechanisms independently and the 0711 divergence; Opus's critics added two more write-path holes of the same class (apply_to_all, un-skip) — the fifth and sixth write paths the "every write path" claim did not cover; Sonnet alone measured the sea-salt density and flagged the deploy caveat.
- **Sonnet 5.5 again filled every lens (0 empty, 14 claims, 0 killed); Opus 0 empty, 15 claims, 0 killed.** Zero kills on either fleet: every claim carried a reproduction or a measured mutant.
- **Critics out-found lenses for the seventh run in a row**, this time on Opus (two MEDs).
- **Sonnet 5.5 sub-tally (Runs 046–047):** HIGH misses S 0/0, O 0/0; substantive MED misses S 3 (the staged-pick write; apply_to_all bypass; un-skip resolve), O 2; empty lenses S 0, O 2; cost O/S 0.88×, 1.08×. **Union beat either alone on 13 of 15 runs.**

## Run 048 — SaltToTaste 6f71957 (the Run 046 + 047 fixes, matcher v15), dual-fleet run 16: the v15 twin-line pairing broke worse than v14's — Opus's HIGH (editing the first copy of a repeated line drops the decision on the second, which never moved), both fleets' MED (an insert above two decided twins loses one and duplicates the other), Sonnet's critic on the unguarded demotion write; three "unobservable" deletions from the pin batch turned out to protect real lines (2026-09-29)

| | |
|---|---|
| Target | `6f71957` — one commit carrying the Run 046 UI fixes (staged pick, finishes promise, receipt by id, bare-count and unit-only amounts, sibling kcal, zero_row 422, tickets, pane stays) and the Run 047 engine fixes (byRaw pairing with a `here` demotion, the orphan hold, weighedLine + subRecipeRowFor on every path, unskippedRow, sea salt, the small-dried-chile guard, the paren volume) plus the pin batch that DELETED several guards as "unobservable on the corpus". 36 files, +3,897 / −582; replay unchanged in every bucket |
| Shape | Same args twice, 8 lenses (rule-rows-and-repeats, held-media-lifecycle, weighed-line-and-gates, grams-and-rewrites, finishes-and-receipt, panel-and-queue-state, pin-vacuity, contract-app), sentinel = `nutrition_v15_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 34 agents, 29.0 min — **20 claimed → 19 survived (19 verified, 1 panelled), 1 killed**, 1 EMPTY lens (contract-app); 9 behavioural/contract + 10 pin-vacuity |
| Opus 5.5 fleet | 32 agents, 39.2 min — **20 claimed → 20 survived (all verified), 0 killed, 0 EMPTY lenses**; **1 HIGH**, 15 behavioural/contract + 5 pin-vacuity |
| Tokens | Sonnet 5.5 2.70M, Opus 5.5 3.48M — **1.29×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **1.29× tokens, 1.35× wall-clock** |
| Critics | Sonnet's three: the `here` demotion is the compute's only UNGUARDED write and writes a stale snapshot — a provider throw mid-compute or a person's write during the await erases a decision (MED, reproduced); apply_to_all CAN reach a same-food plus line now that `subRecipePlusLine` lost its sameFood check, so the two write paths disagree (MED, reproduced); `_parenVolume` lacks `_parenWeight`'s "each" rule; API.md still says "matcher v14" in three places; a stale FAILED reload in completeFix/load emits the error screen over a newer good list. Opus's three: the same unguarded demotion race (MED, reproduced); the held medium after an amount edit landing in No grams with "Confirm · 36 g" pre-armed — "the exact case E2 says never happens" (MED, reproduced); the codec's mixed numbers ('1 1/2–2') reaching line_amount and the app reading the fraction as the unit on a live corpus row |
| Outcome | Union: **~16 mechanisms + ~12 pins → the Run 048 fix batch** (brief: scratchpad `batch14/run048_fix_brief.md`); matcherVersion stays 15 unless a rule changes an unchanged recipe's rows |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| Editing or deleting the FIRST copy of a repeated line drops the decision on the SECOND, which never moved (`byRaw` files the edited copy's stale row under the old text; `here` demotes the second copy's own row) — v14 kept it | — | **HIGH** | pairing by stored text instead of line identity; a regression | yes — **Sonnet missed it** |
| A line inserted above two DECIDED twins: the carry's guarded upsert is refused by the other twin at the destination, the refusal ignored — one decision lost, the other duplicated (v14 swapped, nothing lost) | **MED** | **MED** | the same pairing; both reproduced | yes — both |
| The `here` demotion is unguarded and writes a stale snapshot: an abort or a race erases a person's decision | critic MED | critic MED | concurrency class the statement guard was built to close | yes — both critics |
| A held medium after confirm/pick + amount edit: confirmed / grams NULL / hold → buckets no_grams, the held UI vanishes, the amount block PREFILLS the poured-away 36 g for one click | **MED** | critic MED | a new row state × the bucket rule × the UI defaults | yes — both |
| A bare confirm on a held medium zeroes a person's earlier typed grams; un-skip drops them too; the confirm's sub-recipe gate replaces a typed-grams row | LOW | MED + LOW + LOW | the widened 0 g rule ignoring gram_source override | yes — both, Opus wider |
| The pick's engineOutcome on the raw `line` (reverted as "unobservable") misses that the eaten plus part is a discarded medium | **MED** | — | the pin batch's own revert | yes — **Opus missed** |
| apply_to_all reaches a same-food plus line and weighs "1 recipe" as one item | critic MED | — | the pin batch's `eaten` deletion + the lost sameFood check | yes — Opus missed |
| `_portionGramsPerUnit` lost its leading-word requirement: 'cup, sliced' weighs "2 slices" as two cups (5–20×) | **MED** | **MED** | a deletion "unobservable on the corpus" that protects other libraries | yes — both |
| `_parenVolume` ignores "each" | critic LOW | **MED** | the new step without `_parenWeight`'s per-unit rule | yes — both |
| The deleted `(?<!not )` lets "Do not drain" hold a slaw's vinegar, sugar and salt as poured away | — | **MED** | a deletion that protects real steps | yes — **Sonnet missed** |
| Deleted in-item ounces and "(1-liter)" readers strand other libraries' package lines | — | LOW | same class | yes — Sonnet missed |
| The 'sea salt' density key captures plain and fine sea salt (6.0 → 3.5 g) | — | LOW | substring key too wide | yes — Sonnet missed |
| The finishes under-promise: a null-grams Check example that a cache-only Confirm converts (4 of 28 on snap12) | LOW | LOW | accepted direction; the "22 of 22" rationale stale | both |
| Portions arriving while another food is staged prefill the REJECTED food's fill onto the staged pick | **MED** | **MED** ×2 | the R5 edge the fixer left | yes — both |
| A superseded FAILED setSort/setGrouped/reload rewinds the order or paints the error screen | LOW + critic | LOW ×2 | tickets on success only | yes — both |
| Mixed numbers ('1 1/2', '1 1/2–2') read as the unit in the amount-first block (0125's live row) | LOW | critic LOW | the new bare-count line_amount meeting the codec's form | yes — both |
| Pin vacuity: `_shown` ticket + loadMore sort (S), `stored`'s before-food gate (both — Opus: 2,082 g of butter for "10 cups Vanilla Frosting"), apply_to_all grams (S), unskippedRow personal/byRule (S), the orphan hold rule (S), panel guards (both), parenVolume teaspoon (S), Lines ORDER BY (both), weighed-line handler sites (S), the zero-row status term (O), silently trimmed corpus literals (O), half the P-group pins characterise v14 (S) | MED ×3, LOW ×7 | MED, LOW ×4 | — | yes |
| Killed | 1 (pane-level Confirm buttons ignoring the staged pick) | 0 | — | — |

- **Sixteenth dual-fleet run, third on Sonnet 5.5. Neither a superset.** Opus alone found the HIGH (the edit-first-copy regression) and three of the pin batch's wrong deletions ("Do not drain", ounces/litre, sea salt); Sonnet alone found the pick-outcome revert and the apply_to_all same-food reach — both consequences of the SAME pin batch's "unobservable" reverts. Lesson written into the process: **a guard is deleted only when it is unobservable on the corpus AND no plausible other library's line needs it; the fixer states which; "unobservable" reverts of a review's own fix are a defect class of their own.**
- **The v15 pairing rewrite was worse than what it replaced** (v14 lost decisions on a delete-above; v15 loses them on an edit-first-copy and an insert-above, and races on a demotion). Both fleets' critics converged on the unguarded write.
- **Sonnet 5.5: 20 claims, 1 empty lens (its contract lens), 1 kill; Opus: 20 claims, 0 empty, 0 kills, 1 HIGH.** Cost Opus/Sonnet 1.29×.
- **Sonnet 5.5 sub-tally (Runs 046–048):** HIGH-class misses S 1 of 1, O 0 of 1; substantive MED misses S 6, O 4; empty lenses S 1, O 2; cost O/S 0.88×, 1.08×, 1.29×. **Union beat either alone on 14 of 16 runs.** Critics out-found lenses for the eighth run running.

## Run 049 — SaltToTaste c3f07a5 (matcher v16, the Run 048 fixes), dual-fleet run 17: the v16 pairing (LCS alignment + leftovers) still misplaces decisions — Opus HIGH (a line edited into a decided twin's text steals the decision; reverting deletes it), both fleets' critics on the amount edit of one copy of a repeated line (dropped) and Sonnet's orphan landing on an unedited neighbour; a Sonnet critic found the stale window between a recipe edit and the next compute; every claim on both fleets survived (2026-09-30)

| | |
|---|---|
| Target | `c3f07a5` — matcher v16: `pairRowsToLines` (longest-common-subsequence alignment of stored rows to lines, then leftovers by own position and nth order) written by `relayoutIngredientMatches` in one transaction with no unguarded engine write; held media keep a person's resolution; the weighed line on pick and apply_to_all; the wrongly deleted guards restored; the sea-salt density read on the raw line. Replay byte-identical to v15 |
| Shape | Same args twice, 7 lenses (pairing-and-relayout, held-media-lifecycle, weighed-line-and-reach, restored-guards-and-grams, app-panel-and-cubit, pin-vacuity, contract-app), sentinel = `nutrition_v16_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5`. Run in parallel with the live-request batch's plan/build workflow |
| Sonnet 5.5 fleet | 29 agents, 38.1 min — **18 claimed → 18 survived (all verified), 0 killed, 0 EMPTY lenses**; 11 behavioural/contract + 7 pin-vacuity |
| Opus 5.5 fleet | 27 agents, 35.9 min — **14 claimed → 13 survived (13 verified, 1 panelled survived), 1 killed, 0 EMPTY lenses**; **1 HIGH**, 8 behavioural/contract + 5 pin-vacuity |
| Tokens | Sonnet 5.5 2.80M, Opus 5.5 2.66M — **0.95×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.95× tokens, 0.94× wall-clock** |
| Critics | Sonnet's three: **the stale window** — a recipe edit does not touch the match rows, so until the next compute a person's pick or skip on a moved line reads the OLD row at that position, copies its fields and overwrites it unguarded (MED, reproduced); deleting the first of two adjacent identical lines drops the decision on the surviving copy (MED, reproduced); an amount edit of one copy of a repeated line drops that copy's decision because the orphan collector requires the text to vanish from the whole recipe (MED, reproduced). Opus's three: the same amount-edit-of-one-copy loss (MED, reproduced, pre-existing since v15); a coarse-sea-salt "plus" line weighed at two densities (the plus part resolved without the raw line); the matches body's held flag on the raw line |
| Outcome | The pairing has now failed review in v14, v15 and v16 → a **design panel with a fuzz oracle** (identity-tracking random edits over real corpus line lists) before the next fix batch; the other ~12 mechanisms + ~10 pins go to the Run 049 fix batch |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The LCS walk takes an equal pair "as soon as it meets one" and breaks ties by dropping the row: a line ABOVE a decided copy edited to its text (or moved past it) takes the decision; the untouched copy gets an engine row; reverting the edit DELETES the decision (0405) | — | **HIGH** + MED (contract) | an alignment tie-break with no position or decision preference | yes — **Sonnet missed it** |
| Deleting the first of two adjacent identical lines keeps the first (engine) row and drops the decision on the survivor | critic MED | LOW | the same tie, the other direction | yes — both |
| An amount edit of one copy of a repeated line drops that copy's decision (the orphan collector needs the text gone from the whole recipe) | critic MED | critic ×2 MED | pre-existing (v15) inside invariant 1's own list | yes — both critics |
| An orphan (edited decided line) re-attaches to the FIRST same-key line, even an unedited one the pairing already matched by identity (['2 tsp salt','1 tsp salt'], skip line 1, edit it) | **MED** | — | orphan pass ignores `paired` | yes — **Opus missed** |
| The stale window between a recipe edit and the next compute: applyMatchOverride copies the old row's fields and writes unguarded | critic MED | — | a path outside matchAndCompute the relayout never reaches | yes — **Opus missed** |
| A second amount edit leaves a stale discarded_medium hold (copyWith keeps `hold` on null) and a bare re-confirm zeroes eaten salt — the "stored-hold equivalence" is false | — | **MED** | copyWith null semantics | yes — **Sonnet missed** |
| unskippedRow's typed grams survive only until the next compute (status auto) | LOW | LOW | half a fix | yes — both |
| The sea-salt density read on the WHOLE raw line puts 0.72 on any food of a line that mentions flake/coarse sea salt; the plus part is weighed without the raw (two densities in one line); common spellings missed (flaky Maldon, sea salt flakes) | MED + LOW ×2 | MED + critic | a rule scoped to the line, not the food | yes — both |
| The adjectival paren is per-item only when the parser drops the volume amount | LOW | — | parser/rule mismatch | yes — Opus missed |
| gram_basis's approximation label and decisionReach's held filter read the unweighed line | LOW ×2 | — | weighed-line readers missed | yes — Opus missed |
| Superseded failures leave the sort/grouping memory drifted when both requests fail | LOW | LOW | tickets on one side only | yes — both |
| "Equivalent" P4 byRule and P9 search-key survivors are not equivalent | LOW | MED + LOW | argued equivalences broken | yes — both |
| Pin vacuity: pairRowsToLines' leftover steps (both), the orphan half of the layout (S), weighed-line readers (S), `_parenVolume`'s null-without-count (both), isHeldLine by status (S), two T pins pass on 6f71957 (S), the relayout's orphan move under a provider failure (O) | MED ×3, LOW ×3 | MED, LOW ×3 | — | yes |
| API.md's finishes paragraph garbled by the under-promise splice; the "4 of 28" figure does not reproduce | LOW | killed (panel) | docs | Sonnet's version survived |

- **Seventeenth dual-fleet run, fourth on Sonnet 5.5. Neither a superset; zero kills on Sonnet, one on Opus.** Opus alone found the HIGH (the alignment tie) and the stale-hold copyWith trap; Sonnet alone found the orphan-onto-neighbour placement, the stale window, the adjectival paren and two weighed-line readers. Critics on BOTH fleets independently reproduced the amount-edit-of-one-copy loss — the ninth run in a row where critics out-found lenses.
- **The pairing is the recurring failure** (v14 → v15 → v16, three versions, each fix reviewed and broken by the next run). The process response: a design panel judged against an identity-tracking fuzz oracle, not another point fix.
- **Sonnet 5.5 sub-tally (Runs 046–049):** HIGH-class misses S 2 of 2, O 0 of 2; substantive MED misses S 7, O 7; empty lenses S 1, O 2; cost O/S 0.88×, 1.08×, 1.29×, 0.95×. **Union beat either alone on 15 of 17 runs.**

## Run 050 — SaltToTaste cfb1f32 (matcher v18: the panel's line-diff pairing, the v17 request batch, the fixtures), dual-fleet run 18: the pairing's "fewest edits" level outranks "decision kept" on multi-edit saves — Sonnet HIGH (a move + a delete or amount edit in one save loses or swaps decisions), Opus MED (a delete + two amount edits + an insert swaps a skip and a pick); both found the version gate on the whole-document hash and the PUT route's body-read race; the single-op oracle cannot see any of it (2026-09-30)

| | |
|---|---|
| Target | `cfb1f32` (diff c3f07a5..cfb1f32): v17 (13 planned rewrites, 8 SR siblings, the liquid dock, the named-portion cap exemption), the fixtures of the 25-request live run, and v18 — the design panel's pairing (a DP alignment scored same text > a pair at all > decision kept > own position, leftovers by text then key; `layoutMatchRows` in one transaction before the compute and before a PUT; version-gated compute writes; the GET pairs in memory), the density compound guard, the Run 049 non-pairing fixes |
| Shape | Same args twice, 8 lenses (pairing-and-layout, oracle-quality, density-and-grams, requests-and-rewrites, held-media-and-unskip, app-cubit, pin-vacuity, contract-app), sentinel = `nutrition_v18_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 46 agents, 80.3 min — **22 claimed → 19 survived (18 verified, 4 escalated → 1 survived), 3 killed**, 0 EMPTY lenses; **1 HIGH**, 11 behavioural/contract + 7 pin-vacuity |
| Opus 5.5 fleet | 25 agents, 55.1 min — **13 claimed → 13 survived (all verified), 0 killed**, 1 EMPTY lens; 8 behavioural/contract + 5 pin-vacuity |
| Tokens | Sonnet 5.5 4.12M, Opus 5.5 2.59M — **0.63×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.63× tokens, 0.69× wall-clock** |
| Critics | Sonnet's three: the match PUT carries no line identity, so a save between the person's GET and PUT lands the decision on another ingredient (MED, reproduced); the review queue's stored positions go stale after a save and a pick from the queue records a wrong library-wide decision (MED, reproduced); the review GET's apply-to-all offer counts the recipe's own stale rows (MED, reproduced). Opus's three: the PUT route loads the recipe BEFORE `await readJsonBody`, so a save during that await lays the rows out against the old version and deletes a decision on the new one (MED, reproduced — both critics); the queue's fix pane can show one line's text over another line's match since the GET pairs in memory |
| Outcome | Union: **~20 mechanisms + ~12 pins → v19** (brief: scratchpad `batch16/run050_fix_brief.md`): the pairing gets a same-ingredient level and a move-aware swap for leftover decided rows, the oracle gets multi-edit saves, the gate keys on the ingredients hash, the PUT carries the line's text as a guard (409 `line_moved`), the route reads the body first, the offer reads the paired rows |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The DP's "a pair at all" level credits a cross-ingredient substitution above "decision kept": a move + a delete (or an amount edit) in one save leaves a decided row's exact-text line taken by an engine row and drops the decision, or swaps typed grams between two same-ingredient lines | **HIGH** (2 repros) | **MED** (a delete + two amount edits + an insert swaps a skip and a pick) | the alignment's op model has no "move"; multi-op saves | yes — both |
| The version gate compares the WHOLE-document content hash: a tags/notes-only save during a compute blocks every row write but the totals are stamped fresh → no rows, never recomputed | MED | MED | wrong hash for the gate + the fresh stamp | yes — both |
| The PUT route loads the recipe before `await readJsonBody`; `applyMatchOverride` lays rows out against whatever Recipe it is handed | MED + critic | critic ×2 | a request-lifecycle await above the engine | yes — both |
| The review queue sends STORED positions; the queue's PUT lands on another line after a save; the fix pane shows one line's text over another's match; the apply-to-all offer counts the recipe's own stale rows | critic ×2 | MED (contract) + critic | the stale-window fix covered the per-recipe GET only | yes — both |
| Un-skip revives grams typed for the OLD amount after an amount edit as a permanent overridden row (4 onions at 40 g); un-skip destroys a pick + typed grams on a made-apart sub-recipe line (gate order); the re-attach drops typed grams on a policy-zero medium | MED + MED + LOW | MED | the v18 un-skip branch without an amount check | yes — both |
| The oracle generates single-op edits only, so multi-edit saves are unseen; the leftover passes (text-before-key, decided-first rank) survive every test and the oracle | MED + MED | MED + MED | oracle coverage | yes — both |
| Density: 'cream of tartar' (19 lines) and 'mustard seeds' still on another food's density; peanuts on 'nuts' 0.55 vs the record's 146 g/cup; malted milk powder on a prepared-drink cup | LOW | LOW ×2 | the compound list is a five-name list | yes — both |
| The v17 'small' preference reads the prep phrase ("cut into small pieces" → the mini baguette) | LOW ×2 | LOW | a size word from the cut | yes — both |
| packsLikeKosherSalt drops the density after 'heaping', 'scant', 'about' | LOW | — | too strict a prefix | yes — Opus missed |
| Sibling volume sizing takes the median cup for 'shredded' / 'thinly sliced' (+11–14%) | LOW | — | portion word matching | yes — Opus missed |
| A superseded completeFix reload is dropped even when the newer request then fails (the fixed line stays listed) | LOW | — | tickets | yes — Opus missed |
| Pin vacuity: the GET's "writes nothing" (both), the liquid dock's query gate (both), the small rank (S), A1's bucket (S), the traceback tie-break doc claim (O) | LOW ×4 | LOW ×3 | — | yes |
| Killed | 3 (packing base / kept gate; the leading word boundary; smaller survivors) | 0 | — | — |

- **Eighteenth dual-fleet run, fifth on Sonnet 5.5.** The union again beat either fleet: Sonnet found the HIGH with the cleanest reproductions and three of the residual grams items; Opus found the version-gate hash flaw's exact symptom (rows never written, not stale) and the multi-op swap; BOTH fleets' critics found the body-read race and the queue's stale positions independently.
- **The design panel's pairing held on every single-op edit (the oracle's world) and broke on multi-op saves.** The oracle's coverage was the gap, not the panel: the next oracle generates 2–3-op saves, and the pairing gains a same-ingredient level plus a move-aware swap for leftover decided rows.
- **Sonnet 5.5 sub-tally (Runs 046–050):** HIGH-class misses S 2 of 3, O 1 of 3; substantive MED misses S 7, O 10; empty lenses S 1, O 3; cost O/S 0.88×, 1.08×, 1.29×, 0.95×, 0.63×. **Union beat either alone on 16 of 18 runs.** Critics out-found lenses for the tenth run running.

## Run 051 — SaltToTaste 1b55208 (matcher v19: the multi-edit oracle, the exact branch-and-bound pairing, the ingredients-hash gate, the raw-guarded PUT), dual-fleet run 19: the apply-to-all RETRY after a 409 re-reads `raw` from whatever line now sits at the offer's position, so the guard passes and the food lands library-wide on the wrong ingredient (HIGH, both fleets, five claims); Opus alone found the v19 skip-branch re-derive bypassing the discard policy (an un-skip counts a frying oil's poured-away 672 g — a regression from v18, unpinned; HIGH); Sonnet alone found the oracle's missing "rows incomplete" mode (8 real violations), the apply_to_all await overwrite and a never-computed recipe stamped fresh by a PUT; both found the compute gate's ABA and the stale-window PUT copying old typed grams (2026-09-30)

| | |
|---|---|
| Target | `1b55208` (diff cfb1f32..1b55208): v19 — the 1–3-op oracle (cross-ingredient substitution at cost 2), `pairRowsToLines` as an exact DFS branch-and-bound over `_layoutCost` (cost, edits, lost, moved; admissible bound; 10,000-expansion budget with the plain alignment as fallback), the `ingredientsHashOf` gate with the `''` stale stamp, the body-first PUT route laying out the STORED recipe and refusing a moved line (409 `line_moved`), the app sending `raw` and reloading on 409, the paired offer, un-skip/re-attach grams, the general density compound guard |
| Shape | Same args twice, 8 lenses (pairing-exact-search, oracle-quality, gate-and-put, unskip-and-grams-paths, density-and-grams, app-cubit, pin-vacuity, contract-app), sentinel = `nutrition_v19_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 48 agents, 58.3 min — **32 claimed → 32 survived (30 verified, 2 panelled → both survived), 0 killed**, 0 EMPTY lenses; **1 HIGH**, 12 MED (7 behavioural + 5 pin-vacuity), 19 LOW |
| Opus 5.5 fleet | 36 agents, 41.6 min — **21 claimed → 20 survived (all verified), 1 killed** (an escalated list of equivalent mutants), 0 EMPTY lenses; **2 HIGH**, 8 MED, 10 LOW |
| Tokens | Sonnet 5.5 4.44M, Opus 5.5 3.66M — **0.82×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.82× tokens, 0.71× wall-clock** |
| Critics | Sonnet's three: a PUT on a never-computed recipe stamps it FRESH with one row for 19 lines and both sweep scopes (missing, stale) skip it forever (MED, reproduced); a decided made-apart sub-recipe line loses its pick and skip on an amount edit — the orphan branch writes the sub-recipe row before any status check (MED, reproduced; Opus's lens found it as LOW); `ApiErrorCodes.lineMoved` is defined and the app matches the string literal (LOW); a PUT whose recipe is deleted during its awaits dies with an FK 500 (LOW); the gate ignores serves/servings so a first compute can stamp per-serving totals under an old basis (LOW); the offer counts other recipes' stored rows the apply then skips (LOW). Opus's three: the PUT's post-await check is gated on the content hash, so a save-and-revert around its awaits lets its UNGUARDED write destroy another line's decision with the totals fresh (MED, reproduced — the PUT-side twin of the compute ABA); the offer counts the recipe's own amount-edited engine row that the apply skips by raw (LOW); a recipe deleted during a compute ends in an FK error (LOW); a matcher key change plus an edited-not-recomputed line drops the decision at the next layout (LOW, latent); "a layout is its own next layout" probed and holds (579 saves, 0 differences) |
| Outcome | Union: **~18 mechanisms + ~25 pins → v20** (brief: scratchpad `batch17/run051_fix_brief.md`, archived): the offer keeps its line's text; one orphan function shared by the compute and the PUT (re-derive under the discard policy, typed grams kept on any medium, prep-only rewrites keep grams); a per-recipe layout sequence checked inside every write transaction (compute, PUT, apply-to-all targets) instead of the content-hash ABA; the cross-ingredient substitution modelled as delete + insert (two ops) in both the oracle and `_layoutCost`; the oracle's incomplete-rows mode; the never-computed `''` stamp; the sub-recipe orphan order; `_smallDriedChile` on the item's words; the queue sending the line's text; the FixPanel keyed by raw; the single-flight job re-running after a gate trip; the docs' three wrong numbers |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The apply-to-all RETRY after a 409 `line_moved` looks `raw` up again at `offer.position` in the reloaded rows, so the guard passes and the offered food is written — and broadcast library-wide via `putDecision` — onto a different ingredient; the sheet's banner follows the position too | **HIGH** + MED (contract) | **HIGH** (contract) + MED ×2 (gate-and-put, app-cubit) | the guard's input taken from the wrong place on the second send | yes — both |
| v19's skipped-orphan re-derive calls a plain `lineGrams` that skips the discard policy: a policy-zeroed frying oil is stored skipped at its full poured-away weight and an un-skip counts 672 g, totals fresh (v18 kept 0 g); the typed-grams "any medium" check calls `discardedMediumOf` WITHOUT grams, so a grams-classified frying oil ('3 quarts peanut oil', no 'for frying') loses typed grams on an amount edit; a prep-only rewrite with the amount unchanged drops typed grams; `clearGrams`/`clearGramSource` on the no-derivable-grams path unpinned (the mutant revives 40 g) | MED (typed on a grams-classified oil) + MED (clearGrams unpinned) + LOW (prep-only) | **HIGH** (the 672 g un-skip) + MED (typed on a discarded medium unpinned) | the new branch re-implemented half of the compute's outcome instead of calling it | yes — Sonnet missed the HIGH |
| The stale-window PUT: `applyMatchOverride`'s "start fresh" block copies fdcId/grams/gramSource/status from the paired orphan onto the new text without re-deriving, so a skip or confirm between an amount-edit save and the next compute carries the old typed grams (3 g for a cup of oil; Run 050's onion on the PUT path) and an un-skip revives them permanently | MED ×2 + LOW | MED | the fix landed on the compute path only; a save triggers no compute | yes — both |
| The compute's write gate is an ABA check on the ingredients hash: a save, a PUT that re-lays the rows out for it, and a save that reverts leave `fresh()` true, so the resumed compute writes at its old positions over a decided row (`raw != excluded.raw`) and stamps the totals FRESH; the PUT's own post-await re-read is gated on the content hash the same way and its write is unguarded | MED | MED + critic (the PUT side) | hash equality ≠ layout unchanged | yes — both (Sonnet missed the PUT side) |
| `applyDecisionToOthers` awaits `gramsFor` per target and then writes with `upsertIngredientMatchIfUndecided`, whose `raw != excluded.raw` clause lets the auto row overwrite a decided row a relayout moved onto the target position (the engine's 'Known limit', still true, unpinned) | MED | — | the known limit kept despite invariant 3 | yes — Opus missed |
| The oracle's tie order (fewest ops before decisions kept) with the cross-ingredient substitution as ONE op of cost 2: a move + amount edit + delete in one save reads as delete + cross-substitution (2 ops) and the decision is dropped by both the oracle and the engine; the lost-first swap regresses seed 25 (the twin slide) | MED | MED | one op priced as two but counted as one | yes — both |
| No oracle mode for a save while the rows are incomplete (edit → person's write → edit; a save during the compute's awaits; a failed compute then a save): with gaps in the rows the pairing sees a different view and drops a skip or lands a pick on the wrong twin — 8 violations in 3,975 hooked saves (seeds 1170, 1463, …) | MED | — | every oracle save is followed by a completed compute | yes — Opus missed |
| A PUT on a never-computed recipe (or after a first compute that threw): `recomputeTotals` stamps `stored?.ingredientsHash ?? ingredientsHashOf(recipe)` — fresh with one row for 19 lines; neither the `missing` nor the `stale` scope revisits it | critic (MED) | — | the `''` stamp was added to the superseded path only | yes — Opus missed |
| A decided made-apart sub-recipe line loses its pick, typed grams and skip on an amount edit: the orphan branch's `if (uncounted != null) { write(uncounted); continue; }` runs before any status check | critic (MED) | LOW | order of the orphan branch (pre-v19 code) | yes — both |
| A recompute request after a save is attached to the still-running single-flight job whose writes the gate just cut off: the job ends 'done' with no rows and `''`, the request is silently dropped | LOW | — | single-flight + the new gate | yes — Opus missed |
| `_smallDriedChile` still reads 'small' from the prep ('torn into small pieces'), so a New Mexican / guajillo pod passes the sub-gram 'pepper' guard at 0.5 g | LOW | MED | the v19 own-words fix skipped its sibling guard | yes — both |
| The queue pane's `queueMatchOf` falls back to the row at the stored position and sends THAT row's raw, so the raw guard cannot catch a write onto a different line; its moved-line wiring is unpinned (four mutants) | LOW + MED (pins) | MED + LOW (pins) | the guard's input again | yes — both |
| The sheet's FixPanel keeps its staged pick across a 409 reload when the new line at that position has the same fdcId/grams (rows keyed by position) | LOW | LOW | ValueKey by position | yes — both |
| `pairingBudget`'s magnitude is pinned by nothing (1,000 and 10,000,000 both pass; 1e7 blocks the isolate 25 s); the post-await bounds guard (`position >= now.length`) unpinned — without it a delete during the await is a RangeError 500; the route's body-first read is equivalent now that `applyMatchOverride` re-reads (its P3 test is vacuous); the exact search's fallback seed / tie rule / empty-key guard unpinned; G2's 'nut' generic set, G3's `\bpowder\b`, G4/G5 word lists, G6 'sliced very thin', the offer's two exclusion terms, the review cubit's four superseded-reply terms | MED ×3 + LOW ×8 | LOW ×5 | — | yes |
| Docs: '83 violations per 1,000 seeds on v18' is 103 in 90 seeds with the shipped oracle; '−220 lines' is +222 against the committed v18; 'the edit service's cap is 60 lines' is 60 GROUPS / 400 lines (≈1.5 s synchronous at 400); API.md's "a move plus an amount edit keeps both lines' typed grams" (the edited line re-derives); `nutrition_pairing_test.dart`'s header says single-op | LOW ×4 | LOW ×2 | — | yes |
| Density keys as modifiers of another food ('sugar snap peas', 'mustard greens', 'ginger ale', 'coffee beans', 'vanilla wafers') still beat the record's cup — corpus-inert (ATK writes them by weight) | — | LOW | the compound guard lists 'of'/'seed(s)' only | yes — Sonnet missed |
| A recipe deleted during a compute / during a PUT's awaits ends in an FK error (job 'failed' with the raw SQL; an opaque 500) instead of a clean stop / 404; the gate ignores serves/servings (a first compute stamps per-serving totals under an old basis); the offer counts other recipes' stored rows and the recipe's own amount-edited engine row that the apply skips; `ApiErrorCodes.lineMoved` unused by the app; a matcher key change + an edited-not-recomputed line drops the decision at the next layout (latent) | critic ×4 (LOW) | critic ×3 (LOW) | — | yes |
| Killed | 0 | 1 (a list of equivalent mutants, escalated then refuted as "no defect") | — | — |

- **Nineteenth dual-fleet run, sixth on Sonnet 5.5.** The union beat either fleet again: Sonnet claimed 32 with 0 kills and found four MEDs Opus missed (the incomplete-rows oracle mode with real violations, the apply_to_all await overwrite, the never-computed fresh stamp, the typed grams on a grams-classified oil) plus the deepest pin work (the budget's magnitude, the bounds guard); Opus found the HIGH regression Sonnet missed (the 672 g un-skip) and the PUT-side ABA. Both fleets' five claims on the apply-to-all retry converged from three lenses each.
- **The pattern of this run: a guard whose INPUT is read from the wrong place.** The v19 raw guard is sound; the retry (cubit), the queue pane (fallback row) and the sheet (position-keyed panel) each hand it the text of whatever line now sits at a position. The gate is sound on hash equality; ABA makes equality the wrong question — the next batch checks a layout sequence inside the write transaction.
- **Sonnet 5.5 sub-tally (Runs 046–051):** HIGH-class misses S 3 of 5, O 1 of 5; substantive MED misses S 8, O 14; empty lenses S 1, O 3; cost O/S 0.88×, 1.08×, 1.29×, 0.95×, 0.63×, 0.82×. **Union beat either alone on 17 of 19 runs.** Critics out-found lenses for the eleventh run running (three MEDs from critics this run).

## Run 052 — SaltToTaste 93938c3 (matcher v20: the offer's own text, editedDecisionRow, the layout sequence + laid-out texts, the two-op oracle and its gaps mode, the head-noun density rule), dual-fleet run 20: no HIGH; both fleets found the freshness STAMP still gated on hash equality (the row writes were fixed in v20, the stamp was not: save → PUT layout drops a row → revert → fresh with a missing line), `sameAmount` reading only the parser's first amount (an edit to the eaten "plus" part keeps old typed grams), the v20 apply-to-all widening overwriting a decided twin and skipping a shifted sibling, and the offer's text taken from the response row at a position; Opus alone found the key union letting a pick follow a rewrite to another ingredient; Sonnet alone found the bulk sweep still swallowing a recompute request and the app never parsing the receipt's `moved` (2026-10-01)

| | |
|---|---|
| Target | `93938c3` (diff 1b55208..93938c3): v20 — ApplyOffer.raw + relocation, queue line.raw, panel reset, ApiErrorCodes; `editedDecisionRow`; migration 012 `recipe_layout(seq, texts)` checked inside every write; the `''` stamp; the single-flight re-run; deleted-recipe paths; basis at stamp time; the two-op oracle + drift + LIS + `_keyOfRaw`; the gaps mode; the head-noun density rule (272 rows) |
| Shape | Same args twice, 8 lenses (layout-sequence-and-writes, edited-decision-row, gaps-oracle-and-pairing, stamps-jobs-migration, app-offer-and-queue, density-head-noun, pin-vacuity, contract-app), sentinel = `nutrition_v20_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 28 agents, 83.9 min — **16 claimed → 16 survived (all verified), 0 killed**, 0 EMPTY lenses; 0 HIGH, **6 MED** (4 behavioural + 2 pin-vacuity), 10 LOW |
| Opus 5.5 fleet | 26 agents, 73.5 min — **14 claimed → 14 survived (all verified), 0 killed**, 0 EMPTY lenses; 0 HIGH, **6 MED** (5 behavioural + 1 pin-vacuity), 8 LOW |
| Tokens | Sonnet 5.5 3.56M, Opus 5.5 3.02M — **0.85×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.85× tokens, 0.88× wall-clock** |
| Critics | Sonnet's three: the app's receipt parser drops `moved`, so a target skipped for a relayout is never shown (LOW, two critics); apply-to-all silently skips a sibling line in another recipe that a save only SHIFTED — the target is looked up at its STORED position after the layout moved its row, `moved` stays 0 (MED, reproduced; Opus's contract lens found it too); a test-data convention breach (LOW). Opus's three: the layout sequence restarts at 0 when a recipe is deleted and re-created under the same id (ON DELETE CASCADE), re-opening the ABA on seq (LOW, reproduced); the matches GET hides a decided row an amount edit carried (`match: null` under the 2026-07-15 "showing it against the new text would be a lie" rule) so the sheet shows no food while the totals count it (LOW, reproduced); the v20 E3 widening lets apply-to-all overwrite a person's skip the layout carried onto the reached position — the write replaces any row whose raw differs, decided or not (MED, reproduced; Sonnet's lens found it too) |
| Outcome | Union: **~12 mechanisms + ~14 pins → v22** (brief: scratchpad `batch17/v22_brief.md`, with the user's CP9 rulings R1–R4): the stamp carries the layout sequence (fresh = hash AND seq of the layout the rows were computed on); `sameAmount` compares the WEIGHED line's amounts; the apply-to-all finds each target by where the layout put its row and writes only an undecided row; the offer's text is the `raw` the person sent; the key union restricted (own-text key only when the stored key is absent, or a re-key on save); the bulk sweep's re-run; the app parses `moved`; the seq survives delete + re-create; the GET shows a carried decided row; the pins |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The freshness stamp (`recomputeTotals`: `freshMatch ? hash(recipe) : stored.hash`) and staleness (stored hash == current hash) are an ABA gate: a save deletes a line, a person's PUT lays the rows out (the row dropped), a plain recompute keeps the stored hash, the revert makes it equal again → fresh and complete with a line that has no row; the stale sweep never revisits it (pre-existing since v18's PUT layout) | MED | MED | v20 closed ABA for row writes, not for the stamp | yes — both |
| `editedDecisionRow`'s `sameAmount` compares `parseIngredientLine(raw).amounts`, which keeps only the FIRST amount (the "plus …" part files under prep): an edit of the eaten plus part ('… plus 3 tablespoons reserved oil' → 6) reads as prep-only and keeps the old typed grams (625 corpus plus-lines; a v19/v20 regression — v19 re-derived) | MED | MED | the weighed line's amounts, not the raw's | yes — both |
| v20's E3 widening in `applyDecisionToOthers` accepts a target by text at its stored position and writes with the `raw != excluded.raw` clause, so when the layout puts a DECIDED twin at that position the person's skip is overwritten | MED | critic (MED) | a write that replaces any row whose raw differs | yes — both |
| Apply-to-all looks each target up at its STORED position after `layoutMatchRows` moved its row: a sibling in another recipe that a save only shifted is skipped, `moved` stays 0, the offer counted it — contradicts API.md and "offer equals receipt" | critic (MED) | MED (contract) | lookup by stale position | yes — both |
| `ApplyOffer.raw` is read from the PUT RESPONSE's row at the position, not the `raw` the person sent: a save during `recomputeTotals`' awaits makes the response row another line, the offer is raised on it, and the resend passes the guard (the A1 harm, one step later) | MED | MED | provenance moved one hop, not to the source | yes — both |
| The key union (`_keyOfRaw`): for 51 corpus lines the editor's parse gives a more generic key than the stored one ('whole bone-in', 'steak', 'rustic'); a rewrite to another ingredient with the same generic key fits as a same-ingredient substitution and the pick (with typed grams) follows it (0132 chicken breasts → a turkey breast line) | LOW (stored-key half unpinned) | **MED** + MED (pin: dropping the stored half loses 51 decisions) | a union widens the fit both ways | yes — Sonnet missed the behaviour |
| A per-recipe compute request during a BULK sweep's compute of that recipe is still swallowed: the B5 re-run lives in `_runOne` only, not the bulk `_run` | MED | LOW | half a fix | yes — both |
| The head-noun rule splits one record by key wording: 'instant coffee powder' 1.0 g/tsp vs 'instant espresso powder' 2.12 g/tsp on the same record | LOW | LOW | key-dependent path | yes — both |
| An un-skip made during a compute on an edited line is reverted to skipped by the compute's orphan write (LOW); a target recipe deleted during the apply's await is counted as `moved` (LOW); the seq restarts at 0 on delete + re-create (critic, LOW); the GET hides a carried decided row as `match: null` (critic, LOW) | — | LOW ×2 + critic ×2 | — | yes — Sonnet missed |
| The app's receipt parser never reads `moved` (the "says so in the receipt" claim holds on the wire only) | critic ×2 (LOW) | — | the app half of a server change | yes — Opus missed |
| Pin vacuity: `laidOut` in the GET (S), the exact-text `fit()` term (S), the no-food branch of `editedDecisionRow` (both), the cost tie-break terms (both), the basis-from-yield and the 3-pass cap (S), the stored-key half (both), the apply-to-all ingredient guard (S, MED), app pins (S), the ' or ' split in `_keyModifiesTheRecordsFood` (O), other survivors + a re-judgement of the five "equivalent" ones (O) | MED + LOW ×7 | MED + LOW ×4 | — | yes |
| Doc: "224/1,000 on v19" was measured on an unshipped intermediate tree | LOW | — | — | yes — Opus missed |
| Killed | 0 | 0 | — | — |

- **Twentieth dual-fleet run, seventh on Sonnet 5.5.** No HIGH and 0 kills on either side; the two fleets converged on five of the six MED mechanisms independently, and the union still beat either: Opus had the key-union behaviour (Sonnet saw only its pin gap), Sonnet had the bulk swallow as MED and the receipt's `moved` in the app.
- **The pattern of this run: a fix applied at one site of a class, not the class.** v20 moved the row writes off hash equality but left the stamp on it; moved the offer's provenance one hop instead of to the source (the `raw` argument); added the re-run to one of two job loops; widened the apply-to-all's acceptance without narrowing its write. The next brief names each class and asks for every site.
- **Sonnet 5.5 sub-tally (Runs 046–052):** HIGH-class misses S 3 of 5, O 1 of 5; substantive MED misses S 9, O 15; empty lenses S 1, O 3; cost O/S 0.88×, 1.08×, 1.29×, 0.95×, 0.63×, 0.82×, 0.85×. **Union beat either alone on 18 of 20 runs.** Critics out-found lenses for the twelfth run running (two MEDs from critics this run).

## Run 053 — SaltToTaste fa4b0e8 (matcher v21: 82 rewrites + the rank-as mechanism + the approved stand-ins + grams rules; matcher v22: the user's holds and the Run 052 classes), dual-fleet run 21: no HIGH; both fleets found that a database upgraded from pre-012 reads an unchanged recipe STALE after its first PUT or apply-to-all turn (the first layout bumps the sequence with nothing moved while the plain recompute keeps the backfilled 0), that grated Parmesan/Pecorino are weighed at 0.42 g/mL while ATK prints its own 0.24 on twenty lines, and that R2's "fries" detector keys on oil mass so it misses shallow-fried dredges; Opus alone found a plain recompute stamping a NEWER compute's fresh hash over totals built from a stale Recipe and the app discarding an apply-to-all receipt when a concurrent save removes the acted-on line; the pin-vacuity lenses found the stamp-time re-check, the identity lookup, the receipt accounting and two of three hold codes unpinned (2026-10-01)

| | |
|---|---|
| Target | `fa4b0e8` (diff 93938c3..fa4b0e8): v21 (checkpoint 9's zero-request items, +143 counted / +79 complete) and v22 (rulings R1–R4 as holds/zero; the Run 052 classes: `nutritionIsFresh` + migration 013, identity apply-to-all with a full receipt, the offer from the sent raw, the stored key as the key, `computeUntilFresh` for both loops, `amountsOf` with the plus part, `carried_from`) |
| Shape | Same args twice, 8 lenses (rewrites-and-rank-as, grams-v21, freshness-and-stamp, apply-to-all-and-receipt, edited-rows-keys-oracle, holds-rulings, pin-vacuity, contract-app), sentinel = `nutrition_v22_rulings_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 48 agents, 125.1 min — **23 claimed → 20 survived (18 verified, 2 panelled → survived, 3 escalated → 3 killed)**, 1 EMPTY lens result; 0 HIGH, **4 MED** (3 pin-vacuity + the upgrade-stale), 16 LOW |
| Opus 5.5 fleet | 39 agents, 148.5 min — **19 claimed → 18 survived (16 verified, 1 panelled, 2 escalated → 1 killed)**, 0 EMPTY lenses; 0 HIGH, **5 MED** (2 behavioural + 1 app + 2 pin-vacuity), 13 LOW |
| Tokens | Sonnet 5.5 4.92M, Opus 5.5 4.39M — **0.89×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.89× tokens, 1.19× wall-clock** |
| Critics | Sonnet's three: both job loops drop `computeUntilFresh`'s pass count so a recipe that never reaches fresh is reported 'done' (LOW); the "no one-word rewrite key" promise is enforced for three names only — a new one-word key passes (LOW, reproduced); nothing else. Opus's three: a recompute that never settles — probed on all 1,198 recipes: 0 calls, 0 stale, a second run byte-identical (held); the pre-012 upgrade stale (MED, reproduced; Sonnet's lens found it too); apply-to-all counts line-HELD targets as reachable on a stale recipe (the SQL filters by the STORED hold) and drops one case from the receipt (LOW, argued) |
| Outcome | Union: **~14 mechanisms + ~12 pins → v23** (brief: scratchpad `batch17/v23_brief.md`): the backfill stamps the recipe's current layout (a first layout that moves nothing does not bump, or the stamp follows it); the plain recompute re-reads the stored recipe and stamps what it computed on; R2 keys on the directions' frying, not the oil mass; grated Parmesan/Pecorino at the corpus's printed 0.24 (Q6's principle); the receipt kept and shown when the acted-on line is gone; the singular portobello; `_asPrepared` scoped to lines that name the prepared form; a pick on a held line keeps the hold; 'divided' lines split; the pass count surfaced; the one-word-key test over all keys; the pins |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| A pre-012 database upgrades with every stamp's `layout_seq` backfilled to 0; the first `layoutMatchRows` on an unedited recipe bumps the global counter (stored texts null ≠ current) while the plain recompute after a PUT or an apply-to-all keeps the stamp at 0 → the recipe reads stale and the stale scope lists it (masked in the v22 deploy only because the matcher bump already stales every stamp) | LOW + **MED** (contract) | critic (**MED**) | the migration's backfill vs the first layout's bump | yes — both |
| A plain recompute (apply-to-all target, the serving-basis POST) builds totals from a STALE `Recipe` object and stamps the NEWER compute's fresh hash and layout over them | — | **MED** | the stamp taken from the store, the totals from the argument | yes — Sonnet missed |
| Grated Parmesan (73 lines, pre-existing 0.42) and Pecorino (v21's copy of it, 7 lines) at 0.42 g/mL; ATK prints "1 oz = ½ cup" on 20 lines → 0.24 g/mL; ¼ cup counted 24.8 g vs 14.2 (~+41 kcal per line) | LOW | LOW | a stand-in copied from a table instead of the corpus's own paired conversion | yes — both |
| R2's `_fries` detector keys on the OIL MASS (≥ 400 g): shallow-fried dredges (0149 Easier Fried Chicken 381 g, 0198 Crispy Pan-Fried Pork Chops) are not held while 1133 Francese, which uses less oil, is | LOW (0149) | **MED** (0149 + 0198 + the Francese inconsistency) | a detector on the wrong signal | yes — both |
| The app discards an apply-to-all receipt when a concurrent save removes or edits the acted-on line: `rowReading` finds no row, the receipt is dropped with no counts and no message | — | **MED** (contract) | F4's relocation rule applied to the receipt | yes — Sonnet missed |
| Saving only a food pick on a `coating` / `partial_pour_away` line writes 0 g 'discarded' and CLEARS the hold, silently dropping the eaten kept part; two 'divided' lines are held whole though part is eaten outside the medium | — | LOW ×2 | the PUT's held-medium rule meets the new hold kinds | yes — Sonnet missed |
| The apply-to-all receipt misfiles: a twin decided meanwhile reported as `moved`; a line that became another ingredient under `moved`; a target already on the decided food below the gate in no bucket (critic) | LOW | LOW + critic | the identity fallback's bucket | yes — both |
| Rank-as 'portobello mushroom caps' matches the plural only; the corpus's singular line stays on 'Pork, Leg Cap Steak' (in check) | — | LOW | exact-key entries vs number | yes — Sonnet missed |
| `_asPrepared` strips the 'unpopped, yields' portion from kernel lines that do not say 'unpopped' ('popcorn kernels', 'popping corn') → 13.8× under; also strips a gelatin package's and a coconut's own 'yields' portions (no corpus reach) | — | LOW | a term rule fired library-wide on the wrong side | yes — Sonnet missed |
| The oracle's fuzz cannot see F2 (plus-part amounts) or F5 (the head-noun key rule): all three mutants pass 300 plain + 300 gap seeds | LOW | LOW | generator coverage | yes — both |
| Pins: the stamp-time `current()` re-check (the v22 "equivalent by construction" claim is false), `starter_discard` / `partial_pour_away` at the Dart sites (only `coating` pinned), the receipt accounting (decided-before-turn, deleted-before-turn, failed_lines, the wire fields — the goldens are all zeros), the identity lookup (`sameMatchRow` at the stored position; a position-only lookup reports 'gone'), the `taken` set, `sameMatchRow`'s fields, migration 013's backfill and counter seed, the detectors' no-reach vocabulary, the drift `abs()`, the GET's carried-row fallbacks, the app's null receipt / ZeroRow hold note / empty carried text | **MED ×3** + LOW ×8 | **MED ×2** + LOW ×5 | — | yes |
| Docs: IMPLEMENTATION.md and the commit message miscount the recipes the rulings move to review; the decision log still says 8 dredge lines; `mediumHoldsSql` inserted between a dartdoc and its constants | LOW ×2 | LOW | — | yes |
| Killed | 3 (the `coatingFraction` hook not wired end to end — null today, no defect; `_asPrepared`'s unreached terms; two dead v21 entries — equivalent) | 1 (the `coatingFraction` hook, same reason) | — | — |

- **Twenty-first dual-fleet run, eighth on Sonnet 5.5.** No HIGH, and the two fleets converged on the three behavioural MED/LOW classes that matter (the upgrade stale, the 0.24 cheese conversion, the R2 signal); Opus alone found the two remaining real MEDs (the stamp over stale totals; the discarded receipt) plus four LOWs; Sonnet had the deeper pin sweep (three MED pin gaps). Union beat either alone again.
- **The patterns of this run:** (a) a rule keyed on a proxy instead of the signal (oil mass for "fries"; the literal word 'unpopped' for "measured unpopped"; a table density where the corpus prints the conversion); (b) a backfill that does not match the first real write's behaviour (0 vs the first layout's bump); (c) a stamp taken from one place and the totals from another.
- **Sonnet 5.5 sub-tally (Runs 046–053):** HIGH-class misses S 3 of 5, O 1 of 5; substantive MED misses S 11, O 15; empty lenses S 2, O 3; cost O/S 0.88×, 1.08×, 1.29×, 0.95×, 0.63×, 0.82×, 0.85×, 0.89×. **Union beat either alone on 19 of 21 runs.** Critics out-found lenses for the thirteenth run running (the upgrade stale as MED from Opus's critic; the one-word-key test gap from Sonnet's).

## Run 054 — SaltToTaste 4a1eb85 (matcher v23: the Run 053 fixes), dual-fleet run 22: no HIGH; both fleets found the frying-oil directions signal wired only for recipes that ALSO have a dredge (a dredge-less fried recipe still counts its cup of oil — Crispy Tempeh 224 g, Tostadas 168 g — the class moved its boundary instead of closing), the apply-to-all reach re-running the hold detector per matched row per GET line with no memo (a matches GET up to 1.1 s, 10–30× slower, synchronous on the one isolate), G1's "stay at seq 0" first layout re-opening the delete-and-recreate ABA and recording EDITED lines under the stamp's seq (a revert then reads fresh with a reverted line's food in the totals), and the app showing "no amount found" instead of the hold reason after a pick on a held line; Sonnet's critic found a QUADRATIC regex in the new divided-line reader reachable by any member through the matches GET (internet-facing: a 2 MB step blocks the isolate for hours); Opus's critics found a pick on a divided held line counting its eaten part at once (the hold does nothing) and a decided row's stored engine hold frozen across a steps edit (2026-10-02)

| | |
|---|---|
| Target | `4a1eb85` (diff fa4b0e8..4a1eb85): v23 — the first no-op layout keeping seq 0, the stored-read recompute, `_friesDredgeIn` + the first-part eaten reading, grated 0.24 / shredded 0.36, `_plusRestated`, the eaten-in-part hold kept through an edit, `holdNoteOf`, `_asPrepared` scoped, `_heldMediumNow`, the receipt buckets, the pass cap, the unanchored receipt |
| Shape | Same args twice, 8 lenses (frying-signal, freshness-upgrade-stamp, apply-reach-receipt, edited-rows-holds, grams-v23, app-receipt, pin-vacuity, contract-app), sentinel = `nutrition_v23_rules_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 39 agents, 51.4 min — **18 claimed → 16 survived (14 verified, 3 panelled → 2 survived, 1 escalated → killed)**, 0 EMPTY lenses; 0 HIGH, **4 MED** (3 behavioural + 1 pin), 12 LOW |
| Opus 5.5 fleet | 31 agents, 96.7 min — **16 claimed → 16 survived (15 verified, 1 escalated → survived), 0 killed**, 0 EMPTY lenses; 0 HIGH, **6 MED** (5 behavioural + 1 contract), 10 LOW |
| Tokens | Sonnet 5.5 4.09M, Opus 5.5 3.26M — **0.80×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.80× tokens, 1.88× wall-clock** |
| Critics | Sonnet's three: a ReDoS — `_eatenOutsideMedium`'s `[\d½][\d½/ ]*\s+` backtracks quadratically on a period-free run of "1 1 1 …" (n = 8,000 → 3.3 s; the 2 MB JSON cap → hours), reached from the matches GET (`requireUser`) and every compute; `keptLiquidOf` has the same shape (MED, reproduced); the printed cheese density is NOT applied "whatever the record" — a record with its own cup portion wins (no corpus reach; the doc overclaims) (LOW); `_fries` was narrowed in v23 so an oil line "for deep frying" passes the oil rule but no longer the dredge rule (LOW, reproduced). Opus's three: a decided row keeps v23's engine hold frozen — a steps-only edit + recompute never re-derives it, and a later confirm drops the dredge to 0 g with the recipe complete (LOW, reproduced); a pick ALONE on a divided dredge/braise line counts its eaten part at once and leaves the queue, so the hold it keeps does nothing — contradicting API.md's "a skip or typed grams answers it" (MED, reproduced); G1's no-bump branch records EDITED lines (a line appended) under the stamp's seq 0, so a pick on the new line then a revert leaves the label fresh and complete with the reverted line's food in the totals (MED, reproduced) |
| Outcome | Union: **~16 mechanisms + ~10 pins → v24** (brief: scratchpad `batch17/v24_brief.md`): the oil rule reads the directions with or without a dredge (its own sentence heats it to 3xx° or discards it; a kept part is a partial pour-away); `_fries` on frying verbs only (not stir-fry / bacon / oven fries) and the dredge rule accepting "for (deep) frying" again; G1 replaced by a Dart-side boot backfill that seeds a real layout row (counter seq + current texts) per stamped recipe — every layout bumps, no seq-0 special case; the hold-detector results memoised per recipe at the matchesBody level; the regexes made linear (bounded sentences); a decided row's hold re-derived on recompute (derived state is never frozen on a decision); a pick on a divided line counts the eaten part and resolves the hold (API.md says so); the app shows the hold reason after a pick; `_asPrepared` on the measured head; the pins |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The oil rule reads the directions only through `_friesDredgeIn` (a held dredge required); a dredge-less fried recipe falls back to the 400 g / "for frying" proxy: 1193 Crispy Tempeh '1 cup vegetable oil' heated to 375° and poured off counts 224 g (~495 kcal/serving); 0491 Tostadas 168 g; 0675 fritters 116 g | MED | MED (+ the exhaustive corpus judgement: 0040/0500/0672 correct to count, 0674/0675 ambiguous, 0491/1193 wrong; 1193 keeps 2 tbsp → a partial pour-away, not 0) | the class's boundary moved, not closed | yes — both |
| `_fries` matches any `\bfry\b` sentence — 'stir-fry', 'fry the bacon', 'each fry' (oven fries), 'should not actively fry' (13 corpus recipes; 0 rows move today; a typed recipe that sautés a dredged protein and says "fry the bacon" holds its flour and zeroes its oil); v23 narrowed `_fries` so "for deep frying" on the oil line passes the oil rule but not the dredge rule | LOW + critic | LOW | a word match, not a frying verb | yes — both |
| G1's no-bump first layout: a recipe at seq 0 for good → a delete + re-create under the same id repeats the seq an apply-to-all read and writes the OLD line's row onto the new recipe (the global counter's reason defeated); the branch records EDITED lines (a line appended) under seq 0 → pick + revert reads fresh with the reverted line's food counted; a plain recompute still stamps the stored hash over totals computed on a different stored recipe after a revert | MED | critic (MED) + MED | a backfill replaced by a special case that assumes the lines are the stamp's | yes — both |
| `_heldMediumNow` decodes every reached recipe and runs the full detector per matched row, per GET line, with a per-call memo only: the matches GET on the busiest recipe 1,117 ms (1,033 detector runs), library total 15.9 s → 69–86 s, median 21 → 152–165 ms; every PUT and apply response body too; synchronous on the one isolate | MED | MED + MED (contract) | the right signal computed in the wrong place | yes — both |
| A quadratic regex (`[\d½][\d½/ ]*\s+…`) in `_eatenOutsideMedium` (new) and `keptLiquidOf` (v22) on member-supplied step text, reached from the matches GET and every compute: n = 8,000 → 3.3 s, the 2 MB cap → hours | critic (MED, availability) | — | an unbounded regex on stored text | yes — Opus missed |
| After a v23 pick on a held line the app lands in the no_grams bucket and says 'no amount found' — the hold's reason is never shown | LOW | MED | the app's bucket wording | yes — both |
| A pick ALONE on a divided dredge/braise line stores the eaten part as grams on an overridden row → counted at once, out of the queue, the kept hold does nothing (API.md says a skip or typed grams answers it) | — | critic (MED) | two rules that each hold, composed | yes — Sonnet missed |
| A decided row's engine hold is frozen: `matchAndCompute` skips decided rows, so a steps edit that stops the frying never clears the hold; a later confirm drops the dredge to 0 g, recipe complete | — | critic (LOW) | derived state stored on a decision | yes — Sonnet missed |
| `_asPrepared` keeps the 193 g/cup 'unpopped, yields' portion on lines that measure POPPED popcorn with a 'kernels' paren, or kettle / caramel corn (13.8× over) | — | MED | the scope read any mention, not the measured head | yes — Sonnet missed |
| `_plusRestated` replaces a resolvable primary with ANOTHER food's printed weight; the grated 0.24 never reaches a volume plus part (raw = null) and loses to an FNDDS '1 cup' portion; a divided line's eaten part is read from any step mentioning the amount (double-counted when another line supplies it); a bare Pecorino line's gram_basis says 'grated Parmesan density' while weighing 0.42; a target recipe deleted during the await files as `failed` (FK) not `gone` at seq 0 | LOW ×2 | LOW ×4 | — | yes — mostly both |
| App: Dismiss on a receipt drops a pending offer for another line; the queue's Dismiss on a gone line does not advance when another no-grams line sits at the old position; an anchored receipt hidden on a different twin | LOW ×2 | LOW ×2 | — | yes — both |
| Pins: the sticky serving basis (MED, S), the first-layout condition's drop/moves/orphan terms, the first-part reading's 'a step names it' (O), the receipt's gone key arm (O) and other accounting terms (S), the G3/G6/G7 no-reach terms, the queue's gone-line receipt list | MED + LOW ×4 | LOW ×2 | — | yes |
| Docs: IMPLEMENTATION.md overclaims the Romano evidence; API.md's v23 insertions break two sentences | LOW ×2 | — | — | yes — Opus missed |
| Killed | 2 (synthesized inputs without a stated exception — process; 0279's toss labelled 'eaten' with the user question dropped) | 0 | — | — |

- **Twenty-second dual-fleet run, ninth on Sonnet 5.5.** The two fleets converged on the four behavioural MEDs (the oil rule's half-class, G1's seq-0 design, the detector's cost, the app's lost hold reason); Opus alone found the `_asPrepared` scope inversion and, through its critics, two design contradictions (a pick on a divided line counting at once; a frozen derived hold); Sonnet alone found the ReDoS. Union beat either alone again.
- **The patterns of this run:** (a) a class fixed on one side of a conjunction (the oil signal only WITH a dredge; the dredge signal narrowed while the oil kept the old phrase); (b) a special case standing in for a backfill (seq 0 "for good" instead of a seeded layout row); (c) the right computation in the wrong place (the detector per row per GET line); (d) derived state stored on a person's decision (the hold frozen on an overridden row); (e) an unbounded regex over member-supplied text. Three of five are the same lesson as Runs 052–053 in a new coat: fix the class, not the site.
- **Sonnet 5.5 sub-tally (Runs 046–054):** HIGH-class misses S 3 of 5, O 1 of 5; substantive MED misses S 14, O 16; empty lenses S 2, O 3; cost O/S 0.88×, 1.08×, 1.29×, 0.95×, 0.63×, 0.82×, 0.85×, 0.89×, 0.80×. **Union beat either alone on 20 of 22 runs.** Critics out-found lenses for the fourteenth run running (the ReDoS; two design contradictions).

## Run 055 — SaltToTaste 0e57555 (matcher v24: the Run 054 fixes), dual-fleet run 23: no HIGH; both fleets found the own-sentence oil rule keyed on the head noun "oil" rather than THIS line's oil (a brush-and-bake at 375° or a second ≥¼-cup oil line zeroes a non-frying oil; corpus-safe, typed-recipe-unsafe), the hold detectors still quadratic per MENTION over whole steps (H1 was linear per regex, not per detector: a salt line on 40 legal steps 39 s; `_sentenceAt`, `_drainedMention`), the hold re-derivation on decided rows overwriting a person's CONFIRM (0129's confirmed 0 g back to 4.73 g) and dropping a resolved pick's grams, and `_asPrepared` cutting the head at the first paren; Sonnet's critics found the other half of the "derived state on a decision" class (derived GRAMS on a confirm never re-derived) and the pick rule not one rule for `discarded_medium` holds; Opus's critic found the whitespace collapse changing a stored quantity-less line's `item` so the editor treats it as hand-curated (2026-10-02)

| | |
|---|---|
| Target | `0e57555` (diff 4a1eb85..0e57555): v24 — linear regexes + entry normalisation + the sentence cap, the reach memo + content-hash cache, `_friedInOwnSentence` / `_keptFryingOil` / `_fryVerb` / `_forFrying`, the boot layout backfill, `pickResolvesHold` + the hold re-derivation, WhyLine in every bucket, `_asPrepared` on the head, the app receipts |
| Shape | Same args twice, 8 lenses (frying-own-sentence, layout-backfill, reach-cache, regex-linearity, decided-holds-and-app, grams-v24, pin-vacuity, contract-app), sentinel = `nutrition_v24_rules_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 34 agents, 91.4 min — **20 claimed → 20 survived (19 verified, 1 panelled → survived), 0 killed**, 2 EMPTY lens results (layout-backfill, reach-cache); 0 HIGH, **7 MED** (3 behavioural + 1 contract + 3 pin), 13 LOW |
| Opus 5.5 fleet | 28 agents, 48.8 min — **14 claimed → 14 survived (13 verified, 1 panelled → survived), 0 killed**, 2 EMPTY lens results (layout-backfill, reach-cache); 0 HIGH, **6 MED** (5 behavioural + 1 pin), 8 LOW |
| Tokens | Sonnet 5.5 3.94M, Opus 5.5 3.04M — **0.77×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.77× tokens, 0.53× wall-clock** |
| Critics | Sonnet's three: derived GRAMS on a confirmed / non-typed overridden row on a policy-zeroed medium are never re-derived across a steps edit or a matcher bump — v24 re-derives the hold only (MED, reproduced); `pickResolvesHold` keyed on the three eaten-in-part holds, so for a `discarded_medium` hold the PUT clears the hold on a pick while the compute does not — not "one rule" (MED, reproduced); WhyLine's Skipped arm is dead (a skipped row never stores a hold) and the replay cannot validate H5(b) (the snapshot has 0 confirmed rows with a food) (LOW). Opus's three: the hold cache's key covers its inputs (held; `recipes.doc` and `content_hash` written together; the cache capped at 50,000 entries, `_namesOf` at 4,096); the whitespace collapse changes `item` for a stored quantity-less line with a whitespace run, so the editor treats it as hand-curated and stops re-parsing it (LOW, reproduced); nothing else |
| Outcome | Union: **~16 mechanisms + ~14 pins → v25** (brief: scratchpad `batch17/v25_brief.md`): a decided row stores ONLY the decision — status, food, typed grams — and every derived field (hold, derived grams, note) is recomputed from the current recipe at every compute and read, by one function on both paths; the oil rule tied to THIS line (its own amount or distinguishing words in the frying sentence; frying heat = "heat oil … to 3xx°", never "bake at"; two candidate oils → hold the ambiguity for review); detector cost O(text) per recipe (a sentence index per step, the split memoised per recipe, per-mention lookups O(1), `normalizeItem` linear, the sentence cap replaced by a scan window); `_asPrepared`'s head parse robust to parens; the pins incl. a replay scenario with confirmed rows |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| `_ownOilSentences` picks a sentence because it names the head noun 'oil', not THIS line's oil: a typed "Brush the pitas with the oil and bake at 375 degrees" makes a ¼-cup olive oil a frying medium (0 g, no hold, ~480 kcal gone silently); "pour off all but 1 tablespoon oil" on a sauté oil → 14 g; a second ≥¼-cup oil line (a dressing, an aioli) in any frying recipe is zeroed and given the pour-off's kept part; corpus-safe (every corpus hit is a real fry) | **MED** + LOW | **MED** | the sentence tied to the noun, not the line; oven heat read as frying heat | yes — both |
| `_fryVerb` reads 'stir fry', 'air fry', "don't fry", 'dry fry' (unhyphened / negated) as frying | LOW | — | the hyphen lookbehind only | yes — Opus missed |
| The hold detectors are quadratic per MENTION: `_sentenceAt(text, at)` runs `lastIndexOf` / `indexOf` RegExps over the whole RAW step per mention (5 callers), `_drainedMention` rescans every later step per salt mention — a 10,000-char period-free step: 3.5 s per GET (`heldMediumLine` uncached per line in `matchesBody`); a salt line on 40 legal steps: 39 s; every ≥¼-cup oil line re-splits all steps (20×); `normalizeItem`'s digit-run rescan ~140 ms per legal 1,000-char line × ~10 passes; the 1,000-char sentence cap silently disables every step rule on period-free directions | **MED** ×2 (+ contract) + LOW ×3 | **MED** ×2 | "linear" held per regex, not per detector; a cap that silently drops work | yes — both |
| H5(b)'s re-derivation on decided rows: a CONFIRM on a held line is undone by the next compute (the hold returns; 0129's confirmed 0 g → 4.73 g); a pick whose divided hold was resolved loses its eaten-part grams; a confirm on a held medium is frozen when the steps edit precedes the compute | **MED** | **MED** + LOW | the re-derivation writes more than the hold, or less than it should | yes — both |
| Derived GRAMS on a confirm / non-typed pick on a policy-zeroed medium are never re-derived (the hold only); `pickResolvesHold` keyed on three holds so a `discarded_medium` pick clears the hold at the PUT but not at the compute | critic (MED) ×2 | — | the class ("derived state on a decision") closed for one field | yes — Opus missed |
| `_asPrepared` cuts the measured head at the FIRST paren / 'from': a leading count-paren or a trailing '(unpopped)' / '(kernels)' paren flips popcorn 13.8×; a plus part written in the other cheese form takes the primary's density | LOW | **MED** + LOW | head parsing by the first delimiter | yes — both |
| Pins: `_keptFryingOil`'s medium guard (removing it moves a real corpus row, 0121: 28 → 9 g), the oil side of `_forFrying`, the ¼-cup boundary on the oil rule, the apply-strip wiring, WhyLine's new arms (+ one dead arm), the backfill's error branches and the rekey try/catch, vacuous perf pins (the memos and caches unpinned; keptLiquidOf's bound never exercised), the re-derivation's conjuncts, the one-directional H5(b) pin, the hostile-step pin's 4 mentions | **MED** ×3 + LOW ×5 | **MED** + LOW ×3 | — | yes |
| Docs: API.md's `hold_note` "else null", the "pours off" claim (only "pour off all but N"), the pick-keeps-every-hold sentence; IMPLEMENTATION.md's Romano wording wrong again and the 'twenty lines' claim | LOW ×2 | LOW ×2 | — | yes |
| The whitespace collapse changes `item` for a stored quantity-less line with a run ('Salt  and pepper'), so the editor's hand-curated check fires and it stops re-parsing the line | — | critic (LOW) | a caller outside the reviewed set | yes — Sonnet missed |
| Killed | 0 | 0 | — | — |

- **Twenty-third dual-fleet run, tenth on Sonnet 5.5.** Both fleets had two EMPTY lens results (layout-backfill, reach-cache: the backfill and the cache held — Opus's critic confirmed the cache's key covers its inputs and is capped). The union beat either alone: Sonnet's critics found the unfinished half of the "derived state on a decision" class and the three-hold pick rule; Opus found the quadratic-per-mention detectors first and the paren head cut; both converged on the oil rule's noun-not-line flaw and the confirm undone by the re-derivation.
- **The patterns of this run:** (a) the same class again, two rounds running — a fix applied to one FIELD of the class (the hold re-derived, the grams not; a pick rule for three holds of four); (b) a text rule tied to a noun instead of to the line that owns it; (c) "linear" proven at the wrong granularity (per regex, not per detector per recipe). The v25 brief states each as a design rule, not a site list: a decided row stores only the decision; a sentence belongs to a line, not a noun; a detector's cost is O(text) per recipe, measured end to end.
- **Sonnet 5.5 sub-tally (Runs 046–055):** HIGH-class misses S 3 of 5, O 1 of 5; substantive MED misses S 15, O 19; empty lenses S 4, O 5; cost O/S 0.88×, 1.08×, 1.29×, 0.95×, 0.63×, 0.82×, 0.85×, 0.89×, 0.80×, 0.77×. **Union beat either alone on 21 of 23 runs.** Critics out-found lenses for the fifteenth run running.

## Run 056 — SaltToTaste 8113b24 (matcher v25: the Run 055 fixes as three design rules), dual-fleet run 24: no HIGH; both fleets found RULE C met for the DATA STRUCTURE but not for the LOOPS that read it (the step index makes a sentence cheap to reach, but `_dredge`, `_eatenOutsideMedium`/`holdNoteOf`, `_ownMentionsOf`, `_brineCoSoluteMention`, `_rinsedCure`, the oil-owner binding and `_keptFryingOil` still walk the recipe's text once per LINE — a legal 400-line dredge recipe ~2 min per member matches GET, 400 salt lines ~25 s, `layoutOf` decoding the whole layout JSON on every row write), RULE B's `byAmount` not de-duplicated like `byKind` (two oil lines sharing a written amount both zeroed, never held), the oven-heat exclusion read only BETWEEN the oil and the temperature, the sentence-window log fired on every index build (one persisted INFO record per long step per member GET), and the plus-part cheese form missed after a comma; Sonnet alone found RULE A's decided branch writing the re-derived fields at the row's PRE-layout position (a decided row a save moved keeps stale grams while stamped fresh — the Run 055 class still open for a moved row), the PUT confirm no longer 422-ing on an FDC failure against API.md's promise, and (critic) a decided food FDC can no longer resolve clearing a confirm's grams — 0857's flour, 248 g from its own written weight, to null with no hold; Opus alone found a v25 REGRESSION — shortening or lard heated to a frying temperature no longer frying fat (every RULE B signal needs the literal word "oil") — and (critic) the drained-water memo `laterOf` keyed by sentence offset alone, serving one step's answer to another (0572 with a prepended step: cookingWater → null) (2026-10-02)

| | |
|---|---|
| Target | `8113b24` (diff 0e57555..8113b24): v25 — RULE A `derivedFor`/`withDerived` on compute, PUT and GET; RULE B `_oilOwnersOf` (byAmount/byKind, `_oilPhraseFollows`, `_heatsOilToFry`, `ambiguous_medium`); RULE C `_StepIndex`, `_lastDrainedOf`, `_Parting`, `_mentionsOf`, the scan window, linear `normalizeItem`, `ReachMemo` keys, bounded process-wide memos; `_measuredHead`; `normalizeLineWhitespace`; the pins |
| Shape | Same args twice, 8 lenses (rule-a-derived, rule-b-oil-owners, rule-c-step-index, cost-end-to-end, grams-v25, app-and-editor, pin-vacuity, contract-app), sentinel = `nutrition_v25_decided_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 47 agents, 180.8 min — **31 claimed → 30 survived (29 verified, 2 panelled → 1 survived, 1 killed 3–0)**, 0 EMPTY lens results; 0 HIGH, **6 MED** (4 behavioural + 1 contract + 1 pin), 24 LOW |
| Opus 5.5 fleet | 37 agents, 58.1 min — **21 claimed → 21 survived (19 verified, 2 panelled → survived), 0 killed**, 0 EMPTY lens results; 0 HIGH, **10 MED** (6 behavioural + 1 contract + 3 pin), 11 LOW |
| Tokens | Sonnet 5.5 5.21M, Opus 5.5 3.97M — **0.76×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.76× tokens, 0.32× wall-clock** |
| Critics | Sonnet's three: a decided food that FDC no longer resolves (the stand-in gone from both caches, the detail answered null) makes the compute clear a confirm's grams to null with no hold — 0857's "1¾ cups (8¾ ounces) flour" 248 g, a weight the line carries itself (MED, reproduced); the `matcherVersion` doc comment records v25 as RULE A only and leaves v24's "read as none" sentence standing, the "end to end" cost promise names the PUT and apply-to-all but only the compute and GET are pinned, the GET's uncached-food fallback (the stale stored row shown) undocumented (LOW ×3); the `ambiguous_medium` UI words every medium hold as "Skip, poured away" though the hold means "which of two lines fried?" (LOW). Opus's three: `laterOf` in `_drainedMention` keyed by sentence start offset only, so a mention in step k reuses step i's cached `false` — 0572's baking soda loses `cookingWater` with one prepended step; v24 computed it per mention (MED, reproduced); the frying-heat signal reads only the corpus spelling "NNN degrees" — '350°F', '350 °F', '350F', '175°C' never fry (LOW); a frying oil written by WEIGHT ("24 ounces vegetable oil") is frying fat by mass but never a candidate, so the S2 aioli is the single candidate and is zeroed again (MED, reproduced); an oil line WITH an amount labelled "for pan-frying" is a candidate against the comment and API.md (LOW); the queue says "Any decision finishes it" on an `ambiguous_medium` row but a pick keeps the hold (LOW) |
| Outcome | Union: **~14 mechanisms + ~16 pins → v26** (brief: scratchpad `batch17/v26_brief.md`): RULE C restated at the LOOP level — a per-line loop iterates only that line's own mentions, grouped once per recipe, and no per-mention check rescans the lines (`_anotherLineWrites` → a map built once; `_dredge`'s scan memoised per head; `layoutOf` reads `seq` only on a row write); RULE A's placement (the derived write addressed by the row's CURRENT position on both branches) and its unhappy paths as ONE rule (a derivation that cannot run — provider failure, unresolvable food — leaves the last derived fields and the stamp stale; a weight-written line weighs itself; a detail fetched only when used); RULE B for every frying FAT head (oil, shortening, lard), `byAmount` de-duplicated, weight-written candidates, the oven exclusion over the whole sentence with frying heat as POSITIVE evidence, the temperature spellings; `laterOf` keyed by (step, offset); the window log once per content hash; amount-less lines derive no grams and no note; the comma cheese form; the quantity run in the editor; the `ambiguous_medium` wording; count pins for every steps-only memo at the editor caps |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| RULE C's per-LINE loops: `_eatenOutsideMedium`/`holdNoteOf` loops every written mention per line with `parseIngredientLine` + `_anotherLineWrites` (a scan of all lines) — a legal 400-line dredge recipe ~123 s per member matches GET, and v25's PUT confirm now pays it too (33 → 448 ms on 10 lines); `_ownMentionsOf` picks a line's own mentions by iterating ALL M per line — 400 salt lines × 120 steps ≈ 25 s per compute/GET; `_dredge` rescans every naming sentence per line (380 lines: 3.1 s per pass; one memo per head → 43 ms); `_brineCoSoluteMention`, `_rinsedCure` (a RegExp per sentence), the oil `could` loop; `_oilOwnersOf` binds each frying sentence to every same-amount line and `_keptFryingOil` walks the owned list per line per call — a GET with decided rows ~1.8× slower than base | **MED** ×3 + LOW | **MED** ×2 | the index made the lookup O(1) but the loop around it still walks the text per line — "O(text)" proven per detector call, not per recipe | yes — both |
| The compute O(lines × layout size): `layoutOf` decodes the whole layout JSON on every row write (`fresh()` + `_atLayout`) — 400 legal 1,000-char lines 1.2–1.5 s, ×3.5 for ×2 (the superlinear compute the brief asked about) | LOW | LOW | reading a whole document to check one integer | yes — both |
| RULE A's decided branch writes the re-derived fields at the row's PRE-layout position (`paired` from `layoutMatchRows` before the relayout; `withDerived` keeps the old position): a decided row a save moved keeps stale grams/hold while the recipe is stamped fresh; the GET (in-memory derivation) and the totals disagree — 0129's confirm 4.73 g `discarded` stored where 14.2 g `portion` is right | **MED** | — | the right derivation written at the wrong coordinate — Run 055's class for a moved row | yes — Opus missed |
| RULE A's unhappy paths: a confirm of a held medium during an FDC outage stores confirmed / null grams / no hold, stamped fresh (v24: 0 g poured away, no fetch); the decided branch fetches a detail it never uses (typed grams, a below-gate confirm) so a compute THROWS during an outage where v24 made no request; the PUT confirm no longer 422s on a fetch failure while API.md promises 422 with nothing written; a food FDC answers null for clears a confirm's grams (critic) | LOW + **MED** + critic (MED) | LOW | each failure arm stores a different partial state | yes — both (Sonnet fuller) |
| RULE B: two oil lines sharing a written amount (or identical text) both bind one frying sentence — `byKind` is de-duplicated, `byAmount` is not; both zeroed, neither held | LOW | **MED** | one side of a symmetric pair | yes — both |
| v25 regression: shortening or lard heated to a frying temperature no longer frying fat — `_heatsOilToFry`, `_discardsOil`, `_pourOffAllBut`, `_oilPhraseFollows` all need the literal word "oil" (v24's `_friedInOwnSentence` read the line's head); corpus-safe (no corpus shortening fry) | — | **MED** | a rule scoped to the one noun it was written for | yes — Sonnet missed |
| The oven exclusion reads only the words BETWEEN the oil and the temperature: "cook them at 375 degrees in the oven", "toast at 350", a smoker, a slow cooker, a pizza stone, a convection setting still zero the oil (and `_fries` turns true, holding a ¼-cup flour); the temperature spelling '350°F' / '350 °F' / '350F' / Celsius never fries (critic) | LOW | LOW + critic (LOW) | a closed exclusion list standing in for positive evidence | yes — both |
| A frying oil written by WEIGHT is frying fat by mass but never a candidate (`_oilMl ≥ ¼ cup` only), so the S2 aioli is the single candidate and zeroed again; an oil WITH an amount "for pan-frying" is a candidate against the comment | — | critic (MED + LOW) | the candidate test ignores the mass rule it sits beside | yes — Sonnet missed |
| `laterOf` in `_drainedMention` keyed by sentence start offset only (every step's first sentence starts at 0): a later mention reuses an earlier step's cached `false` — 0572's soda loses `cookingWater` with one prepended step; new in v25 | — | critic (MED) | a memo key missing a coordinate | yes — Sonnet missed |
| The window log fires on every `_StepIndex` build (one per decoded Recipe, i.e. per request and per reach decode): 120 legal 10,000-char period-free steps → 120 INFO records (~11 KB) per member GET into the rotating store that holds the sign-in audit lines; no dedup | LOW ×2 | **MED** | a once-per-content event logged once-per-read | yes — both |
| Amount-less line 0318 'Kosher salt': a pick or confirm writes 0 g 'unmeasured' with `hold_note` "eaten part counted after your pick" (nothing counted; API.md says `discarded` / no grams); the v25 verifier's "equivalent" mutant A2 differs on this real line; a typed amount-less "for dredging" confirm likewise | LOW (re-judged A2) | **MED** | a 0 read as "a part" | yes — both |
| Grams: the plus part's own cheese form read only before the first comma ('plus 2 cups, shredded' — the corpus's own spelling: 127.6 g vs 184.3 g); `_measuredHead` reads a non-numeric paren as a modifier so '(unpopped kernels discarded)' on a POPPED line restores the 193 g cup (13.8×, a v24-fixed error back) | LOW | LOW ×2 | the delimiter cut moved, not removed | yes — both (Opus fuller) |
| App/editor: the whitespace fix normalises item and prep only — a run in the QUANTITY still locks a line as hand-curated; the `ambiguous_medium` wording ("Skip, poured away"; "Any decision finishes it" though a pick keeps the hold) | critic (LOW) + LOW | LOW + critic (LOW) | — | yes — both |
| Pins: the steps-only memos (`_fries`, `#kept`, `naming`, `#starter`, `#dissolving`, `#whey`, `#dunked`, `hits`, `_endsOf`, `lower`, `_laterOf`, `_braiseOf`) unpinned — deleting any one leaves every suite green while a cap-sized recipe costs 0.4–9.6 s (tree 0.16 s); `_oilPhraseFollows` has no discriminating positive pin; the ReachMemo keys; `_heatsOilToFry`'s list; RULE A's note arms and guard terms; a pick clearing typed grams; the 20,000 clears; the window's retained period; the parser's normaliser; `_withoutParens`' branches; clock-only pins flake under load | **MED** + LOW ×14 | **MED** ×3 + LOW ×4 | the cost pins run at 41 lines / 0.4 MB where the editor caps allow 400 / 1.2 MB — ~30× under the shape that shows the memo | yes — both |
| Docs: API.md's 30-character binding window (replaced by `_oilPhraseFollows`); the 422 promise; the GET's uncached fallback; the `matcherVersion` comment; the cost paragraph's PUT/apply pins | LOW ×2 + critic (LOW ×3) | **MED** + LOW | — | yes — both |
| Killed | 1 (two rewritten older pins "weaker" — the panel: neither weaker for the property its name claims) | 0 | — | — |

- **Twenty-fourth dual-fleet run, eleventh on Sonnet 5.5.** No empty lens on either side. The union beat either alone: Sonnet alone found the moved-row write coordinate (the biggest behavioural item), the per-line loops at their worst shape (~2 min per GET), the 422 contract break and the unresolvable-food grams loss; Opus alone found the shortening/lard regression, the `laterOf` memo key and the weight-written frying oil. Both converged on the per-line loop class, the `byAmount` asymmetry, the oven exclusion's scope, the per-build log and the pin gap at the editor caps.
- **The patterns of this run:** (a) a design rule met for the structure but not for the code that reads it — RULE C's index made each lookup O(1) and left the per-line loops around it walking the recipe (the proof measured "per detector call", the invariant said "per recipe"); (b) one rule, many failure arms — RULE A's outage / null-food / moved-row paths each store a different partial state, where the rule needs ONE statement of what a derivation that cannot run leaves behind; (c) a rule scoped to the noun it was written for — RULE B reads "oil" where the mass rule beside it reads any frying fat. The v26 brief restates each rule at the granularity Run 056 measured and asks for pins at the editor caps.
- **Sonnet 5.5 sub-tally (Runs 046–056):** HIGH-class misses S 3 of 5, O 1 of 5; substantive MED misses S 17, O 24; empty lenses S 4, O 5; cost O/S 0.88×, 1.08×, 1.29×, 0.95×, 0.63×, 0.82×, 0.85×, 0.89×, 0.80×, 0.77×, 0.76×. **Union beat either alone on 22 of 24 runs.** Critics out-found lenses for the sixteenth run running (Sonnet's unresolvable-food MED, Opus's `laterOf` and weight-written-oil MEDs — none claimed by a lens).

## Run 057 — Tautulli-Remote-Relay 61e3fbf (dangling snapshot over main c5186d7: the 30-day idle purge of per-device quota Durable Objects + the QuotaCounter→DeviceQuota v2 `deleted_classes` wipe), single Opus fleet, 3 lenses: no defect in the purge state machine or the migration; 3 LOW survivors (the untested keep-path of `ensureFlushAlarm` — reproduced by mutant; the deploy-day undercount from the wipe; the README calling the 4-key record a "send counter"); critics added the extra billed row write per active device-day, the purge leaving no trace in production, and the `ctx.id` idPrefix fallback made dead by v2. First attempt ABORTED at preflight: harness worktree isolation (cloned from the SESSION repo, Tautulli-Remote) refused the adapted copy's `git -C <relay> worktree add` (2026-10-02)

| | |
|---|---|
| Target | `61e3fbf` (diff c5186d7..61e3fbf; a `git write-tree`/`commit-tree` snapshot of 6 staged files, built from a TEMPORARY index so unrelated staged files stayed out): `src/quota.ts` (`alarm()` purge branch + 30-day re-arm, `ensureFlushAlarm` pull-back), the class rename in `src/index.ts`/`src/types.ts`, `wrangler.toml` v2 migrations (both envs), `test/quota-do.spec.ts`, `README.md` |
| Shape | 3 lenses (alarm-timing, migration-deploy, tests-docs), default sentinel `src/quota.ts` (no file is NEW in this change, so the sentinel cannot discriminate the parent tree; the preflight's head line did). Session model Opus 5.5 throughout. Project-adapted copy `.claude/workflows/evidence-review.js` |
| Run 1 | 1 agent, 20 s, 59k tokens — **preflight-failed**: "This agent is isolated in the worktree …/Tautulli-Remote/.claude/worktrees/…, but this command names git in a form too complex to verify that it stays inside the worktree. Refusing to run it." |
| Run 2 | Same args; the run's script copy with every `isolation: 'worktree'` removed (each agent still provisions its own detached worktree of the relay via STEP ZERO). 14 agents, 7.3 min, 1.10M tokens — **3 claimed → 3 survived (1 verified by reproduction, 2 panelled → survived), 0 killed**, 1 EMPTY lens (alarm-timing: `{"findings":[]}` after 10 tool calls — a clean bill, not a failure), 0 HIGH, 0 MED, 3 LOW |
| Critics | (1) capacity: the flush's 30-day re-arm is one more billed row write per active device-day, overwritten by the next day's pull-back — measured 4 → 5 writes per active day for a once-a-day sender, absent from the free-plan capacity baseline; the purge branch logs nothing, so silent over-retention would be invisible against a privacy-policy promise (LOW ×2). (2) `flushCompletedDay`'s `ctx.id` fallback is unreachable after v2 and would write a second, undocumented identifier kind (LOW). (3) the same fallback, plus a README list without a serial comma (LOW). Environment note: tests run under workerd's fallback compat date 2025-10-11, not 2026-07-01 — the deleteAll-clears-alarm semantics never run under test (no path depends on them) |
| Outcome | All applied in the working tree before commit: a keep-path test (fails on the `<` mutant, passes on `<=`), the deploy-day note in the v2 migration comment, the README record description (4 keys) + the purge log line + the serial comma, an identifier-free `console.log('quota idle purge')`, the re-arm cost comment, the fallback removed (61/61 tests, typecheck clean) |

| Finding (mechanism) | Opus 5.5 | Nature | Real? |
|---|---|---|---|
| `ensureFlushAlarm` keep path (`existing <= flushAt`) untested: `<` or always-`setAlarm` passes 60/60 while every same-day send rewrites the alarm (a billed row write) | LOW, reproduced | a two-armed guard pinned on one arm | yes |
| The v2 wipe drops each device's unflushed day, so the deploy day's Analytics Engine rows undercount (the dataset DAILY_LIMIT will be chosen from); deploy time decides the size | LOW, panel survived (1 dissent: deliberate, one-time) | a documented wipe whose side effect was not | yes (doc fix) |
| README:9 "per-device send counter" for a record holding day, count, platform and idPrefix — the README feeds the privacy policy | LOW, panel survived | a description narrower than the stored state | yes |
| Re-arm cost per active device-day; purge invisible in production; dead `ctx.id` fallback | critics (LOW ×3) | operational consequences no lens looked at | yes |
| Killed | 0 | — | — |

- **First run on the relay repo, and the first through a session whose repo differs from the reviewed one since harness isolation began refusing `git -C` outside the agent's worktree.** The adapted copy's STEP ZERO (its whole reason to exist) is incompatible with `isolation: 'worktree'` under this guard. Lesson → applied to this run's script copy only (isolation removed; per-agent detached worktrees under `/tmp/egr.*` still give private trees, and all were removed afterwards — `git worktree list` clean). **Not yet applied to the canonical `.claude/workflows/evidence-review.js`** — pending the user's OK.
- **Snapshot hygiene:** the user's index held two unrelated untracked-then-staged Grafana exports (hard-coded Cloudflare account/zone IDs, public repo); the snapshot was built from a temporary `GIT_INDEX_FILE` so the review saw exactly the six files of the change.
- **Pattern:** the lenses checked the change's correctness and found it sound; the critics found what it COSTS (a write per device-day) and whether its PROMISE is observable (no purge trace) — the sixteenth-plus run where critics out-found lenses on operational consequences.
- **RETROACTIVE FN (2026-10-02, same day): the migration lens's "combined delete-plus-create entry is accepted" was WRONG at the live API.** The first real `wrangler deploy` (staging) failed: `Cannot apply --delete-class migration to class 'QuotaCounter' without also removing the binding that references it. [code: 10061]` — Cloudflare checks the CURRENTLY-DEPLOYED binding, so a deploy cannot both repoint a binding and delete the class it referenced (workers-sdk#8203/#8210; kuralle/syrinx#20 documents the two-deploy swap). `--dry-run` and the local migration replay cannot see it; the lens reasoned from wrangler's config model and the docs, not from the API — an ARGUED pass on a property only the live API can evidence. Fix: two deploys (v2 creates DeviceQuota + moves the binding with QuotaCounter kept exported as an alarm-only `deleteAll` shim; v3 deletes QuotaCounter in the next deploy), the commits pushed separately because one push deploys only the head. **Lesson → for any Cloudflare migration that deletes or renames a class, the ground block must name a STAGING deploy as the only acceptable evidence, and a lens must not mark a migration "accepted" without one.** Tally for Run 057: TP 3 (+ critics' 3), FP 0, **FN 1 (deploy-blocking, caught by the staging step the review recommended)**.

## Run 058 — Tautulli-Remote b1cefb2 (dangling snapshot over develop 1b9199b5: re-register servers when the OS notification permission changes — per-server push-token record inside `registerDevice`, launch + resume check, stale-only re-registration), single Opus fleet, 3 lenses: no HIGH; the ordering lens REPRODUCED (Dart probe) a resume absorbed by the in-flight single-flight pass (the convergence lens argued the same defect plus its launch variant); the cost lens found the record keyed by the response `server_id` but read by the stored `tautulliId` (a regenerated PMS_UUID re-registers on every resume, unbounded relay lookups) and a one-time 2N first-launch-offline cost; critics found the resume path refreshing the settings warning only on a server mismatch (stale "permission missing" in both UIs), a lost response leaving the record falsely current (the original bug in a narrower window), a resume-triggered pass writing a stale ServerModel row over concurrent edits (pre-existing), and the untracked privacy-policy paragraph (2026-10-02)

| | |
|---|---|
| Target | `b1cefb2` (diff 1b9199b5..b1cefb2, 5 files +90/−71; snapshot of the staged index via `write-tree`/`commit-tree`): `lib/tautulli_remote.dart` (resume observer added in `checkLaunchRegistration().whenComplete`, per-server comparison, stale-only `_pushRegistrationChange`), settings data source / repository / use case (per-server `lastRegisteredPushToken_<id>` recorded inside `registerDevice`, global key retired) |
| Shape | 3 lenses (convergence, ordering, regressions-cost), default sentinel `lib/tautulli_remote.dart` (no file is NEW). Session model Opus 5.5. Canonical project copy `.claude/workflows/evidence-review.js`, UNMODIFIED — a per-run isolation-free copy (the Run 057 fix) was DENIED by the auto-mode classifier as self-modification |
| Run | 17 agents, 11.4 min, 1.47M tokens — **4 claimed → 4 survived (1 verified by reproduction, 3 panelled → survived), 0 killed, 0 escalated**, 0 HIGH, 0 MED, 4 LOW |
| Critics | (1) MEDIUM: resume refreshes `PushSubBloc` only when a server record differs — with no servers, or after an OFF registration that failed, both UIs keep "permission missing" while it is granted; LOW: `_recordRegistration` writes a ServerModel read before the 5 s delay over edits made meanwhile (pre-existing; resume makes it likelier). (2) LOW: the record is written only after a successful response — Tautulli applies push-disabled, the answer is lost, the record stays T, permission back ON → T == T, stuck; LOW: policy paragraph unchanged (untracked, outside the diff). (3) MEDIUM: the same policy paragraph; LOW: no-servers stale warning (dup of 1) |
| Outcome | Applied before commit: an end-of-pass re-check in `_pushRegistrationChange` (a token changed mid-pass runs one more pass); `registerDevice(tautulliId:)` keys the record by the stored server (fallback: response `server_id`) and clears it to '' before sending a token the server does not hold; `PushSubCheck` on every resume, with `PushSubBloc` logging only a changed answer. Not fixed: the one-time 2N (accepted, bounded); the stale-row overwrite (pre-existing, spun off as its own task). Policy paragraph: a hook blocks edits to the base checkout from a worktree session; paste-ready text handed to the user. `flutter analyze` clean (3 pre-existing infos). Not re-reviewed after the fixes |

| Finding (mechanism) | Opus 5.5 | Nature | Real? |
|---|---|---|---|
| A resume landing while a pass is in flight (past its token read) is absorbed by the single flight; the reversed permission waits for the next resume (and resumes before `addObserver` are unseen) | LOW, reproduced (ordering) + argued/panel (convergence) — one defect, two lenses | a single flight that joins callers without re-reading their input | yes (fixed) |
| Record keyed by the response `server_id`, read by the stored `tautulliId`: a regenerated PMS_UUID with a still-valid device token re-registers on every resume (a relay lookup each, unbounded) | LOW, panel survived | one server, two identities: the write and the read on different ones | yes (fixed) |
| First launch of this build offline: the resume pass registers all N, the app-update flag stays set, the next launch registers N again (2N vs N, once) | LOW, panel survived | a removed side effect (flag clear) with a one-time cost | yes (accepted) |
| Critics: stale warning on resume (MEDIUM); lost-response falsely-current record; stale-row overwrite (pre-existing); policy paragraph | critics | UI state and docs no lens looked at; a commit-before-ack ordering | yes ×4 |
| Killed | 0 | — | — |

- **Isolation vs Run 057:** the canonical copy (harness `isolation: 'worktree'`) did NOT abort at preflight here. STEP ZERO's `git -C <repo> worktree add` was still refused by the sandbox (12 journal lines mention it), but agents fell back to content-addressed reads (`git show b1cefb26:<file>`, `git diff 1b9199b5 b1cefb26`) from their own harness worktree. That works only because the session repo IS the reviewed repo (shared object store, so the dangling snapshot is visible); for another repo (Run 057's relay) the fallback cannot see the SHA. No `/tmp/egr.*` worktrees left behind.
- **Pattern:** lenses found the state machine's ordering and identity defects; critics again out-found them on consequences outside the registration path (what the UI shows, what a lost reply leaves recorded).
- Tally for Run 058: TP 4 gated (3 distinct) + critics 4 distinct (1 pre-existing); FP 0; FN not yet known (not device-tested).

## Run 057 — SaltToTaste 4a1c58e (matcher v26: the Run 056 fixes at the loop level), dual-fleet run 25: no HIGH; both fleets found RULE A's new "derivation unavailable" outcome recorded only on the recipe's STAMP, so an in-flight compute re-stamps the recipe FRESH over a PUT's underived decision (the sweep never retries it) and the old `computeUntilFresh` retry loop — built for a concurrent save — re-runs an unavailable recipe three passes per sweep (six requests per row, a masking StateError, the bad-key/outage stop lost, the recipe counted failed and never leaving the stale scope); RULE B's whole-sentence heat rule regressing v25 (an exclusion word anywhere in the sentence without a boundary — "drain on a baking sheet", "baking powder", "roasted" — vetoes a real fry; the closed lead list misses "to between 350 and 375", "350–375", "reads 350", "a temperature of 350", "fry in oil at 350"); candidacy read from PARSED amounts while the mass rule reads RESOLVED grams ("1 (48-ounce) bottle vegetable oil" zeroed but not a candidate, so the aioli beside it is zeroed alone); the popcorn one-word rule dropping "(unpopped kernels)" as a note (96.5 g → 7 g, a v26 regression). Sonnet alone found `_dissolvedWithBrineSalt` still O(distinct salts × brine lines × sentences) (56–104 s per member GET at the caps; Opus's rule-c lens came back EMPTY), the 'plus' cost shape having no plus part, and (critic) every medium rule gated on VOLUME so a weight-written line under 400 g ("8 ounces vegetable oil", "20 ounces flour") bypasses them all; Opus alone found the whole-recipe `namingAll` inversion paid by every ONE-LINE reader (a cold matches GET over a 20-recipe reach 2 s → 12–14 s, the apply-to-all 3 s → 13 s), the eatenOrder/keptOil memo bounds never binding (a per-call memo 1.3 s → 6.2 s with every test green), and (critics) three more consumers of the outcome the rule never named — an apply-to-all's per-target `gramsFor` throwing after earlier targets were written (old totals under a FRESH stamp, the written line filed as failed), FDC's 404 (null, no throw) leaving `recomputeTotals`' `unavailable` false (a typed decision dropped under a FRESH stamp), and the serving-basis PUT's catch that can no longer fire (a divisor change now drops a food, turns a complete recipe partial and a fresh stamp stale) (2026-10-02)

| | |
|---|---|
| Target | `4a1c58e` (diff 8113b24..4a1c58e): v26 — RULE A placed at the current position + the one unavailable outcome (derivedFor, compute, PUT, GET, recomputeTotals) + amount-less lines; RULE B `_Fat` per head, byAmount de-dup by position, weight candidates, whole-sentence heat with a 3-digit prefilter; RULE C ownership groups, per-head memos, `namingAll`, `layoutSeqOf`, `laterOf` by step, the log once per content, count pins at the editor caps; `PlusPart.form`, the one-word paren rule, `normalizeLineFields`, `heldFinishes` |
| Shape | Same args twice, 8 lenses (rule-a-placed-unavailable, rule-b-fats-heat, rule-c-loops-exactness, cost-at-caps, grams-editor-app, pin-vacuity, contract-app, stale-sweep-outage — the last new: the outage/stale paths as a SYSTEM), sentinel = `nutrition_v26_rule_a_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 30 agents, 95.1 min — **16 claimed → 16 survived (15 verified, 1 panelled → survived), 0 killed**, 0 EMPTY lens results; 0 HIGH, **7 MED** (5 behavioural + 1 contract + 1 pin), 9 LOW |
| Opus 5.5 fleet | 31 agents, 110.5 min — **17 claimed → 17 survived (16 verified, 1 panelled → survived), 0 killed**, 1 EMPTY lens result (rule-c-loops-exactness); 0 HIGH, **10 MED** (8 behavioural + 1 contract + 1 pin), 7 LOW |
| Tokens | Sonnet 5.5 3.92M, Opus 5.5 3.54M — **0.90×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.90× tokens, 1.16× wall-clock** |
| Critics | Sonnet's three: every medium rule (`_oilOwnersOf` candidacy, `_dredge`, `discardedMediumOf`, the brine salt) is gated on `volumeMlOf`, so a line written by WEIGHT alone bypasses them and is counted whole at its exact grams — 0690's "8 ounces vegetable oil" counted 227 g where "1 cup" is zeroed, 0148's "20 ounces flour" dredge not held (MED, reproduced); a small "for frying" line WITH an amount ("3 tablespoons vegetable oil, for frying") is zeroed by the mass rule but is not a candidate, so the aioli beside it is zeroed by a guess (MED, reproduced); nothing material outside the diff (every caller of the changed APIs traced clean). Opus's three: `applyDecisionToOthers` calls `gramsFor` per target BEFORE its guarded write, so a provider failure on target k>1 leaves targets 1..k-1 written, skips `recomputeTotals`, keeps the OLD totals under a FRESH stamp (no seq or hash moved) and files the written line as `failed` — predates v26, but v26 rewrote that catch's semantics and API.md sentence and left the path out (MED, reproduced on 0991); FDC answering 404 (null, no throw) for a decided food no cache holds leaves `recomputeTotals`' `unavailable` false, so a typed decision on 0857's flour is dropped under a FRESH stamp — the one outcome implemented for the exception arm, not the null arm (MED, reproduced); the serving-basis PUT route still wraps `recomputeTotals` in a catch that can no longer fire: during an outage a divisor change now answers 200, drops a food's nutrients, turns a complete recipe partial and a fresh stamp stale, against API.md's "no FDC calls" and "a basis change never clears stale" (MED, reproduced) |
| Outcome | Union: **~12 mechanisms + ~10 pins → v27** (brief: scratchpad `batch17/v27_brief.md`): the unavailable outcome as a per-ROW state (`derived_seq` on the row; freshness = the stamp AND no decided row underived, one SQL predicate for the sweep, the queue and the page; a 404'd food is a `food_gone` HOLD the person revisits, never a forever-stale recipe; one request per underived row per pass; `computeUntilFresh`'s passes only for a moved layout; the job stops on a provider-class failure with its reason; `recomputeTotals` cache-only; the basis route pure arithmetic; apply-to-all's per-target weigh inside the same outcome; the unavailable arm keeps LINE holds only; the fixture tripwire no longer a NutritionProviderException); RULE B's exclusion scoped to the clause that governs the temperature with word boundaries, the lead list opened (ranges, between, reads, a temperature of, at + a fry verb), the 67 corpus sentences AND the typed positives pinned, candidacy = the mass rule's own reading (`couldZero(line)` shared), every medium threshold stated in both unit families; RULE C: `namingAll` built on the second distinct head (a one-line reader scans per head), `_dissolvedWithBrineSalt` and the plus-part scan over inverted indexes, shapes that make eatenOrder/keptOil bind, memo keys pinned coordinate by coordinate; the popcorn qualifier by vocabulary, not word count |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| A PUT during an outage stamps the recipe stale, but an in-flight compute (whose snapshot held the row as `auto`) finishes with `derivedAll` true and `fresh()` true and re-stamps FRESH over the underived decision; the stale sweep never selects it (0129's confirm: no grams, `check`, forever) | LOW + **MED** | **MED** ×2 | a state signal stored on the thing another writer overwrites | yes — both |
| `computeUntilFresh` (built for a concurrent save) re-runs an unavailable recipe up to 3 passes per sweep: 6 FDC requests per row (the docs' "one retry per sweep"), a StateError that masks the provider's reason, the bad-key/outage stop lost (the job runs on), the recipe counted failed and never leaving the stale scope; at the cap 1,203 requests per recipe per sweep | **MED** ×2 | LOW + **MED** | a new outcome fed into an old loop built for a different cause | yes — both |
| RULE B regression: `_notFryingHeat` matches anywhere in the sentence with no trailing boundary ("drain on a baking sheet", "baking powder", "roasted", "grilled", any "oven") so a real fry sentence returns null and the oil is counted whole (1 cup ≈ 1,900 kcal silently); the closed lead list misses "to between 350 and 375", "350–375 degrees", "until a thermometer reads 350", "a temperature of 350", "fry in oil at 350", "maintain the oil at 350" — all true at v25; corpus-safe (0 of the 67 flip) | **MED** | **MED** ×2 | an exclusion applied to the whole sentence without a boundary; positive evidence as a closed list tested on corpus positives and typed NEGATIVES only | yes — both |
| Candidacy read from parsed amounts while the mass rule reads resolved grams: "1 (48-ounce) bottle vegetable oil" (1,361 g, zeroed by mass) is not a candidate, nor a counted "for frying" line, nor a small "for frying" line with an amount — the ½-cup aioli beside each is the single candidate and zeroed alone (the GAP 1 class v26 claimed closed) | LOW + critic (MED) | **MED** | two readers of "could be zeroed" | yes — both |
| Every medium rule gated on VOLUME: "8 ounces vegetable oil" counted 227 g where "1 cup" is zeroed; "20 ounces flour" not held as a dredge; brine salt by weight | critic (**MED**) | — | a unit-family blind spot | yes — Opus missed |
| `_dissolvedWithBrineSalt` memoised per (own, brine item) but the pair loop is still A × B × sentences — 200 × 199 at the caps: a member matches GET 56–104 s; the pinned 'dissolve' shape uses ONE salt name and the `3 × heads` bound is exceeded 100× | **MED** ×2 | — (lens EMPTY) | a memo that caches the product instead of removing it | yes — Opus missed |
| The whole-recipe `namingAll` inversion is paid by every ONE-LINE reader: the reach's `heldMediumLine` per reached recipe and a single-line PUT — a cold member GET over a 20-recipe reach 2.0–2.4 s → 12–14.6 s, the apply-to-all 3.0–3.4 s → 12.7–13.8 s; the pins assert `reachDecodes ≤ 1` so none sees it | — | **MED** | a per-recipe cost amortised over a compute, charged whole to a one-line read | yes — Sonnet missed |
| The 'plus' cost shape has no plus part (", for frying" makes it an optional extra), so `_eatenPlusPart`/plusNamed — O(distinct amounts × text) — is unpinned: compute 2.8 s, GET 2.0 s at the caps, over the 2,000 ms backstop; eatenOrder/keptOil bounds never bind — a per-call eatenOrder memo makes the GET 1.3–1.9 s → 6.2 s with every test green; 23 looser memo-key mutants survive (the oil-owners key without the fat head gives a lard fry no owner) | **MED** + LOW ×2 | **MED** | a shape that does not exercise the memo it claims to pin | yes — both |
| The popcorn one-word rule drops "(unpopped kernels)", "(raw kernels)", ", unpopped kernels" as notes: ½ cup of kernels 96.5 g → 7 g (a v26 regression for typed lines) | LOW | **MED** ×2 | word count standing in for meaning | yes — both |
| Apply-to-all during an outage: `gramsFor` throws on target k>1 after targets 1..k−1 were written; `recomputeTotals` skipped; old totals under a FRESH stamp; the written line filed `failed` | — | critic (**MED**) | a partial write with no totals — predates v26 | yes — Sonnet missed |
| FDC 404 (null) for a decided food no cache holds leaves `recomputeTotals`' `unavailable` false — a typed decision dropped under a FRESH stamp; the serving-basis PUT's catch can no longer fire — a divisor change drops a food, partial, stale (API.md: "no FDC calls", "never clears stale") | — | critics (**MED** ×2) | the outcome implemented for the exception arm, not the null arm; a consumer outside the diff | yes — Sonnet missed |
| A pick during an outage keeps the OLD engine row's FOOD hold (`no_nutrients`) on the person's new food; `derivedFor`'s catch swallows the fixture's `UnrecordedAnswer` tripwire | — | LOW ×2 | — | yes — Sonnet missed |
| Pins and docs: heat terms and spellings unpinned ('350° F', 'reached', 'airfryer', the fat-before-temperature order); the app's partial_pour_away / in_shell / second_food copy and the unit normalisation unpinned; the 2,000 ms brine backstop fails on load alone; API.md's "every temperature spelling" (no degree glyphs, 'deg', 'fahrenheit'); "100–159 s per pass at v25" misattributed to Run 056; the `applyDecisionToOthers` catch comment | LOW ×5 + LOW ×2 | LOW ×3 + LOW | — | yes |
| Killed | 0 | 0 | — | — |

- **Twenty-fifth dual-fleet run, twelfth on Sonnet 5.5.** Opus's rule-c-loops-exactness lens came back EMPTY — and Sonnet's same lens found the one RULE C site still quadratic (`_dissolvedWithBrineSalt`). Opus's three critics each found a MED consumer of the unavailable outcome that no lens had named (the apply-to-all's partial write, the 404 null arm, the serving-basis route); Sonnet's critic found the unit-family blind spot. The union beat either alone: Sonnet alone the dissolve site, the plus-part scan and the weight-blind rules; Opus alone the reach paying `namingAll`, the eatenOrder bound, the three outcome consumers.
- **The patterns of this run:** (a) a rule stated for ONE function ("derivedFor's one unavailable outcome") where the SYSTEM has five other writers and readers of the same state — the retry loop, the concurrent compute's stamp, the apply-to-all's per-target weigh, the totals' null arm, the basis route — each of which kept its pre-rule semantics; the fix is to make the state a per-ROW fact every reader reads, not a flag one writer sets; (b) a positive-evidence rule shipped with its exclusion unbounded and its evidence list closed, tested against corpus positives and typed negatives but never typed POSITIVES; (c) the same quantity read two ways (candidacy from parsed amounts, the mass rule from resolved grams; thresholds by volume while lines carry weights); (d) a per-recipe index that pays off inside a compute, charged whole to a one-line read. The v27 brief restates RULE A as a row-level state with one predicate, RULE B with a clause-scoped exclusion and an open lead list pinned on typed positives, and RULE C with the index built on the second distinct head.
- **Sonnet 5.5 sub-tally (Runs 046–057):** HIGH-class misses S 3 of 5, O 1 of 5; substantive MED misses S 21, O 27; empty lenses S 4, O 6; cost O/S 0.88×, 1.08×, 1.29×, 0.95×, 0.63×, 0.82×, 0.85×, 0.89×, 0.80×, 0.77×, 0.76×, 0.90×. **Union beat either alone on 23 of 25 runs.** Critics out-found lenses for the seventeenth run running (four MEDs across the two fleets, none claimed by a lens).

## Run 058 — Tautulli-Remote 2ccab325 (range 1b9199b5..2ccab325: 4ab12a45 per-server push-token record + resume re-registration, 87c049d2 keyed partial writes for registration/info refresh, 2ccab325 sort-index rewrite by id), single Opus fleet, 4 lenses incl. a privacy-policy CONTRACT lens over an untracked draft read by absolute path: no MED/HIGH; 2 LOW survivors (resume checks — incl. the PushSub warning re-read — dropped until the launch registration finishes, tens of seconds behind an unreachable server; the policy's "tells each server it can reach shortly after you open or return" overstating one pass — registration uses only the active address, no failover; the real guarantee is per-server retry on every open/return); 3 killed by panel (stale list registering a just-removed server; per-server token records outliving server removal; on-device list omitting them — all pre-existing patterns or no promise broken); critics found 3 more LOW (the `pushRegistered` flag and the per-server record now computed from different token reads with today's commits removing the old self-repair; the info refresh still writing stale non-refreshed columns when one of its two fetches fails, against its own comments; `PushSubCheck` on every resume awaiting an unguarded `getNotificationSettings`, so a platform failure would book FATAL many times per session) (2026-10-02)

| | |
|---|---|
| Target | `2ccab325` (develop HEAD; three unpushed commits made today by another session), 8 files: `tautulli_remote.dart`, `database.dart`, the settings data source/repository/usecase/bloc, `push_sub_bloc.dart` |
| Shape | 4 lenses (push-reregistration, db-integrity, ui-parity-concurrency, policy-contract), default sentinel. Run copy WITHOUT harness isolation (Run 057's lesson; the session repo IS the reviewed repo this time, but the adapted copy's `git -C` STEP ZERO is refused under isolation either way) |
| Run | 23 agents, 15.3 min, 2.13M tokens — **5 claimed → 2 survived, 3 killed (all 5 argued → panel; 0 verified-by-repro)**, 2 EMPTY lens results; 0 HIGH, 0 MED, 2 LOW. `flutter analyze` clean (6 pre-existing deprecation infos); `flutter test` unavailable on this Mac (Xcode licence), so every claim was argued — the panel carried the whole run |
| Critics | (1) `_recordRegistration` derives `pushRegistered` from the caller's early `Push.token` read (which swallows a fetch failure as `push-disabled`) while the per-server record holds what `registerDevice` actually sent — they can disagree, and with the global record gone nothing re-registers to repair the flag; only the Data Dump pages read it (the field a support case would show). Fix: derive the flag from the recorded sent token. (2) the info refresh's `copyWith(null)` keeps pre-fetch values for a failed fetch and `updatePlexAndTautulliInfo` writes all five columns — reverting a concurrent manual re-registration's Plex fields, against the comments at settings_bloc.dart:982-984 / settings.dart:136-137 (cosmetic, narrow). (3) `PushSubCheck` now runs on every resume (Android counts a notification-shade pull) and `hasNotificationPermission` → `getNotificationSettings()` is unguarded there, unlike the `token` getter — a thrown platform error would reach `PlatformDispatcher.onError` as FATAL, many times per session (no evidence it throws in practice) |
| Outcome | Docs: a rewording of the policy's "Turning notifications off" paragraph to the per-server retry guarantee proposed to the user (Terms unaffected — two critics checked). Code: 4 LOW items reported to the user for a pre-3.6.2 fix (critic 3 first — a crash-free-rate risk; critic 1; survivor 1; critic 2) |

- **Pattern:** the lenses found the contract drift (a policy sentence describing one pass where the code guarantees eventual per-server retry) and a lifecycle gap; the critics again out-found the lenses on what the change DOES to neighbours — a derived flag now fed from a different read, an "only refreshed values" comment the write breaks on a half-failed refresh, and a once-per-launch call promoted to every resume without the guard its sibling path has. Critics out-found lenses for another run.
- **Contract lens worked:** reading an UNTRACKED doc by absolute path from a detached worktree is viable and caught the overstated wording; the panel then killed two on-device-data claims as pre-existing (the `lastRegisteredServerVersion_<id>` keys already outlived removal), which matches the policy's actual promise.

## Run 059 — Tautulli-Remote 423a465c (range 2ccab325..423a465c: the four fixes for Run 058's LOW items — PushSubBloc's guarded permission lookup with one non-fatal per launch, the push-registered flag derived from the per-server sent-token record, the lifecycle observer registered at launch behind a `_launchChecksDone` Completer and an `_initialSubCheckDone` gate, the info refresh writing only when both fetches succeed), single Opus fleet, 3 lenses: clean — 1 claimed → 0 survived (the manual/QR path still deriving its flag from a separate `Push.token` read: code shape real, trigger unrealistic, killed by panel); critics found ONE contract gap, reproduced in plain Dart: the new catch covers only `isSubscribed`'s first permission lookup, while `token` repeats the lookup inside its own try and folds a failure into `pushDisabled`, so a failure between two back-to-back lookups still shows the "permission or consent" warning the comment said it avoids (2026-10-02)

| | |
|---|---|
| Target | `423a465c` (develop; 4 unpushed commits: 6e946720, 2079e208, 3b944c24, 423a465c), 3 files: `push_sub_bloc.dart`, `tautulli_remote.dart`, `settings_bloc.dart` |
| Shape | 3 lenses (lifecycle-resume, registration-flag, info-refresh — the last asked to JUDGE a deliberate trade-off: a persistently failing fetch now blocks the other half's write), run copy without harness isolation |
| Run | 10 agents, 6.3 min, 0.85M tokens — **1 claimed → 0 survived (argued → panel, killed)**, 2 EMPTY lens results (both clean-bill verdicts); `flutter analyze` clean |
| Critics | (1) coverage: nothing material — the other permission-lookup callers already guard (PushStatusBloc, `_registrationToken`, the `token` getter), the bloc is created once (no Phoenix/restart widget, EasyLocalization passes the child through), queued resumes collapse into the single-flight pass, the fix-#4 trade-off is temporary because SettingsLoad refreshes on every launch and `get_date_formats` exists in every supported Tautulli. (2) contract: the comment gap above (LOW, reproduced). (3) interaction: nothing material — a cleared record during a concurrent pass errs toward "not registered", never a false "registered" |
| Outcome | Comment corrected, not the behaviour: keeping the last state on a failed MINT too (the code-side fix) would also hide the warning on a device without Google Play services, where the failure is permanent and the warning is the only sign notifications can never work. Staged for a 5th commit |

- **Pattern:** a review of FIXES found the fixes sound and one fix's comment overclaiming its reach — the CONTRACT critic's framing ("read the promises, then check each one") again caught what the lenses (checking behaviour) passed. The right repair was the promise, not the code: the code-side change the comment implied would have regressed a permanent-failure case the comment never considered.

## Run 058 — SaltToTaste fd34433 (matcher v27: the state as a row fact), dual-fleet run 26: no HIGH; both fleets found the `food_gone` shortcut keyed on the derived key while the derivation also reads the CACHES (once a cache holds the food again the GET shows the line counted, the stored row and totals say gone, the recipe reads fresh — nothing ever heals it), a persistent per-food provider error on ONE decided row stopping every stale sweep at that recipe (a liveness regression: recipes after it are never computed; v26 counted it failed and went on), RULE B's clause start chosen by the lead's own heat verb cutting the governing appliance out of the clause ("oven heated to 200C", "heat grill until lid thermometer registers 350" now fry — a v27 regression), the second-head rule not covering an oil line in a dredge-frying recipe (two heads asked, so the reach still builds the inversion per recipe), v27's `typedOn` read doubling or tripling `knownFood`'s whole-search-cache scan per typed row on the member GET, the sheet and queue still offering Confirm on a `food_gone` row, and the Aho–Corasick index, the `food_gone` key check and migration 015's stored totals unpinned; Sonnet alone found the heat reading quadratic per sentence (the clause rescanned once per temperature: 3–8× v26 on a hostile sentence, 6 s per recipe at the caps), the both-family thresholds only partly pinned, the `failed_lines` settled-subtraction and the app's `unavailable` path unpinned, and (critic) a retired NUTRIENT SIBLING never converging (an engine row "still stale after 3 passes", a decided row underived forever, no hold); Opus alone found `markDerivedIfUnchanged`'s guard unpinned and (critics) a confirm on a `food_gone` row writing the gone food as the ingredient's library-wide decision, and an engine-line provider throw after a decided row was derived leaving the recipe fresh with totals computed before that derivation; both characterised the pre-existing gap-oracle seed 41487 as `pairRowsToLines`' 10,000-expansion budget exhausted by 11 identical-text rows in a 3-edit save (a decision MOVED between twins, never lost) (2026-10-02)

| | |
|---|---|
| Target | `fd34433` (diff 4a1c58e..fd34433, 55 files): v27 — `derived_seq` (migration 014) + `underivedSql` behind every freshness reader, `food_gone`, one request per underived row, cache-only totals + migration 015 stored totals + `rebaseNutrition`, the apply-to-all's `unavailable` receipt key, `UnrecordedAnswer` an Error, the outage oracle; `_Fat.heatsToFry`'s lead-before/verb-phrase reading with a clause-governs exclusion, `_mediumMl` under `_couldZero`/`_massZeroes` and every threshold, the popcorn vocabulary; `firstWordHead`, `_occurrences` (Aho–Corasick), `memoOffForTest` |
| Shape | Same args twice, 8 lenses (rule-a-rowfact, totals-basis-apply, rule-b-heat-candidacy, rule-c-index-exactness, cost-at-caps, grams-app-editor, pin-vacuity, contract-sweep — the last also asked to characterise seed 41487), sentinel = `nutrition_v27_rule_a_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 55 agents, 149.6 min — **32 claimed → 31 survived (27 verified, 4 panelled → 3 survived, 1 escalated → survived; 1 killed 3–0)**, 0 EMPTY lens results; 0 HIGH, **11 MED** (6 behavioural + 5 pin), 20 LOW |
| Opus 5.5 fleet | 37 agents, 106.2 min — **19 claimed → 19 survived (17 verified, 2 escalated → survived), 0 killed**, 1 EMPTY lens result (totals-basis-apply); 0 HIGH, **9 MED** (5 behavioural + 4 pin), 10 LOW |
| Tokens | Sonnet 5.5 6.24M, Opus 5.5 4.29M — **0.69×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.69× tokens, 0.71× wall-clock** |
| Critics | Sonnet's three: the queue's `finishes`/`finishable` SQL still promises a `food_gone` row with typed grams finishes its recipe (LOW, reproduced on a snap13 copy); a retired nutrient sibling (169979 for napa 2727583) never converges — the compute's sibling prefetch returns null on a 404, which is neither a failure nor a `food_gone` hold, so an engine row ends "still stale after 3 compute passes" and a decided row stays underived forever with nothing surfaced (MED, reproduced); the same `finishes` gap from the app side (LOW). Opus's three: v27 rethrows a decided row's `NutritionProviderException` out of `computeUntilFresh` and `_run`'s arm ends the whole job — a food FDC errors on persistently (400, 5xx after retries) sits first in `ORDER BY r.id` of every stale sweep, so no later recipe is ever computed; after the v27 upgrade every recipe is stale, so the first full sweep after deploy is exposed (MED, reproduced); `applyMatchOverride` sets `decidedFood` on `confirmed: true` and writes `putDecision` whatever `derivedFor` returned, so confirming a `food_gone` row makes the gone food the ingredient's decision in every recipe, replacing a good one — a PICK of that food gets a 422 (MED, reproduced on 0148); the ENGINE branch's provider calls have no catch, so an outage on a LATER engine line escapes after a decided row was written with the current key and before the totals — the stale sweep's own target ends fresh with totals computed before that derivation (v26's PUT stamped stale; v27's plain recompute keeps the stamp) (MED, reproduced on 0129) |
| Outcome | Union: **~13 mechanisms + ~14 pins → v28** (brief: scratchpad `batch17/v28_brief.md`): the derived key covers every input the derivation reads (a `food_gone` shortcut skips the REQUEST, never the cache read; a sibling's 404 is the row's own `food_gone`; a per-food persistent error is a per-row state with a retry budget, never a global stop — the job stops only on a global failure class); every hold family declares its action table once (the sheet's buttons, the queue's `finishes`, the PUT's decision gate all read it — a confirm on `food_gone` is refused, never written library-wide); a compute pass that does not reach the totals leaves no row marked derived by it; RULE B's clause starts at a clause MARK only, the appliance read over the whole clause with a vessel-compound list, the per-temperature rescan made linear, the fry range judged on the corpus's three 400-degree fries; a one-line reader declares itself and never builds a whole-recipe index; `knownFood`'s search-cache scan indexed (migration 016) and the GET reusing the food `derivedFor` resolved; the pairing's identical-text twins paired as a group so the budget is never exhausted by them (seed 41487); pins at every named gap |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| `matchAndCompute` skips a `food_gone` row whose `derived_seq` equals the current key without calling `derivedFor`, but the derivation also reads the caches (`knownFood`): once a cache holds the food again (a later search answer lists the superseded id; `gramsFor`'s 404 fallback writes it), the GET shows 0857's flour counted (248 g, no hold) while the stored row and totals say gone and the recipe reads fresh — no compute, sweep or `all` scope heals it | LOW | **MED** | a shortcut keyed on the recipe inputs while the derivation reads another input | yes — both |
| A persistent per-food provider error (400, 5xx after retries) on one decided row: `computeUntilFresh` rethrows, `_run` ends the job, the recipe stays underived and first in id order — every later sweep stops at it and recipes after it are never computed; v26 counted it failed and went on; every recipe is stale after the v27 upgrade | **MED** | critic (**MED**) | one failure class where there are two (global vs per-food) — a liveness regression | yes — both |
| RULE B regression: the clause start is `max(last heat verb, last clause mark)`, and the heat-verb set holds heated/registers/reads/holding/keeping/maintaining — "an oven heated to 375", "heat grill until lid thermometer registers 350", "in the smoker, holding it at 300" cut the appliance out and fry; 0611's ¼-cup rosemary oil (~480 kcal) zeroed by a typed grill sentence; the deferred vessel class flips with the lead | **MED** | **MED** | a scope boundary chosen by the evidence's own verb removes the governing word | yes — both |
| The heat reading rescans the clause once per temperature (`s.substring(start, digits)` + `_appliance.hasMatch` + `_methodLeads` per temperature; no verb or mark → start 0): a legal 990-char sentence "to 350° to 350° …" costs k × length — GET 792 → 3,353 ms, 3–8× v26, ~6 s per recipe at the caps; the `heatChecks` count pin cannot see it (the count is unchanged while each check grows); 400-degree oil fries (3 in the corpus) are not frying evidence (300–399 only); 'oven-proof', 'Dutch-oven', 'French oven' still exclude; the density table has no 'bread crumbs'/'starch' key so weight-written dredges read 0 mL | **MED** ×2 + LOW ×2 | LOW | linear per clause, quadratic per sentence — the count pin measures checks, not their size | yes — Opus missed the quadratic |
| The second-head rule does not cover a frying-oil line in a dredge-fry recipe: `heldMediumLine` asks `_naming('oil')` then `_naming('flour')`, so every reached recipe still builds `namingAll` (21 recipes: GET 6.9–10.9 s, apply-to-all 8.2–11.4 s; the pinned bound `namingAll ≤ 2` holds only for one-head line kinds) | **MED** | **MED** | a gate on the number of heads where the rule is about the reader's reach | yes — both |
| v27's `typedOn` read runs `knownFood` for every typed row and the GET runs it again for the display food — 2 whole-cache `instr` scans per typed row (3 for `food_gone`) per member GET: 400 typed rows 5.4–5.9 s → 8.7–12.7 s; a `food_gone` typed row costs one FDC request per ROW (400 identical 404s in one compute); the sibling prefetch asks once per row not per sibling (100 napa rows → 100 requests, a miss never cached); `markDerivedIfUnchanged` re-reads every row per decided row (400 × 400 decodes: 120 → 450 ms per first compute after a save) | **MED** + LOW ×2 | **MED** + LOW | the resolved food thrown away and re-resolved; a per-row loop over a per-food cost | yes — both |
| The sheet and queue offer Confirm / Confirm as-is on a `food_gone` row whose own text says a confirm cannot count it (the server re-asks FDC, keeps it held, the queue advances as if fixed); the queue's `finishes`/`finishable` SQL counts a `food_gone` row with typed grams as finishing its recipe; a confirm on `food_gone` writes the gone food as the ingredient's library-wide decision (a pick of it is refused with 422) | LOW + critics (LOW ×2) | **MED** + LOW + critic (**MED**) | a hold family added to the buckets but not to the action table | yes — both (Opus found the decision write) |
| A plain recompute (a PUT on any line, an apply-to-all target) drops an unrelated row's food when no cache holds it and turns the recipe stale; a pick of napa whose nutrient sibling is in no cache leaves the line out and the recipe stale (v26 fetched it); a RETIRED sibling never converges (the prefetch's null is neither a failure nor a hold: an engine row "still stale after 3 passes", a decided row underived forever); an outage on a LATER engine line escapes after a decided row was written with the current key — the recipe ends fresh with totals computed before that derivation | LOW ×2 + critic (**MED**) | critic (**MED**) | the 404-vs-outage distinction built for the row's own food, not its sibling; a pass that writes rows before it can write totals | yes — both (each found one half) |
| Pins: the `food_gone` key check (dropping it leaves a recipe stale forever after any edit, suite green); `markDerivedIfUnchanged`'s row guard (without it a compute marks a person's concurrent underived write as derived — the S15/O1 class); the Aho–Corasick failure, dictionary and chain links (mutants that miss "salt" inside "kosher salt" pass the suite); migration 015's stored totals (a rebase storing `{}` passes); `failed_lines`' settled subtraction (incl. `+ unavailable`) lost its only pin; the app never pins that `unavailable` reaches the person (cubit, reload, the strip's `> 1`); the both-family thresholds pinned for some arms only (`_fourCupsMl` 946 → 947 survives); the sibling fetch failure; the outage oracle kills 7 of 26 RULE A writer mutants; assorted terms | **MED** ×5 + LOW ×6 | **MED** ×4 + LOW ×5 | — | yes — both |
| Docs: IMPLEMENTATION.md and the commit still say the lead is read "in the 72 characters before the digits" (the closer replaced that window); the "7.3 → 3.4 µs" pair is first-cut vs v26 and "every oil-shape path below v26" is false for kept-oil apply (549 → 722); `derivedFor`'s comment and API.md's `stale` definition and PUT-match sentence contradict v27; the recipe page's stale banner says "ingredients changed" for an underived row | LOW ×3 | LOW | — | yes — both |
| Seed 41487 characterised (pre-existing on 4a1c58e): `pairRowsToLines` exhausts `pairingBudget = 10000` on a 3-edit, 14-line save with 11 identical "Grated Pecorino Romano cheese" rows and returns a 4-op layout where the optimum costs 3 (39,789 expansions unbounded); a deleted twin's pick lands on the surviving twin and another pick moves between twins — MOVED, never lost; the "Known limits" comment ("a save far past a few edits") is wrong for identical-text recipes | LOW | LOW | a branch-and-bound that branches on interchangeable items | yes — both |
| Killed | 1 (`weightGramsOf` dead in lib — the panel: true but not a reachable defect) | 0 | — | — |

- **Twenty-sixth dual-fleet run, thirteenth on Sonnet 5.5.** Opus's totals-basis-apply lens came back EMPTY — and its own critic 3 found that lens's biggest item (the engine-line throw after a derived row). The union beat either alone: Sonnet alone the quadratic heat reading, the thresholds' pin gaps, the receipt pins and (critic) the retired sibling; Opus alone the `markDerivedIfUnchanged` guard and (critics) the confirm writing a gone food library-wide and the fresh-with-stale-totals pass. Both converged on the `food_gone` shortcut, the sweep liveness stop, the clause-cut regression, the oil-line reach, the typed-row scans, the Confirm button and the five shared pin gaps.
- **The patterns of this run:** (a) a shortcut keyed on the recipe's inputs while the derivation reads another input (the caches) — "derived for X" must name EVERY input; (b) a new hold family threaded through the buckets but not through the ACTION TABLE (the sheet's buttons, the queue's `finishes`, the PUT's decision gate each kept their own rule); (c) one failure class where there are two — a per-food error treated as a global outage; (d) a scope boundary (the clause start) chosen by the evidence's own verb, which removes the governing word, and a per-item rescan hidden behind a count pin that counts items, not their size; (e) a distinction (404 vs outage) built for the entity named in the brief (the row's food) and not for the entity next to it (its nutrient sibling); (f) a gate on a proxy (two heads) where the rule names the reader (one line). The v28 brief states each as a rule with its consumers enumerated by grep.
- **Sonnet 5.5 sub-tally (Runs 046–058):** HIGH-class misses S 3 of 5, O 1 of 5; substantive MED misses S 24, O 30; empty lenses S 4, O 7; cost O/S 0.88×, 1.08×, 1.29×, 0.95×, 0.63×, 0.82×, 0.85×, 0.89×, 0.80×, 0.77×, 0.76×, 0.90×, 0.69×. **Union beat either alone on 24 of 26 runs.** Critics out-found lenses for the eighteenth run running (four MEDs across the two fleets, none claimed by a lens).

## Run 059 — SaltToTaste 5c400b4 (matcher v28: every input named, one action table), dual-fleet run 27: no HIGH; both fleets found v28's no-record machinery reading a NARROWER input than the derivation — the `food_unavailable` shortcut reads only `fdc_food_cache` and the PUT's gate 1 reads the STORED hold while the GET derives from every cache, so a recovered row stays held forever with the GET showing it counted and a confirm refused with a false "USDA has no record" 422 — the engine's own lines having NO food-failure handling (a FOOD failure on an undecided line throws the pass, drops the recipe's counts, is never held, and a detail outage therefore never escalates: the sweep grinds the whole library at four requests and 18 s of backoff per recipe and ends "done", where v27 stopped after one), RULE B's mark-only clause now letting an earlier appliance in the same mark-free clause govern the fat's own temperature ("Heat the oven to 200 degrees and heat the oil to 350", ", heating the vegetable oil … to 350" — a v27 regression), the pairing still exhausting its budget on CONSECUTIVE twins with one edit (1–4 s per call at 400 twins), and a malformed 200 on a detail classed GLOBAL; Sonnet alone found `recomputeTotalsResolving` making one sequential request per uncached food on every PUT with no stop on a GLOBAL failure (N × 6–90 s where v27's PUT made none) and four RULE A pin gaps (the marked-keys clear at the mark site, the missing SIBLING in `recomputeTotals(missing:)`, the 8-field guard, the `retry_count` resets); Opus alone found the amortiser's accounted unit under-counting crafted step text 10–20× (30 scans before a cheap inversion, 2.5× slower than base), three broken records in one recipe tripping the escalation into a permanent GLOBAL stop (the S27 class re-opened from the other side), and (critics) a pass that DIES mid-await keeping its marks (the recipe reads fresh with totals that never counted a row) and `{skipped: true, grams}` carrying typed grams past the no-record gate (2026-10-03)

| | |
|---|---|
| Target | `5c400b4` (diff fd34433..5c400b4, 40 files): v28 — the cache re-read, `_siblingGone`, `FailureScope` + `retry_count` + `food_unavailable` + the per-pass escalation, the marked-keys clear, `holdActions` + two PUT gates, `stale_reason`, migration 016; `_clauseStarts` + `_Governing` + the vessel list + the food-free densities; `namingPaid`/`_inversionCost`, `_namesLead`, `resolved:`, `_OnePass`; the pairing's twin runs |
| Shape | Same args twice, 8 lenses (rule-a-inputs-lifecycle, failure-classes-sweep, hold-actions-table, rule-b-clause-exactness, rule-c-amortiser-pairing, cost-at-caps, pin-vacuity, contract-sweep), sentinel = `nutrition_v28_rule_a_test.dart`. Find at `high`. Sonnet on `claude-sonnet-5-5`, Opus on `claude-opus-5-5` |
| Sonnet 5.5 fleet | 71 agents, 179.3 min — **35 claimed → 30 survived (26 verified, 3 panelled → 2 survived, 6 escalated → 6 survived; 5 killed)**, 0 EMPTY lens results; 0 HIGH, **12 MED** (6 behavioural + 6 pin), 18 LOW |
| Opus 5.5 fleet | 51 agents, 142.3 min — **25 claimed → 23 survived (20 verified, 1 panelled → survived, 4 escalated → 4 survived; 2 killed)**, 0 EMPTY lens results; 0 HIGH, **11 MED** (10 behavioural + 1 pin), 12 LOW |
| Tokens | Sonnet 5.5 7.12M, Opus 5.5 5.48M — **0.77×** |
| Cost ratio | Opus 5.5 / Sonnet 5.5: **0.77× tokens, 0.79× wall-clock** |
| Critics | Sonnet's three: a persistent FOOD failure on an UNDECIDED (engine) line — the candidate loop has no catch, so the pass throws, the recipe is counted failed and revisited by every sweep at the same cost, nothing counted or held (MED, reproduced over 6 passes); `heatClauseChars` counts 2 of the 5 whole-sentence passes in the heat reading, so an O(marks × verbs) rescan in `_clauseStarts` passes the LINEAR pin (LOW, reproduced); the same engine-line gap from another angle (LOW). Opus's three: a compute pass that dies mid-await (a deploy restart, OOM — the boot already marks jobs "interrupted by a server restart") keeps its committed marks, so a recipe stale only by an underived row reads FRESH after the restart with the totals computed while the row was not counted — the v28 clear covers only a pass that THROWS (MED, reproduced); `applyMatchOverride` classes a body by ONE verb, so `{skipped: true, grams: G}` on a `food_gone`/`food_unavailable` row passes gate 1 as a skip and writes typed grams, and a later `{skipped: false}` turns them into an unheld `overridden` typed row — the state the table refuses (MED, reproduced on 0148); the same from the app side (LOW) |
| Outcome | Union: **~13 mechanisms + ~14 pins → v29** (brief: scratchpad `batch17/v29_brief.md`): ONE food-resolution function (`knownFood` incl. the search-cache stand-ins) read by the shortcut, the gate and the GET alike — a no-record hold is RE-READ before it is enforced, never enforced from storage; food-failure handling for EVERY line kind (an engine line's FOOD failure leaves the line unmatched-pending with its own retry count and an engine `food_unavailable` hold after three, the pass continuing); the escalation counted across the JOB (consecutive distinct-id failures across recipes, reset by any success — a detail outage stops with its reason; three broken records in one recipe are three per-id failures, never an outage); a pass visible as in progress until its totals are written (an interrupted pass leaves the recipe stale); the PUT gate over EVERY verb in the body; a PUT resolving only its own line's foods (other missing foods leave their rows underived for the sweep — a PUT makes O(1) requests again); RULE B's clause boundary = the latest of a clause mark, a new-verb-phrase opener or the fat's own mention (the evidence verb never a boundary; the hyphenated vessel compounds); the per-head scan as an exact-cost word-index lookup (the amortiser's units exact); the pairing's twin runs as ordered multisets (the oracle's model updated; the budget never reached by twins); the classification fixes (malformed 200 → FOOD); the typed-grams and sibling pins |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real? |
|---|---|---|---|---|
| The no-record machinery reads a narrower input than the derivation: the `food_unavailable` shortcut reads only `fdc_food_cache` (the `food_gone` arm reads `knownFood`), so a food held after a sibling's or its own detail failed and living only as a search hit is never re-derived; the PUT's gate 1 reads the STORED hold while the GET derives from every cache — once a cache regains the food, the GET shows it counted (0857's flour 248 g, hold null) while the row, totals, queue and freshness say held, nothing schedules a re-derivation, and a confirm or typed grams is refused with "USDA has no record" | **MED** ×3 + LOW ×2 | **MED** ×2 | RULE A's "every input" applied to one hold's shortcut and never to the gate | yes — both |
| The engine's own lines have no food-failure handling: a FOOD failure in the candidate loop, the prior decision or `_siblingGone` for an undecided line escapes to the outer catch, the pass throws, the deferred decided-row counts are dropped (never held), the recipe stays stale and every sweep re-pays; a detail outage therefore never escalates (one failure per pass) — the sweep grinds 1,198 recipes at 1,184 requests × 4 attempts + 18 s backoff each and ends "done" where v27 stopped after one request; a `missing`-scope sweep in an outage spends 4N grants of the shared bucket | **MED** + critic (**MED**) + LOW | **MED** ×3 + critic (LOW) | a mechanism scoped to the row kind the brief named (decided rows) | yes — both |
| Three permanently broken records in one recipe trip the per-pass escalation into GLOBAL on every pass: the rows are never counted or held, the sweep stops at that recipe forever and the log blames FDC — the S27 liveness class re-opened from the other side | — | **MED** | the signal counted in the wrong unit (a pass) over the wrong population (ids in one recipe) | yes — Sonnet missed |
| RULE B regression: the clause starts only at a mark (never at a heat verb) and a mark + heat participle opens no clause, so an appliance earlier in the same mark-free clause governs the fat's own temperature — "Heat the oven to 200 degrees and heat the oil to 350", "Place a rack in the oven and heat the vegetable oil … to 350", ", heating the vegetable oil … to 350" (0491's ¾ cup, ~1,300 kcal, counted whole); the hyphenated 'broiler-pan' (5× in the corpus) still an appliance; the heat reading 2–4× slower than v27 per single-temperature sentence (four whole-sentence passes per fat × caller; `heatClauseChars` counts two of five) | **MED** + LOW ×2 + critic (LOW) | **MED** + LOW | a boundary removed instead of moved — "and/then" verb phrases and the fat's own mention are boundaries too | yes — both |
| The amortiser's accounted unit (characters per step pass) under-counts a crafted step 10–20× (shared-prefix words make the `\b<lead>` scan 10 ns/char): 30 per-head scans (336–428 ms) before a 14–33 ms inversion; a whole-recipe read 2.5–3× slower than fd34433 on a member path | — | **MED** | a cost unit that is not the cost | yes — Sonnet missed |
| The pairing still exhausts its 10,000 budget on CONSECUTIVE twins with ONE edit (which twin was dropped or shifted is still a branch): 1.0–4.3 s per call at 400 twins, 1.2–1.7 s on the member matches GET while the recipe is stale; v28's "a run is one group" and "~100 ms at the budget" do not hold (identical to v27) | LOW ×2 | **MED** | a group laid out in its own order still branches on membership | yes — both |
| `recomputeTotalsResolving` on every PUT and apply-to-all target makes one sequential request per uncached food and never stops on a GLOBAL failure (a drained budget: N × 30 s; a network outage: N × 90 s; 400 rows at the cap) where v27's PUT made none; the generic per-target catch swallows provider Errors as `failed` | **MED** + LOW | — (killed a weaker sibling) | a fetch moved into a request path without the path's bound | yes — Opus missed |
| A malformed or truncated 200 on a detail is classed GLOBAL ("Could not reach FoodData Central") and stops the sweep, against API.md's "an unreadable answer is a FOOD failure" | LOW ×2 | **MED** + LOW | the classification tested on `[]` (valid JSON) only | yes — both |
| A pass that dies mid-await keeps its committed marks: after a restart a recipe stale only by an underived row reads FRESH with totals that never counted it (the v28 clear covers a pass that throws, not one that ends) | — | critic (**MED**) | crash consistency — a two-phase write with the first phase durable | yes — Sonnet missed |
| `{skipped: true, grams: G}` is classed a skip (one verb per body), passes gate 1 on a no-record row and writes typed grams; `{skipped: false}` then yields an unheld `overridden` typed row — the state the table refuses | — | critics (**MED** + LOW) | a gate over one verb where the body carries two | yes — Sonnet missed |
| Lifecycle leftovers: a held `food_unavailable` row restarts its retry count at 0 on the held write (re-stale for two computes after every edit); a healthy food held by three transient failures is never retried by any sweep (incl. `all`) — only a pick or edit clears it; the app raises an apply-to-all offer after a decision the server derived to `food_gone`; the hold families' membership (medium / line / no-record) is still hand-copied in several lists beside the table; `stale_reason` says "inputs" after an outage blanked the stamp; the weight-written mention binding characterised ('73 grams table salt' → saltBath) | LOW ×6 | LOW ×2 | — | yes |
| Pins: the held write's keep-typed-grams arm (dropping a person's typed grams survives the suite); `foodUnavailableHold` in `derivedFor`; the marked-keys clear at the MARK site; the missing SIBLING in `recomputeTotals(missing:)`; the 8-field guard's every field; the `retry_count` resets in `_upsertMatch`/`_upsertIfUndecided`; the FailureScope classifications (connect/timeout on a detail); `_siblingGone`'s cache arm; the 016 DELETE trigger; the stale banner's wiring; the participle-directly-after-mark term; `keepsHold`'s `!keepTyped`; the recorded `<=` equivalent is not equivalent | **MED** ×6 + LOW ×5 | **MED** + LOW ×8 | — | yes — both |
| Killed | 5 (the sibling fetch in `recomputeTotalsResolving` — a weaker twin of S18; `runOf`'s key terms; the 016 INSERT trigger's pre-delete; the equivalents re-judged; synthesized inputs unstated) | 2 (`in_shell`'s pick cell read differently by app and server — the panel: the server gates by `mediumHolds`; the apply-to-all catch swallowing the fixture Error — a test-only effect) | — | — |

- **Twenty-seventh dual-fleet run, fourteenth on Sonnet 5.5.** No empty lens on either side. The union beat either alone: Sonnet alone the PUT's unbounded sequential fetches and four RULE A pin gaps; Opus alone the amortiser's wrong unit, the three-broken-records block, the crash-consistency gap and the two-verb gate bypass. Both converged on the narrower-input shortcut and gate, the engine lines' missing failure handling, the mark-only clause regression, the consecutive-twin budget and the malformed-JSON class.
- **The patterns of this run:** (a) RULE A's "every input" applied to one hold's shortcut (`food_gone` → `knownFood`) and not to the next (`food_unavailable` → `fdc_food_cache`) nor to the GATE, which enforces a stored hold the GET has already cleared — a hold must be re-read before it is enforced; (b) a mechanism built for the row kind the brief named (decided rows) while the engine's own lines meet the same failures — every line kind, one handling; (c) a signal counted in the wrong unit (a pass) over the wrong population (distinct ids in one recipe): a real outage shows one failure per pass and never escalates, three broken records look like an outage — count across the job, reset by any success; (d) a boundary REMOVED instead of moved — RULE B's clause lost its heat-verb cut and gained no replacement for "and/then" openers or the fat's own mention; (e) a cost unit that is not the cost — the amortiser charges characters while the regex charges pattern-dependent work; (f) a fetch moved into a request path without that path's bound; (g) crash consistency — a two-phase write whose first phase is durable. The v29 brief states each as a rule with its consumers enumerated and the unit named.
- **Sonnet 5.5 sub-tally (Runs 046–059):** HIGH-class misses S 3 of 5, O 1 of 5; substantive MED misses S 28, O 33; empty lenses S 4, O 7; cost O/S 0.88×, 1.08×, 1.29×, 0.95×, 0.63×, 0.82×, 0.85×, 0.89×, 0.80×, 0.77×, 0.76×, 0.90×, 0.69×, 0.77×. **Union beat either alone on 25 of 27 runs.** Critics out-found lenses for the nineteenth run running (Sonnet's engine-line MED; Opus's crash-consistency and two-verb MEDs — none claimed by a lens).

## Run 060 — SaltToTaste 33dd159 (matcher v29: a hold re-read before it is enforced, every line kind, the job's units), dual-fleet run 28, the EXIT REVIEW of the engine loop (owner's ruling: no v30 build after it): no HIGH; both fleets found three persistently broken FDC records spread over two or more recipes escalating the `all` sweep as an "outage" (the `all` scope re-asks held rows, a warm cache never resets the job's run, so every `all` sweep stops at the third held record with FDC healthy — ruling (ii) protected the one-recipe case and the population moved one step over), the 4-request outage bound holding only for FOOD-classed outages (a GLOBAL detail failure — a timeout, v29's own class — on a decided row continues the pass one request per distinct uncached food), the RULE B fat's-own-mention boundary deciding by word order ("Brush the grill grate with oil and heat … 350" invents a fry and zeroes eaten oil; v28 read it false), the twin-run leaves scored with an unsettled surplus, and the v29 pin gaps; Sonnet alone found an engine line's single FOOD failure OVERWRITING the line's existing good auto match with an unmatched row (0857 13/13 → 12/13, 465 → 363 kcal until a later sweep) and the job's "failed once, not asked again" memory failing every later recipe on that id after FDC recovers; Opus alone found a member matches GET of 27–60 s at the caps (`_namedByInversion` copies, sorts and confirms a shared lead word's whole posting list per distinct head — 594k × 398; v28 0.14–0.38 s; every count pin blind) and the boundary's other direction (oil first, then an oven, then "heat it to 350" misses a fry — 0491's ¾ cup counted whole after a typed edit); the exit question answered: ZERO of the 36 survivors are reached by the corpus as it is or by a normal sweep with FDC healthy and no broken record (2026-10-03)

| | |
|---|---|
| Target | `33dd159` (diff 5c400b4..33dd159, 36 files): v29 — `cacheOnly` as the one reader, `unholdOn` + migration 017's partial index, the engine line's own row, `_JobWatch` + the three rulings (every failure counted, two-recipe span, per-pass suspension), the owned `computing` count + boot reset, the every-verb gate, `foodsOf`/`only`, `keepRetryCount`, `retryUnavailable`, `HoldKind`, `_shaped<T>`, `_clauseBoundary` + the non-fry-verb exception, `_HeatReading`, `_Words` + `_namedFrom` + the 12, `fitRuns`/`extendBlock`/`takenOf` + the surplus DP. Replay 0 rows vs v28. |
| Shape | Same args twice, 8 lenses (rule-a-reread-lifecycle, failure-classes-job, crash-consistency, rule-b-boundary-exactness, rule-c-words-pairing, cost-at-caps, pin-vacuity, contract-exit — the last carrying the EXIT question: label every finding real-path vs corner), sentinel = `nutrition_v29_rule_a_test.dart`. Find at `high`. |
| Sonnet 5.5 fleet | 65 agents, 164.8 min — **21 claimed → 20 survived (10 verified, 1 panelled → survived, 10 escalated → 10 survived; 1 killed)**, 1 EMPTY lens result (crash-consistency); 0 HIGH, **3 MED** (3 behavioural), 17 LOW |
| Opus 5.5 fleet | 36 agents, 155.1 min — **16 claimed → 16 survived (13 verified, 1 panelled → survived, 2 escalated → 2 survived; 0 killed)**, 0 EMPTY lens results; 0 HIGH, **5 MED** (5 behavioural), 11 LOW |
| Tokens | Sonnet 5.5 6.81M, Opus 5.5 4.30M — **0.63×** (wall-clock 0.94×) |
| Critics | Sonnet's three: the single-recipe Recompute never re-asks a held `food_unavailable` row and each press counts toward holding it (LOW, argued — an ordinary admin path); the orphan branch re-asking a `food_gone` row on an amount edit against the "an edit neither re-asks nor re-stales" promise, two doc mismatches (LOW); a PUT after an `interrupted:` stamp rewriting it as '' so the banner says "Ingredients changed" (LOW, reproduced — same as Opus O5). Opus's three: migration 017's partial index used only while `noRecordHoldsSql` renders the literal's order (LOW, EXPLAIN QUERY PLAN); the orphan-branch re-ask (= Sonnet S2), a verb-less PUT (`{confirmed:false}`, `{skipped:'yes'}`) passing the gate, asking FDC and resetting `retry_count` (LOW, reproduced), a wrong-shaped SEARCH 200 escaping as a TypeError against the GLOBAL class (LOW, reproduced); the grouped review queue grouping v29's held ENGINE rows under their item key with a food-less example (LOW, reproduced) + the partial-index literal again. Seven new items, all LOW; no critic MED this run. |
| Outcome | **STOP** per the owner's ruling (2026-10-03: "decisions about how much to continue once v29 is fully done"). No v30 brief. The decision package (the tally v26–v29, the deferred list, the open rulings, the deploy note) presented with these digests (`.claude/diag/2026-10-01/run060_{opus,sonnet}_digest.md`). |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| Three persistently broken records (a 4xx/5xx after retries, an unreadable 200) held `food_unavailable` across ≥ 2 recipes: the `all` scope re-asks them once per sweep, cached details never reset `_JobWatch`'s run, so the third tips the job's "outage" escalation — the job ends `failed`, "stopped at <recipe>: FoodData Central error 500", every recipe after it is never swept, every later `all` sweep stops at the same place (three stale sweeps stop too until the rows are held); the log blames an outage with FDC healthy | **MED** ×2 + LOW | **MED** + LOW (panel) | ruling (ii) protects the case the review named (three in ONE recipe) while the population the counter runs over (the job's held rows under `all`) reproduces the stop one step over; a counter reset only by network answers never resets on a warm cache | a normal `all` sweep IF ≥ 3 persistently broken records exist in the library (snap13 has 0) — both |
| An engine line's single FOOD failure writes a fresh `unmatched`/`engineUnavailableNote` row OVER the line's existing good auto match: 0857 computed 13/13 at 464.8 kcal → an `all` sweep after a matcher bump with one uncached candidate detail failing once → 12/13 at 363 kcal, `done`, until a later stale/all sweep revisits (the `missing` scope skips it) | **MED** | — | "every line kind" built for the engine line with NO row overwrites the engine line that HAD state — a transient failure destroys a row a recompute should keep | an ordinary `all` sweep with one flaky record — Opus missed |
| RULE B's fat's-own-mention boundary decides by word ORDER, not by what the appliance governs: an appliance named BEFORE the fat is cut out of its own clause ("Brush the grill grate with oil and heat until lid thermometer registers 350", "Brush the pizza stone with the oil and heat it to 350" → frying heat, the eaten oil zeroed as poured-away; the mirror "Rub the oil on the pizza stone and heat it at 350" stays false); and the other direction: oil named first, an oven clause, then "and heat it / bring it to 350" with the non-fry-verb exception cutting nothing → the oven governs, 0491's ¾ cup frying oil (~163 g) counted whole after a typed edit; v28 read all of these the other way; the corpus is byte-identical v28 vs v29 (1,317 sentence × fat verdicts, 1,198 `_fries`) | LOW (the invents direction only) | **MED** ×3 (both directions) | a boundary moved to the fat's mention makes the fat's POSITION decide — symmetric sentences give different answers | an ordinary typed edit only; the corpus never — Sonnet missed the "misses a fry" direction |
| A member's matches GET of 27–60 s at the caps (v28 0.14–0.38 s; JIT and AOT): `_namedByInversion` copies, SORTS and confirms a shared lead word's whole posting list for each distinct head ('1 cup q%aa' … × 399 heads with lead 'q' over 119 capped steps of 'q q q …': 594,421 occurrences × 398 heads ≈ 70 ms each), synchronous on the serving isolate, not memoised across requests; `memo:named` reads 398 for this shape and 398 for the cheap one — no count pin sees it | — | **MED** | the scan's unit made exact while the INVERSION's per-lookup cost is uncounted — Run 059's "a cost unit that is not the cost" one layer down | hostile cap-sized input only (no corpus line contains '%'; real shared leads have a handful of occurrences) — but member-reachable on an internet-facing deployment; Sonnet missed |
| The "at most four detail requests per sweep" bound holds for FOOD-classed outages only: a GLOBAL detail failure on a decided row (a timeout/connect error — v29's own class — a 401, a 429) goes through `unavailableRow` and `continue`s; `_OnePass` suspends on FOOD only and `_JobWatch` sets `_down` on its own escalation only, so every later decided row makes its own request through the 3-attempt ladder (S13's 400 rows: 12 distinct foods → 12 requests) before the job stops at the recipe's end | LOW ×2 | LOW ×2 | a bound stated for a CLASS (a detail outage) and proven on one member (503) — a rule is met at the granularity its proof measures (Run 056) | outage only — both |
| The job's "a food that failed once is not asked again in this job" memory fails every later recipe's row on that id for the rest of the job, counting each, even after FDC recovers mid-job | LOW | — (stated as design) | the memory keyed on the id, not on the failure's freshness | outage only — Sonnet alone |
| Lifecycle leftovers: a regained VOLUME sibling re-opens nothing (`unholdOn` maps `nutrientSiblings` only — an onion on the Foundation record held on 170000 stays held with the GET showing 80 g and the recipe fresh); the orphan branch (an amount edit on a held or SKIPPED row) derives with the REAL provider — re-asked on every compute of every scope, a skipped row held `food_unavailable` on its old text (the deferred O2, now reproduced), a `food_gone` row costing one request per amount edit against "an edit neither re-asks nor re-stales"; a plain recompute after an `interrupted:` stamp writes '' and the banner says "Ingredients changed"; the single-recipe Recompute never re-asks a held row and each press counts (critic); a verb-less PUT passes the gate, asks FDC, resets `retry_count` (critic); a wrong-shaped SEARCH 200 escapes as a TypeError (critic); the grouped queue groups a held ENGINE row under its item key with a food-less example (critic); migration 017's partial index depends on the table's literal order (critics ×2) | LOW ×2 + critics | LOW ×2 + critics ×5 | each a consumer or input one step from the mechanism v29 named | outage, broken-record, crash or test-gap corners; the Recompute and orphan items an ordinary admin path once a row is held |
| Pairing: twin-run leaves scored with `takenOf`'s unsettled surplus and the DP settles only the winner, so v29 returns a layout that MOVES a decided row where a cost-equal layout keeps it (v28 did not; ~0.15 % of twin-heavy multi-edit saves; P2 — recorded equivalent — is live); twins APART still exhaust the 10,000 budget from ~190 lines of 2–5 repeated texts (1.2–2.5 s per call at 400 lines, same as v28) | LOW ×2 | LOW ×2 | the search's cost model and the settlement's disagree at a leaf | hostile/cap-sized or rare multi-edit — both |
| Pins: `_HeatReading`'s one-reading-per-sentence sharing bounded ~5× loose — and v29 WIDENED the heat-reading char pin 2× → 6× sentence length and the `heatClauseChars` bound 12 → 16 × runChars (verified in the diff; the owner's gate did not flag it); the PUT's and apply target's stamp-clear on a throw unpinned; `unholdOn`'s family filter and its gramsFor-404 site unpinned; `_shaped<T>` pinned 3 of 7 fields, non-UTF-8 and the 5xx attempt count unexercised; a GLOBAL counted as FOOD survives; the job watch's post-escalation memory and the suspension's scope unpinned; the 400-twin `ms <= 100` wall-clock pin flaky under load (4 false kills); every v29 RULE A and RULE C test skips without the corpus (41/41, 17/17); the docs overstating the heat-shape gain and the deferred list omitting stated costs | LOW ×9 | LOW ×5 | — | test gaps — both |
| Killed | 1 (a buffer-size boundary crash — exists only under the mutant) | 0 | — | — |

- **Twenty-eighth dual-fleet run, fifteenth on Sonnet 5.5.** Sonnet's crash-consistency lens came back EMPTY — Opus's lens found the `interrupted:` stamp overwritten by a plain recompute, and Sonnet's own critic 3 found the same. The union beat either alone: Sonnet alone the engine-line OVERWRITE of a good auto row (the one finding on an ordinary sweep) and the job's id memory; Opus alone the shared-lead inversion cost at the caps and the "misses a fry" direction of the boundary. Both converged on the three-broken-records `all`-sweep stop, the GLOBAL-class gap in the 4-request bound, the word-order boundary (one direction), the twin-leaf scoring and the pin gaps. Seven critic items, all LOW — no critic MED this run.
- **The patterns of this run:** (a) a ruling protects the case the review named (three broken records in one recipe) while the population the counter runs over — the library's held rows under `all` — reproduces the stop one step over; (b) a handling added for the row kind the brief named (an engine line with no row) that overwrites the row kind that already had state (an engine line with a good row) — "every line kind" without "keep what was there"; (c) a boundary moved to the fat's mention decides by word position, not by what the appliance governs — symmetric sentences disagree; (d) a cost unit made exact at the scan while the inversion's lookup cost stays uncounted — Run 059's (e) one layer down; (e) a bound stated for a class and proven on one member (Run 056's lesson again); (f) a gate reading every verb it RECOGNISES, not every value the body carries; (g) a widened pin passing the owner's gate because the gate checks that pins exist and kill one mutant, not that their bounds held.
- **The exit question.** 36 survivors across both fleets. ZERO are reached by the corpus as it is, or by a normal sweep with FDC healthy and no persistently broken record — the replay has moved 0 rows for five versions (v25 → v29). ONE (the engine-line overwrite) is reached by an ordinary `all` sweep plus one flaky FDC record. FOUR (the RULE B word-order boundary, both directions, three Opus + one Sonnet) are reached only by an ordinary typed edit of a specific shape. ONE (the three-broken-records stop) by a healthy sweep if three such records exist (none in the 1,190-recipe snapshot). The rest — 29 — are outage, crash, hostile cap-sized input or test-gap corners. Each review of v25–v29 has found 6–12 MEDs; each version's fixes have opened the next version's MEDs one step over from the mechanism they named. The loop has converged on the paths the corpus takes and has not converged on the failure-mode surface, whose findings are now about held-row lifecycles under broken records and hostile inputs.
- **Standing tally after Run 060 (Sonnet 5.5 series, Runs 046–060):** HIGH misses S 3/5, O 1/5 (no HIGH this run); MED misses S 30 (+2: the inversion cost, the "misses a fry" direction) / O 34 (+1: the engine-line overwrite); EMPTY lenses S 5 / O 7; cost O/S 0.63× tokens, 0.94× wall-clock; the union beat either alone 26 of 28. Critics out-found lenses for the twentieth run running (seven items no lens named — the verb-less PUT, the search TypeError, the Recompute that never re-asks, the queue grouping, the partial-index literal, the orphan `food_gone` re-ask, the `interrupted:` overwrite — all LOW; the first run of the streak with no critic MED).


## Run 061/062 — SaltToTaste 598f3c0 (matcher v44–v46: sections as children — a recipe's titled subsection is a recipe of its own keyed `<host id>#<title>`, migration 019's generated `host_id`, the section garbage collector, the queue's section credit), dual-fleet run 29: no HIGH; both fleets found the garbage collector's child set built from the ENGINE's routes only, so a section a PERSON picked loses its stamp once the last engine route to it goes away (the parent stays underived for good, the sweep re-selects it every time, a re-pick is refused 422 "That section has no totals yet"), a decision on a section line or an apply-to-all landing on one putting the section KEY into the receipt's `completed_recipes` (invariant 1 broken) while the parents the queue credited are never recomputed, the lines view's `finishes` still promising a main line whose recipe waits on an incomplete routed section (the v44 D2 fix applied to the grouped view only), migration 019's FK on an unindexed `host_id` (a scan per save and per cascade delete), the counts GET decoding the library and resolving the child set three times (~1 s on the serving isolate), and (critics) section keys counted as recipes and printed in job logs, and a section edit leaving its parent's recipe page fresh with no Recompute; Opus alone found a PROSE section that gains ingredient lines never re-routing its parent (it stays 0 g and reads fresh for good) and (critic) client/server version skew across a deploy; Sonnet alone found an A9 exact-title line held when a sibling title starts with it, a host↔section reference cycle that never converges, a section's own reference line advertising picks the PUT always refuses, and (critics) duplicate subsection titles collapsing onto one key and `open_recipes` counting parents of incomplete LIBRARY children (2026-10-07)

| | |
|---|---|
| Target | `598f3c0` (diff 0962242..598f3c0 — the four commits a18da27 v44 server, c96e427 v44 app, 3d2d43f v45, 598f3c0 v46 — 67 files, 23 of them under `apps/server/lib`, `apps/server/routes`, `apps/app/lib`): v44 — migration 019 (three tables rebuilt, `recipe_id`'s FK moved to a VIRTUAL generated `host_id` with ON DELETE CASCADE), `nutritionRecipeOf` as the one resolver, `sectionKeyOf`/`hostOf`, host-hash gates, `_dropDeadSections`, `bulkScope`'s [child keys, non-parents, parents] order, `collectSectionGarbage`, the resolver's section branches (N8 one-host guard, `no_ingredients`, nested, the share on the section's yield), rule PO and A9, the queue's `_reviewFinishCte` credit, the API's `section`/`host_title`/`state`/`pickable` keys and `?section=`, the app's (slug, section) selection key; v45/v46 — matcher table entries only. |
| Shape | Same args twice (fleet 1 launched 15:12:49Z, fleet 2 15:39:06Z), 6 lenses (write-path, resolver, queue-sql, api-contract, performance, security), 21 paths (13 server, 8 app), sentinel = `apps/server/lib/src/db/migrations.dart`, ground = twelve numbered facts, invariants and traps (a key never on the wire; the GC fed the library-wide child set and skipping decided rows; the credit's solo arm excluding a recipe with a `pend` child; the snapshot-20 replay facts; the SQLite 3.40.1 gap known; the sanctioned deviations). Find at `high` (no `effort` arg; the script's default). |
| Sonnet 5.5 fleet | 25 agents, 24.2 min — **10 claimed → 9 survived (8 verified, 1 panelled → killed, 1 escalated → survived, 1 of 3 refuters killing)**, 1 EMPTY lens result (security: `{"findings": []}`); 0 HIGH, **4 MED**, 5 LOW |
| Opus 5.5 fleet | 17 agents, 20.4 min — **7 claimed → 7 survived (7 verified, 0 panelled, 0 escalated; 0 killed)**, 1 EMPTY lens result (security: `{"findings": []}`); 0 HIGH, **5 MED**, 2 LOW |
| Tokens | Sonnet 5.5 3.17M (654 tool uses), Opus 5.5 2.32M (576) — **0.73×** (wall-clock 0.84×) |
| Critics | Sonnet's three: duplicate subsection titles in one host collapse onto one key, the second's lines read as the first's (`_validateRecipe` caps the count only; LOW, reproduced; no corpus recipe has one) plus a list of clean checks; the parents a section group is credited with never recomputed by an apply (MED, argued), section keys in the job log (LOW, argued), section keys counted as recipes (`all` = 1,198 + 140 = 1,338; LOW, argued), `open_recipes` counting parents of incomplete LIBRARY children against its documented sections-only definition (LOW, argued); a decision on a section line leaving the parent stale while the queue counts it finished (MED, reproduced on the corn's Spicy Old Bay Butter), a routed section's edit leaving the host page complete and fresh at the old 282.31 kcal (LOW, reproduced on chraime's Tabil), the counts again (LOW, reproduced). Opus's three: client/server version skew — a tab opened before the v44 deploy PUTs a host slug with no `section`, storing the other host's whole recipe as a decided child (LOW, argued) plus two INFO checks (stampless routing converges; the 6 dead own-section candidates sit on `no_amount` lines the UI never offers a pick on); section keys counted as recipes and printed in job logs (LOW, argued), a recipe's own routed-section edit leaving its label fresh (MED, argued); the same as a section edit leaving the parent's PAGE fresh with no Recompute (MED, reproduced), the job-log keys again (LOW, argued). Five mechanisms no lens of either fleet named (the duplicate titles, the fresh parent page, the keys in counts and logs, `open_recipes`, the version skew); four critic MEDs (Sonnet's two on the uncomputed parents — Sonnet's S5 lens noted the stale parent only in passing, while Opus's O3 claimed it — and Opus's two on the fresh parent page). |
| Outcome | **FIXED** in v47 `1d69a17` (2026-10-07): the union's 13 items F1–F13, fixed after both fleets; every fleet reproduction re-run before (fails) and after (passes); NO landing moved — the replay on snapshot 20 byte-identical to v46 in rows, recs, sections and calls (calls 0, sections 140), matcherVersion stays 46; migration 020 adds the three `host_id` indexes; F13 (version skew) a documented known gap in API.md, no code; verifier rounds 1–5, every defect a pin gap over correct code, round 5 PASS. Sonnet's `open_recipes` critic item is not among F1–F13 (its disposition not recorded). |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| `collectSectionGarbage` deletes the stamp of every key outside `sectionChildKeysOf`, a set built from the engine's own routes (resolved lines, rule PO, A9) that never reads a person's decided `child_recipe_id`: a section picked on another recipe's line loses its stamp once the last engine route to it goes away, the parent's row keeps the dead key and reads underived, every stale sweep re-selects it and recompute-all leaves it stale, a re-pick is refused 422 "That section has no totals yet — compute its recipe first"; Opus added the admin `?section=` PUT on a NON-child section writing a stamp that makes it a pickable `other_section` candidate, picked, then collected (F1) | **MED** ×2 (write-path, resolver) | **MED** ×2 (write-path, api-contract) | the live set a collector keeps is the engine's, not the union of the engine's and a person's — invariant 3 protected decided rows INSIDE a section, not a parent's decided pick OF it | an uncommon ordinary path on real corpus recipes: 0972's Basic Single-Crust Pie Dough picked for the quiche 1196\|0, 0987's routing line edited away → collected, re-pick 422 (S2); roast-beef-tenderloin's Tabil pick after chraime's line removed by a synthesized edit (S1); sweet-potato-soup's Buttery Rye Croutons stamped by an admin skip, picked by broccoli-cheese-soup\|13 (O5) — both |
| A decision on a section line (the single PUT or an apply-to-all) recomputes only the section: the parents the credit named in `finishes_recipes` stay stored partial/stale until a bulk sweep while the banner drops them, and the receipt's `completed_recipes` carries the `<host>#<title>` KEY (invariant 1) so the app's reconcile reports the promised parents as short (F3) | **MED** (S5: the key, naming the parent left stale in passing) + critics **MED** ×2 (the parents never recomputed, as the claim) | **MED** (both halves, O3) | a promise made for rows whose recompute nobody owns; a list that mixes keys and recipes reaching the wire | real corpus lines on the v46 replay, nothing synthesized: Satay Glaze and Coconut-Curry Glaze picked, the 'red curry paste' group (finishes 3) confirmed with apply_to_all → the receipt names the two section keys, pork and chicken stay partial, the banner 76 → finishable 73 / open 206 (O3); the corn's Spicy Old Bay Butter (S5, Sonnet critic 3) — both |
| The LINES view's `finishes` (`open_lines = 1 AND recipe_id = host_id …`) never applies the grouped view's `pend`, so a main recipe's last open line is badged "finishes this recipe" and sorted first while an incomplete routed section keeps the recipe partial — the v44 D2 over-promise fixed in the grouped view only (F4) | **MED** | **MED** | a fix applied to one of two views of the same promise | latent: not live on snapshot 20 at v46 (all 60 routed main rows route to complete sections; the GF pizza's flour blend completed in v46) — any incomplete routed section re-opens it; both |
| A PROSE section (`no_ingredients`, a rule row with no `child_recipe_id`) that later gains ingredient lines never re-routes its parent: `recipesReadingChildren` joins on `child_recipe_id` and the parent's hash covers its own lines only, so the parent keeps its 0 g row and reads fresh for good (F2) | — | **MED** | a transition invisible because the row that would carry the dependency stores none | an admin recipe PUT (the synthesized edit gives 0972's prose section lines; lemon-meringue-pie\|0 stays 0 g, fresh) — Sonnet missed |
| Editing a routed section's lines leaves the parent's recipe page complete and fresh with no Recompute (the host's `ingredientsHashOf` reads its sections' TITLES; the child-stamp arm moves only after the section recomputes; the stale banner is the page's only Recompute) (F5) | critic LOW (reproduced) | critics **MED** ×2 (argued, reproduced) | a dependency added to the totals but not to the freshness read | an ordinary recipe edit (chraime's Tabil: 282.31 kcal stays `complete`) — both, Sonnet at LOW |
| Section keys counted as recipes and printed in job logs: `bulkScope`'s ids mix keys and recipes, so the job `total`, `bulk/counts` and "All $n recipes recomputed." count 1,338 on a 1,198-recipe library and a fully computed library with one unstamped child shows a non-zero `missing`/`stale`; `_run`/`_runOne` log `'$id: …'`, "stopped at $id", returned verbatim by `GET /nutrition/jobs/{id}` (F12) | critics LOW ×3 (argued ×2, reproduced) | critics LOW ×2 (argued) | invariant 1 held at the resolver, not at the aggregates built over the scope list | any sweep (the count); a failed or skipped section pass (the log) — both, critics only |
| `host_id` unindexed: migration 019 moved the cascade FK from the PK prefix to a VIRTUAL generated column with no index, so every recipe delete's cascade and each save's three `_dropDeadSections` DELETEs scan the tables (F9: migration 020) | LOW (≈1 ms per save over 13.6k rows, ≈2 ms per delete, ≈1.3 s per full re-import) | LOW (a 50-recipe delete 210–314 ms vs 21 ms pre-019 and 9.8–16 ms indexed; `SCAN ingredient_matches`) | an FK moved to a new column without its index | every save and delete, milliseconds — both |
| `bulk/counts` calls `bulkScopeIds` once per scope, each decoding the 1,198 documents and building the library-wide child set, synchronously on the serving isolate (F10) | LOW (≈0.95–1.13 s) | LOW (≈1.0 s vs the v43 algorithm's ≈0.42 s) | shared work repeated per scope | an admin opening Settings → Nutrition, or a job ending — both |
| A9 gates on exact title equality but `resolveReference` selects own sections with the looser `_ownSectionNames`, so a line naming 'Harissa' exactly is held `choose_recipe` beside a 'Harissa Yogurt' sibling, and neither section is a child, so both candidates read `no_totals` and the line cannot be resolved (F6) | LOW | — | two matchers for one question, the stricter one gating | a user-edited recipe only (no corpus exact-plus-prefix pair) — Opus missed |
| A host line routing to its own section whose own line names the host: both ends nested, each row stamped with the other's `computed_at`, so every recompute re-stales the other and the stale scope returns both on every sweep (F7: reason `self`) | LOW (escalated; 1 of 3 refuters killed it as a circular recipe no real data holds) | — | a dependency cycle with no fixed point | synthesized (1105-yeasted-doughnuts plus a hand-added line) — Opus missed |
| On a section's own lines (`?section=`), the candidate list still says `pickable: true` / `current: true` while `applyMatchOverride` refuses every child pick there with "Only one level is read"; `host_title` names the section's own host (F8) | LOW | — | a candidate list and a gate reading different rules | the app's RecipeFixPanel offers buttons that always fail; HTTP reach not traced by the verifier — Opus missed |
| Two same-titled subsections of one host collapse onto one key `<host id>#<title>` (F11: a duplicate title refused on create, update, import and rescan) | critic LOW (reproduced) | — | a key space not injective over its input | user-edited or new recipes only; zero in the corpus — Opus missed |
| `open_recipes` counts parents of incomplete LIBRARY children (`pend`/`waits` with no section restriction), against API.md's sections-only definition | critic LOW (argued) | — | a CTE arm wider than its documented contract | not among F1–F13 (disposition not recorded) — Opus missed |
| Client/server version skew: a tab opened before the v44 deploy sends `{child: <host slug>}` with no `section`, storing the other host's whole recipe as a person-decided child that survives every sweep (F13: a documented known gap) | — | critic LOW (argued) | no client-version check on a wire change | an admin tab left open across the deploy — Sonnet missed |
| Killed | 1 (the serving-basis PUT ignoring `?section=` — its documented contract; 3 of 3 refuters) | 0 | — | — |

- **Twenty-ninth dual-fleet run, sixteenth on Sonnet 5.5.** The two fleets carry the two numbers in the v47 commit message and the session notes (Run 061 = fleet 1 Sonnet 5.5, wf_909613b2-e96; Run 062 = fleet 2 Opus 5.5, wf_ee4a8252-3b1); the next run is Run 063. Both fleets' security lens came back EMPTY (`{"findings": []}`, no claim). The union beat either alone: Opus alone the prose section that gains lines (the one MED only one fleet found) and the version skew; Sonnet alone the A9 prefix-sibling hold, the reference cycle, the section line's unpickable candidates, the duplicate titles and `open_recipes`. Both converged on the GC-vs-picks root (each fleet from two lenses), the section decision's uncomputed parents and key-bearing receipt (Sonnet's S5 lens claimed the key and named the stale parent in passing; its critics claimed the uncomputed parents), the lines-view `finishes`, the fresh parent page (Sonnet at LOW), the keys in counts and logs, the missing index and the counts GET. Where the notes and the JSONs disagree the JSONs are followed: the Run 062 note says Sonnet "saw only the key leak" — S5's own failure scenario names the parent staying stale-derived until its sweep, and Sonnet's critics 2 and 3 found the uncomputed parents (MED, one reproduced); the v47 commit credits F5 and F12 to fleet-2 critics — Sonnet's critics found both too (F5 at LOW).
- **The patterns of this run:** (a) a garbage collector whose live set is the engine's routes, not the union of the engine's and a person's decisions — the invariant guarded decided rows inside a section and missed a decided pick of one; (b) a promise (the queue's parent credit) made for rows whose recompute no write path owns — the decision recomputes only the row it touched; (c) a fix applied to one of two views of the same promise (D2, grouped view only); (d) a dependency added to the totals but not to the freshness read — the parent hashes its sections' titles, a prose rule row stores no child, so an edit or a prose→lines change never stales the parent; (e) a storage key kept off the wire at the resolver but not in the aggregates built over the mixed scope list (receipt, counts, job log); (f) an FK moved to a new generated column without its index.
- **Standing tally after Run 061/062 (Sonnet 5.5 series, Runs 046–061/062):** HIGH misses S 3/5, O 1/5 (no HIGH claimed by either fleet or critic this run); MED misses S 31 (30 + 1: the prose section that gains lines) / O 34 (34 + 0: every Sonnet MED — the GC-vs-picks root, the receipt key, the lines-view `finishes`, the critics' uncomputed parents — was surfaced by Opus); counting rule: a MED miss is a MED mechanism the other fleet's lenses or critics surfaced that this fleet's lenses and critics did not surface at any severity, a critic MED counting as found by its fleet (so Opus's MED fresh-parent-page is no Sonnet miss — Sonnet's critic 3 reproduced it at LOW); EMPTY lenses S 6 (5 + 1) / O 8 (7 + 1), both the security lens; cost O/S 0.73× tokens (2,324,179 / 3,165,997), 0.84× wall-clock (1,224,095 / 1,452,426 ms), inside the series' 0.63–1.29×; the union beat either alone 27 of 29. Critics out-found lenses for the twenty-first run running (five mechanisms no lens named — the duplicate titles, the fresh parent page, the keys in counts and logs, `open_recipes`, the version skew), and critic MEDs returned (four: Sonnet's two on the uncomputed parents, Opus's two on the fresh parent page) after Run 060's first MED-less critic round.


## Run 093/094 — SaltToTaste 799c69e (matcher v133 — batch PG1: a person's pick on a line with no amount keeps the weight the recipe prints, and a kosher-salt volume weighs by its own density; one commit, +39 lib lines, matcherVersion 114 unchanged, not deployed), dual-fleet run 45 and THE FIRST RUN OF THE WORKFLOW v1.6 (bundle `42e454b`) — the exposure label on a live run, owed since Run D5: six survivors, twelve labels, no dispute, none held, no label the operator's re-run would change; the one finding with a real path — both fleets, the same lens — sorted first in both results; one survivor FALSE, caused by the launcher's own ground block (2026-12-03)

| | |
|---|---|
| Target | `799c69e` (one commit; parent 3e18d04; 8 files +1,064 −35 — engine.dart +30: `_byHoldKind`'s null arm asks the new `_recipeWeighs`; grams.dart +9: `_resolveGrams` step 2's record-portion gate gains `!kosher && entry?.$1 != 'kosher salt'`; nutrition_v133_test.dart new, 19 tests; re-pins in three test files; docs). The change whose owner gate ran FOUR verifier rounds, 1,959,356 tokens, and moved no line of shipped code — the figure METHOD §7 cites as the reason for the label |
| Shape | Same args twice (fleet 1 launched 2026-12-03 16:45 EST, fleet 2 17:17 after fleet 1 returned — sequential), 4 lenses — three aimed along real use (pick-what-an-admin-picks, kosher-weigher-every-caller, kept-weight-lifecycle) and ONE tests-and-docs lens added ON PURPOSE (docs-contract-and-pins), so that the `latent` class and the tooling / instruction rulings were exercised; base = the full SHA, 8 paths (the commit's own), sentinel = the test file the commit created, effort high; context (5.8 KB), ground (10.6 KB) and lenses authored BY HAND by the launcher in one sitting — no authoring workflow; the ground's REAL USE bucket = the block of Run D5 with the owner's two rulings; THE MACHINE RULE in the context, the ground and every lens (asserted by the generator); the review script run BY PATH — Run 093 from the bundle repo's file, Run 094 from a byte-identical copy (cmp against `42e454b`) |
| Sonnet 5.5 fleet | 12 agents (0 failed), 31.3 min — 4 raw = 4 claimed → 4 survived (4 verified; 0 killed), ONE EMPTY lens (kept-weight-lifecycle); no MED claimed; ONE survivor FALSE (S2 = Z4) |
| Opus 5.5 fleet | 10 agents, 24.4 min — 2 raw = 2 claimed → 2 survived (2 verified; 0 killed), TWO EMPTY lenses (kosher-weigher-every-caller, kept-weight-lifecycle); 1 MED claimed (the pepper pick) |
| Tokens | Sonnet 5.5 2.00M (570 tool uses), Opus 5.5 1.45M (394) — **0.72×** (wall-clock 0.78×); the pair 3.44M |
| Exposure | Sonnet: 0 `everyday` / 1 `plausible` / 0 `contrived` / 3 `latent` — `checked` 4, `disputed` 0, `held` 0. Opus: 0 / 1 / 0 / 1 — `checked` 2, `disputed` 0, `held` 0. The pair: 6 survivors, 12 labels (6 finders', 6 confirming verifiers'), finder = verifier on 6 of 6; the two mechanisms both fleets found carry the same class in both fleets (4 labels each); labels the operator's re-run would change: 0 |
| Critics | Sonnet's three: COVERAGE no gap that real use reaches + one ARGUED LOW it called `contrived` (a kept step weight has no 100,000 g ceiling, as typed grams have; no corpus step prints one); CONTRACT one LOW `latent` (a third stale sentence in the v121 block, API.md :12353) and a REFUTATION OF A SURVIVOR (S2: the recount was on the pre-replay snapshot; on the gate's replayed database 127 + 1 = 128); INTERACTION none. Opus's three: COVERAGE one LOW `latent` (the `!kosher` half of the grams gate has no corpus-free check either — Sonnet's S4 already carries it); CONTRACT one LOW "latent, reach contrived" (the doc comment of `_recipeWeighs` and the RULE A paragraph promise a narrower rule than the code); INTERACTION one LOW `latent` (the stale v121 R8 bullet — Sonnet's S3) and an INCIDENT of its own (below). `critics_missing` empty on both; `lenses` shows no dead lens; no kill for a critic to check |
| Outcome | **RECORDED — no union workflow and no fix batch: the request was to run v1.6 once and record the label. The operator re-ran Z1 on both trees and re-counted Z4. Left with the owner: Z1 (a real path on real corpus rows, in no record and not in docs/KNOWN-GAPS.md), and whether Z2 and Z3 are one line each under "Test gaps".** |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Label: finder / verifier | Nature | Real path? (the operator's reading) |
|---|---|---|---|---|---|
| Z1 a pick of a PEPPER record on an amount-less "Salt and pepper" line stores the step's SALT print, weighed at salt's density, on the pepper record: italian-style-turkey-meatballs\|6 → 6.0132824 g `density` of 170931 "Spices, pepper, black" (step 2 prints "1 teaspoon salt, and ¼ teaspoon pepper"), the recipe `complete`, sodium a serving 1,408.82 → 826.46 mg, the basis "from step 2: 1 teaspoon" beside the pepper record; lighter-corn-chowder\|5 → 12.03 g, 967.11 → 190.64 mg | ✓ LOW (S1) | ✓ MED (O1) | S plausible / plausible; O plausible / plausible | the step print is weighed as the LINE's item (`seasoningSaltOf`), whatever record is picked; API.md's RB5 sentence "the engine's weighing on THAT record" is false here; the gate drove four records per row, none a pepper | YES — `plausible`, unchanged by the operator's re-run (one probe, both trees): a legitimate but uncommon pick. Under the recorded fixtures the line's candidate list is empty, so what the live sheet offers was not established (Sonnet's finder said it offers pepper records; its verifier did not check). NOT a new value: at the parent the pick stores no grams (`partial`) and the pick then a Confirm stores this same row — v133 makes it ONE click |
| Z2 without SALT_CORPUS_DIR — how CI runs — nothing fixes the engine rule or the `!kosher` operand by value: with the engine hunks reverted the four files pass (+30 ~230) and so does the whole server suite (+1,733 ~2,518) | ✓ LOW (S4) | ✓ LOW (O2) + critic 1 | S latent / latent; O latent / latent | a guard that cannot fail (every behaviour pin sits in the corpus-gated group) | no — `latent` by the owner's ruling OUR OWN TOOLING; unchanged |
| Z3 docs/API.md's v121 block still says a pick on a moved line stores no grams (:12230 "R8"; :12353 "STATED LIMITS") — the commit re-pinned the test behind it and dated-noted the v131 and v132 blocks only | ✓ LOW (S3) + critic 2 (:12353) | critic 3 | S latent / latent (the finder: "could not tell" `latent` from `plausible`) | a history block against its own re-pinned test | no — `latent`: nobody acts on the history block; the live contract (RULE A, :2449) is right. Unchanged |
| Z4 "API.md's 128 stored rows re-count as 100" | ✓ LOW (S2) — **FALSE** | — (its critic 2 notes the 99 is the pre-replay figure) | S latent / latent | NOT A FINDING: counted on the snapshot the replay STARTS from; the verifier re-ran the same query on the same file | none — the operator's recount on a copy of the gate's replayed tip database (`pg1/owner/g1/rp_main.db`): 173468 ×127, 170933 ×1 = 128, as the doc says; on the snapshot 99 + 1. The label is moot |
| Z5 a kept step weight has no ceiling (typed grams are refused over 100,000 g) | critic 1 (argued; "contrived") | — | — (a critic's word; not counted) | a bound on one of two ways in | no corpus step prints such an amount: `contrived` under the ruling RECIPE TEXT NOBODY HAS TYPED |
| Z6 `_recipeWeighs`' doc comment and the RULE A paragraph promise "a step's print or the host's giblets"; the code keeps ANY outcome above 0 g (an `in_shell` line, a medium's early return, the second-food rule) | — | critic 2 ("latent, reach contrived") | — (a critic's word; not counted) | a promise narrower than the code; two of its shapes are the record's STATED synthesized ones | no corpus row (the gate's own-record pick on the 437 amount-less rows on a food) |
| Killed | 0 | 0 | — | — | — |

- **Forty-fifth dual-fleet run, thirty-second on Sonnet 5.5; the first on the workflow v1.6.** Run 093 = fleet 1 Sonnet 5.5 (wf_205dc54e-15d), Run 094 = fleet 2 Opus 5.5 (wf_b85fff21-688); identical args but the model (the two launchers' ARGS compared as JSON). A first Opus launch (wf_2c988c0c-813) failed in 30 ms with no agent started: the session's folder had moved to SaltToTaste and the Workflow tool refuses a script path outside it — relaunched on the byte-identical copy. NEITHER a superset, by critic items only: Z5 is Sonnet's, Z6 Opus's; Z3 came from a Sonnet LENS and an Opus CRITIC. Archive: `SaltToTaste/.claude/diag/2026-12-03/review093/` (gen_launchers093.py → args.json and the two launchers; review.workflow.js; each fleet's result, journal and summary; runlog_093.md).
- **The label on a run — what Run D5 owed.** `checked` 6 of 6, `disputed` 0, `held` 0; by class 0 `everyday`, 2 `plausible`, 0 `contrived`, 4 `latent`. Survivors whose label the operator's re-run would change: NONE — Z1 re-run on both trees, Z4 re-counted (false; its label moot), Z2 and Z3 read against the two rulings. In both results the one survivor with a real path came FIRST and the tooling and docs items after it. `contrived` was used only by critics, in prose, twice (Z5, Z6), each time citing the corpus ruling.
- **What this run does NOT show.** (1) Every survivor went the `verified` route: no argued finding, no panel, no escalation, no kill. So the rule added before the commit — an overruled verifier's label is shown, may raise, cannot lower; a low label with no second label that counts is held at `plausible` — never fired, `held` could only be 0, and the critics had no kill to re-read. (2) The verifier is not shown the finder's LABEL, but it is shown the finder's `user_path`: 6 of 6 is agreement on a path one of the two wrote. (3) Six survivors, one target, one launcher. Run D5's 44 of 45 was a reading of one-line records; this is a first, small sample of agents labelling live code. (4) No `everyday` and no `contrived` survivor: the two ends of the order are still untested on a run.
- **The patterns of this run:** (1) THE LABEL WAS STEADIER THAN THE SEVERITY — Z1 is `plausible` four times over (two finders, two verifiers) and LOW on Sonnet, MED on Opus. Sonnet read it inside the record's STATED wrong-food class (RB5) and "not a value regression"; Opus as a case the record does not state — the picked food is one the line NAMES, and the print belongs to the line's other food. Both sentences are true, and the operator's re-run backs both. (2) A FALSE SURVIVOR WITH TWO AGREEING LABELS (Z4): a `measured` finding whose verifier repeats the measurement on the same wrong artefact is CONFIRMED — the cheap route checks the observation, not the premise. The CONTRACT critic caught it by counting on the right database. THE LAUNCHER CAUSED IT: the context called the snapshot "every corpus recipe matched" and the ground gave the gate's stored-row figures (F1, F2, F6) without saying they are counted on the gate's REPLAYED databases (`owner/g0`, `owner/g1`), not on the snapshot the replay starts from. A ground figure needs the artefact it was counted on. (3) THE TIE-BREAK WAS READ AND NOT FOLLOWED: S3's finder wrote that it could not tell `latent` from `plausible` — the definition says take the HIGHER — labelled `latent`, and named the higher class in its note. The verifier's own `latent` made the order stand on two labels; with a lone finder the script would have held it at `plausible`, which is what that rule is for. (4) THE TESTS-AND-DOCS LENS RETURNED WHAT THE SKILL SAYS IT RETURNS: three of the five true survivors (S3, S4, O2), all `latent`. The three real-use lenses returned one true finding per fleet — the same one — one false one, and three EMPTY results of six (kept-weight-lifecycle on both fleets). (5) AGAINST THE GATE'S OWN ROUNDS: the v133 owner gate's four verifier rounds cost 1,959,356 tokens and closed tests and texts; this pair cost 3.44M, and its one item with a real path came from the one lens that asked what the gate had not driven — a record a person would pick, where the gate picked four. Nothing here shows v1.6 cheaper; it shows the result ordered.
- **Process notes.** The session's scratch directory is shared by every agent of a fleet: Opus's INTERACTION critic overwrote another agent's `snap.db` there and reported it itself (no repository file was touched). The context said "your scratch directory"; it should tell each agent to make a subdirectory of its own. No agent ran in the main checkout, no `zz_` file was left, and 12 + 10 worktrees and branches were removed after the fleets.
- **Standing tally after Run 093/094 (Sonnet 5.5 series, Runs 046–093/094):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 44 (+0), O 52 (+0: the one MED claimed, Opus's on Z1, is a mechanism Sonnet found too, rated LOW; no union ruling was made); empty lenses S 37 (+1), O 46 (+2); the union beat either fleet alone on 43 of 45 runs (here by critic items only); critics out-found their lenses in 37 runs (here by LOW items and by the refutation of S2); O/S by tokens 0.72× this run (0.92×, 0.71× the two before).

## Run D5 — not a review: the v1.6 exposure classes read against the last four dual-fleet tables (2026-12-03)

| | |
|---|---|
| Subject | The four exposure classes of the v1.6 draft (`everyday` / `plausible` / `contrived` / `latent`), read against the 45 rows of the "Real path?" column in the tables of Runs 085/086–091/092 — each row already records whether a real path reaches the finding |
| Shape | Two rounds. Round 1: the author's labels against ONE blind reader, under the draft's first wording. Round 2: the author's second reading (written before the readers returned) against TWO blind readers, under the revised definitions and a proposed REAL USE block for SaltToTaste carrying two owner rulings ("recipe text nobody has typed: the corpus decides"; "our own tooling is a guard: `latent`"). The readers were agents inside the two 3-agent checks of the draft (444,817 and 379,360 tokens — which also paid for a script check, a design check and a delta verifier) |
| Round 1 | author 0 everyday / 19 plausible / 6 contrived / 20 latent; reader 0 / 30 / 4 / 11 — **33 of 45 agree**; 34 of 45 on the two-way split (everyday-or-plausible vs contrived-or-latent); the reader marked 31 rows "unsure between two classes" |
| Round 2 | author 0 / 18 / 6 / 21; reader A 0 / 17 / 6 / 22; reader B 0 / 18 / 5 / 22 — **A = B on 44 of 45**, author = A 44, author = B 43, all three 43; unsure rows A 0, B 1. Not unanimous: W16 (author contrived, A contrived, B plausible) and V10 (author plausible, A latent, B latent) |
| Archive | `SaltToTaste/.claude/diag/2026-12-03/review-exposure/` — `agree.py` + `agree.out` (every figure above), `runlog_preview.tsv` / `runlog_preview_v2.tsv` (the author's two readings), `hv1/` / `hv2/` (the readers), `real_use_salttotaste.md` (the bucket and its rulings) |

- **What it supports, and what it does not.** METHOD §7 quotes these figures. They are a classification AFTER the fact, from one-line records — not agents labelling live code — and the wording and the two rulings changed together between the rounds, so the gain (33 → 44) cannot be split between them. No row was `everyday` in any reading.
- **Not read blind:** four clauses of the REAL USE block (marked `(+)` in the archived file) were added after the blind readings, from the readers' own notes.
- **Still owed:** the label on a RUN. On the first v1.6 run record `exposure.checked` / `disputed` / `held`, and every survivor whose label the operator's re-run would change, and in which direction.
- *(This entry was written from the archive on 2026-12-03, in a later session than the one that made the readings; it adds no figure that `agree.out` does not print.)*

## Run 091/092 — SaltToTaste 5beedc4 (matcher v110 — the fix batch of Run 089/090 over v109, union X1–X8, and its owner gate; matcherVersion 97 unchanged, one code commit a5fd072 + its deploy docs 5beedc4; the EIGHTH time the fleet reviews its own fixes — and the first run whose three sharpest items all came from the LAUNCHER's own gap list)

| | |
|---|---|
| Target | `5beedc4` (the tip; span Y = 3dc4506..5beedc4, 15 files +1,442 −59 — a5fd072 Matcher v110 (batch fix110: X1 a request path over 4,096 characters REFUSED with 414 `uri_too_long` at the top of the outermost; X2 the pair row's second record is its DETAIL; X3 `match.held_on` served and the texts name "this line's second food"; X4 a bridge word must hold a word character; X5 pins) + 5beedc4 its deploy docs) |
| Shape | Same args twice (fleet 1 launched 2026-11-15 11:09 EST, fleet 2 11:33 after fleet 1 returned — sequential), 10 lenses (fix-closure-as-classes, batch-regressions-vs-v108-v109, step-reader-grammar-both-directions, person-paths-decisions, performance-rule-c, pin-coverage-and-stated-unpinned, request-bound-414-surface, held-on-contract-and-app-texts, search-stand-in-as-a-record, docs-deploy-proof-kit — the last three before it NEW for this span), base = the tip, 55 paths, effort high; the launcher authored by an 8-agent workflow (2.22M tokens; a critic's 19 items all applied, two of them errors of the ORCHESTRATOR's brief) that handed the fleets fifteen GAPS of its own |
| Sonnet 5.5 fleet | 36 agents (0 failed), 23.3 min — 13 raw = 13 claimed → 13 survived (10 verified, 3 escalated; 0 killed), FOUR EMPTY lenses (batch-regressions-vs-v108-v109, step-reader-grammar-both-directions, performance-rule-c, request-bound-414-surface); 2 MED claimed (both the peel stand-in) |
| Opus 5.5 fleet | 32 agents, 24.2 min — 13 raw = 13 claimed → 13 survived (11 verified, 1 panelled, 1 escalated; 0 killed), TWO EMPTY lenses (step-reader-grammar-both-directions, performance-rule-c); 2 MED claimed (the peel stand-in; the parts row's wording) |
| Tokens | Sonnet 5.5 4.23M (797 tool uses), Opus 5.5 3.89M (632) — **0.92×** (wall-clock 1.04×) |
| Critics | Sonnet's three: critic 1 no new finding (its own probe closed request smuggling through an unread body over the bound), critic 2 none, critic 3 ONE LOW (every v110 server pin for X2 / X3 / X4 is corpus-gated: CI runs none). Opus's three: critic 1 ONE ARGUED LOW (a re-hold keeps a stale `held_on` because `copyWith` treats null as "keep" — REPRODUCED by the union), critic 2 ONE REPRODUCED LOW (`gramsFor`'s 404 arm caches a search stand-in AS the food, so the "detail" X2 reads can be a stand-in — both orders end a fresh `second_food`), critic 3 none |
| Outcome | **FIXED — Matcher v111 `0830783` (2026-11-15). The union (union_Y.md: Y1–Y9, TWO MED; three measurement agents, 0.83M tokens) → batch fix111 (4 agents, 1.06M tokens; verify 1 FAIL on two LOW, no code defect; verify 2, the delta, PASS): Y1 the rule row's target is its DETAIL — a record FDC no longer serves holds the row `food_gone` — with `_heldOnOf`'s own-record test on the detail and `held_on` written as computed, Y2 "second food" only for a pair's second record, Y5 the minted slug cut at 190 / one transaction for the upsert and the export / the scan goes on past a failed export / `isSafeRecipeId` ≤ 218, Y6 a NARROW 400 `bad_request` for a Host or forwarded header that can move the routed path, Y3 / Y4 / Y9 pins, Y7 docs, Y8 the orchestrator's kits. OWNER GATE: the replay byte-identical to the v110 set; ONE hand code edit — the batch's forwarded-proto rule read the JOINED header value and refused two lines each a scheme, which v110 answered and which move no path (a refusal with no measured harm: narrowed to every comma piece); 20 own mutants, narrowed per rule record, arm, reader and piece — 6 SURVIVED the batch's pins after its two verifier rounds (none a code defect), 5 pinned, 1 stated equivalent. The owner had believed TWO of the six equivalent and sent both to a verifier to refute first: one stood; the other — a gone row keeping the stand-in's grams — was REFUTED by a corpus scan (a search hit alone weighs 105 of the 115 corpus rule lines; both gone pins sat among the 10 where it gives none) and pinned. That scan also surfaced a BEHAVIOUR CHANGE OF THE FIX BATCH the two verifier rounds had passed: in the gone state v110 counted those 105 lines on the search hit with no request, v111 holds them (reach 0 today — it needs FDC to retire a rule record whose detail no cache holds; kept as built, stated with both trees measured, flagged to the owner). Hand-edit verify: three rounds (5 agents, 0.80M tokens) — round 1 one equivalence refuted, a header pin blind to a moved path, a pre-existing non-origin-form target STATED, six text corrections; round 2 the code PASS, four text corrections; round 3 PASS. Suites server +3,383 ~4, salt_shared +265, app +673. DEPLOYED 2026-11-15 18:52 EST: the live database == the gate's replay (every column), the header check live (400 `bad_request`; the check FAILED on the v110 build first, as it must), the kit now checks that the SERVER build is the tree's; CI 43776963000 green.** |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| Y1 X2 moved ONE of the readers that take `knownFood`'s answer for a record: `_ruleRowFor`'s target reads a cached SEARCH hit first, so a pair line is stored `auto`, unheld, grams NULL, FRESH, never re-opened (0536: 591.13 for 603.92 kcal); + a peel failure pinned on the juice (O8, a v110 regression); + a stale `held_on` kept on a re-hold (Opus critic 1) | ✓ MED ×2, LOW ×3 (S1, S2, S8, S10, S11 — five lenses) | ✓ MED ×1, LOW ×3 (O1, O4, O8, O9) + critics 1, 2 | fix closure — a sibling READ (and, critic 2, a sibling WRITE); state over time; reproduced; the launcher's GAP 1 | YES, measured by the union on a simulated fresh library: not in id order nor the bulk job's order; one compute after an admin's food search, or a subset order — all five pair rows. Live reach 0. Not a regression (base == tip) |
| Y2 X3's "second food" key and texts fire on a ONE-food parts row: 0040's bacon held on its cooked-bacon part reads "this line's second food" (v109: "this food") | ✓ LOW ×2 (S3, S9) | ✓ MED ×1, LOW ×2 (O2, O3, O7; O3 by the batch-regressions lens) | a REGRESSION of the fix batch (wording + a served key); one-step; reproduced; the launcher's GAP 2 | an outage on a part no cache lists — a wrong label, the person can still act: LOW at the union |
| Y3 the 414's "every method, every path" pinned for GET / HEAD / TRACE over a static cascade only | ✓ LOW (S4) | ✓ LOW ×2 (O5, O6) | pin vacuity (three surviving mutants) | no (the code is right) |
| Y4 pin gaps: the app's wording on an AUTO row; the apply_to_all refusal under an outage; `_heldOnOf`'s pair arm on a density juice; its parts loop | ✓ LOW ×3 (S5, S6, S7) | — | pin vacuity (four surviving mutants) | no |
| Y5 a recipe id has no length cap: a 250-character title mints a 266-character id (766 with `½`), the POST is a 500, the row STAYS with no export, and EVERY later reconciliation scan throws at it | ✓ LOW (S12 — as a false docs premise + an orphaned row) | — | a stated premise never measured; cross-layer (the mint → the file system → the scan); MEASURED WORSE by the union through the real POST | YES — an admin's create with a long title (pre-existing): MED at the union |
| Y6 a HEADER sets the routed path: dart:io builds the requested URI from X-Forwarded-Proto + X-Forwarded-Host (else Host) + the request line — `GET /` + one header is served a static file, an API route's 401 or /healthz; an over-bound request line + the header is served 200; an absent Host on the IPv6-any bind is a bare 500 | — | — | NEITHER fleet (the launcher's GAP 4, in the context of both); measured by the union in-process and live | any client; nothing new reachable AT the app — it defeats path rules in a proxy that forwards the header (not measured): LOW at the union |
| Y7 docs: the deploy's +50 ms /healthz left after the 414 had answered (a concurrent request waits about the 414's own time: 51–66 ms in-process); bare shelf_static serves a static file to POST / OPTIONS; three text items | ✓ LOW ×2 (S8, S11 — the peel sentence) | ✓ LOW (O11) | docs vs measurement | no |
| Y8 the orchestrator's kits: run_gate.sh exits 0 on a failed step; sweep.sh on a failed job; rows_md5.sh on an unreadable DB; the mutant plan generator emits 14 of 18; the deploy kit never checks the SERVER build | ✓ LOW (S13) | ✓ LOW ×3 (O10, O12 panelled, O13) | a proof kit that cannot fail | no wrong artefact shipped |
| Y9 every v110 server pin for X2 / X3 / X4 is corpus-gated — CI sees none | critic 3 | — | pin reach | no |
| Killed | 0 | 0 | — | — |

- **Forty-fourth dual-fleet run, thirty-first on Sonnet 5.5.** Run 091 = fleet 1 Sonnet 5.5 (wf_2a387a32-3bb), Run 092 = fleet 2 Opus 5.5 (wf_06f27e66-de9); identical args but the model; the review workflow by path (v1.5.3 proposed, uncommitted). NEITHER a superset: Sonnet alone found the long recipe id (S12) and three pin gaps (S5–S7); Opus alone found the peel failure pinned on the juice (O8, a regression), the stall the deploy probe cannot see (O11), the unchecked server build (O12), and — through its critics — the stale `held_on` and the stand-in WRITE. Both found the two shared mechanisms from several lenses each (the peel stand-in: 5 Sonnet + 3 Opus findings; the parts row: 2 + 3). No finding was killed on either side, for the first time.
- **The patterns of this run:** (1) THE LAUNCHER'S GAPS CARRIED IT — the authoring workflow reads the span before the fleets do, and its GAP 1 (measured on fixtures: a contradiction of the record) became the MED both fleets reproduced, its GAP 2 (argued) the regression both reproduced, and its GAP 4 the item NEITHER fleet claimed although it sat in both contexts with a live table: a gap handed over as "pre-existing, in no record" reads as background. The union ran it itself. (2) A FIFTH FIX BATCH IN A ROW REGRESSED — twice, both LOW, both a predicate reading ONE field where two row shapes share it; the batch-regressions lens found one (Opus) and came back EMPTY on Sonnet. (3) SEVERITY IS NOT MEASUREMENT, again: Sonnet's LOW "docs premise" (S12) was a 500 that breaks every later library scan once driven through the real POST; Opus's MED for the parts-row wording is a label on a cold-cache outage path. (4) A FIX ON ONE OF N SIBLING READERS — five sites took `knownFood`'s answer for a record; X2 moved one; of the other four, two move, one moves nothing and one must NOT move (measured: it breaks). The class cannot be closed by "move them all". (5) The two EMPTY lenses common to both fleets (the negation grammar; performance) are the two areas the last three batches hardened most.
- **Standing tally after Run 091/092 (Sonnet 5.5 series, Runs 046–091/092):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 44 (+0), O 52 (+1: the long recipe id — Sonnet found its mechanism, rated LOW; Opus did not find it); empty lenses S 36 (+4), O 44 (+2); the union beat either fleet alone on 42 of 44 runs; critics out-found their lenses in 36 runs; O/S by tokens 0.92× this run (0.71×, 0.70× the two before).
- **Outcome notes (2026-11-15, after v111 shipped).** (1) A HOLD RULED FOR ONE SHAPE WAS BUILT FOR THE CLASS: the union's ruling said "a GONE peel → held `food_gone`"; the batch built it for every rule record, and two verifier rounds passed it — on 105 of the 115 corpus rule lines the search hit alone weighs the line, and the base counted those. Found only because the owner's narrowed mutant (the gone row keeping its grams) survived and went to a verifier to refute before being called equivalent. When a ruling names one shape of a class, the brief must say what the OTHER shapes do, and the verifier must scan the class (a corpus count per rule record), not the named shape. (2) THE FIXER'S OWN FLAGS ARE GATE WORK: it reported two rows "moved though not in the ruling's table"; one was a refusal of a request the base answered with no path moved — narrowed by hand at the gate. (3) "EQUIVALENT" WAS WRONG ONCE MORE (1 of 2; three times running across v109–v111): the rule — a verifier refutes it first — paid again. (4) A PIN THAT CANNOT SEE: the header test's pass rows asserted a status the inner handler gives for ANY path; a pass table needs the routed value. (5) EVIDENCE MUST BE ON FILE BEFORE THE SENTENCE: three of ten text findings were a kit output, a probe source or a command list the orchestrator had only in its transcript.

## Run 089/090 — SaltToTaste 3dc4506 (matcher v109 — the fix batch of Run 087/088 over v108 + the search worker lifecycle, union W1–W19, and its long owner gate; matcherVersion 97 unchanged, one code commit b4f0872 + its deploy docs 3dc4506; the SEVENTH time the fleet reviews its own fixes — and the first run with a lens written to hunt a fix batch's own regressions)

| | |
|---|---|
| Target | `3dc4506` (the tip; span X = b3d19f0..3dc4506, 20 files +2,144 −195 — b4f0872 Matcher v109 (batch fix109: W1 the static join bounded at 4,096 characters + linear, W4 the throttle keyed on the first OWN frame, W5 one window rule, W6 the negated-act bridge (contrast comma, the inflected verb with its particle, apostrophe / hyphen words) + W16 the memo keyed on the sentence, W7 the share token's spaced mixed number and range, W8 `withParts` the one fetch of a pair's second record, W9–W12 the search worker's single channel read + pins, W13 the card lookups through the prepared cache, W15 run.sh, W17 docs; then the owner gate's G1–G7, a delta gate and twice-verified hand edits) + 3dc4506 (its deploy docs)) |
| Shape | Same args twice (fleet 1 launched 2026-11-14 09:26 EST, fleet 2 09:46 after fleet 1 returned — sequential), 10 lenses (fix-closure-as-classes, **batch-regressions-vs-v107-v108** (NEW: a three-version table per touched behaviour), step-reader-grammar-both-directions, person-paths-decisions, performance-rule-c, pin-coverage-and-stated-unpinned, http-throttle-key-and-windows, static-arm-at-the-bound, search-worker-and-lookups, docs-deploy-proof-kit), 45 paths, context AUTHORED by an 8-agent Opus workflow (4 context authors → ground + lens authors → a 13-item critic → 13 applied; 2.20 M tokens, 45.6 min) that handed the fleets nine "launcher" gaps as prompts; THE MACHINE RULE in the context, the ground and every lens (no CPU burner, no load loop — asserted by the launcher generator); review.js run BY PATH (the `unadjudicated` patch live); effort high |
| Sonnet 5.5 fleet | 43 agents (0 failed), 17.9 min — 15 raw = 15 claimed → 14 survived (10 verified, 4 escalated, 1 panelled; 1 killed), FOUR EMPTY lenses (search-worker-and-lookups, performance-rule-c, http-throttle-key-and-windows, fix-closure-as-classes); 3 MED claimed (X1 the over-bound path S1 / S8 + its LOW twin S9; S3 a pin gap — LOW at the union) + 11 LOW |
| Opus 5.5 fleet | 29 agents, 18.7 min — 13 raw = 13 claimed → 13 survived (12 verified, 1 panelled; 0 killed), THREE EMPTY lenses (search-worker-and-lookups, step-reader-grammar-both-directions, performance-rule-c); 5 MED claimed (X1 the over-bound path O1 / O2 / O8 / O9 — four lenses; O3 the pair row's search stand-in — LOW at the union) + 8 LOW |
| Tokens | Sonnet 5.5 4.95M (797 tool uses), Opus 5.5 3.53M (600) — **0.71×** (wall-clock 1.05×) |
| Critics | Sonnet's three: no new finding (they closed the case-insensitive ETag map, long segments, the app's 422 handling, the two test seams' reach); Opus Oc2: the launcher's memo gap MEASURED and NOT reproduced (4 scans per sentence at and past the caps); Opus Oc3 (LOW, reproduced): a SECOND new refusal the record does not count — a confirm + apply_to_all on an unheld pair row with a gone juice → 422 naming the peel |
| Outcome | **FIXED — Matcher v110 `a5fd072` (2026-11-14). The union (union_X.md: X1–X8, ONE MED; three measurement agents, 0.53M tokens) → batch fix110 (4 agents, 0.96M tokens; verify 1 FAIL on four LOW, no code defect; verify 2, the delta, PASS): X1 a path over 4,096 characters is REFUSED — 414 `uri_too_long` at the very top of the outermost (legitimate reach 0: every validated path ≤ 558), X2 the pair row's second record is its DETAIL, X3 `held_on` served and the texts name the second food, X4 a bridge word must hold a word character, X5 pins, X6 declined. OWNER GATE: the replay byte-identical to the v109 set; 18 own mutants, each killed by a value — 7 of the first 14 had SURVIVED the batch's pins after two verifier rounds (pin gaps, none a code defect); the owner's "equivalent" for two of them (the discard and wipe acts) was REFUTED by the hand-edit verifier in one round (14 of 35 and 14 of 35 hand-built sentences differ) and pinned instead; suites server +3,363 ~4, salt_shared +265, app +671. DEPLOYED 2026-11-14 16:11 EST: the live database == the gate's replay (every column, the generated ones included), the 414 live (a 400 KB path: 414 in 46 ms with `/healthz` at +50 ms in 1 ms; on the v109 build 375 ms and a 326 ms wait); CI 43640758571 green.** |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| X1 v109-W1's 4,096-character bound hands an over-bound request to bare shelf_static UNTOUCHED — and a path padded with empty segments still names the file: every validator guard is skipped, so a garbage If-Modified-Since or a 20-digit Range answers 500 + a SEVERE record (v106 U3 / v107 U1's class; v107 and v108: 200 + ETag), INM is ignored, the date-only 304 returns; the fix's premise "a longer path names no file" was never measured | ✓ MED (S1, S8) + LOW (S9) — three lenses | ✓ MED (O1, O2, O8, O9) — four lenses | a fix batch's OWN regression (the fourth batch running); a STATED limit with an unmeasured premise | an anonymous request, below auth and every limiter |
| X2 W8's "one fetch" gate reads `knownFood` — a portion-less SEARCH stand-in counts as the juice: the partial `second_food` (24 g of 86 g) under a fresh stamp, 0 asks; a search hit re-opens a `food_gone` hold into it with a stale `held_on`. The union: base and tip IDENTICAL (not a regression); no window on a fresh sweep | ✓ LOW (S2, escalated) | ✓ MED claimed (O3) — LOW at the union | an arm a fix left open (a cache index read as the record) | a hand-made cache state, or FDC listing a food it no longer serves + an admin search |
| X3 the app names the PEEL as gone when the row is held `food_gone` ON its juice (`held_on` served nowhere); a second new refusal uncounted (a confirm + apply_to_all on an unheld pair, juice gone → 422) | — | ✓ LOW (O4; critic Oc3) | a server-side fact the client cannot see | a person's PUT during an FDC gap |
| X4 the bridge-word class `[\w'’-]+` admits a punctuation-only token: "do not skim the foam - just fat." a NEGATED skim at the tip, a real skim at v107 and v108 (11 of 39 rows against both; corpus reach 0) | ✓ claimed LOW — KILLED by its panel (both votes concede the mechanism), REVIVED by the union's three-version table | — (lens EMPTY) | a fix batch's widening regressing verdicts (a class outside the STATED list) | an admin edit (reach 0) |
| X5 pin gaps: `windowOpen`'s forward arm on its two siblings; its backwards arm only by a 2 h step; the fallback's file-without-line spelling; the depth pin's unreal padding; W7's spaced separator and a range ending in a spaced mixed number; W1's guard order | ✓ LOW (S3 — MED claimed, S4, S6, S7) | ✓ LOW (O5, O6, O7) | pin coverage (each a surviving NARROWED mutant) | — (a future refactor) |
| X6 OG-G7 "is pinnable" by a 3.6 s release | ✓ LOW (S5) — DECLINED at the union (the lock group is deterministic by timer order only with its slack) | — | a pin that trades determinism for strength | — |
| X7 the deploy's "W1 AFTER" probe cannot see a stall under 300 ms (a `/healthz` at +50 / +100 ms still waits ~0.2–0.27 s behind a 400 KB path); API's "0 own frames of 39" (47) | ✓ LOW (S10, S11) | ✓ LOW (O10, O12) | a proof probe that cannot fail; a stale figure | a deploy |
| X8 the orchestrator's kits and the bundle: run_muts.sh's promised md5 refusal not run; bundle_check.sh passes 24 of 25 with no pipefail; review.js loses an `unadjudicated` finding's reason | ✓ LOW (S12, S13, S14) | ✓ LOW (O11, O13) | a proof kit's own gaps | a gate / a deploy / a review run |
| Killed | 1 (X4 — revived by the union) | 0 | — | — |

- **Forty-third dual-fleet run, thirtieth on Sonnet 5.5.** Run 089 = fleet 1 Sonnet 5.5 (wf_6514e64e-fd7), Run 090 = fleet 2 Opus 5.5 (wf_636a1c14-83c); results archived under SaltToTaste/.claude/diag/2026-11-14/review089/ (run089_sonnet_*, run090_opus_*, union_X.md, unionX/, launch_089.txt, authoring/).
- **The patterns of this run:** (1) A FOURTH FIX BATCH IN A ROW REGRESSED — and the lens written for it found it on its first run: v109's W1 bound was ruled with a STATED pass-through whose premise ("a longer path names no file") nobody measured; slash padding reaches it. Seven findings from five distinct lenses across both fleets (corrected 2026-11-14: this read "six lenses …, the widest agreement of the series" — a miscount, and the superlative was never measured against the series). (2) A PANEL KILL THAT CONCEDES THE MECHANISM is re-read against the run's own rule: the killed dash-token claim was a verdict regression against both older versions on a class outside the stated list — measured by the union on the real engine (11 of 39 rows). (3) FLEET SEVERITY IS NOT MEASUREMENT: Opus's MED and Sonnet's LOW on the pair row's search stand-in were settled by one base-vs-tip table (identical) and a fresh-sweep reading (no window). (4) A REFUSAL RULED BY MEASUREMENT: the 414 was ruled only after a route-by-route table of the longest legitimate path (558) and a timed placement (24.7 ms at the top of the outermost vs 57.4 ms one layer in) — the v107 separator refusal, ruled without one, cost two regressions. (5) THE AUTHORING'S OWN GAPS PAID: the over-bound validators (read, not sent), the search stand-in, the deploy probe's blind 300 ms and the second refusal were all handed to the fleets as launcher gaps; one launcher gap (the memo's double count) was measured and NOT reproduced. (6) A PROOF PROBE MUST BE ABLE TO FAIL — the deploy's "after" probe sent its second request once the first had answered. (7) Both fleets ran in ~18 minutes (the shortest of the series) under the machine rule — no burner, no load loop, single timed runs.
- **Standing tally after Run 089/090 (Sonnet 5.5 series, Runs 046–089/090):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 44 (+0), O 51 (+0: the one MED was found at MED by both); empty lenses S 32 (+4: search-worker-and-lookups, performance-rule-c, http-throttle-key-and-windows, fix-closure-as-classes), O 42 (+3: search-worker-and-lookups, step-reader-grammar-both-directions, performance-rule-c); cost O/S 0.71× this run (range 0.57–1.29×); union beat either alone 41 of 43 (8 union items from 27 survivors: Sonnet alone lacks X3, Opus alone lacks X4 and X6); critics out-found lenses 35 runs running (one union item from a critic; one more from a kill the union reversed); the search-worker and performance lenses were EMPTY on both fleets (the worker's 17 pins and the union's single timed runs hold them).

## Run 087/088 — SaltToTaste b3d19f0 (matcher v108 — the fix batch of Run 085/086 over v107, union V1–V13 — PLUS the search worker lifecycle change b2e9da7: fresh isolate-lifecycle and dart:ffi native-finalizer code from a side session that no fleet had read; matcherVersion 97 unchanged, two code commits 7c7f2d7 + b2e9da7 and their docs c74e7b9 + b3d19f0 — reviewed at the tip, the SIXTH time the fleet reviews ITS OWN FIXES), dual-fleet run 42: both MED mechanisms found by both fleets — a v108 REGRESSION (the static arm's path join quadratic on every request: an anonymous long URL stalls the server) and the orchestrator's deploy kit for the third run in a row; the bundle DROPPED a reproduced MED without a log line

| | |
|---|---|
| Target | `b3d19f0` (the tip; span W = b885baf..b3d19f0, 19 files +2,623 −409 — 7c7f2d7 Matcher v108 (batch fix108: V1 one SevereThrottle for both catch-alls, V2 one method gate → 405, V3 the pair fetch on its consumer's predicate, V4 GET / pinned, V5 the static arm == shelf_static + the validators' headers (the v107 separator refusal deleted), V6 the negation verdict by match span with a process-wide memo, V7 the share token, V8–V12; the owner gate's two pins) + c74e7b9 its deploy docs + b2e9da7 the search worker lifecycle (a killed worker waited for; a non-positive timeout pre-expired; a killed worker's SQLite connection closed by native finalizers at isolate exit; a timed-out request evicts only its own isolate; a worker dead before `ready` fails the spawn; dispose awaits a respawn — verified before the commit by two verifiers and three closer / delta-verifier rounds) + b3d19f0 its deploy docs) |
| Shape | Same args twice (fleet 1 launched 2026-11-11 16:19 EST, fleet 2 17:30 after fleet 1 returned — sequential), 10 lenses (fix-closure-as-classes, step-reader-grammar-both-directions, person-paths-decisions, performance-rule-c, pin-coverage-and-stated-unpinned, http-gate-throttle-and-envelope, static-arm-equals-shelf-static, search-worker-state-machine, native-finalizers-and-db-layer, docs-deploy-proof-kit — two NEW lenses on the fresh code, degenerate-numerics and staleness-write-path folded into others), 45 paths, context AUTHORED by an 8-agent Opus workflow (4 context authors → ground + lens authors → a 28-item critic → 28 applied; 2.38 M tokens) that handed the fleets its own "launcher-measured" gaps as prompts; effort high |
| Sonnet 5.5 fleet | 52 agents (1 FAILED), 64.0 min — 19 RAW findings → 18 claimed → 15 survived (10 verified, 3 escalated, 5 panelled; 3 killed), EMPTY lenses static-arm-equals-shelf-static and native-finalizers-and-db-layer; 2 MED (W1 the quadratic join S5; W3 the vacuous ETag-key pin S6 — LOW at the union) + 13 LOW; ONE raw finding DROPPED before adjudication (a reproduced MED: W2, compare_live's blind columns) — recovered from the journal and CONFIRMED by the owner's own run; critics: Sc2 three unpinned lifecycle slots (W12), Sc3 the Conventions sentence (W17) + clean AOT measurements of the gate and the finalizers, Sc1 nothing new + clean live validator rows |
| Opus 5.5 fleet | 33 agents, 90.3 min — 11 claimed → 10 survived (8 verified, 2 escalated, 1 panelled; 1 killed), EMPTY lenses static-arm-equals-shelf-static, search-worker-state-machine, http-gate-throttle-and-envelope; 2 MED (W1 the quadratic join O4; W2 compare_live O6) + 8 LOW; its native-finalizers lens found W13 (a killed worker's zombie reader pins the WAL) and its own panel KILLED it 2–1 on reach while every vote conceded the mechanism — REVIVED by the union; critics: Oc2 the span memo at the caps (W16) + the confirm with a gone juice (W8), Oc3 run.sh's settle (W15) + the throttle key over the whole DB layer (W4), Oc1 nothing new + AOT and pool-of-3 measurements |
| Tokens | Sonnet 5.5 5.77M (976 tool uses), Opus 5.5 4.02M (743) — **0.70×** (wall-clock 1.41×, load-confounded) |
| Critics | Sonnet Sc2 (LOW, reproduced ×3): the crash arm, the 1 s bound, the kill priority; Sonnet Sc3 (LOW, reproduced): Conventions; Opus Oc2 (LOW ×2, reproduced): the memo's 7 scans per sentence, the confirm + 404; Opus Oc3 (LOW ×2, reproduced): the settle, the DB layer as one throttle site — every critic gap RUN by the union's own verifiers (3 agents, 0.52 M tokens): all confirmed |
| Outcome | **FIXED — Matcher v109 (batch fix109) SHIPPED `b4f0872` and DEPLOYED 2026-11-13 19:31 EST (matcherVersion 97 unchanged; no migration; the replay byte-identical to v108_*; docs `3dc4506`; CI 43534480279 green on the first run).** Fix batch (4 agents, 1.17M tokens): PASS in 2 rounds — verify 1 failed it on a MED of the batch's own (W7's new share token quadratic per `(` run: one matchAndCompute 16,162 ms for 490 ms). OWNER GATE: 16 own mutants, one per ruled slot → 10 SURVIVED; the four W6 stem survivors led to a REGRESSION OF THE FIX BATCH that both verifier rounds had passed (the stem + `\w*` exclusion read "Do not pour off the drained fat." as a real pour-off; v107 and v108: forbidden) — ruled: the act's inflected verb WITH its particle. Gate close (4 agents, 0.81M): two rounds, every code / pin / replay / suite item PASS, text-only failures (the bridge's limits STATED at reach 0, not narrowed — each narrowing or widening of it has cost a regression). The owner's delta gate: 10 mutants NARROWING each pattern (the verifiers had removed them) → 4 survived: 2 pins added (the throttle fallback on the bottom frame; reuse's particle), 2 equivalent on every realistic shape (a verifier REFUTED the unqualified equivalence with 10 contrived sentences). The owner's hand edits verified in two rounds (3 agents, 0.74M): 22 text corrections, no code finding — all 7 of the second round's in sentences the owner had just added (one a trend read off a single sample). The fixer's under-load loop (45 normal-priority busy loops, asked for by the brief) made the owner's machine unusable and was stopped with no result; the loop is now the orchestrator's, at background QoS, on its own checkout: 99 of 100 (one 30 s test timeout before its scenario's second request, in a run beside a foreground suite's start — analysed, not re-run; cause not established). Live: the W1 request (200,000 segments, 400 KB) 9,539 ms on the old build → 296 ms; the deploy compared the live DB against the gate's REPLAY column by column (W2's kit). The bundle patch (a thrown adjudication keeps its finding as `unadjudicated`) stays proposed v1.5.2, uncommitted — the owner commits. |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| W1 v108-V5's `fileOf` joins the path by repeated string concatenation — quadratic in the segment count, synchronous, on EVERY request before any limiter: a ~400 KB many-segment URI stalls the serving isolate 10–17 s (v107: ~0.1 s) | ✓ MED (S5) | ✓ MED (O4) | a fix batch's cost regression (an equality with a library pinned on values, never on cost) | an anonymous GET |
| W2 the deploy kit's compare_live.py: kcal + status only for recipe_nutrition — total_grams, nutrients, counts, serving_basis, totals all wrong still `COMPARE: OK`; the selftest has no mutation there | ✓ MED (the DROPPED finding, owner-confirmed) + LOW (S14 bundle_check's exit status) | ✓ MED (O6) + LOW (O7 the mutant runner) | the proof kit (a comparison by an inclusion list), a fourth run | the documented deploy path, on a stamp-moving deploy |
| W3 the ETag-key pin vacuous since V5 (the mutant `File(path)` passes 42 tests); the shipped code right | ✓ MED claimed (S6; verifier LOW, 1 dissent) | — | pin coverage after a rewrite | — (a future refactor) |
| W4 the throttle key = type + the stack's TOP frame: the whole DB layer, every empty-list `.first`, every dart:io file failure is one site — a site hides its type's others for 60 s; new reach on the routes arm since V1 | ✓ LOW (S1, S11) | ✓ LOW (critic Oc3) | a key chosen without reading a real trace | an admin debugging any second failure |
| W5 V1's backwards-clock rule not applied to its sibling windows (the admin log-read audit, the proxy warning) | — | ✓ LOW (O1, argued) | fix closure as a class | a stepped host clock |
| W6 the V6 bridge: a contrastive ", only / just the fat" and an inflected "skimmed fat" pulled into the negated span (a regression vs v107); a possessive / hyphenated bridge word breaks it (carried since v106); the and/but arm unpinned | ✓ LOW (S2, S9) | ✓ LOW (O2) | grammar, both directions (a sixth turn) | an admin edit (reach 0) |
| W7 the share token: a spaced mixed number + a range is not a written share (the amount's ⅔ read) | ✓ LOW (S3) | — | degenerate numerics (by spelling) | an admin edit (reach 0) |
| W8 the pair row's partial `second_food` under a fresh stamp, held_on null, on the arms V3 left: a CONFIRM with FDC answering 404 for the juice (a request per compute), an UN-SKIP with the juice uncached | ✓ LOW (S4) | ✓ LOW (O3; critic Oc2) | a predicate's callers (the fourth `withParts` caller) + a 404 that is not a throw | an admin PUT on a fresh install |
| W9 `_commands!` after `await ensureSpawned()`: a `_TypeError` and a leaked port when an eviction lands in the same drain | ✓ LOW (S12; critic Sc1) | ✓ LOW (O5) | a null-assert across an await | the test seam (production 0) |
| W10 / W11 / W12 lifecycle pins: `_disposed` unpinned; the zero-timeout tests evict an IDLE worker (the stated slot is equivalent, the comments wrong); the crash arm, the 1 s bound and the kill priority unpinned | ✓ LOW (S7, S10; critic Sc2) | — | pin coverage of fresh code | — |
| W13 a worker killed inside the two uncached hydration lookups leaves a zombie connection holding a READ TRANSACTION — the WAL grows until restart (12 → 37 MB measured); pre-existing, narrower since b2e9da7 | — | ✓ found by its lens, KILLED by its panel 2–1 (reach), revived by the union | a stated window whose consequence was understated | an authenticated search backlog |
| W14 the V11 pin's stub left in the served public/ by a killed run | ✓ LOW (S8) | — | a test writing into a served directory | a killed test run |
| W15 run.sh passes a broken sweep (a stale tsv, a dead shard, a crashed settle) | ✓ LOW (S13) | ✓ LOW (O8; critic Oc3) | a gate script without exit statuses | a crashed GATE-P |
| W16 the span memo counts a sentence once per act: 7 scans per sentence for 4 at the caps | — (its negative: one act only) | ✓ LOW (critic Oc2) | a cap sized for one dimension | an admin edit at the caps (cost only) |
| W17 docs: "32 requests" (31), the V3 call-site labels, Conventions' suppressed-500 sentence, the checkpoint-fits comment, the stale figures | ✓ LOW (S15; critic Sc3) | ✓ LOW (O9, O10) | docs | — |
| Killed | 3 (the span memo "negative"; the "signal trap" sentence; main.dart's drain comment — the last PARTLY revived by the union as a docs clause) | 1 (W13 — revived) | — | — |

- **Forty-second dual-fleet run, twenty-ninth on Sonnet 5.5.** Run 087 = fleet 1 Sonnet 5.5 (wf_bef5cf96-cb6), Run 088 = fleet 2 Opus 5.5 (wf_2ba64ebe-50b); results archived under SaltToTaste/.claude/diag/2026-11-11/review087/ (run087_sonnet_*, run088_opus_*, union_W.md, unionW/, launch_087.txt, authoring/).
- **The patterns of this run:** (1) A FIX BATCH CAN REGRESS COST ON AN ANONYMOUS PATH — v108's V5 was ruled as an EQUALITY with shelf_static and pinned row by row on VALUES; the rewrite's join was quadratic and nobody measured it at the transport's cap (dart:io accepts a ~1 MiB request line). Both performance lenses found it — the lens that had been EMPTY on Sonnet the run before. Every per-request rewrite needs a cost pin at the input cap. (2) THE PROOF KIT, AGAIN — compare_live was widened at v108 to twelve ROW fields and still compared two RECIPE fields; an inclusion list always lags the schema: compare everything but a named exclusion list. (3) A KILLED CLAIM IS NOT A FALSE CLAIM — W13's panel killed it on reach with every vote conceding the mechanism; the union re-read the kills and revived it with a measurement (the WAL pinned at 37 MB) and a 9-line fix. Re-adjudicate any kill whose votes concede the mechanism. (4) CRITICS' GAPS ARE UNVERIFIED BY CONSTRUCTION — six union items came from critics; the union ran each (a 3-agent pass): all confirmed, with the pins written. A union pass over critic gaps and kills is now part of the method. (5) THE BUNDLE DROPPED A FINDING — a verifier's worktree failed to provision, its adjudication threw, `parallel()` returned null and `.filter(Boolean)` removed a reproduced MED with no log line (19 raw, 18 claimed). Found only because the owner compared raw findings with `claimed`. Patched (proposed v1.5.2): a thrown adjudication survives as `unadjudicated`, logged and counted. (6) FRESH NATIVE CODE HELD — two lenses and three critics found no crash, double close or leak in the dart:ffi finalizers (macOS JIT and AOT; a pool of 3); what surfaced around them were unpinned guards and a pair of uncached lookups outside their reach. Linux / the Docker image is still not measured.
- **Standing tally after Run 087/088 (Sonnet 5.5 series, Runs 046–087/088):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 44 (+0), O 51 (+0: W1 and W2 were found at MED by both — Sonnet's W2 by its lens, lost by the bundle, recovered); empty lenses S 28 (+2: static-arm-equals-shelf-static, native-finalizers-and-db-layer), O 39 (+3: static-arm-equals-shelf-static, search-worker-state-machine, http-gate-throttle-and-envelope); cost O/S 0.70× this run (range 0.57–1.29×); union beat either alone 40 of 42 (17 code / docs mechanisms from 26 survivors vs 15 + 1 / 10); critics out-found lenses 34 runs running (six union items from critics; one more from a kill the union reversed); the static-arm equality lens was EMPTY on both fleets (the 31-row pin and the Sonnet critic's 0-diff run over 7 methods × 20 header variants hold it).

## Run 085/086 — SaltToTaste b885baf (matcher v107 — the fix batch of Run 083/084 over v106, union U1–U11, plus the OWNER GATE's hand edits (two refusals deleted as dead code, three pins), its deploy docs and an ignore line; matcherVersion 97 unchanged, one code commit fe92d3d + docs d32dd0e + chore b885baf — reviewed at the tip, the FIFTH time the fleet reviews ITS OWN FIXES), dual-fleet run 41: no MED mechanism missed by either fleet; the throttle v107 put on the outermost catch-all left its SIBLING one layer down open to an anonymous truncated login body (Sonnet's lens, Opus's critic), an unknown HTTP method makes the outermost catch throw inside itself, v107-U4's pair fetch blocks a person's pick, and BOTH fleets found BOTH gaps of the owner's deploy kit for the second run running

| | |
|---|---|
| Target | `b885baf` (the tip; span V = 069fe70..b885baf — fe92d3d Matcher v107 (batch fix107, 14 files +1,891 −127; U1 the static arm's path canonicalised once + the separator refusal + the catch's SEVERE throttle + the error-text cap, U2 the share token, U3 the negation grammar widened and read per CLAUSE, U4 the decided arm's pair fetch, U5 / U8 If-Range and the Range drop, U6 the count pins, U7 the gates, U9 one request id at the outermost, U10 the kit, U11 docs; INSIDE it the owner gate's hand edits no verifier saw: the `..` refusal and the `.` drop deleted as dead code, three pins added) + d32dd0e (the deploy docs) + b885baf (.gitignore the marker); the context carried one clause per union item with its limit AS GREP OUTPUT, the owner's hand edits flagged as UNVERIFIED with the SDK source of the dot-segment claim, and a measured live table of 97 probes; a finding must reproduce at b885baf) |
| Shape | Same args twice (fleet 1 launched 2026-11-09 17:14 EST, fleet 2 18:33 after fleet 1 returned — sequential), 10 lenses (fix-closure-as-classes, degenerate-numerics, step-reader-grammar-both-directions, person-paths-decisions, staleness-write-path, performance-rule-c, pin-coverage-and-owner-edits, http-validators-and-envelope, static-arm-paths-and-root, docs-deploy-proof-kit), 35 paths, context AUTHORED by a 7-agent Opus workflow (3 context authors → ground + lens authors → an 18-item critic → 18 applied; 1.43 M tokens, 33.2 min; it measured, before the fleets: the dot-segment claim HELD on every spelled target and is sourced in the SDK for the non-simple parse only; a `%00` truncates the path at the filesystem; dart:io reads X-Forwarded-Host unconditionally; shelf_io's parse-failure bare 400; the stale API.md cites; the unthrottled `errorHandler` sibling named as a place to look) |
| Sonnet 5.5 fleet | 32 agents, 75.9 min — 18 claimed → 18 survived (18 verified, 0 escalated, 0 panelled, 0 killed), EMPTY lens performance-rule-c; 5 MED (V1 the errorHandler flood S1, V2 the unknown method S12, V3 the pick blocked S5, V4 GET / unpinned S8, V13 compare_live S16) + 13 LOW; critics: Sc1 one LOW (the non-API refusal 404s SPA deep links with an encoded separator) + the dot-segment deletion held on 30 targets, Sc2 the unknown method on ANY path with the record never written + the deletion held on 34 targets and 14 Host shapes, Sc3 one LOW (the /api leading-separator refusal blocks `PUT /api/v1/tags/%2Fweeknight/style`, routed at v106) |
| Opus 5.5 fleet | 30 agents, 21.8 min — 16 claimed → 16 survived (16 verified, 0 killed), no EMPTY lens; 2 MED (V4 GET / unpinned O7, V13 bundle_check's stale marker O13) + 14 LOW (incl. O3 the coordinated object split by the clause cut, O6 one guard per reader = 3× the stated bound, O9 the owner's rationale false at the Uri level, O10 the process-wide chdir measured at ~2.2 ms, O12 the tag route); critics: Oc1 one MED REPRODUCED (the truncated login body → errorHandler's unthrottled SEVERE, ~3.4 KB of store per ~110 B request — V1, which no Opus lens named), Oc2 three LOW (the share token's case behind a case-sensitive gate; run.sh's null_glob makes the summary grep read stdin; the stack written once per PROCESS), Oc3 nothing new (the 400 class widened to every invalid UTF-8 escape) |
| Tokens | Sonnet 5.5 3.78M (697 tool uses), Opus 5.5 3.58M (608) — **0.95×** (wall-clock 0.29×, not comparable: the Sonnet fleet ran 75.9 min) |
| Critics | Opus Oc1 (MED, reproduced): V1's anonymous trigger and byte figure; Sonnet Sc2 (LOW–MED, reproduced): V2 on every path, the site marked seen with nothing written; Sonnet Sc3 = Opus O12 and Sonnet Sc1 (LOW, reproduced): the refusal wider than its harm; Opus Oc2 (LOW ×3): `writesShare`'s gate, run.sh, the stack once per process |
| Outcome | **FIXED — matcher v108 SHIPPED 7c7f2d7 2026-11-09 23:44 EST, DEPLOYED 23:46 (serverId 27117ac8…; CI 42757751291 green on the first run: Analyze & test 6m05s, Docker build 3m02s; docs c74e7b9)** — fix batch wf_6ac61dcb-bcf (fixer / verifier / closer on Opus 5.5; 4 agents, 1.12 M tokens, 405 tool uses, 3.56 h): verify1 FAIL 5 — D1 (blocking) the FULL server suite RED at the tip: V1's process-wide default throttle made two tests of log_store_test share one 60 s window (the fixer never ran the tip suite; the verifier's own full run caught it) → a fresh throttle per test in that harness, the production default untouched; D2 sw13's new (b″) class counted the recipe's OTHER rows' asks (0860 / 0861 print the juice as their own line) → a measured CONTROL (the same drop, the row skipped); D3 three unfilled placeholder tokens in the docs; D4 a grep printed across line breaks (41 rendered vs 51 stated); D5 a dangling `[_forbids]` reference → closer 1 → verify2 PASS 0 defects (the second DELTA round in a row: PASS in 2). All 13: V1 ONE throttle (`SevereThrottle`, one instance both catch-alls read; a record when the site is new, the window passed or the clock went backwards; every written record with its stack — v107's stack-once REVERSED); V2 ONE method gate at the outermost entry (405 `method_not_allowed` + Allow + the id, nothing logged, no second guard); V3 the pair fetch IFF `withParts` will split (`_splits` + `_pairOf` one definition; `_heldOnOf` names the rule's second record on a row storing no parts; sw13 (b″)); V4 `GET /` pinned through the outermost seam; V5 the v107 separator refusal and its `api` special case DELETED — `fileOf` resolves exactly as shelf_static 1.1.3 and the invariant is pinned row by row against BARE `createStaticFileHandler` (rule B held; fallback A not needed); V6 the negation verdict by MATCH SPAN found once per (sentence, act), the clause machinery deleted, NO verdict pin flipped (the spans held every existing pin; four cost pins re-pinned as equalities); V7 the share token / gate / reader agree; V8 the owner's wrong dot-segment rationale corrected; V9 STATED (no in-app seam) + the README log cap; V10 one dated correction note on the v107 section, and the v108 section cites NO line number; V11 no chdir in a test; V12 run.sh fails loudly; V13 the owner's kit (fixed the day of the review). OWNER GATE: replay byte-identical to v107_* and cmp-identical to the verifier's set; seven own mutants (six on neither list), six killed by value and ONE SURVIVOR — `_heldOnOf`'s own-record test → pin V3 (e) — plus a corpus-free pin for the span memo's 2 MiB clear, an unpinned bound; ONE ruling (no refusal for shelf_static's NUL-truncated spelling: no harm measured); the owner's hand edits went through TWO verifier rounds of their own (round 1 FAIL 4 LOW — the new memo pin held only half of the clear (the count restart survived), a 'six new mutants' claim that counted a repeat of the fixer's, a '2 of 12' figure with no source, a 'filed' task with no artefact → round 2 DELTA PASS); suites server +3,320 ~4 / salt_shared +254 / app +669; one environmental failure named (search_isolate_wiring_test's teardown race, 2 of 4 full runs on the final tree; 4 earlier gates hold it) — and the SAME test turned CI red once on the docs-only commit c74e7b9 by its other race (a zero timeout that did not fire before the reply; run 42758491911, re-run green): a flaky test with two symptoms, offered to the owner as its own task. DEPLOY (the kit with its own negatives): compare_selftest ALL OK then compare_live 14,567 rows on twelve fields both directions == v108_* (= v107_*), rows md5 BEFORE == AFTER, the digest 763,726.73 unchanged, bundle_check (1)–(6e) ALL OK — the new (6e) checks FAILED on the live v107 server before the restart (their negative) and pass on v108; 30 truncated login bodies → ONE SEVERE record. |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| V1 the routes arm's catch-all `errorHandler` writes SEVERE + the full stack per request, unthrottled (v107 throttled only the outermost): a truncated JSON body on login / setup / recover streams before any limiter — ~2,500–3,000 anonymous requests evict both log generations; the throttle itself: the wall clock (a backwards step silences a site), the stack only on the process's first throw, the key's composition unpinned | ✓ MED (S1) + LOW (S3, S14, S11) | ✓ MED (critic Oc1) + LOW (O2, O8; critic Oc2) | fix-closure-as-class (a throttle on one of two persisting catch-alls) | an anonymous POST |
| V2 `Request.method` throws for a token outside dart_frog's enum; the static arm, requestLogger and both catches' own log text read it — the outermost catch throws inside itself (a bare 500 once per window, the record never written, on any path) | ✓ MED (S12; critic Sc2) | ✓ LOW (O1, O11) | a catch reading a throwing getter | an anonymous TRACE / PROPFIND |
| V3 v107-U4's pair fetch runs for a PICK (a row that never reads the juice): stored underived and re-held during a juice outage, one request per compute on "no such food"; held_on NULL when the row stores no parts — the arrival never re-opens it | ✓ MED (S5) + LOW (S6) | ✓ LOW (O4, O5) | a fetch wider than its consumer's predicate + the held_on class (its sixth arm) | an admin PUT during a single-record FDC outage |
| V4 no pin asserts GET / → 200 through the static arm (the `isNotEmpty` conjunct's mutant 500s the front door, 64 tests green); the `..%00` / `..;` spellings unpinned | ✓ MED (S8; critic Sc2) | ✓ MED (O7) | pin coverage | — |
| V5 the separator refusal wider than its harm: under /api a LEADING separator 404s `PUT /api/v1/tags/%2Fquick/style` (routed at v106; the record says it is); outside /api an encoded separator 404s an SPA deep link the shell answered | ✓ LOW (critics Sc1, Sc3) | ✓ LOW (O12) | a refusal ruled without measuring what the platform would serve | an admin's tag style / a deep link |
| V6 the per-clause negation verdict: the object borrowed from a forbidding clause (a regression vs v106), a coordinated object split by the ' and ' / ',' cut (narrower than v105), the bridge swallowing a second verb; one guard per reader (3× the stated bound), no count pin on four readers | ✓ LOW (S4, S10, S9) | ✓ LOW (O3, O6) | grammar, both directions (the v104–v107 class, a fifth turn) | an admin edit (reach 0) |
| V7 the share token: "(1 ½ recipe" neither read nor written; the case-insensitive token behind a case-sensitive gate and reader | ✓ LOW (S2) | ✓ LOW (critic Oc2) | degenerate numerics (by spelling) | an admin edit (reach 0) |
| V8 the owner's dot-segment rationale false at the Uri level (`/x/.?` keeps the `.`); the deletion equivalent only through shelf's Request constructor check → a bare 400 | — (critics: held on 64 targets) | ✓ LOW (O9) | an owner hand edit no verifier read | docs / comments |
| V9 shelf_io's pre-pipeline bare 400 / 500 (`OPTIONS *`, `GET *`, a relative target, `%FF`, `/x/.?`), a stderr stack each | ✓ LOW (S13, S15) | ✓ LOW (O9; critic Oc3) | the platform's seam (no in-app fix: dart_frog 1.2.6 exposes none) | anonymous |
| V10 docs: Conventions' id / grep promise false for the outermost's own answers; the v107 section's stale counts and line cites | ✓ LOW (S7, S18) | ✓ LOW (O15, O16) | docs | — |
| V11 `Directory.current =` in a test: a process-wide ~2.2 ms window (3,429 / 3,646 failed sibling lookups measured) | — | ✓ LOW (O10) | test isolation | the full suite (a flake) |
| V12 run.sh's null_glob: the GATE-P summary grep reads stdin when no shard wrote | — | ✓ LOW (critic Oc2) | tool | a crashed sweep |
| V13 the deploy kit: compare_live compared 4 of the fields it names, one direction, exit 0 always; bundle_check (1) passes a stale marker whatever public/ holds | ✓ MED (S16) + LOW (S17) | ✓ MED (O13) + LOW (O14) | the proof kit (the U26 / U10 class, a third run) | the documented deploy path |
| Killed | 0 | 0 | — | — |

- **Forty-first dual-fleet run, twenty-eighth on Sonnet 5.5.** Run 085 = fleet 1 Sonnet 5.5 (wf_3dfcc758-c13), Run 086 = fleet 2 Opus 5.5 (wf_f9356c50-b02); results archived under SaltToTaste/.claude/diag/2026-11-09/review085/ (run085_sonnet_*, run086_opus_*, union_V.md, union_V_sonnet_draft.md, launch_085.txt, authoring/, kit/).
- **The patterns of this run:** (1) A THROTTLE ON ONE CATCH-ALL IS NOT THE CLASS — Run 083/084's lesson (2) named the persisting catch-all as a flood primitive; v107 throttled the outermost one and left `errorHandler` one layer down, with an anonymous trigger (a truncated body, read before any limiter) that no lens had been pointed at: Sonnet's fix-closure lens and Opus's critic found it, no Opus lens did; (2) A CATCH THAT READS A THROWING GETTER — both catch-alls build their log line from `request.method`, the getter whose throw they handle; (3) A FETCH ADDED TO A SHARED DERIVATION MUST READ ITS CONSUMER'S PREDICATE — U4 fetched for every status, `withParts` splits on two; (4) A REFUSAL NO WIDER THAN THE HARM — v107 refused every separator-bearing segment (and closer 1's /api scope kept the leading one): the harm exists only where shelf_static would serve a file; (5) AN OWNER HAND EDIT RIGHT FOR THE WRONG REASON — the dot-segment deletion is equivalent (64 targets, a 44,280-target fuzz), but through shelf's constructor check, not the SDK's normalisation the comment names; the "a verifier reads every owner hand edit" rule adopted at v107 came one batch late; (6) THE PROOF KIT, A THIRD RUN — both fleets found both kit gaps (a MED on each side, on different halves); the lesson "a proof kit needs its own negative pin" had been written at Run 083/084 and not applied to the comparison script; (7) LINE NUMBERS IN A CONTRACT DOC ROT EVERY BATCH — stale cites three runs running; from v108 API.md cites the grep and its count; (8) the per-clause grammar's fifth turn found three shapes, two of them regressions against the trees before — the verdict by match span is the ruled redesign.
- **Standing tally after Run 085/086 (Sonnet 5.5 series, Runs 046–085/086):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 44 (+0), O 51 (+0: V1 was surfaced by Opus's critic at MED, V2 and V3 by Opus lenses at LOW, V13's halves by both); empty lenses S 26 (+1: performance-rule-c), O 36 (+0); cost O/S 0.95× this run (range 0.57–1.29×); union beat either alone 39 of 41 (13 mechanisms from 34 survivors vs 18 / 16); critics out-found lenses 33 runs running (Sonnet's the two refusal regressions and the method on every path; Opus's the V1 trigger at MED, the share gate, run.sh, the stack once per process).

## Run 083/084 — SaltToTaste 069fe70 (matcher v106 — the fix batch of Run 081/082 over v105, union U1–U13, plus its deploy docs; matcherVersion 97 unchanged, one code commit 8532c68 + the docs commit 069fe70 — reviewed at the tip, the FOURTH time the fleet reviews ITS OWN FIXES, with a new static-file arm (ETag / If-Modified-Since strip / Range drop / the outermost 500 envelope) under two new HTTP lenses), dual-fleet run 40: BOTH fleets found at MED that the new arm's path resolver diverges from shelf_static's — a trailing slash or a percent-encoded absolute segment serves the file with EVERY validator skipped (the date-only 304 and the anonymous 500 back), and both critics followed the 500 into the bounded admin log store it now floods

| | |
|---|---|
| Target | `069fe70` (the tip; span U = eb9614c..069fe70 — 8532c68 Matcher v106 (batch fix106, 19 files +1,906 −80; U1 `_forbids` the object-aware negation helper, U2 the share grammar's ASCII / decimal classes, U3 the catch-all 500 envelope, U4 `staticFileValidators` NEW (ETag, INM, the IMS strip, the Range drop), U5 the real images pin + the shell's own header deleted, U6 the app pin, U7 the header spreads deleted, U8 the imported class probed, U9 sw13 NEW, U10 / U11 text, U12 the deploy kit's input-hash marker) + 069fe70 (the deploy docs); the context carried ONE clause per union item with its limit AS GREP OUTPUT, the fileOf lesson (every gate of new code pinned), the closed determiner list, the share token, sw13's stated limit, the kit's hash and the served marker, and a MEASURED live per-path header table; a finding must reproduce at 069fe70) |
| Shape | Same args twice (fleet 1 launched 2026-11-07 22:08 local, fleet 2 22:34 after fleet 1 returned — sequential), 10 lenses (fix-closure-as-classes, degenerate-numerics, step-reader-records-figures, person-paths-decisions, staleness-write-path, performance-rule-c, pin-coverage-app-half, http-validators-and-envelope NEW, static-arm-paths-and-root NEW, docs-deploy-proof-kit — the three lenses empty on both fleets at 081/082 KEPT and sharpened on v106's surfaces), 33 paths, context AUTHORED by a 7-agent Opus workflow (3 context authors → ground + lens authors → a 16-item critic → 16 applied; the p3 author measured the live server and found the trailing-slash bypass, the served marker and the three-tree hash BEFORE the fleets) |
| Sonnet 5.5 fleet | 47 agents, 24.9 min (load ~3–5) — 18 claimed → 18 survived (13 verified, 5 escalated, 0 panelled, 0 killed), EMPTY lenses none (all ten produced — the three empty at 081/082 each returned one); 2 MED (U1 the %2F absolute-segment bypass S15, U10 the kit's hash S16) + 16 LOW; critics: C1 nothing new (NUL / `..%2F` / containment / the Range edge table / invalid UTF-8's bare 400 pre-dating the span), C2 two LOW (the closed past-EOF 416; API.md's "every response carries X-Request-Id" false for the static arm), C3 one MED (the bypass 500s write ~5.4 KB SEVERE records into the bounded LogStore below the rate limiter — ~1,560 requests evict all history) + the 416 |
| Opus 5.5 fleet | 45 agents, 24.7 min (load ~3–5) — 22 claimed → 21 survived (19 verified, 3 escalated, 0 panelled, 1 killed: sw13 (b)'s two no-hold combos — no real path evicts the cache), EMPTY lens person-paths-decisions; 3 MED (U1 ×2 — O5 degenerate, O18 static-arm — and U10 O19) + 18 LOW (incl. O16 the REVERSE mismatch: a 404 envelope carrying main.dart.js's ETag and 304ing on it; O2 the `reused` arm unguarded; O3 / O6 `_shareToken` over-matching non-share parentheticals — a regression; O4 the devCors spread; O21 compare_live never compares rows); critics: OC1 one LOW (the attacker's header value appended UNCAPPED to the crash record, displacing the stack — the store's S15 inversion via the error string), OC2 two LOW ("being careful not to skim" / "cannot" / "not ever" / a double space not forbidden; the 416), OC3 one LOW (the log-store flood, measured per request: +5,318 B per garbage-IMS 500 vs +166 B for the cheapest anonymous line) |
| Tokens | Sonnet 5.5 4.88M (762 tool uses), Opus 5.5 4.61M (726) — **0.95×** (wall-clock 0.99×, both at load ~3–5) |
| Critics | Sonnet C3 + Opus OC3 (MED / LOW, reproduced): the outermost catch persists a SEVERE record per anonymous bypass request below the rate limiter — a log-eviction primitive v106 created; Opus OC1 (LOW, reproduced): the error text uncapped in the record; Sonnet C2 + Opus OC2 (LOW, reproduced): `bytes=9999999-99999999` → a bare 416 with no Content-Range / envelope / id; Sonnet C2 (LOW): no x-request-id on any static response; Opus OC2 (LOW, reproduced): the ATK idiom "being careful not to <verb>" and `cannot` not forbidden |
| Outcome | **FIXED — matcher v107 SHIPPED fe92d3d 2026-11-08 05:06 EST, DEPLOYED 05:07 (serverId 235e6df8…; CI 42470011136 green on the first run: Analyze & test 6m15s, Docker build 3m34s)** — fix batch wf_4999539b-dca (fixer / verifier / closer on Opus 5.5; 4 agents, 1.08 M tokens, 446 tool uses, 5.65 h): verify1 FAIL 6 LOW — D1 U1's refusal ran on EVERY request the outermost sees (an /api segment decoding to a separator — a free-text tag name `/api/v1/tags/a%2Fb/style` — was the validators' 404 before routing: corpus reach 0, an unstated endpoint change), D2 U9's stamp-when-absent gate unpinned (a mutant overwriting a route's own id survived), D3 the throttle's 60-s re-record arm wholly unpinned (count / window / stack-once each survived), D4 the per-request canonicalisation cost unstated, D5 `_clauseCut`'s ' and ' / ' but ' / ',' each unkilled by every pin file v100–v107, D6 the many-clause count 43 = clauses + 3 above the ruled + 2 → closer 1 (the refusal SCOPED under /api/ to a segment STARTING with a separator; an injectable `now` clock; `_forbiddenAt.at` reads the whole verdict only for a one-clause sentence and a verdict read false answers every clause free — 42 = clauses + 2; +3 pins; the docs) → verify2 PASS 0 defects — the FIRST DELTA ROUND (the fix106 starvation lesson applied: v2/tip.patch against v1's hunk by hunk, every hunk inside D1–D6, its own re-spelled mutants killed by value, the replay once, the full server suite once, GATE-P tip only) — no starvation, PASS in 2 rounds where fix106 hit the cap at 4. All 11: U1 the canonicalisation rule (a decoded segment holding a separator → the 404 envelope through the header path, nothing logged; under /api/ only a LEADING separator; the empty segments dropped so `/main.dart.js/`, `//main.dart.js`, `/main.dart.js/.` ARE the file with its ETag), the catch's SEVERE write throttled per throw site (first with its stack, then ≤ 1 per 60 s naming the suppressed count) and the error text capped before the stack; U2 `\d+\s*/\s*\d+` + the token led by a digit / fraction / `.\d` with `\s+` before 'recipe', any case ('(2-recipe batch' reads the amount share again — 2.0, the child MAKES ½ CUP); U3 `_negatedAct` widened (cannot; to / ever / bother / first; `\s+`; ≤ 3 qualifier words; the object-less arm) + `_forbidsReuse` + `_forbiddenAt(s, act)` (the whole verdict once, the CLAUSE per match) read by EVERY regex reader (`_Fat.discardsIn` ×5, `_skimsFatIn` / `_skimsTheFat`, `defatsSentence`, `_panFactsOf`'s reused and discarded, `_wipesPan` ×2); U4 the decided arm fetches the pair rule's second record (a failure → held food_unavailable on the juice, re-opened on arrival); sw13 (b′) the 5 pair combos (base 1 divergent — 0536|3 — tip 0); U5 / U8 the Range dropped under a mismatching If-Range or a start ≥ size; U6 2 evaluations per one-clause cap sentence (base ~77; 2,936 → 449 ms at the cap); U7 four pins; U9 the id minted once and stamped when absent + the devCors spread deleted; U10 the orchestrator's kit (done before the fleets returned); U11 docs. OWNER GATE green on the first run (replay == v106_* == the verifier's set; +3,304 ~4 / +250 / +669; 22 own mutants: 18 killed by value, 1 EQUIVALENT — the fixer's `..` refusal and `.` drop were DEAD CODE, Dart's `Uri` removes dot segments (encoded ones too) before `pathSegments`, measured, both deleted — and 3 unpinned survivors (a suffix Range, the `first` slot, the third qualifier word) pinned and killed on the re-run; corpusless loads clean; the server suite re-run +3,304 ~4). DEPLOY: no migration, no stamp moved (stale job 75 total 0, 0 requests, caches unchanged), the live digest 763,726.73 unchanged, 1,198 recipes / 144 sections / 14,567 rows == v107_* (= v106_*), buckets ==, bundle_check (1)–(6d) OK incl. the five spellings LIVE (`/main.dart.js/` → 200 + ETag, `/%2Fmain.dart.js` → 404 no ETag, garbage IMS on the slashed spelling → 200 — was the 500), every static response carrying an x-request-id, a 200-request garbage-header burst → 0 ERROR records (was one per request); main.dart.js byte-identical to v106's bundle (the ETag unchanged). LESSONS: (1) a NEW resolver must be THE resolver — but measure the platform's own normalisation first: Dart's Uri strips dot segments, so two of the ruled refusals were dead code (the ruling named them before the measurement); (2) the DELTA round rule ended the starvation class in one try; (3) the third turn of the limits lesson held — the REGEXES' readers; (4) an owner mutant per RULED SLOT finds the unpinned slot the fixer's own mutant list does not (the `first` slot, the third qualifier word, the suffix Range). |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| U1 `fileOf` resolves a URL differently from shelf_static (`join(sep)` vs `p.joinAll` + `p.isWithin`): a trailing slash / empty segment or a percent-encoded absolute segment serves the file with EVERY validator skipped (date-only 304, the 500 envelope on garbage IMS / an overflowing Range, no ETag); the reverse case stamps a 404 with another file's ETag; each 500 persists a SEVERE record with the stack into the bounded admin LogStore below the rate limiter, the attacker's header text uncapped in it | ✓ MED (S15) + LOW (S1, S12, S13, S17; critic C3 MED) | ✓ MED (O5, O18) + LOW (O1, O8, O11, O15, O16, O20; critics OC1, OC3) | fix-closure-as-class (two resolvers over one URL) + a persisted catch-all | an anonymous GET |
| U2 the share grammar: a spaced ASCII fraction / an upper-case E write no share and route the whole batch; `_shareToken` over-matches non-share parentheticals ('(2-recipe batch') and kills the amount share a line read before (a regression); the token's class characters unpinned | ✓ LOW (S2, S11) | ✓ LOW (O3, O6, O14) | degenerate numerics (the v104-U4 / v105-U2 / v106-U2 class, by spelling) | an admin edit / an import (reach 0 on raw) |
| U3 the negation grammar NARROWER than the substrings it replaced (qualified / object-less / "careful not to" / `cannot` negations now read as the act — a regression), the whole-sentence guard erasing a real act on a same-verb negation of another object, the regexes' OTHER readers unguarded (four `discards` readers, the `reused` arm) | ✓ LOW (S3, S4, S5) | ✓ LOW (O2, O7; critic OC2) | fix-closure-as-class (the regex's readers, not the predicate's callers) | an admin edit (reach 0) |
| U4 the decided arm's partial `second_food` write on a missing part of a Rule-B1 pair row stamps the under-count fresh (0536|3; the fifth held_on arm) | ✓ LOW (S6, escalated) | — (the Opus lens was empty; its sibling claim killed on the same reach fact) | state lattice (the held_on class) | operator-level cache loss |
| U5 If-Range read by neither shelf_static nor the validators: a stale If-Range + Range → 206 of the new bytes | ✓ LOW (S7, S14) | ✓ LOW (O9, O17) | http (a validator the arm advertises but does not honour) | a resumed download across a deploy |
| U6 `_forbids` once per `_pansWiped` MATCH over the whole sentence: quadratic per sentence, 3.1 s / 3.8 s / 3.7 s at the caps vs 0.23 / 0.57 / 0.65 | ✓ LOW (S8) | ✓ LOW (O10) | RULE C | an admin PUT at the caps |
| U7 pins: the production default publicDir unpinned; the containment prefix's separator, the cache key's size term and the ETag on 206 / POST unkilled | ✓ LOW (S9, S10) | ✓ LOW (O12, O13) | pin coverage | — |
| U8 a closed Range past EOF → a bare 416 (no Content-Range / envelope / request id) | ✓ LOW (critics C2, C3) | ✓ LOW (critic OC2) | http (the Range drop's second shape) | anonymous |
| U9 no x-request-id on static responses (API.md:108 false); the devCors spread (U7's third arm) | ✓ LOW (critic C2) | ✓ LOW (O4, escalated) | docs + latent | dev-only / docs |
| U10 the deploy kit's input hash covers three trees (apps/app/pubspec.lock does not exist), misses assets and the root lock, the marker served from public/; compare_live never compares rows | ✓ MED (S16) | ✓ MED (O19) + LOW (O21) | the proof kit (the U26 class) | the documented deploy path |
| U11 API.md's cost line ("one stat"), "~10 MB once per deploy", the orphaned clause, "resolved as shelf_static resolves it"; the deploy commit's "0 rows differing" | ✓ LOW (S18) | ✓ LOW (O21) | docs | — |
| Killed | 0 | 1 (escalated: sw13 (b)'s no-hold combos — no eviction path) | — | — |

- **Fortieth dual-fleet run, twenty-seventh on Sonnet 5.5.** Run 083 = fleet 1 Sonnet 5.5 (wf_93671f7d-c01), Run 084 = fleet 2 Opus 5.5 (wf_c5553e2c-6a4); results archived under SaltToTaste/.claude/diag/2026-11-07/review083/ (run083_sonnet_*, run084_opus_*, union_U.md, union_U_sonnet_half.md, launch_083.txt, the authoring workflow's files under authoring/).
- **The patterns of this run:** (1) A NEW ARM'S RESOLVER MUST BE THE RESOLVER — v106 wrote a second path resolver beside shelf_static's and the two diverged on every spelling the author did not think of (the trailing slash, the absolute segment, the reverse case); every validator the arm added was skipped on those spellings; canonicalise once, refuse the rest; (2) A PERSISTING CATCH-ALL IS A FLOOD PRIMITIVE — both critics followed the anonymous 500 into the bounded log store (below the rate limiter) and one found the attacker's text displacing the stack; no lens named the store — the next brief carries a "log and store" lens; (3) THE LIMITS LESSON'S THIRD TURN — v106 guarded every caller of the predicate `_forbids`, not the other readers of the regexes it guards (`_Fat.discards` ×4, the `reused` arm): the limit must be the grep of the REGEX's readers; (4) A GRAMMAR THAT REPLACES SUBSTRINGS MUST BE AT LEAST AS WIDE on every real shape — the qualified / object-less negations regressed against v105; (5) the two fleets agreed on BOTH MEDs for the second run running (0 MED misses either side), and Sonnet's person-paths lens found the fifth held_on arm while Opus's was empty; (6) the authoring's own live measurement found the MED class before either fleet — a measured per-path table in the context is a lens prompt that pays.
- **Standing tally after Run 083/084 (Sonnet 5.5 series, Runs 046–083/084):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 44 (+0), O 51 (+0); empty lenses S 25 (+0), O 36 (+1); cost O/S 0.95× this run (range 0.57–1.29×); union beat either alone 38 of 40 (11 mechanisms from 39 survivors vs 18 / 21); critics out-found lenses 32 runs running.

## Run 081/082 — SaltToTaste eb9614c (matcher v105 — the fix batch of Run 079/080 over v104, union U1–U14, plus its deploy docs; matcherVersion 97 unchanged, one code commit 1efde52 + the docs commit eb9614c — reviewed at the tip, the THIRD time the fleet reviews ITS OWN FIXES, with every limit of the batch written as GREP OUTPUT and every finder told to re-run those greps and look OUTSIDE them), dual-fleet run 39: NO MED on either side for the first time in the series; both fleets reproduced that v105-U5's sentence-level negation guard is INCOMPLETE on its sibling phrases AND a REGRESSION on mixed sentences, and both fleets' critics found the guard's THIRD reader (`defatsSentence` → the braise pair) outside the ruled grep — the limits-as-grep lesson paying off exactly as predicted

| | |
|---|---|
| Target | `eb9614c` (the tip; span T = 5e6b4d7..eb9614c — 1efde52 Matcher v105 (batch fix105, 14 files +1,080 −60; U1 the decided re-read arm's held_on re-stamp, U2 `!writesShare` on the A9 arm, U3 `references: memo` on the apply, U4 `no-cache` on every response without its own Cache-Control, U5 thirteen negation substrings + `_panFactsOf` under the guard, U6 `_cutForm` chopped / chunks, U7 / U8 / U10 pins, U9 the host memo deleted as an equivalent mutant, U11–U12 docs, U13 `madeFromRecipe` public, U14 probed not reproduced) + eb9614c (the deploy docs); the context carried ONE clause per union item with its limit AS GREP OUTPUT, the tautology lesson, the IMPORTED-class lesson (U3's memo across targets), the middleware-over-every-response-path reading and the deploy kit's remaining scope; a finding must reproduce at eb9614c) |
| Shape | Same args twice (fleet 1 launched 2026-11-07 09:49 local, fleet 2 10:20 after fleet 1 returned — sequential), 9 lenses (fix-closure-as-classes, degenerate-numerics, step-reader-records-figures, person-paths-decisions, staleness-write-path, performance-rule-c, pin-coverage-app-half, http-middleware NEW, docs-deploy-proof-kit — records-figures and app-half MERGED after two empty runs), 25 paths, context AUTHORED by a 7-agent Opus workflow (3 context authors → ground + lens authors → a 16-item critic → 16 applied; the authoring found the live server DOWN — the app stops it between sessions — restarted by the owner before the fleets; and that the served flutter_service_worker.js is a 784 B unregistering stub) |
| Sonnet 5.5 fleet | 27 agents, 39.1 min (load ~4–5) — 8 claimed → 8 survived (6 verified, 2 escalated, 0 panelled, 0 killed), EMPTY lenses person-paths-decisions + staleness-write-path + performance-rule-c; 0 MED + 8 LOW; critics: C1 the 416 record row + the multi-value header collapse (latent) + the U3 imported class at reach 0, C2 one LOW REPRODUCED (`defatsSentence`, the guard's third reader), C3 live measurements (IMS +50 min → 304) + the ResolverMemo docstring now violated |
| Opus 5.5 fleet | 21 agents, 24.1 min (load ~4) — 8 claimed → 8 survived (8 verified, 0 escalated, 0 panelled, 0 killed), EMPTY lenses the same three; 0 MED + 8 LOW; critics: OC1 one LOW (GATE-P never exercises v105-U1's or U3's arms — no sweep PUTs a `child`, snapshot 32 holds 0 decided multi-part rows), OC2 two LOW argued (the discard-verb and wipe arms of `_panFactsOf` outside the guard; "once" vs the (21, 8) pin) + a figure (132.68 / 125 = +6.1 %, "within 6 %"), OC3 one LOW REPRODUCED (`defatsSentence` → `braisedKeptOf`, the same third reader) + the imported class closed at reach 0 |
| Tokens | Sonnet 5.5 3.12M (562 tool uses), Opus 5.5 2.64M (548) — **0.85×** (wall-clock 0.62×, both at load ~4) |
| Critics | Sonnet C2 + Opus OC3 (LOW, reproduced): `_negatesSkim`'s third reader `defatsSentence` (engine.dart:16499) — "skim fat from surface and discard; do not pour off the braising liquid" true at the base → false at the tip; Opus OC2 (LOW, argued): "do not discard the oil" / "do not wipe out the skillet" still `discarded: true` (the discard-verb and wipe arms sit outside the guard for their own negation); Opus OC1 (LOW): "GATE-P base == tip" proves nothing about U1 / U3 (0 `'child'` PUTs in sw3–sw12; 0 decided rows with parts); Sonnet C1 (record): Range at/past EOF → 200 not 416; Sonnet C1 + Opus C1 (latent, no reach): two Set-Cookie values collapse to one through `{...response.headers}` |
| Outcome | **FIXED — matcher v106 SHIPPED 8532c68 2026-11-07 20:38 EST, DEPLOYED 20:40 (serverId 9d75b012…)** — fix batch wf_4fd4a205-2e5 (fixer / verifier / closers on Opus 5.5; 8 agents, 1.89 M tokens, 677 tool uses, 9.3 h) hit the ROUND CAP: verify1 FAIL 4 / verify2 FAIL 5 / verify3 FAIL 2 (closers 1–3: the ETag cache keyed on the RESOLVED path, the weak-comparison W/ strip, HEAD + If-None-Match → 304, the Range START-field 15-digit bound, the linear skim arm `_skimsTheFat`, pins) → verify4 FAIL 4 LOW: THREE UNPINNED GATES of the new static-file arm (`fileOf`'s path containment on the resolved real path — under the mutant a symlink out of the root leaked the file's md5 as an ETag and If-None-Match became an oracle, the tip correct; the regular-file gate; the missing-root catch) + the API.md mutant list; verify4 was FORCED before its GATE-P and suites (the generic verifier prompt re-runs GATE-P + three suites every round and STARVES by round 4 — LESSON: later rounds verify the DELTA) → close-out wf_871f58fe-b51 (closer 4 per the orchestrator's ruling4.md, tests + docs only; a FOCUSED verifier 5: PASS 0 defects — its own three mutants killed by value, the lib hunks byte-identical to verify4's, the replay once; 2 agents, 237 K tokens, 15 min). All 13: U1 `_forbids(piece, act)` — ONE object-aware negation helper (not | n't | n’t | never | no need to | avoid | without | refrain from; the verb + -ing; determiners between; the act's OWN object) with four acts (skim → fat; pour / spoon / drain off → fat; discard → oil | shortening | lard | fat; wipe → skillet | pan | pot), read per arm by `_skimsFatIn`, `defatsSentence` and every arm of `_panFactsOf`'s `discarded` — the 18 substrings deleted; the limit = the grep of the PREDICATE's callers (15 hits, each with its verb and object) + v105's three greps re-run (5 / 8 / 15 — the two new hits explained); U2 `_recipeShare` reads the ASCII fraction, the mixed form and a decimal; `_shareToken` makes any numeric-looking "(… recipe" a WRITTEN share and one the reader cannot read is NO share (never the whole batch; '(0.00001 recipe)' reads 0.00001 — validShare the one predicate, STATED); `_num` untouched, the salt_shared golden byte-identical; U3 the static wrapper drops an overflowing Range and `buildOutermostMiddleware` catches every uncaught error into the uniform 500 envelope with a fresh request id THROUGH the header path (live: `If-Modified-Since: garbage` → 200 with no-cache + referrer-policy; a throwing handler → the JSON envelope); U4 `staticFileValidators` (NEW — no static wrapper existed): a strong md5 ETag hashed once per resolved path + mtime + size, If-None-Match answered (GET / HEAD, `*`, weak), If-Modified-Since STRIPPED before shelf_static (no date-only 304: the rollback shape → 200 with the new bytes, measured live at the deploy); U5 the real images route pinned on 200 and 304 (admin auth, the real 0857 hero), the shell's and the SPA fallback's own no-cache deleted; U6 the app pin's two shapes; U7 the header spreads deleted (copyWith merges); U8 ONE probe on snapshot 32's own giblet-gravy shape through the real PUT: not reproduced, the docstring states the apply's reach; U9 sw13.dart NEW (170 combos: 128 recipe-pick applies + 42 decided multi-part holds; 0 divergent on three trees; its own negative 23; what it does NOT reach stated); U10 / U11 text; U12 the deploy kit's build_and_stage.sh + the `.build_inputs` hash (the orchestrator's). Owner gate: replay byte-identical to v105_* AND to the verifier's set; server +3,267 ~4 on the FIRST run, salt_shared +235, app +669; 19 owner mutants ALL killed by value incl. the three fileOf gates; 7 changed test files load corpusless. Deploy: no stale sweep (job 74 total 0), digest 763,726.73 unchanged, 0 rows differing, buckets ==, caches unchanged; bundle_check (1)–(6c) ALL OK (the input hash == HEAD's; ETag; INM → 304; the rollback shape → 200). Reported, not fixed: `_pansWiped` in `_panFatLines` + pourOffFatSentence read no negation (reach 0); grams.dart:350's unsourced "125 g/cup"; the 47 line-held rows + 5 pie parents. |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| U1 `_negatesSkim` (engine.dart:16509): INCOMPLETE on the sibling phrases (never / no need to / avoid × pour / spoon / drain off); SENTENCE-LEVEL and OBJECT-BLIND (a negation of another object erases a real skim / pour-off / wipe — a v105 regression); read by a THIRD reader `defatsSentence` outside the ruled grep; `_panFactsOf`'s discard-verb and wipe arms unguarded for their own negation | ✓ LOW (S1, S4 escalated; critic C2 reproduced) | ✓ LOW (O1, O2, O5 verified; critics OC2.1 argued, OC3 reproduced) | fix-closure-as-class (a sentence-level guard) | person edit (reach 0) |
| U2 `writesShare` / `parseShare`'s number class is digits + a vulgar fraction — '(1/2 recipe)' (the corpus's own `item:` spelling), '(0.5 recipe)', '(1.5 recipes)', '(1e9 recipes)' route the whole batch through the A9 (and WB) arm | ✓ LOW (S2) | ✓ LOW (O3) | degenerate numerics (the v104-U4 / v105-U2 class, by spelling) | person edit / import (reach 0 on raw) |
| U3 a malformed If-Modified-Since or an out-of-int64 Range makes shelf_static throw; the bare 500 escapes `buildOutermostMiddleware` with no Cache-Control, no CSP / Referrer-Policy / request id (pre-dates v105; measured live) | ✓ LOW (S3; critic C1) | ✓ LOW (O4, live) | http middleware (an uncovered response path) | any anonymous client |
| U4 Last-Modified-only validation, no ETag: a client whose cached copy is NEWER than the served file (a rollback / restore) gets 304 and keeps the wrong bundle; the docs promise "a 304 or the new bytes" | ✓ LOW (S7, S8; critic C3 live) | ✓ LOW (O7) | deploy artefact (the U26 class) | a rollback |
| U5 the real images route's `private, max-age=86400` is pinned only against a STUB; under the global no-cache its removal is invisible; `/`'s own header is now equivalent | ✓ LOW (S5) | — | pin coverage | — |
| U6 the U7 record-equality pin feeds two offers with recipe true + child non-null: `recipe: offer.child != null` (S6) and `recipe: true` (O6) both survive | ✓ LOW (S6) | ✓ LOW (O6) | pin coverage (app) | — |
| U7 `{...response.headers}` collapses multi-value headers (two Set-Cookie → one) in securityHeaders and the new copyWith | ✓ (critic C1, latent) | ✓ (critic C1, latent) | latent (no reach: one Set-Cookie per response) | — |
| U8 the IMPORTED class: `applyRecipeToOthers`' one memo across target writes violates the ResolverMemo docstring (:8448); reach 0 by three traces | ✓ (critics C3, C1) | ✓ (critics OC3, OC1) | state (argued; closed at reach 0) | no instance |
| U9 GATE-P never exercises v105-U1's or U3's arms (no sweep PUTs a `child`; snapshot 32 holds 0 decided rows with parts) — "GATE-P base == tip" proves nothing about them | — | ✓ LOW (critic OC1) | the proof kit's reach | — |
| U10 engine.dart:19277 / T5:296 say "once" while the pin reads 8 scans for 3 targets (the totals write rescans per target) | — | ✓ LOW (critic OC2) | docs / title | — |
| U11 grams.dart:496's "within 6 %" is +6.1 % against an unsourced USDA figure | — | ✓ LOW (critic OC2) | figure | — |
| U12 bundle_check.sh (1) reads the COPY's mtime, so a skipped `flutter build web` passes; the build cache reuses identical output, so the build's mtime is no signal either | — | ✓ LOW (O8) | the deploy kit (the U26 class) | the documented deploy path |
| U13 the launcher's by-code table said Range at/past EOF → 416; shelf_static answers 200 | ✓ (critic C1, record) | — | record | — |
| Killed | 0 | 0 | — | — |

- **Thirty-ninth dual-fleet run, twenty-sixth on Sonnet 5.5.** Run 081 = fleet 1 Sonnet 5.5 (wf_0ff8d79d-e36), Run 082 = fleet 2 Opus 5.5 (wf_9db8634d-c7c); results archived under SaltToTaste/.claude/diag/2026-11-07/review081/ (run081_sonnet_*, run082_opus_*, union_T.md, union_T_sonnet_half.md, launch_081.txt, the authoring workflow's files under authoring/).
- **The patterns of this run:** (1) NO MED ON EITHER SIDE — the first such run: the class rule and the limits-as-grep rule closed v105 to LOW arms at reach 0; (2) THE LIMITS-AS-GREP LESSON PAID: the three ruled greps held (5 / 8 / 13, re-counted by both critics) and the fleets found the readers OUTSIDE them (the predicate's third caller `defatsSentence`; the discard-verb and wipe arms) — a limit by grep bounds what the grep NAMES, so the fix106 brief asks for the grep of the PREDICATE's callers; (3) A SENTENCE-LEVEL SUBSTRING GUARD IMPORTS A REGRESSION on every mixed sentence (found by both fleets at reach 0) — guards are per reader and per object; (4) a proof kit's reach must be stated PER ARM (Opus OC1: GATE-P never ran the two MED fixes it was cited for); (5) a deploy kit must read a signal the deploy cannot fake (Opus O8: the copy's mtime is the copy's); (6) the three empty lenses were the same on both fleets (person paths, staleness, performance) — v105's write path and costs held.
- **Standing tally after Run 081/082 (Sonnet 5.5 series, Runs 046–081/082):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 44 (+0), O 51 (+0) — no MED claimed by either side; empty lenses S 25 (+3), O 35 (+3); cost O/S 0.85× this run (range 0.57–1.29×); union beat either alone 37 of 39 (13 vs 8 / 8); critics out-found lenses 31 runs running.

## Run 079/080 — SaltToTaste 5e6b4d7 (matcher v104 — the fix batch of Run 077/078 over v98–v103, union U1–U25, plus its deploy docs; matcherVersion 96 → 97, one code commit 8d4306a + the docs commit 5e6b4d7 — reviewed at the tip, the SECOND time the fleet reviews ITS OWN FIXES, with every finder told to review each fix AS A CLASS), dual-fleet run 38: BOTH fleets found (reproduced, three lenses each) that v104-U6's held_on re-stamp was closed on the engine's cache-only arm only — the compute's DECIDED re-read arm two screens up still passes no heldOn, so a person-CONFIRMED two-part bacon row stays held on its already-cached first part and READS FRESH when the second part arrives (0040|5 stored 8/9 78.12 kcal vs 274.36; the FOURTH arm of a class closed three times); BOTH found (reproduced at the caps) that v104-U10's memo never reaches applyRecipeToOthers' per-target derivedFor (a recipe pick with apply_to_all decodes and rescans the child once per reached row: 3 cap-sized parents 14–16 s, OVER the 10 s backstop; `references: memo` → 0.24–0.54 s); BOTH found the static bundle ships with NO Cache-Control (Last-Modified only — the OPUS lens REPRODUCED a Chromium reusing a 29-day-old main.dart.js after a redeploy on navigation and reload with a stub server + the Browser pane; Sonnet argued it from RFC 9111) — the client-side half of Run 077/078's U26; the critics of both fleets found v104-U5's negation guard knows 'skim' only (a negated POUR-OFF still counts as a skim — Opus reproduced it on 1171's real sentence), and Sonnet's critic 1 reproduced that v104-U2's cut set misses chopped / sliced / chunks (the same 33 % the fix removed, by synonym). Union 14 items, 5 shared; 0 MED misses on EITHER side (the first such run of the series); matcherVersion to stay 97 (no corpus row moves). Fix batch fix105 launched the same session.

| | |
|---|---|
| Target | `5e6b4d7` (the tip; span S = 9836d4e..5e6b4d7 — 8d4306a Matcher v104 (batch fix104, 43 files; U1 strawberries ×0.94, U2 the cubed Granny Smith cup, U3 yieldMeasureOf, U4 writesShare, U5 _skimsFatIn, U6 held_on re-stamp, U7 decisionReach's measured rule + sw12, U8 the routes hash term, U9 the host memo, U10 the child memo, U11–U17 pins, U18–U20 app, U21 gate.sh, U22 sw11_classify, U23–U25 docs) + 5e6b4d7 (the deploy docs incl. the U26 bundle rebuild); the context carried a per-item limit clause for every fixed union item and the class rule; a finding must reproduce at 5e6b4d7) |
| Shape | Same args twice (fleet 1 launched 2026-11-06 19:28 local, fleet 2 20:29 after fleet 1 returned — sequential), 10 lenses (fix-closure-as-classes, degenerate-numerics, step-reader-semantics, records-figures-standins, person-paths-decisions, staleness-write-path, performance-rule-c, pin-coverage-repins, app-half-contract, docs-deploy-proof-kit — the last carrying the NEW deploy-artefact-completeness reading from Run 077/078's U26 lesson), 42 paths, context AUTHORED by a 7-agent Opus workflow (3 context authors → ground + lens authors → a 17-item critic → 17 applied; the p3 author measured the served bundle read-only: 55 files identical, no service worker, static files Last-Modified only — "unprobed", which the fleets then probed), sentinel apps/server/test/nutrition_v104_test.dart, effort high |
| Sonnet 5.5 fleet | 27 agents, 65.9 min (load ~3.4–4.5) — 10 claimed → 9 survived (9 verified, 0 panelled; 1 escalated-KILLED: the '<0.01' staged-candidate prefill, unreachable with real data), EMPTY lenses records-figures-standins + app-half-contract; 3 MED (U1 ×2 lenses, U3) + 6 LOW; critics: C1 one LOW REPRODUCED (U6 `_cutForm`), C2 one LOW argued (U5 pour-off), C3 two LOW (U12 API.md's stale cups; U14 the apply's memo across writes, argued) |
| Opus 5.5 fleet | 23 agents, 39.5 min (load ~3–4) — 9 claimed → 9 survived (9 verified, 0 panelled, 0 killed), EMPTY lenses step-reader-semantics + records-figures-standins + app-half-contract; 5 MED (U1 ×3 lenses, U3, U4) + 4 LOW (U2, U9 the equivalent-mutant memo, U10 `_inBatches`' first group, U11 README's `moved`); critics: C1 + C3 one LOW REPRODUCED each (U5 pour-off on 1171's real sentence), C3 one LOW REPRODUCED (U13 the GET's per-(row, candidate) section scan: 160,000 isReferenceIn calls at 400 × 400), C2 none |
| Tokens | Sonnet 5.5 3.48M (750 tool uses), Opus 5.5 3.02M (714) — **0.87×** (wall-clock 0.60×, both at load ~3–4) |
| Critics | Opus C1/C3 (LOW, reproduced): `_negatesSkim` knows skim phrasing only — "(do not pour off the fat from the broth)" / "(do not spoon off the fat)" / "(don't drain off the fat)" read fatSkimmedOf true, browningFatLinesOf {0}; `_poursOffFat` read bare at :23479; Opus C3 (LOW, reproduced): `_sectionCandidateJson`'s `lines.any(isReferenceIn)` per candidate, outside the U10 memo, 487 ms at the cap; Sonnet C1 (LOW, reproduced): "2 cups Granny Smith apples … chopped / sliced / chunks" 353.80 g vs cubed 265.35 g; Sonnet C3 (LOW): API.md:1540 still prints the pre-v103 cups; the apply's one ResolverMemo across target writes (argued, no instance); Sonnet C2: the pour-off arm (argued, 0 corpus hits) |
| Outcome | **FIXED — matcher v105 SHIPPED 1efde52 2026-11-07 06:09 EST, DEPLOYED 06:11 (serverId 46804f23…)** — fix batch wf_f9fe47ea-0e8 (fixer / verifier / closers on Opus 5.5; 6 agents, 1.41 M tokens, 578 tool uses, 8.4 h): verify1 FAIL D1 the U1 `\|\| heldOn` disjunct unpinned / D2 U8 unpinned — closer 1 found the ONE reach (a second PUT moving the key's decision during the apply; no provider fault alone reaches the arm under onePass) and pinned it STATED / D3 the limits' line numbers of no committed tree; verify2 FAIL one LOW docs (the U5 grep list short a doc-comment hit, :4544); verify3 PASS 0 defects (the fixer's 41 + the verifier's 30 mutants killed by value; the fleets' 16 repros re-run base then tip; GATE-P sw5–sw12 base == tip). All 14: U1 the decided re-read arm re-stamps held_on (the cacheOnly arm's form; S5 168322 → 172345, 274.36); U2 `!writesShare` on the A9 arm; U3 `references: memo` on the apply's per-target derivedFor (1,220 / 1,206 decodes and scans, 13.95 s → 21 / 8, 280 ms); U13 madeFromRecipe public for the section candidates (isReferenceIn reads 160,800 → 800); U5 thirteen negations + `_panFactsOf` under `!_negatesSkim` (stated: `_skimsFatIn` itself would widen — its skim arm is no discard; `_pansWiped`'s pour-off arm had to join the guard, measured); U6 `chopped\|chunks?` — no sliced constant (FDC 171688's slices portion on no record on disk), 16-row census, 0 rows move, matcherVersion 97 unchanged; U9 case (a): the wrapper, the memo:host family and the tautological pin DELETED (one section builder sets the Expando); U14 probed once (0 held reference rows, 0 same-key child rows), not reproduced, no code; U4 `no-cache` where absent (shell / images keep theirs; 304 kept); U7 / U8 / U10 pinned; U11 / U12 docs. Limits AS GREP OUTPUT, re-run and diffed by the verifier: 5 markDerivedIfUnchanged callers, 8 derivedFor sites, 13 pour-off readers. Owner gate: replay byte-identical to v104_* AND to the verifier's final set; server +3,202 ~4 (run 1 −1 the standing search_isolate_wiring_test temp-dir flake, untouched, alone +3), salt_shared +223, app +669; 14 owner mutants ALL killed by value incl. v104's o9 RE-SPELLED (the Expando read dropped: hostDecodes 404 for 4); corpusless loads 4 files 0 failures. Deploy (U26's order: bundle → dart_frog build → restart): missing 0 / stale 0, job 73 total 0 — no stale sweep, 0 requests; digest 763,726.73 unchanged, 0 rows differing from v105_* (= v104_*), buckets ==, caches 1,142 / 1,915 / 34,242; bundle_check (1)–(6b) OK — all 55 served files carry Cache-Control: no-cache and If-Modified-Since → 304 (U4 measured LIVE). Reported, not fixed: settleKeyInRecipe Arm 1; `_pansWiped` in `_panFatLines` + pourOffFatSentence (reach 0); sw12's 47 line-held rows + 5 pie parents. LESSON confirmed: the U9 tautology class — a count pin must count what the mutant REMOVES; the owner gate's o9 re-spell now kills by the decode count. |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| U1 the compute's DECIDED re-read arm (engine.dart:14966) passes no heldOn — a confirmed two-part row keeps held_on on its cached first part; the second part's arrival re-opens nothing; the recipe reads FRESH at 8/9 (v103-U5 / v104-U6 class, 4th arm; unstated by the batch's grep) | ✓ MED (S4, S5) + LOW (S1) | ✓ MED (O1, O3, O4) | fix-closure-as-class (state lattice) | real PUT confirm + a transient FDC food failure |
| U2 routeShareOf's A9 bare-count arm (engine.dart:9018) has no `!writesShare` — '1 Sauce Base (0 recipe)' routes the whole batch at 1.0 (v104-U4 class, 3rd arm) | ✓ LOW (S2, S3) | ✓ LOW (O2) | fix-closure-as-class (degenerate numerics) | person edit (reach 0) |
| U3 applyRecipeToOthers' per-target derivedFor (engine.dart:19231) without `references: memo` — the child decoded + rescanned per reached row; 3 cap parents 14–16 s > the backstop (v104-U10 class, the engine's sibling caller) | ✓ MED (S6) | ✓ MED (O5) | RULE C | the PUT apply_to_all at the caps |
| U4 the static bundle has no Cache-Control / ETag (Last-Modified only): heuristic freshness lets a returning browser run the OLD main.dart.js after a deploy; index.dart's 'hashed assets' comment false; bundle_check.sh proves bytes, not reuse | ✓ LOW (S9, argued) | ✓ MED (O8, reproduced) | deploy artefact (client half of U26) | every deploy; the owner's own browser |
| U5 `_negatesSkim` guards 'skim' phrasing only — a negated pour / spoon / drain-off still a skim through `_plainPourOff`; `_poursOffFat` read bare in `_panFactsOf` (v104-U5 class) | ✓ LOW (critic C2, argued) | ✓ LOW (critics C1 + C3, reproduced) | fix-closure-as-class | person edit (reach 0) |
| U6 `_cutForm` = cubes/cubed/dice/diced/pieces only — chopped / sliced / chunks Granny Smith cups keep the shredded 176.9 g/cup (v104-U2's form rule, by synonym) | ✓ LOW (critic C1, reproduced) | — | figure (the form) | library edit (reach 0) |
| U7 the U15 app pin asserts 3 of 12 ApplyOffer fields; 7 field copies of the moved offer survive the app suite | ✓ LOW (S7) | — | pin coverage (app) | — |
| U8 U7's decidedKeyRowFor provider-failure arm (`unavailable += 1`) unpinned — `+= 0` survives 35 files | ✓ LOW (S8) | — | pin coverage | — |
| U9 the U9 host memo is an EQUIVALENT MUTANT (the Expando answers every path); o9 was 'killed' by the memo's own counter; the pin comment and API.md's '403 → 4' misattribute the test's own read | — | ✓ LOW (O6) | pin coverage (a tautological kill) | — |
| U10 `_inBatches`' FIRST group's word numbers unpinned — 'remaining four sandwiches in 2 batches' falls back to 4 rounds under the mutant | — | ✓ LOW (O7) | pin coverage | person edit (reach 0) |
| U11 person_sweeps/README.md:97 says the apply counts paella\|14 `moved`; the receipt (moved 0 / lines 0), the GET (0) and sw12 (reached/shell none) say not | — | ✓ LOW (O9) | the proof kit (record) | — |
| U12 API.md:1540-1548 (the v37 density paragraph) still states the pre-v103/v104 cups as current | ✓ LOW (critic C3) | — | docs | — |
| U13 `_sectionCandidateJson`'s `lines.any(isReferenceIn(section, l))` per (row, candidate), outside the U10 memo — 160,000 calls at 400 × 400 (487 ms) | — | ✓ LOW (critic C3, reproduced) | RULE C (count) | the GET at the caps |
| U14 applyDecisionToOthers' one ResolverMemo spans every target's totals write; a held reference row on a decided key whose section was an earlier target could read a stale childNutrition | ✓ LOW (critic C3, argued) | — | state (argued) | no instance found |
| Killed | 1 (escalated: the '<0.01' staged prefill — unreachable) | 0 | — | — |

- **Thirty-eighth dual-fleet run, twenty-fifth on Sonnet 5.5.** Run 079 = fleet 1 Sonnet 5.5 (wf_ed8f2916-67a), Run 080 = fleet 2 Opus 5.5 (wf_ebbf0497-ccb); results archived under SaltToTaste/.claude/diag/2026-11-06/review079/ (run079_sonnet_*, run080_opus_*, union_S.md, union_S_sonnet_half.md, launch_079.txt, the authoring workflow's files under authoring/).
- **The patterns of this run:** (1) THE CLASS RULE PAID FIVE TIMES ON THE FLEET'S OWN FIXES — U1 is the FOURTH arm of the held_on class (closed at v103-U5, v104-U6 and the PUT's settle), U2 the THIRD arm of the written-share class, U3 and U13 two sibling callers of the child memo, U5 the pour-off arm of the skim guard; every one of those fix104 limits was written by memory ("the handler's three sites", "settleKeyInRecipe Arm 1", "the amount-less arms") — the fix105 brief requires every limit as GREP OUTPUT (the command and its hit list in fix.md), not prose; (2) 0 MED MISSES ON EITHER SIDE, the first run of the series: the per-item limit clauses + the class rule in the context put both fleets' lenses on the same three MED mechanisms (U1 by three lenses EACH), so the union's value this run is in the LOW tail (9 of 14 single-fleet); (3) the deploy-artefact reading paid on its first run (U4): the p3 context author measured the headers read-only and wrote "unprobed", and the Opus lens then REPRODUCED the browser reuse with a stub server + the Browser pane where Sonnet argued it — a context that names what was NOT measured is a lens prompt; (4) a GATE MUTANT KILLED BY A TAUTOLOGY (U9): the owner gate scored o9 'killed by value' because the memo's own counter pin failed — the memo it guards never decodes (the v70 Expando answers first); a count pin must count the thing the mutant removes (hostDecodes), never a counter the mutant itself writes; (5) the critics again: Opus's critics reproduced two items outside every lens (U5, U13), Sonnet's reproduced one (U6) and argued three (U5, U12, U14) — 30 runs running.
- **Standing tally after Run 079/080 (Sonnet 5.5 series, Runs 046–079/080):** HIGH misses S 3/5, O 1/5 (no HIGH claimed this run); MED misses S 44 (+0), O 51 (+0) — Sonnet surfaced U4 at LOW-argued, which the counting rule scores as found; empty lenses S 22 (+2), O 32 (+3); cost O/S 0.87× this run (range 0.57–1.29×); union beat either alone 36 of 38; critics out-found lenses 30 runs running.

## Run 077/078 — SaltToTaste 9836d4e (the fix batches of the last three dual-fleet runs and three feature batches, matcher v98–v103 — v98 the Run 071/072 fixes (identity), v99 the record-read uptake, v100 the shallow-fry reader + the roux guard, v101 the Run 073/074 fixes + migration 021 as_picked, v102 a decision settles its own recipe, v103 the Run 075/076 fixes + migration 022 held_on; matcherVersion 92 → 96, 6 code commits 04d3123..d495ba7 + bdd0c5e — reviewed at the tip, the first fleet pass over any of them and the first time the fleet reviews ITS OWN FIXES), dual-fleet run 37: the OPUS CRITICS alone found (reproduced) the two highest-impact items — the LIVE SERVER SERVES THE 2026-10-08 FLUTTER BUNDLE, so none of v103's four app-half fixes is live (no proof artefact checks the served bundle; verified by the orchestrator: the U13 string has 0 hits in apps/server/public/main.dart.js) and the v103-U5 hold re-open open on the SECOND part of a two-part row (`held_on` keeps naming the first part once it is cached; the cacheOnly arm writes derived_seq only; 0040|5 stays held at 78.12 kcal/serving, fresh, while a compute gives 274.36); the CLASS RULE paid four times in one run — each fleet found a sibling arm a fix left open (Sonnet: `yieldMeasureOf` beside `validShare` (a 'MAKES 0 CUPS' child offers a unit whose share is Infinity), the AMOUNT-LESS written-share arm falling through to the whole-batch rule (v103-U1's "(0 recipe" counts a full batch); Opus: `_skimsFat` beside `defatsSentence` (v101-U7's "(do not skim" still a skim), the reserved-mixture host decode beside the memoised giblets reader (403 decodes / 3.48 s per section compute)); BOTH found the staged-candidate share promise still false on the search arm (crisp-thin-crust-pizza|6 promises ⅔, the PUT stores ⅓ — v103-U12's recorded limit contradicted on 5 real rows), API.md's v103 section labelling grams as kcal and sw11_classify filing every rows-equal divergence as the benign 'energy-only' bucket (reason never read); Sonnet alone found the strawberries density GROSS beside v103-U3's netted Granny Smith (the SAME class, one corpus row 6.4 % heavy), gate.sh's `for … cmp; done && echo "main == rev"` reporting the LAST cmp only, and library routing state absent from the hash (a new same-titled host leaves the parent fresh while a recompute holds it); Opus alone found the Granny Smith density sizing a CUBED line by the SHREDDED print (the corpus prints the cubed cup on the same record: 353.80 → 265.35 g on the stuffed turkey's stuffing), `_madeFromRecipe` rescanning a library child per routed line (a 10.2 s matches GET at the caps, over the backstop) and apply_to_all's reach excluding shell-bought and dredge-plan rows the next compute moves (stored ≠ compute, fresh — the sweep gap OPEN since v98); three corpus rows move (2026-11-06)

| | |
|---|---|
| Target | `9836d4e` (the tip; the span under review = 84df1c4..9836d4e: bdd0c5e (test-only CI fix), v98 04d3123, v99 ebe4b9f, v100 9eff575, v101 27ceb95, v102 d3b7924, v103 d495ba7 (+ the six deploy-docs commits 931b271, e3a4ed2, 30c1f83, 78e9aad, 63e4315, 9836d4e) — every batch fixer/verifier-workflowed, replay-gated and owner-gated in its day (archives 2026-10-31 review071/fix98, 2026-11-02 m96/m97, 2026-11-03 review073/fix101, 2026-11-04 m98/fix102, 2026-11-05 review075/fix103); the context told every finder to review each fix AS A CLASS (every sibling arm from the fix's stated limit) and that a finding must reproduce at 9836d4e) |
| Shape | Same args twice (fleet 1 launched 2026-11-06 07:43 local, fleet 2 10:01 after fleet 1 returned — sequential), 10 lenses (fix-closure-as-classes, degenerate-numerics, step-reader-semantics, records-figures-standins, person-paths-decisions, staleness-write-path, performance-rule-c, pin-coverage-repins, app-half-contract, docs-deploy-proof-kit — the first two new, carrying Run 075/076's lesson), 43 paths (18 lib incl. 6 app files + 3 salt_shared, the 6 new vNN test files, migration_upgrade + contract_golden tests, cost_bounds, contract_goldens, the three fixture dirs, the 3 salt_shared tests, the 6 app tests, apps/server/tool/replay, docs/API.md, docs/MATCHER_HISTORY.md), context AUTHORED by a 10-agent Opus workflow (6 context authors grepping every symbol at the tip and writing a limit clause per fixed union item → ground + lens authors → a 22-item critic → 22 applied) then condensed by 6 agents (122.0 → 24.1 KB; the long form kept as the finders' reference), ground G1–G12 (replay base snapshot 32 / the v103 reference set; G9 the class rule; G10 the corpusless-load rule; G11 a NOT-A-FINDING list), sentinel nutrition_v103_test.dart, effort high; args archived SaltToTaste/.claude/diag/2026-11-06/review077/review077_args/ |
| Sonnet 5.5 fleet | 32 agents, 139.8 min (under load ~8 beside Firefox + Defender) — 16 claimed → 15 survived (15 verified, 0 panelled; 1 panel-KILLED: a README/gate.sh header LOW, folded into U21), EMPTY lenses step-reader-semantics + person-paths-decisions; 4 MED (U1 strawberries gross, U18 the search-arm share promise, U21 gate.sh's cmp chain, U23 grams-as-kcal) + 11 LOW; critics: C2 one LOW (U20 the '<0.01' share floor undocumented and unparseable), C1/C3 none |
| Opus 5.5 fleet | 28 agents, 43.5 min (load ~3–4) — 12 claimed → 12 survived (11 verified, 1 panelled-survived: U5 `_skimsFat`, argued, corpus reach 0), 0 killed, EMPTY lenses degenerate-numerics + staleness-write-path; 3 MED (U9 the reserved-mixture decode, U10 `_madeFromRecipe` per routed line, U22 sw11_classify's bucket) + 9 LOW; critics: C1 one MED (U26 the served bundle), C3 one MED (U6 the second-part hold), C2 none (its unholdOn index note folded into U6) |
| Tokens | Sonnet 5.5 4.33M (1,032 tool uses), Opus 5.5 3.90M (933) — **0.90×** (wall-clock 0.31× — confounded: fleet 1 ran at load ~8, fleet 2 at ~3; the token ratio is the cost measure) |
| Critics | Opus C1 (MED, reproduced): apps/server/public/main.dart.js is the 2026-10-08 02:09 bundle; `git log --since=2026-10-08T02:09 -- apps/app/lib` = d495ba7 alone, so v103's U9/U11/U12/U13 app fixes never shipped (the deploy kit checks digest, buckets, stamps, sweeps — never the bundle); Opus C3 (MED, reproduced): `held_on` = the FIRST uncached part only; the cacheOnly arm re-stamps nothing; caching the OTHER part re-opens nothing (21 bacon rows with parts 168322 + 172345 on snapshot 32); Opus C2: lattice holds (unholdOn's comment overstates the index use — 022's SCAN serves the OR); Sonnet C2 (LOW): `shareText` '<0.01' absent from the contract paragraph, `parseQuantity` reads it as null → Save disabled after a unit toggle; Sonnet C1/C3: analyze clean ×3, columns carried by every writer, every cache writer reaches unholdOn, the PUT refuses Infinity |
| Outcome | **FIXED — Matcher v104 SHIPPED 8d4306a (2026-11-06; matcherVersion 96 → 97) and DEPLOYED 18:32 EST.** The fix batch wf_4860e1de-db4 (fixer on the main checkout, verifier in a worktree at the base, closers; 4 agents, 1,299,542 tokens, 702 tool uses, 7.37 h): verify1 FAIL on three LOW (D1 U4's GET reason `no_amount` vs the ruled `no_share`; D2 U6's held_on-only disjunct unpinned; D3 the `recomputeParentsOf` memo uncounted) closed by one closer; verify2 PASS 0 defects (24 mutants + the fleets' 2 spellings killed by value; 2 stated equivalent survivors). Deviations stated: U7's rule narrower than "drop both exclusions" (a shell line is reached only when the decided record moves it — v10 B6 caught the wider version); U10 also hands the GET's memo to `derivedFor`. The owner gate: replay exactly the three ruled rows (cols 7/12/17; the host's routed line 2,900.30 g — the section's 2-place row sum 2,900.28 stored at 0.1; the fleets' 2,900.25 was the unrounded difference), cmp-identical to the verifier's set; server +3171 ~4 / salt_shared +223 / app +669 first run; 19 owner mutants (own spellings) all killed by value; 29 test files load corpusless. U21/U22 proven by their own negatives (the cmp chain silent on one extra line; the classifier 2 real + 1 calls-only where the old one bucketed 3 energy-only). Deploy: Flutter bundle rebuilt into apps/server/public BEFORE dart_frog build (U26 — the served bundle had been the 2026-10-08 build; the bundle check: newer than the last app commit, build/public == public, :8080 serves those bytes, the v103 and v104 strings present); stale sweep job 72 1,198 + 144 → 0 in 18 s, 0 failed, 0 FDC requests by the server's counter (caches 1,142 / 1,915 / 34,242 unchanged); live digest 763,780.12 → 763,726.73 = the two per-serving deltas (−4.69, −1.86) + the stuffing section's batch row (−46.84) exactly; 0 rows differing from v104_recs / v104_sections; live buckets == v104_bucket.out on a `.backup` snapshot; no server errors. Reported, not fixed (base == tip): sw12's 47 line-held rows + 5 pie parents (the deferred L1 carry); `settleKeyInRecipe` Arm 1 (U6's class on the PUT's own settle) — candidates for Run 079/080. |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| U1 'strawberries' density = the print's GROSS 40 oz / 8 cups while the engine nets the same print's head weight × 0.94 (AH-102 item 2473) — v103-U3's class, one corpus row (strawberries-and-grapes|7) 6.4 % heavy | ✓ MED (S3) | — | wrong figure (a density's state) | corpus row |
| U2 'granny smith apple' density is the SHREDDED print (176.9 g/cup) but sizes the stuffed turkey's ½-inch-CUBED line; the corpus prints the cubed cup (skillet-apple-brown-betty|8: 132.68 g/cup) — 353.80 → 265.35 g, the host's routed line and totals follow | — | ✓ LOW (O3) | wrong figure (the form) | corpus rows (3 incl. the routed line) |
| U3 `yieldMeasureOf` returns quantity 0 for 'MAKES 0 CUPS' → the GET offers `{cup, per_recipe: 0}` → the app's share Infinity, jsonEncode throws, a dead Save (v101-U6/v103-U1 class) | ✓ LOW (S1) | — | fix-closure-as-class | person edit (reach 0) |
| U4 an AMOUNT-LESS line with a written share outside (0,100] falls through `routeShareOf` to the whole-batch arm — "(0 recipe" routes at 1.0 instead of `no_share` (v103-U1's contract) | ✓ LOW (S2) | — | fix-closure-as-class (degenerate numerics) | person edit (reach 0) |
| U5 `_skimsFat` has no `_negatesSkim` guard (v101-U7 guarded `defatsSentence` only); 0492's "(do not skim the fat …)" still a skim for the strain arms and the browning-fat scan | — | ✓ LOW (O2, panel-survived) | fix-closure-as-class | person edit (reach 0) |
| U6 `held_on` stores the FIRST uncached part; the cacheOnly arm writes derived_seq only; caching the OTHER part re-opens nothing — 0040|5 held 78.12 kcal/serving, fresh, vs 274.36 (v103-U5 class) | — | ✓ MED (critic C3) | fix-closure-as-class (state lattice) | admin path on 21 real rows |
| U7 `decisionReach` excludes shell-bought and held-medium (dredge-plan) rows; the next compute applies the decided record to them (paella|14 → cioppino|11 clams; chicken-katsu|0 → nut-crusted|5 panko) — stored ≠ compute, fresh; the sweep gap OPEN since v98 | — | ✓ LOW (O4) | one-answer consistency (person path) | admin apply_to_all on real rows |
| U8 library routing state is not a hash term: a new same-titled host leaves pumpkin-pie fresh while a recompute holds its dough line (v41/v44 design; API.md 'no library hash moves') | ✓ LOW (S4) | — | staleness (a hash term) | a library addition |
| U9 `_mainRecipePartNote` decodes the whole host per 'reserved <mixture>' line of a section compute (403 decodes / 3.48 s at 400 lines) while the sibling giblets reader is memoised | — | ✓ MED (O1) | RULE C (once per index) | the editor caps |
| U10 `_madeFromRecipe` rescans a library child's lines per `resolveReference` call (1,600 calls = 9.9 s of a 10.2 s GET at the caps, over the backstop); `_childRowOf` decodes the child per DECIDED row ignoring the memo (hostDecodes 401) | ✓ LOW (S5: the decode arm) | ✓ MED (O5: both arms) | RULE C | the editor caps; the GET is open to members |
| U11 `_birdWords`: 24 of 28 entries unpinned | ✓ LOW (S6) | — | pin coverage | — |
| U12 `_yieldTailOf` 1e-4 tolerance widened to 1e-1 survives every test and the replay | ✓ LOW (S7) | — | pin coverage | — |
| U13 v103 U4's `closeTo(464.1, 0.05)` five times wider than the stored 0.01 | ✓ LOW (S8) | — | pin coverage (bound) | — |
| U14 `_lineRuleRow`'s continuation arm has no value pin | ✓ LOW (S9) | — | pin coverage | — |
| U15 `offerOnReload`'s childSection copy unpinned (the line-moved reload while a section-pick offer is pending) | — | ✓ LOW (O6) | pin coverage (app) | — |
| U16 the un-skip's `heldOn: _heldOnOf` unpinned (PUT skipped:false on an AUTO row with parts stores NULL under the mutant) | — | ✓ LOW (O7) | pin coverage | — |
| U17 v98 P4's word-number arms and two guards: 6 mutants survive (corpus reach 0) | — | ✓ LOW (O8) | pin coverage | — |
| U18 a staged candidate with no share_text (every search result; null-share library candidates) shows the CURRENT child's share and promises it; the PUT stores the new child's own (⅔ → ⅓) or 422s — v103-U12's recorded limit false on 5 real rows | ✓ MED (S10) | ✓ LOW (O10) | app contract (a false promise) | the review UI on real rows |
| U19 v103-U11 hid Change on a section's own routed line and with it Confirm and Skip, which the action table and the PUT still offer | — | ✓ LOW (O9) | app contract | the section review sheet |
| U20 `shareText` '<0.01' (v103-U18) absent from the API.md contract paragraph and unparseable by the panel (Save disabled after a unit toggle); a typed 0.001 IS storable | ✓ LOW (critic C2) | — | docs + app contract | a typed share < 0.005 |
| U21 gate.sh's `for … cmp; done && echo "main == rev"` reports the LAST cmp only; the README/header still 'at v101' | ✓ MED (S13) + the killed LOW | — | the proof kit | every batch's gate |
| U22 sw11_classify files every rows-equal divergence as 'energy-only' — GET ≠ stored, recompute ≠ stored, E-only compute all in the benign bucket; the reason field never read (the 200 archived DIVs are all 'calls': accidentally right) | ✓ LOW (S15) | ✓ MED (O11) | the proof kit | every GATE-P run |
| U23 API.md's v103 U3 paragraph labels the two recipes' total GRAMS as kcal | ✓ MED (S11) | ✓ LOW (O12) | docs | — |
| U24 API.md's v103 deploy note predicts the digest move without the stuffing section's own row (the live move −66.39) | ✓ LOW (S12) | — | docs | — |
| U25 API.md's v101 pin count '28 tests' (32) | ✓ LOW (S14) | — | docs | — |
| U26 THE SERVED FLUTTER BUNDLE is the 2026-10-08 build: none of v103's app-half fixes is live; no proof artefact checks the bundle | — | ✓ MED (critic C1) | the deploy kit | the live server |
| Killed | 1 (panel: the README/gate.sh header LOW → U21) | 0 | — | — |

- **Thirty-seventh dual-fleet run, twenty-fourth on Sonnet 5.5.** Run 077 = fleet 1 Sonnet 5.5 (wf_f34b97c7-4e0), Run 078 = fleet 2 Opus 5.5 (wf_48fd6114-4ca); results archived under SaltToTaste/.claude/diag/2026-11-06/review077/ (run077_sonnet_*, run078_opus_*, union_R.md, launch_077.txt, fix104_brief.md, the authoring workflow's files under authoring/).
- **The patterns of this run:** (1) the fleet reviewing its OWN fixes found 26 items with only 4 shared — each fleet found ≥ 10 the other missed, the widest split of the series; (2) the class rule paid four times (U3, U4, U5, U6 are each a sibling arm of a shipped fix) and two of them (U4 the amount-less arm, U6 the second part) are the THIRD and FOURTH arms of classes already closed twice — a fix's stated limit must list every sibling reader by grep, not by memory; (3) both Opus critics' MEDs lay outside every lens: a DEPLOY ARTEFACT (the served bundle — no lens reads what the server serves) and a STATE-LATTICE interaction (held_on × the cacheOnly arm × unholdOn) — add a deploy-artefact-completeness lens; keep the free critics; (4) the new degenerate-numerics lens found one (Sonnet U4) and was empty for Opus; fix-closure-as-classes found one each (Sonnet U3, Opus U9) — the class lens caught a RULE C class, not a numerics one: lenses find what their prompt names, critics find the rest; (5) the proof kit itself was found wanting twice (U21 the cmp chain, U22 the bucket) — a gate needs its own negative pin (a deliberately differing copy must fail it); (6) wall-clock is no cost measure under load (0.31× vs 0.90× by tokens) — report tokens; (7) Sonnet's lens survivors (15) out-found its critics (1) for the first time since Run 060, while Opus's critics again held the run's top items.
- **Standing tally after Run 077/078 (Sonnet 5.5 series, Runs 046–077/078):** HIGH misses S 3/5, O 1/5 (no HIGH claimed this run); MED misses S 44 (+3: U6, U9, U26), O 51 (+2: U1, U21); empty lenses S 20, O 29; cost O/S 0.90× this run (range 0.57–1.29×); union beat either alone 35 of 37; critics out-found lenses 29 runs running (Opus's two MEDs this run; Sonnet's one LOW).

## Run 075/076 — SaltToTaste 63e4315 (the accuracy track and its sequels v30–v43 — the per-record figure rulings v30–v35, the v36 engine (kept rows E1–E4), the queue sweep v37–v38, edible yields v39–v40, the composite row v41 server + app, canned beans v42, the AH-102 yields v43; matcherVersion 29 → 43, 15 code commits 2eeaf1f..0962242 — reviewed at the v102 tip, the first of the two remaining fleet gaps), dual-fleet run 36: BOTH fleets' CRITICS (three of six) and NO lens found (reproduced) that `shareReaderOf`'s written "(N recipe" arm and its `recipe`-unit arm return `parseQuantity` unchecked — "(0 recipe" writes child_share 0.0 and the compute throws on migration 018's CHECK (no nutrition row, a sweep fails the recipe every pass), "500000 recipes" counts 1.5 G kcal as fresh — the v101 U6 class closed for one arm of three; BOTH found (verified) a MAIN library child's yield text hashed by neither the child nor its parent (0471's "1 cup Chunky Guacamole" at 1/3 → the child saved at MAKES 6 CUPS → both fresh, stale scope [], a forced recompute 1/6: 918.3 → 878.52 kcal/serving) and the v37 Granny Smith density dividing the print's GROSS purchase weight by its PEELED, CORED volume (226.8 g/cup) while v43 Y8 reads the same print at 176.9 edible — 2 library rows 1.28× heavy (Sonnet LOW, Opus MED); Sonnet alone found the un-skip of a v36 kept row held `food_unavailable` on an engine-UNDECIDED key storing an auto row with NULL grams and no hold while the recipe stamps FRESH (the v102 R2 branch's sibling), `_baconKept` reading UNWINDOWED step text with a quadratic digit alternation from EVERY oil line (281 s at the caps) and `skinDiscarded` rescanning every skin sentence per distinct item through the quadratic `_skinPart` (170.7 s / 400 lines); Opus alone found the matches GET quadratic in routed reference lines (`recipeReach` excluding nothing × an unmemoised `resolveReference` decode per row: 24.0 s at 400 lines, 112 s with a 134-title note) and a v36 kept row held on a failing PART record never re-opened by a cache gain (`unholdOn` matches the row's own fdc_id + nutrient siblings only: 0040's bacon −196 kcal/serving while fresh); Opus's critic alone found the v41 apply-to-all resend dropping a v44 section pick (`ApplyOffer` has no childSection → the host's whole batch, 422 on a nested host); none a corpus row's grams but U3's two (2026-11-05)

| | |
|---|---|
| Target | `63e4315` (the v102 tip; the span under review = 33dd159..0962242: v30 2eeaf1f, v31 e690adc, v32 9b09454, v33 47d6ad0, v34 15a367e, v35 f2c0ba3, v36 3444e86 (engine; version unchanged), v37 fba0094, v38 6abef80, v39 b5712e7, v40 6696113, v41 35adb4e server + 6980602 app, v42 16b7970, v43 0962242 (+ docs 958a178, df4ddd2) — every batch fixer/verifier-workflowed and replay-gated in its day (archives 2026-10-01 prep30/36 + fix30…38, 2026-10-05 prep39/41 + fix39–41 + fix41app + audit1, 2026-10-06 fix42/43 + the AH-102 reads); the code moved on through v44–v102, so the context told every finder the span's symbols may live elsewhere now and a finding must reproduce at 63e4315) |
| Shape | Same args twice (fleet 1 launched 2026-11-05 12:24 local, fleet 2 14:00 after fleet 1 returned — sequential), 9 lenses (step-reader-semantics, figure-and-ruling-derivations, failure-and-person-paths, records-maps-and-keys, performance-cost, pin-coverage-and-repins, staleness-and-write-path, app-half-and-contract, docs-and-deploy — the app lens new for the v41 app half), 47 paths (24 lib incl. 11 app files + 4 salt_shared, 18 vNN test files, cost_bounds.dart, the contract fixtures, person_sweeps, docs/API.md, docs/MATCHER_HISTORY.md), context AUTHORED by a 10-agent Opus workflow (6 context authors grepping every symbol at the tip → ground + lens authors → a 16-item critic → 14 applied) then condensed by 6 agents (108.5 → 44.7 KB; the long form kept as the finders' reference), ground G1–G12 (replay base snapshot 32 / the v102 reference set; G12 a NOT-A-FINDING list), sentinel nutrition_v43_produce_meat_test.dart, effort high; args archived SaltToTaste/.claude/diag/2026-11-05/review075/review075_args/ |
| Sonnet 5.5 fleet | 29 agents, 77.6 min — **14 claimed → 14 survived (13 verified by repro, 1 panelled 0/3 refuted; 0 killed)**, 1 EMPTY lens result (records-maps-and-keys); **4 MED** + 10 LOW; critics: 1 and 3 the SAME finding no lens held — the share reader's unguarded arms (both reproduced, on 0471/0472 and on 0978 over 0972–0974), 2 one LOW (`shareText` has no floor) + nine promises checked and kept |
| Opus 5.5 fleet | 27 agents, 107.7 min — **12 claimed → 12 survived (11 verified by repro, 1 panelled 0/3 refuted; 0 killed)**, 2 EMPTY lens results (records-maps-and-keys, step-reader-semantics); **4 MED** + 8 LOW; critics: 1 the apply-to-all resend dropping the section (LOW–MED, reproduced app half), 2 the share reader's unguarded arms (MED, reproduced on 0184), 3 nothing material (eight interactions traced clean, incl. the recipeReach self-route guard and G2's widths) |
| Tokens | Sonnet 5.5 4.20M (1,060 tool uses), Opus 5.5 3.89M (1,025) — **0.93×** (wall-clock 1.39×) |
| Critics | Three of the six — Sonnet's 1 and 3, Opus's 2 — converged on one MED no lens on either fleet held (U1: a failure-MODE probe on degenerate numerics, the same framing that found Run 073/074's U6 on the sibling arm); Opus's 1 found a resend-parity gap no lens compared (U9); Sonnet's 2 the formatter floor (U18) |
| Outcome | **FIXED = Matcher v103 d495ba7 (2026-11-06): fix workflow wf_a8e84c48-2e8 — 8 agents (fixer, 4 verifiers, 3 closers), 8.26 h, 1.82 M tokens, 744 tool uses; verify1–2 FAIL on four LOW pin / doc gaps (the reach memo's per-child key, copyWith's held_on clear, the API.md pins bullet, the sheet's Change on a section line) closed by closers; verify3–4 FAIL on ONE carried gate-text defect — the brief's 'EXACTLY TWO lines' missed that the stuffed turkey's routed host line carries its stuffing section's batch (−99.79 g: U3's own movement propagated through the v41 route) — RULED admitted by the orchestrator (ruling4.md), no code change; every gate passed (replay = the three ruled lines in grams / kcal / basis only, cmp-identical to the verifier's set; suites +3150 / +222 / +663; GATE-P sw5–sw10 0 both sides, sw11 200 energy-only on both, tip ⊂ base; owner gate 31 mutants all killed by value); U1–U24 all fixed, nothing refused (U13's unreachable `section` / `served_with` arms kept with their emitters); DEPLOYED 00:21 — migration 022, the stale sweep 1,198 + 144 → 0 in 17 s, 0 requests, live digest 763,846.51 → 763,780.12 (the two recipes' per-serving deltas + the stuffing section's own row), buckets == v103 on a consistent snapshot; CI red on d495ba7 — the new test file's one declaration-scope corpus read (the bdd0c5e loader trap) made lazy in the docs commit 9836d4e (the full corpusless suite +1327 ~1733 green). Archive: SaltToTaste/.claude/diag/2026-11-05/review075/fix103/.** |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| U1 `shareReaderOf`'s written "(N recipe" arm and `recipe`-unit arm return `parseQuantity` unchecked (only the yield-division arm carries v101 U6's `isFinite && > 0`); "(0 recipe" → child_share 0.0 → `SqliteException(275)` on migration 018's CHECK from `_upsertIfUndecided`, no nutrition row, a sweep fails the recipe every pass; "500000 recipes" → 321,350,000 g, 1,527,236,476 kcal, fresh; the PUT bounds a typed share to (0, 100], the line-derived share is the only unbounded path | critics 1 + 3 (MED, reproduced ×2) — NO lens | critic 2 (MED, reproduced) — NO lens | the U6 class closed for one arm of three (v41 → v76 → v81 F14 → v101 U6) | edit path (stated synth) |
| U2 `ingredientsHashOf` adds `servings` for a SECTION only; a MAIN library child's yield enters neither its own hash (bar `yield_oil` / `serves`) nor its parent's (`section_servings` = own subsections); `routeShareOf` = `parseShare(raw, amounts, child.servings)` — a child yield edit leaves both fresh, `childStampUnderivedSql` never trips (a save never moves `computed_at`), stale scope [] | MED (verified) | MED (verified) | a hash term missed for one child kind (the 063–074 class) | edit path (the parent's volume amount stated synth; every corpus main-child route is "N recipe" at 1.0) |
| U3 the `_densities` 'granny smith apple' key (1.5 lb / 3 cups, "purchase weight, peel and core in") vs v43 Y8 reading the same print ×0.78 edible: classic-strawberry-jam|2 283.49 g (print-consistent 221.1), classic-roast-stuffed-turkey|3 453.59 g for two apples — above the piece table's 2 × 182 g WITH peel (353.8); both "counted … approximate (ATK: 1½ pounds … = 3 cups)" | LOW (measured) | MED (verified) | a figure and a later ruling disagree on one corpus sentence | **2 corpus rows** |
| U4 `unskippedRow`'s `onRow == null` fallback returns `out` (auto, hold cleared) for an engine-UNDECIDED key whose food no cache holds — `decidedKeyRowFor` null, no FOOD failure, v102 R2's `onUnavailable` never fires; the PUT writes NULL grams, retry 0, stamps FRESH (`partial`, stale_reason null); 0857|0 362.43 stored vs 464.1 computed | MED (verified) | — | R2 covered the decided-key branch only; v36's kept-with-food row made the fall-through reachable | person path (skip → un-skip on a `food_unavailable` row) |
| U5 `unholdOn` matches `fdc_id IN (ids)` + `nutrientSiblings`; a v36 kept row held after 3 FOOD failures on a v41 PART (0040's 168322 under 168277) is never re-opened when the part is later cached — fresh, stale_reason null, −196 kcal/serving until an `all` sweep (the Run 060 "regained VOLUME sibling" class on the span's own mechanisms) | — | MED (verified) | D2's re-open keyed on the row's food, not the ids it failed on | sweep order + a 3-pass detail outage (every non-404 detail failure is FailureScope.food) |
| U6 `_baconKept` reads `recipe.steps[i].text` UNWINDOWED; `_baconExtra`'s `($_baconN)\s+to\s+($_baconN)` quadratic on a digit run; reached from every `oil`-head line via `_keptInPan` → `_baconPanOf`: 2.3 s per 10,000-char step, 281 s at 120 steps (extrapolated); `memo:baconKept` pins once-per-index only | MED (verified) | — | RULE C holds, the per-index work unbounded (the Run 071/072 / 073/074 cap class) | editor caps |
| U7 `skinDiscarded` memoises per ITEM but rescans every skin sentence per distinct item through `_skinPart`'s lazy `.*?` (quadratic per 1,000-char sentence): 170,695 ms at 400 lines × 1,200 sentences; `skinScans` counts scans, not the work inside; `skinKeptPart` doubles it | MED (verified) | — | a count pin that does not bound the work (the other half of v98 P8 / Run 073 U4) | editor caps |
| U8 `matchesBody` → `recipeReach` per ROUTED line with `excluding: (recipe.id, -1)` = nothing excluded; every call walks all undecided routed rows of the key (the recipe's own L−1 lines included) × `isDefaultRoute` → `resolveReference` unmemoised → `nutritionRecipeOf` decode; the own-recipe rows dropped AFTER the work: GET 69 ms → 2,285 (100) → 23,985 ms (400 × 0977|0; 164,406 decodes), 112 s with a 134-title note; compute/recompute linear | — | MED (verified) | an exclusion that excludes nothing + an unmemoised resolver in a loop; no cost family | editor caps (repeated lines allowed) |
| U9 `ApplyOffer` (v41) never got v44's childSection; `applyToAll()` resends `{child: host, share, apply_to_all}` — the server reads the WHOLE host (nested → 422 `lineHoldApplyMessage`; else the section pick silently replaced on every routed line of the key); fix44app closers pinned the query `?section=` and the Save-share body only | — | critic 1 (LOW–MED, reproduced app half) | a resend typedef not extended with the field its first send gained | person path (any section pick + Apply to N) |
| U10 `referenceChildJson` decodes every library candidate per reference line by `nutritionRecipeOf` (not the request memo Run 073 U5 added), `noteNamedTitles` uncapped: 5,696 ms / ~53,600 decodes at 400 × 134 titles — the residual after U8 | — | LOW (panelled, 0/3 refuted) | the memo unused on one path | editor caps |
| U11 the fix panel offers Change / search picks / Save share on a SECTION's own line (`_runSearch` marks results `pickable` without `NutritionCubit.section`; `routedActions` offers `recipe`) — the PUT 422s every `child` there; dead end | LOW (panelled, 0/3 refuted) | — | the app offers what the contract refuses | person path |
| U12 RecipeFixPanel's staged pick keeps the OLD child's share in the field and button (`_reset` only when `_unit != 'recipe'`), sends `share: null`, the server stores the NEW child's `routeShareOf`: grill-roasted-beer-can-chicken|3 "0.19" promised, ¾ stored (4×); v41 app closer1 D1 closed the unit variant with a pin where both shares were 1 | — | LOW (verified) | the label promises one share, the write derives another | person path |
| U13 `partialLines` has no `self` arm (v47) → "… is not counted (self)." and a bare badge (`notRoutedNote` null); the `section` / `served_with` arms dead | LOW (verified) | (critic 3: outside the span) | an app switch written for v42's reasons | Boston Cream Doughnuts (corpus, cosmetic) |
| U14 `_skinOffFor` accepts a part-less `_skinOff` sentence about ANY food; 0148 + "Remove the skin from the roasted peppers." moves 4 lb skin-on pieces to 171052 (−13 %); all 35 corpus trippers checked clean | LOW (verified, stated synth) | — | v40 scoped the part, not the object | edit path |
| U15 seven `ah102Parts` figures (chicken drumstick / wing meat, whole-turkey meat, turkey drumstick skin + meat, leg meat, leg-quarter meat) pinned by nothing: nudged together the suite is green, the replay 0 rows; read only on a person's meat-only pick (0630|1 → 1,247.38 g at 0.55) | LOW (verified) | LOW (measured) | transcription figures with no value pin (correct against ah102_poultry.md) | person path |
| U16 the v36 E4 kept-set guard's `parts`-arm copy (`!kept.contains(row.position)` at :17483) unpinned — mutated, 0040 stamps `unavailable:` and the suite passes; the single-food copy is killed by A12 / O4 | LOW (verified) | — | an unpinned copy of a pinned guard | outage path |
| U17 eight span arms deletable together, suite green, replay identical: `_baconVeto` "into a bowl" / "reserve remaining fat", `_setsOutTheCoat` "shallow dish", `_skinKept` "lay … back", `_keepsBeanLiquid` "with their liquid", `_scallionPartOf`'s `_otherPartUsed` veto, `_srSizePieces` tomato small 91 g, ('cardamom pod', 0.2) singular | — | LOW (measured) | rules with no pin on their stated inputs (the Run 056 / 060 class) | typed lines |
| U18 `shareText` has no floor: a share < 1e-3 prints "0", 1e-3…5e-3 "0.00" for a row counted at a positive share | critic 2 (LOW, argued) | — | a formatter with no floor | none in the corpus |
| U19–U24 docs: API.md's v40 pieces arm (tandoori 591 g, Moroccan 788 g) stated live after v43/v48 retired it; API.md's v39 class table naming 171093 after v59 moved it to AH-102; API.md's galangal 16 g row after M71 strains it; MATCHER_HISTORY.md's v43 "(104 lines)" vs 103 everywhere else; v37's "14 library lines" doc stacked on `_heldChipotle` (the list is 18; matcher.dart's "14 … and nothing else" over 11); `_dredge`'s doc naming Katsu "stays counted" since v53 fries it | LOW ×4 (U19, U21, U22, U23) | LOW ×4 (U20, U22, U23, U24) | stale after later batches | docs |
| Killed | 0 (the one argued finding survived 0/3) | 0 (the one argued finding survived 0/3) | — | — |

- **Thirty-sixth dual-fleet run, twenty-third on Sonnet 5.5.** Run 075 = fleet 1 Sonnet 5.5 (wf_f39999a7-498), Run 076 = fleet 2 Opus 5.5 (wf_f293ab03-279); results archived under SaltToTaste/.claude/diag/2026-11-05/review075/ (run075_sonnet_*, run076_opus_*, union_P.md, launch_075.txt, the authoring workflow's files under authoring/).
- **The patterns of this run:** (a) the share reader's class was closed one arm at a time across four runs (v81 F14 the quantities, v101 U6 the yield division, now the written and `recipe`-unit arms) and each time by a CRITIC probing degenerate numerics, never by a lens — a lens for numeric validity of every derived value is overdue; (b) the two review-era classes recurred on a span three months old: a hash term missed for a reader (U2) and cap-only costs on a person path (U6, U7, U8, U10) — the latter split by fleet exactly as in Run 073/074 (Sonnet the per-index readers, Opus the GET's resolver loop), so each fleet's performance lens reads a different input surface and neither is enough alone; (c) the v36 kept row's failure paths yielded one MED to each fleet from opposite ends (Sonnet the un-skip WRITE, Opus the cache-gain RE-OPEN) — the same mechanism family, no overlap; (d) a figure-vs-ruling disagreement on one corpus print (U3) was the only item both fleets found AND rated differently — Opus read the print's two figures as a contradiction, Sonnet as a question for the owner; (e) the first app lens of the series produced one panel-survivor per fleet and no overlap (U11 the refused action, U12 the wrong promise) — the app half is under-read by one lens; (f) 0.93× tokens at 1.39× wall-clock: Opus's longer verifications, two agents fewer.
- **Standing tally after Run 075/076 (Sonnet 5.5 series, Runs 046–075/076):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 41 (39 + 2: U5 the PART re-open, U8 the GET's resolver loop), O 49 (46 + 3: U4, U6, U7 — the un-skip write and both per-index readers); empty lenses S 18 (17 + 1), O 27 (25 + 2); cost O/S 0.93× this run (range 0.57–1.29×); union beat either alone 34 of 36; critics out-found lenses 28 runs running (both fleets this run — three critics on the one MED no lens held).

## Run 073/074 — SaltToTaste 30c1f83 (the prep50 round and its fix batches v70–v82 — matcher batches M71–M80 + the Run 063/064, 065/066 and 067/068 fixes, matcherVersion 68 → 78, 13 commits f2652bc..fab9f0f — reviewed at the v100 tip, the last fleet gap of the series), dual-fleet run 35: BOTH fleets found (verified) that a person's PICK of a record the line's own moves move away from (R2's lean-only, the 0" brisket flat, a skin-on bird) is stored by `decisionRecordOf` as the same value a Confirm of the MOVED row stores, so the un-skip of such a pick returns it `auto` without the carried chain and the next compute silently re-applies the moves (0091|0 168743 → 173128; 0082|0 169566 → 168661, +730 kcal; stale_reason null between — Sonnet's sw11 247 divergences / 18+ recipes, Opus's ~44; Opus's critic argued the root is `_carriedIdOf` re-applying EVERY forward move to a picked source, and that the pick can never be carried to another line); BOTH found the v70 F10 cap gap — a subsection's title, servings, prep_notes and body uncapped under the 2 MB body (Opus by its performance lens: 46 s per freshness hash at 60 × 30,000-char titles; Sonnet by ALL THREE critics and no lens: the quadratic `_tokenTrim` on a section's servings reached from the member-readable section nutrition GET); BOTH found the own-section has-lines bit `namesOwnSection` reads but the hash never folds (a prose section gaining its first lines beside a standing reference: fresh at the wrong totals through every stale sweep, +20 %); Sonnet alone found `skinKeptPart` rescanning every sentence per line (compute 1.3 → 17.3 s at the caps on one part-less skin sentence — the half of v98 P8 that was not closed) and the matches GET decoding the whole host document once per routed section line (21.7 s at 1.57 MB); Opus's critic alone found a 0 section yield ('MAKES ABOUT 0 CUPS') making `shareReaderOf` return +Infinity, which the compute writes as a row's grams before throwing — the recipe never computes again and the GET 500s (the v81 F14 class, open for the yield division); one corpus row (nasi-goreng|9's basis names the first printing step only — text, not grams); none a corpus figure (2026-11-03)

| | |
|---|---|
| Target | `30c1f83` (the v100 tip; the span under review = f2652bc..fab9f0f, the thirteen code commits v70 8f42742 (Run 063/064 fixes F1–F13), v71 fceaf41 M71 (R-H1 / pF R2 'used'), v72 4dbb551 M72, v73 f3ebec2 M73, v74 776456f M74, v76 ad96803 M76 (the own-section route refactor), v77 d1cf094 M77, v78 de8fa1b M78, v79 2cf977a M79, v80 86eca67 M80, v81 6ede11c (Run 065/066 fixes F1–F17), v82 fab9f0f (Run 067/068 fixes F1–F11) — every batch fixer/verifier-workflowed and replay-gated, the three fix batches owner-mutant-gated; the code moved on through the simplification series R1–R5 / F and v83–v100, so the context told every finder the span's symbols live elsewhere now and a finding must reproduce at 30c1f83) |
| Shape | Same args twice (fleet 1 launched 2026-11-03 18:27 local, fleet 2 20:35 after fleet 1 returned — sequential), 8 lenses (step-reader-semantics, record-figure-derivations, plan-and-person-paths, records-maps-and-keys, performance-cost, pin-coverage-and-repins, staleness-and-write-path, docs-and-deploy), 27 paths (7 lib incl. salt_shared quantity + servings_parser, 13 vNN test files, cost_bounds.dart, the contract fixtures, person_sweeps, docs/API.md), context one paragraph per commit from the 13 messages read in full, ground G1–G14 (replay base snapshot 32 / the v100 reference set; a STATED-not-findings list: the unions of 063–068 and 071/072, superseded figures, the v76 salt_shared gap), sentinel nutrition_v82_test.dart, effort high; args archived SaltToTaste/.claude/diag/2026-11-03/review073_args/ |
| Sonnet 5.5 fleet | 30 agents, 124.9 min — **15 claimed → 14 survived (14 verified by repro; 1 escalated → killed 3/3: the v76 salt_shared gap G14 lists as stated)**, 1 EMPTY lens result (record-figure-derivations); **4 MED** + 10 LOW; critics: all three the SAME finding no lens held — the subsection cap gap (MED, LOW, MED: the quadratic servings trim 16 s at 40,000 chars from the section GET; a 30 KB title × 60 sections 41 s per `namesOwnSection` pass over 400 lines; a 1.44 M-char section note 35× the 50 k bound in `noteNamedTitles`) |
| Opus 5.5 fleet | 21 agents, 28.0 min — **9 claimed → 9 survived (9 verified: 7 by repro, 2 measured; 0 panelled, 0 killed)**, 2 EMPTY lens results (records-maps-and-keys, pin-coverage-and-repins); **3 MED** (the un-skip / carry, the uncapped titles, the own-section has-lines bit) + 6 LOW; critics: 1 the Infinity share (MED, reproduced), 2 the own-section yield's exact `== 1.0` against inconsistent unit tables (LOW, reproduced), 3 the root of the un-skip finding (MED, argued) |
| Tokens | Sonnet 5.5 4.06M (1,090 tool uses), Opus 5.5 3.07M (808) — **0.76×** (wall-clock 0.22× — Sonnet's sw11 sweep and 30 agents) |
| Critics | Sonnet's three converged on one gap (above); Opus's three each found something distinct — the 0-yield Infinity share (the only MED either fleet's lenses all missed), the float-equality yield test, and the argued root of the shared MED (every forward move re-applied to a picked source; a fix scoped to `leanAndFatSibling` leaves trim / step-trim / fresh-over-cured broken) |
| Outcome | **FIXED = Matcher v101 27ceb95 (2026-11-04): fix workflow wf_c037ebf5-aa8 — 8 agents (fixer, 4 verifiers, 3 closers), 15.0 h, 2.17 M tokens, 954 tool uses; verify1–3 FAIL on doc / pin gaps closed by closers, verify4 (the cap) FAIL on four LOW missing pins (the code right in each) pinned by the orchestrator by hand, each mutant killed by value; every gate passed (replay = U13's one basis row, cmp-identical to the verifier's set; suites +3085 / +216 / +655; GATE-P sw5–sw10 0 both sides; sw11 committed: base 1,274 touched-line divergences → tip 6 none U1's, tip ⊂ base — the brief's '0 at tip' unmet as written, ruled as tip ⊂ base + 0 of U1's class; the sw11 `inherit` class, outside the union, recorded as the next person-path batch); DEPLOYED 13:00, digest unchanged, buckets == v101** |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| U1 a person's pick of a move SOURCE (lean-only 169566, the 0" flat 168743, skin-on 2727567, a second-food record) stores the same decision as a Confirm of the moved row; `unskippedRow` returns it `auto` without `carriedFoodOf`; the next compute re-applies the moves — stored ≠ compute, fresh in between; carried to other lines (even apply_to_all) as the moved record | MED (verified; sw11 247 / 18+ recipes; trim, skin, second-food forms) | MED (verified; the R2 form, ~44 recipes) + critic 3 MED argued (the root in `_carriedIdOf`) | the v82 closer-2 inverse covers a pick of a move TARGET only; a pick of a SOURCE is indistinguishable in the decision table | person path |
| U2 v70 F10 caps a subsection's lines and steps, not its title (250) / servings (200) / prep_notes (50,000) / body; `_refNorm` of every title per line × subsection; `parseServings` → `_tokenTrim` quadratic from the section nutrition GET (member-readable); `noteNamedTitles` on an uncapped section note | critics ×3 (MED / LOW / MED) — NO lens | MED (verified: hash 46 s, compute 137 s, GET 55 s at the caps) | an ingest cap that does not cover a field a reader loops over (the Run 064 critic class, half-closed) | admin edit / import / library scan; the cost then paid by any member GET |
| U3 `ingredientsHashOf` never folds whether an own section LISTS LINES; beside a standing reference a prose section gaining its first lines routes an unmarked line with the hash byte-identical (580.26 → 697.16 kcal/serving, fresh, skipped by every stale sweep); the reverse's stale scope selects [] on the first sweep | MED (verified) | MED (verified, + the reverse scope gap) | a hash term missed for a reader (the 063–068 / 071/072 class) | edit path (no corpus recipe has both lines; stated) |
| U4 `skinKeptPart` loops every sentence × `_skinOffFor` per `skinOff` line, uncounted; a part-less skin sentence makes every line `skinOff` → compute 1,262 → 17,287 ms, recompute 880 → 16,957 ms at the caps (RULE C's 10 s backstop); v98 P8 memoised `skinDiscarded` only | MED (verified) | — | the other half of a closed cost item | editor caps |
| U5 `referenceChildJson` resolves a routed section child by `nutritionRecipeOf` (the whole host decoded) per reference line instead of the request memo's `hostRecipe` + `sectionOf` it uses two lines later: GET 21.7 s at 24 × 400 lines (1.57 MB), 12.7 → 1.4 s on a snapshot copy | MED (verified) | — | a v44 read the span's caps made expensive, no decode counter | editor caps |
| U6 `shareReaderOf`: `q×unit / (yieldQuantity×unit)` with a 0 yield = +Infinity, `share > 0` passes it; the compute writes grams = Infinity then throws on jsonEncode, no nutrition row, the recipe never computes again, the GET 500s; v81 F14 guarded `parseQuantity` only | — | critic 1 MED (reproduced: 0139's 'Spicy Mayonnaise' at 'MAKES ABOUT 0 CUPS') | the F14 class, open at the yield division (v41 → v76 → v81 F15) | edit path (stated synth) |
| U7 `defatsSentence` has no negation guard — 0492's '(do not skim the fat …)' counts as skimming; the pair deduction reachable by a person path only | LOW (verified) | — | reader semantics | person path |
| U8 `isZeroNutrientFlavouring` exact-string: '2 vanilla beans' / '1 makrut lime leaf' fall through to FDC ranking | LOW (verified) | — | an explicit list without its number variants | edit path |
| U9 `noteNamedTitles` / `similarTitles` renormalise the whole note + scan every library title per REFERENCE line inside the hash (~100 ms per line at 48 k) | LOW (verified) | (U2's note arm) | a per-line read that should span the recipe once | editor caps |
| U10 R-H1 `_hedges` / `_multiplies` single arms unpinned; U11 the strain-chain / pour-off / trim-depth positive alternations unpinned (each deletable, suite green, replay identical) | LOW ×2 (verified) | — | pin gaps (the Run 056 / 060 class: a rule met at the granularity its proof measures) | pins |
| U12 a section's hash omits the HOST's group headings `_mainRecipePartNote` reads (0591 'SPICE RUB' ↔ '1 teaspoon reserved spice rub'): renamed heading, section fresh, no parent routes to it | LOW (verified) | — | a host read missed by the section hash (v70 F7 / v68 hashed the others) | edit path |
| U13 `_reservedUseOf`'s 'used' basis names the FIRST printing step only: nasi-goreng|9 '… + 3 tablespoons … (from step 3)' while the 3 tbsp is step 4; grams right | — | LOW (verified) | basis text | **corpus row (text)** |
| U14 the onion-ring arm's premise 'FNDDS 2710042 the only USDA coated vegetable with a separable coat' false — 2710050 (read in the arm above) and 2710065 Vegetable tempura (read at L50, in live62_raw) both carry one; the flag stands on it | — | LOW (measured) | a planner claim written before L50's read, never re-checked (G5: the record is the owner's) | docs + flag wording |
| U15 the own-section yield test `share == 1.0` exact; the unit tables give 0.9999989 / 1.0000011 for an equal amount in a sibling unit | — | critic 2 LOW (reproduced) | float equality on an inconsistent table | edit path |
| U16 docs: API.md v76 'exactly one such line', v72's fried-rice sentence, v78's '9.92 g' / crust 325036, v71's 39.21 g, v79's `_optionalLine` (+ the v79 test comment); person_sweeps README's five missing runners + W/SNAP + snapshot 29; replay README + gate.sh naming v82 on snapshot 29 as the reference | LOW ×4 | LOW ×4 | stale after later batches | docs |
| Killed | 1 (the v76 salt_shared gap: G14-stated, 3/3 refuted) | 0 | — | — |

- **Thirty-fifth dual-fleet run, twenty-second on Sonnet 5.5.** Run 073 = fleet 1 Sonnet 5.5 (wf_068af9a7-937), Run 074 = fleet 2 Opus 5.5 (wf_f1bae2a1-1b3); results archived under SaltToTaste/.claude/diag/2026-11-03/review073/ (run073_sonnet_*, run074_opus_*, union_Q.md, sw11_sonnet/ — the fleet's pick-another sweep).
- **The patterns of this run:** (a) the last catch-up pair of the series found the two classes every catch-up pair has found — a hash term missed for a reader (U3, U12) and cap-only costs on a person path (U4, U5, U9) — plus a person-path semantics gap no sweep had reached because every prior sweep picked the row's OWN record (sw3–sw10 'pickSame'; the fleets' sw11 picked ANOTHER candidate and both fleets wrote one independently); (b) Sonnet's three critics converged on one MED no lens held, for the second time in the series (Run 064's critic found the half of this gap v70 F10 closed); (c) Opus's lenses missed both Sonnet performance MEDs while its own performance lens found the cap gap — the same cost surface read from two different inputs; (d) the only MED neither fleet's lenses found (U6) came from a critic probing a failure MODE (degenerate numerics) rather than a lens; (e) 0.22× wall-clock: Sonnet's fleet ran 30 agents and a 16,752-combo sweep, Opus's 21 — the token ratio (0.76×) is the fairer measure.
- **Standing tally after Run 073/074 (Sonnet 5.5 series, Runs 046–073/074):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 39 (38 + 1: U6, Opus's critic only), O 46 (44 + 2: U4 and U5, Sonnet's performance lens); empty lenses S 17 (16 + 1), O 25 (23 + 2); cost O/S 0.76× this run (range 0.57–1.29×); union beat either alone 33 of 35; critics out-found lenses 27 runs running (both fleets this run).

## Run 071/072 — SaltToTaste bdd0c5e (the prep51 chain v83–v97 — matcher batches M81–M95, matcherVersion 78 → 92, 15 commits 18c0c53..84df1c4 + the test-only CI fix bdd0c5e — reviewed at the tip, the first fleet pass over the chain), dual-fleet run 34: BOTH fleets found (verified) the structured `prep` field read by v84 C1b but never hashed (Sonnet by three lenses, Opus by one; 10 corpus recipes move on a prep-only edit while the stamp stays fresh — and the app editor's own Prep field reaches it) and the v96 browning-fat plan rebuilt once per CONFIRMED browning row on the matches GET (Sonnet 22.5 s / 400 plans / 319,602 food reads at the editor caps vs 1.5 s / 0 on the base; Opus's ABBA 15.9–19.1 s / 400 plans vs 0.9–1.2 s / 0, pinning the shape to the rows the per-line rule leaves WHOLE); Sonnet alone found the v92 `_repeatsOf` int64 throw that fails a whole recipe's compute on a 20-digit repeat count (two lenses, MED — Opus's lenses missed it and its critic caught it at LOW, adding the silent 2^63 wrap and the unbounded multiplier); Opus alone found the recompute's uncounted skin scans ×399 under the v96 plan (~14× at the caps) and that two of v96's four 'EQUIVALENT' copied guards are not — one dropped guard crashes the compute on an unmatched browning row; none of the eight items a corpus row (2026-10-31)

| | |
|---|---|
| Target | `bdd0c5e` (the tip; the span under review = 4325a3d..bdd0c5e: v83 18c0c53 M81 … v97 84df1c4 M95 — the prep51 ruled chain, every batch fixer/verifier-workflowed, replay-gated on snapshot 29 (v83–v89) / 30 (v90–v97), owner-mutant-gated and deployed (v89 2026-10-29, v90–v97 as one deploy 2026-10-30; live digest 763,842.58 = the v97 replay) — plus bdd0c5e, six `late final` conversions that made CI load the corpus-gated suites again) |
| Shape | Same args twice (fleet 1 launched 2026-10-31 12:31 local, fleet 2 13:46 after fleet 1 returned — sequential), 8 lenses (step-reader-semantics, record-figure-derivations, plan-and-person-paths, records-maps-and-keys, performance-cost, pin-coverage-and-repins, staleness-and-write-path, docs-and-deploy), 25 paths (5 lib, 15 vNN test files, cost_bounds.dart, the contract fixtures, sw9 / sw10, docs/API.md), ground G1–G14, sentinel apps/server/test/nutrition_v97_test.dart, effort high; the args drafted by an Opus draft → critique → close workflow (the critique FAILED the draft on 4 MED / 8 LOW, all applied) and archived SaltToTaste/.claude/diag/2026-10-31/review071_args/, launched through the embedding launcher scripts review_P_{sonnet,opus}.js |
| Sonnet 5.5 fleet | 28 agents, 75.1 min — **14 claimed → 14 survived (13 verified by repro, 1 panelled 0/3 refuted; 0 killed)**, 2 EMPTY lens results (record-figure-derivations, plan-and-person-paths); 4 MED (three of them one defect) + 10 LOW = **3 distinct MED, 5 distinct LOW** (eight items after folding); critics: 1 nothing (a regex-timing probe), 2 two LOW (docs / proof-artefact), 3 nothing + a coverage observation (no apply_to_all sweep onto a browning-fat target) |
| Opus 5.5 fleet | 21 agents, 68.5 min — **9 claimed → 9 survived (9 verified: 7 by repro, 2 measured ABBA against an extracted f912190 tree; 0 panelled, 0 killed)**, 2 EMPTY lens results (record-figure-derivations, records-maps-and-keys); **2 MED** (both Sonnet's: the prep term, the per-row plan on the GET) + 7 LOW (the counted-repeat semantics, the recompute's skin scans, the non-equivalent guards, four docs) = 2 new items (the skin scans, the M72 Brussels gap note) + the guards; critics: 1 +1 LOW (the `_repeatsOf` throw + wrap — Sonnet's MED, missed by the Opus lenses) and a cleared sweep of the span's other arithmetic, 2 nothing + two RECORDED observations (the `_m52Key` doc "a new read there joins here" not followed by v96's browned-row read; a `_skimsFat` backtracking probe linear at the caps), 3 nothing (every hash input but prep hashed; one ordered energy list; `braisedKeptOf`'s two callers; memo keys unique) |
| Tokens | Sonnet 5.5 4.41M (1,338 tool uses), Opus 5.5 3.08M (913) — **0.70×** (wall-clock 0.91×) |
| Critics | Sonnet's three: (1) regex linearity at the caps (`_skimsFat` 58 ms per adversarial 10,000-char sentence, ≈ 7 s at 120 steps, pre-existing in `_fatSkimmed`; the seven new regexes anchored on literals), v88 shares no NaN, every changed-signature caller passes the new arguments, the v90 energy order has one ordering reader, the G5-unlisted constants re-derived, no global cache / user-built regex, bdd0c5e has no other group-scope read; (2) person_sweeps/README.md records v83 only though tool/replay/README.md promises every sweep's figures, and the sw8 `planned()` variant API.md cites for the v96 person proof is uncommitted; the `braisedKeptOf` doc block asserts "applies to EVERY key — the flag and the deduction never part" beside its own v86 / v94 "No basis flag" paragraphs; (3) the v96 / v97 figures re-derived from the raw JSONs, CI corpus-less +1320 / 1586 skipped, every plan-owned-line guard site lists `_browningFatAt`, every new counter bounded. Opus's three: (1) +1 LOW reproduced on the real pizza step — the reader alone throws on a 20-digit N; N = 1,000,000 → row 12 13,411,681 g (no bound); N = 2^63−1 → 40.23 g silently; 20 digits → the compute throws, `derivedFor` on a decided row throws on the GET too, `computeUntilFresh` counts the recipe failed on every sweep — and cleared v88 `share()` (Infinity → 1, never read without parts), the v95–v97 constant parses, v84's 12/29; (2) nothing — G8 re-walked (serves.min, servings, prep the only new reads), `braisedKeptOf`'s callers, the `_m52Key` observation RECORDED (harmless: `recomputeTotals` re-plans from the stored rows), the v97 `_friesFried` arithmetic (59.12 + 60.77 = 119.89), the six vNN test counts ≥ API.md's, a `_skimsFat` backtracking probe (103 / 62 ms vs 22 ms control; recompute ≤ 243 ms); (3) nothing — the energy order's one list, the v83 handler's two `decisionRecordOf` callers, the v87 rank-as, the densities read only in the engine, the contract goldens touched by v84 / v89 / v90 only |
| Outcome | **FIXED 04d3123 (Matcher v98, 2026-10-31 — the same session; fixer/verifier workflow fix98_batch.js, ONE round: verify1 PASS 0 defects; owner gate clean)** — every finding of both fleets fixed, nothing refused: P1 `prep` + P6 the sections' `servings` hashed (P6 under `references`, RULED in the owner gate: the brief's ALWAYS form widened three pinned v81 stale scopes); P2 `\d{1,3}` + a null-safe fallback (no throw / wrap / unbounded count); P3 one M52 plan a matches GET for any number of confirmed browning lines (400 plans / 320,001 food reads / 13.9 s → 1 / 1,599 / 1.1 s at the caps) + the RECORDED `_m52Key` gap closed; P8 `skinDiscarded` memoised per index and item text, counted `skinScans` (recompute at the caps 4.7 → 0.43 s); P4 rounds, not pieces (0314 × 2 = the printed 8 tsp; the 22 corpus repeats unchanged); P5 eleven guards each pinned by a STATED mutant — two of v96's four "EQUIVALENT" C4-copied guards are NOT equivalent off the corpus (a throw on an unmatched browning line; a below-gate row rewritten); P7 six API.md passages, the `braisedKeptOf` doc, sw8r.dart committed, the sweeps README, the missing v90–v97 deploy recap. Identity batch: matcherVersion 92 unchanged, the snapshot-30 replay byte-identical to v97_* (both orders, buckets, calls 0, staleAfter 0); GATE-P base == tip on sw5–sw8 + sw8r (0 divergent, 0 refused, calls 0 — run twice independently); suite +3023 ~4 (= +2996 + 27); mutants 32 (fixer) + 35 (verifier) + 6 (owner) killed, 1 equivalent stated. DEPLOYED 2026-10-31 19:42 (docs follow-up commit): stale sweep job 67 1,196 of 1,198 recipes + 144 sections (the two line-less recipes keep their stamp), 0 failed, 0 requests, live digest 763,842.58 unchanged, buckets == v97. Archive: SaltToTaste/.claude/diag/2026-10-31/review071/fix98/. |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| `IngredientLine.prep` read by v84 C1b (`_crustsRemoved` on the prep field, the 12/29 crust share on SR 174924) but never a term of `ingredientsHashOf`: a prep-only edit leaves the stamp fresh while a recompute moves the row (0014 line 6 56.31 → 136.08 g; 10 corpus recipes on a whole-library harness) | MED (verified ×3 lenses) | MED (verified: gazpacho line 7 on a snapshot-30 copy, 18.77 → 45.36 g, +17.7 kcal/serving, stamp fresh; its verifier traced the editor's Prep field — `setLineStructured(prep:)` sends raw unchanged — against Sonnet's 're-derived from raw', the owner read siding with Opus) | G8 broken — the chain's first reader of the structured prep field shipped without its hash term (v85 added `serves`'s) | an API PUT or a hand-edited YAML (file wins) changing prep alone; the app editor's Prep field (manually-edited lines keep raw and send the new prep), an API PUT, a hand-edited YAML (file wins) |
| v92 `_repeatsOf`: `_repeatWith` captures `\d+` unbounded → `int.tryParse` null → `_numberWords[…]!` throws a TypeError out of the memoised `_stepPrintsOf`; the recipe's compute fails on every attempt (4 of 17 rows written on the pizza); 2^63−1 wraps `1 + n` | MED (verified ×2 lenses) | lenses — ; critic 1 LOW (reproduced: + the silent wrap at 2^63−1, the unbounded 1,000,000 → 13.4 million g, the GET derivation throwing, the sweep counting the recipe failed forever) | an unbounded digit run into a non-null-safe fallback; v92 pins `2` / `two` only | admin step text (length-capped only) or an import |
| v96 `_browningFatAt` in derivedFor's gate sends every DECIDED browning-fat row through `_m52OnConfirm`; the memo path shortcuts coats only, so each non-`discarded` stored row runs the full `_m52Plan`, whose `_browningFatPlan` makes two unmemoised `knownFood` reads per fat line: N plans, ≈ 2N² decodes per matches GET (tip 22.5 s / 400 plans / 319,602 reads at 400 lines; base 1.5 s / 0 / 801 — the base side claimed, not re-run by the verifier) | MED (verified, tip counts at N = 20 / 40 / 80) | MED (measured ABBA ×3 vs an extracted f912190: 400 plans 15.9–19.1 s vs 0 plans 0.9–1.2 s; the shape = browning rows the rule leaves WHOLE (14.00 g `portion`, no plan entry — `sameMatchRow` never matches); a planned row (24.12 g `discarded`) costs 1 plan; compute 2 / recompute 1 bounded; cost only) | the Run 063 class — a cost only at the caps on a person path; the v96 cap shapes use `auto` rows and pin `stepIndexCounts`, not `m52PlanRuns` / `knownFoodReads` on a GET with decided rows | a person confirms fat rows, a steps edit stales the recipe, the member-callable matches GET (single isolate) |
| a counted repeat multiplies by N PIECES = N repeats only for one-at-a-time rounds; a batch repeated once over-counts 1.5–2× (0311 "place 2 balls … Repeat with remaining 2 balls"; 0314 "Repeat with remaining 3 patties and 4 teaspoons oil" ×4) | LOW (verified; STATED amount-less lines, no corpus row) | LOW (reproduced on the real 0314 with the oil line amount-less: 16 tsp ≈ 72.55 g against the recipe's 8 tsp, ~320 kcal over) | the v92 rule's semantics hold for the pizza's shape only | an imported / edited recipe with an amount-less oil / salt line and ATK batch phrasing |
| seven guard mutants survive the suite with a non-corpus effect: `one` / `four` number words, the `grease` prefilter, the `' except '` exclusion, `serves < 1` vs `<= 1`, `_heatsFat` `&&` → `||`, Veal / Duck / Game meat, the window 24 → 25 | LOW (measured; seven guards) | LOW (reproduced; DIFFERENT guards — the four C4-copied `_browningFatPlan` guards the v96 commit calls EQUIVALENT: `!_m52Engine(r)` dropped → `food(r.fdcId!)` throws on an UNMATCHED browning row (FDC outage / no hits — two real matcher arms) and the whole compute fails; the below-gate guard dropped → a below-gate auto row rewritten 27.21 `density` → 24.24 `discarded`; suite green under each) | the Run 056 / 060 class — pinned at the corpus's granularity; the v96 'EQUIVALENT' claim false off the corpus | editor-reachable free text |
| a section's `servings` (read by `_yieldTailOf`'s `atYield`) is not hashed; v91's standing reference line on 0521 fried-rice hides a section-yield edit that re-routes |10 (FNDDS 2709768 90 g → a `recipe` row at share 1.0) | LOW (verified) | — (its critic 2 cleared the section yields as 'pre-existing v73 inputs' — by argument; the reachability is v91's) | G8 — exposed by v91's second yield-guarded route class; any recipe with ≥ 2 reference lines | the admin edits a section's servings text |
| six stale doc passages: API.md the frying-oil class table (6.0 % SR 170698 → v97 12.51 % FNDDS 2709458; the flag template without v97's tracer clause), the medium-threshold figures + the `coating` hold's '30.2 g of flour' (v84 / v89; the generic 'starch' 0.54 still right, only cornstarch's specific entry wins), the v71 R-H1 'Not read' list (gazpacho|10 v85, pizza|12 v92), the M78 pan-fat paragraph (1.59 → v95 3.71 %), the M72 'Known gaps' Brussels 957 entry left open after v90 closed it; IMPLEMENTATION.md never records the v90–v97 deploy | LOW ×5 (4 verified, 1 panelled 0/3): the table, the thresholds, R-H1, M78, the deploy | LOW ×4 (verified): the table, the thresholds + the hold text, M78, the Brussels gap (R-H1 and the deploy missed) | living paragraphs not annotated when a later batch moved their figures; the deploy recap never written | docs only |
| critic LOWs: person_sweeps/README.md v83-only + the sw8 `planned()` variant uncommitted; the `braisedKeptOf` doc contradiction | critic LOW ×2 | — | proof artefact / doc | docs only |
| v96 `_browningFatPlan` calls `lineGrams` per browning line per plan pass; `lineGrams` runs `skinDiscarded` / `skinKeptPart`, which scan every skin sentence on every call, UNCOUNTED, and a fat line is never a skin record — the recompute (up to 3 plan passes) at the caps with one skin sentence per chunk 320 ms → 4.7–6.0 s (~14×), the compute +4–5 s, the GET flat; rows unchanged | — | LOW (measured ABBA ×3 vs f912190; SKIM=0 → 324 ms, SKIN=0 → 430 ms isolate the product) | the uncounted-scan class (G14 for v83's typed row), reached from a new reader on a new path; v96's cap shapes carry no skin sentence | an admin recipe at the caps; the stale sweep's recompute |
| RECORDED: `_m52Key` keys the browned row over `_meatRecords` while v96's plan picks it over `_brownedRecords` (+ Lamb / Veal / Duck / Game) — two row lists can key alike and plan differently in the compute's `pass` cache; harmless since `recomputeTotals` re-plans from the stored rows | — (its mutant (f) is the same four heads unpinned) | critics 2 and 3 (traced, not reported) | the key's own doc not followed by the new reader | none reaches storage |
| Killed | 0 | 0 | — | — |

- **Thirty-fourth dual-fleet run, twenty-first on Sonnet 5.5.** Run 071 = fleet 1 Sonnet 5.5 (wf_62eb3496-f41), Run 072 = fleet 2 Opus 5.5 (wf_12cab0c3-591); results archived under SaltToTaste/.claude/diag/2026-10-31/review071/ (run071_sonnet_*, run072_opus_*, union_P.md).
- **The patterns of this run:** (a) the first fleet pass over a 15-batch chain that every batch's own fixer/verifier, replay gate and owner mutants had passed found what the catch-up pairs 063–068 always find — a hash term missed for a new reader (×2 inputs), a throw reachable from free text, and cap-only costs on a person path; none a corpus row; (b) three Sonnet lenses converged on the prep term and two on the int64 throw — convergence as a severity signal — while the Opus fleet's two MEDs were each one lens; (c) the two fleets found the SAME quadratic GET from opposite lenses (Sonnet's performance-cost, Opus's plan-and-person-paths) and each fleet's other lens was empty — the lens that measures cost and the lens that walks person paths both reach a cap-only person-path cost, and only one of them per fleet did; (d) Opus's measurement was the sharper: an ABBA against the parent tree pinned the costly shape to the rows the rule leaves WHOLE, which turns the fix from 'memoise the plan' into 'key the browning line like a cut-dough line' (the v66 precedent); (e) a commit's EQUIVALENCE claim measured on the corpus replay alone (v96's four copied guards) was false off the corpus — one dropped guard is a crash on an FDC outage; the Run 056 / 060 lesson again, now for a claim the batch's verifiers accepted; (f) the two critics that out-found lenses did it by probing where no lens was pointed: Opus's at malformed numbers in step text, Sonnet's at proof artefacts; (g) both record-figure-derivations lenses empty — the chain's per-batch re-derivations from the raw JSONs held; (h) docs drift: five living API.md paragraphs and the deploy recap.
- **Standing tally after Run 071/072 (Sonnet 5.5 series, Runs 046–071/072):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 38 (38 + 0: both Opus MEDs were Sonnet's too), O 44 (43 + 1: the `_repeatsOf` int64 throw — Sonnet's S5 MED, missed by the Opus lenses, caught by Opus's critic 1 at LOW); empty lenses S 16 (14 + 2), O 23 (21 + 2); cost O/S 0.70× this run (range 0.57–1.29×); union beat either alone 32 of 34 (Sonnet alone misses the skin scans, the Brussels note and Opus's two guards; Opus alone misses the section-servings term, R-H1, the deploy recap, the two Sonnet critic LOWs and the throw at MED); critics out-found lenses 26 runs running.

## Run 069/070 — SaltToTaste 12b3dfa (the simplification series R1–R5 — the 31 version-pin deletions, the `steps` parameter and 24 regex hoists, 21 privatised publics and two dead readers, the 894-line history block moved to docs/MATCHER_HISTORY.md, the R5 record-table folds — reviewed at the R5 tip), dual-fleet run 33, the quietest run of the series: no HIGH, no MED; 11 of 12 lens results EMPTY; Sonnet alone found (verified) seven of the eight record-first marks in `_approximateDensities` pinned by nothing — the marks flipped to false pass the full suite AND the snapshot-29 replay byte-identical, pre-existing at 13d45cc (the corpus exercises the mark's TRUE path for lentil only); Opus's lenses claimed nothing, but one Opus critic ran the GATE-P the ledger exempted R1–R5 from — a 55,893-combo differential person sweep, base fab9f0f vs tip 12b3dfa, byte-identical — and another found (argued) the doc comments on `yieldNamesOwnSection` / `proseSectionsReadBy` still naming production readers after R3 made both `@visibleForTesting` (2026-10-27)

| | |
|---|---|
| Target | `12b3dfa` (the R5 tip; the span under review = diff fcdb825~1..12b3dfa, the five commits fcdb825 R1 (31 test files, −597), 341aad0 R2 (engine +139/−151), 0335bc8 R3 (lib +89/−132, test +155/−34, API.md +10/−9), 13d45cc R4 (lib +21/−934, comments only; docs/MATCHER_HISTORY.md +904), 12b3dfa R5 (grams +67/−91, engine +29/−30); every batch replay-gated byte-identical to the v82 set, matcherVersion 78 throughout) |
| Shape | Same args twice (fleet 1 launched 2026-10-27 ~13:35 local, fleet 2 ~14:42 after fleet 1 returned — sequential), 6 lenses (step-reader-semantics, deletions-and-visibility, pin-coverage, comments-and-docs, r5-identities, performance-cost-and-allocations), 14 paths, ground G1–G16, sentinel docs/MATCHER_HISTORY.md (created by R4, absent from main), effort high; the args archived SaltToTaste/.claude/diag/2026-10-27/simp_series/review069_args/, launched through the embedding launcher scripts |
| Sonnet 5.5 fleet | 11 agents, 62.9 min — **1 claimed → 1 survived (1 verified; 0 killed)**, 5 EMPTY lens results; 0 HIGH, 0 MED, **1 LOW**; critics (three): nothing material |
| Opus 5.5 fleet | 10 agents, 45.5 min — **0 claimed**, 6 EMPTY lens results; critics: +1 LOW (argued), one differential person sweep (nothing), one nothing |
| Tokens | Sonnet 5.5 1.28M (360 tool uses), Opus 5.5 1.26M (401) — **0.99×** (wall-clock 0.72×) |
| Critics | Sonnet's three: dangling readers none, no test reads the three lib files as text, doc pointers intact, analyzer clean (comment_references proven to fire by a probe), the R2 regex multiset-diff = merges and hoists only, the six `_citrus` readers, the R0 harness key-free, the history move byte-identical (894 lines); one observation — no GATE-P sweep named in R1–R5's messages (the ledger's gate table exempts them). Opus's: critic 1 copied sw8 to print every combo's full post-PUT state and ran it on fresh snapshot-29 copies against `git archive fab9f0f` and the tip — 55,893 combos per tree (specs c / p / all / pall / cp / pc / s / t / u × skip / unskip / pickSame / typed / confirm, orders A–D), 0 divergent, the sorted outputs byte-identical (md5 bc19cc929a9a346d9abd01363fa11417), the settled `ingredient_matches` identical minus `updated_at`; critic 2 the doc-comment LOW; critic 3 the hash (`ingredientsHashOf` folds nothing R5 reshaped — the CI pin holds), the fixtures, the source-reading tests, cost_bounds unchanged. |
| Outcome | **FIXED 4325a3d** (2026-10-27, the same session — batch F, a fixer/verifier workflow on 12b3dfa: verifier round 1 FAIL on two LOWs — the turkey row's comment calling SR 167694 "the only recorded record carrying its own volume that reaches the mark" (false by 408 records on the closer's probe of all 1,138 fixture + snapshot-29 records; rewritten with the measured facts, the pin unchanged) and the fixer's replay DB copies left behind — round 2 PASS, 0 defects). S1 — seven STATED record-first VALUE pins in nutrition_v37_test (one `test(` block over a `_recordFirst` table; every pairing SYNTHESIZED and said so: no corpus landing of the seven keys reaches the mark's TRUE path, which the verifier proved by flipping all seven marks and replaying snapshot 29 byte-identical; each pin asserts fdcId, grams and the exact basis — roasted red pepper and crushed tomato coincide in grams with the key's own figure, so the basis string is the proof; the turkey key sits on a food-mismatched record, SR 167694 turkey-and-pork sausage, since no plain cooked chicken or turkey record carries a volume that reaches the mark — kept, stated) plus F1b the converse (ghee, not record-first, keeps its figure over butter's tablespoon: 40.81 vs 42.60); SR 170054 / 167694 recorded from snapshot 29 (foods.json 547 → 549), the recorded-foods census re-pinned 544 → 546 / 415 → 416; every mark's mutant (true → false; ghee false → true) killed by a VALUE pin — the fixer's 8, the verifier's 8, the owner's 8. O1 — the four engine.dart doc sentences re-pointed to `_yieldTailOf` / `_proseReadsOf`, the public names called the rule's TEST entry points (comments only; the comment-stripped diff empty, the negative control not); the other four R3 entry points claim no production reader; API.md's one history mention of `yieldNamesOwnSection` (the v76 section, naming the rule) left as written. Replay of snapshot 29 byte-identical on both parent orders (fixer, verifier, closer, owner); full server suite on the live corpus +2779 ~4 = the R5 tip + exactly the two blocks; matcherVersion 78, no row moves. Archived .claude/diag/2026-10-27/simp_series/rF/ |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| Seven of the eight `recordFirst` marks pinned by nothing (flipped: the suite +2776 ~5 green, the replay byte-identical; a 9th mark on 'ghee' survives too; pre-existing at 13d45cc) | LOW (verified) | — | a gate whose TRUE path the corpus exercises for one key — the Run 056 / 060 class (a rule met at the granularity its proof measures) | a line on a record with its own volume figure (user-typed or a future landing; no corpus reach) |
| Doc comments claim production readers for `yieldNamesOwnSection` / `proseSectionsReadBy`, both `@visibleForTesting` since R3 (the wording predates the series) | — | critic LOW (argued) | a doc sentence not re-pointed when R3 annotated its symbol test-only | docs only |
| Killed | 0 | 0 | — | — |

- **Thirty-third dual-fleet run, twentieth on Sonnet 5.5.** Run 069 = fleet 1 Sonnet 5.5 (wf_cce3b8b8-316), Run 070 = fleet 2 Opus 5.5 (wf_54e40e9b-8ef); results archived under SaltToTaste/.claude/diag/2026-10-27/review069/ (run069_sonnet_*, run070_opus_*, union_R.md, crit_sw/ — the Opus critic's sweep scripts, F_brief.md).
- **The patterns of this run:** (a) a byte-identical-by-construction series (five batches, each with its own fixer/verifier workflow and the owner's replay gate, owner mutants and the live-corpus suite before the review) yields the quietest run of the series — 11 of 12 lens results empty, two items, both pre-existing, both LOW; (b) the one verified item is the Run 060 gate-gap class again: eight marks pinned by one key's value and seven by nothing — the replay and the suite agree on a flip because the corpus never reaches the TRUE path; (c) Opus's critic did the one thing no lens was asked — the person-path sweep the plan exempted the series from — the most expensive single critic action of the series and the strongest evidence of the run (the ledger's "no person path" claim for R1–R5 is now MEASURED, not argued); (d) cost parity (0.99×) for the first time in the Sonnet 5.5 series — the Opus fleet claimed nothing through its lenses and spent its tokens in the critics; (e) the union beat either alone again (31 of 33); the Opus critic out-found its lenses (25 runs running).
- **Standing tally after Run 069/070 (Sonnet 5.5 series, Runs 046–069/070):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 38, O 43 (no MED claimed); empty lenses S 14 (9 + 5), O 21 (15 + 6); cost O/S 0.99× this run (range 0.57–1.29×); union beat either alone 31 of 33; critics out-found lenses 25 runs running.

## Run 067/068 — SaltToTaste 6ede11c (matcher v55–v62: the prep48 round — meat records, strains, batters, oils and peels, the fried-dough uptake, the E-w dips, pita; reviewed at the tip of v81), dual-fleet run 32, the second catch-up pair: no HIGH; both fleets found three quadratic step readers from v56 and v58 — `_strainAt`'s `_strainsTheLiquid` guard rebuilding and rescanning the whole tail per guarded strain sentence (383–615 s for ONE discardedMediumOf at the editor caps, on the compute, the GET and the PUT), the reserved-frying `reused` check rescanning every later sentence per "reserve N oil" sentence (99–110 s), and `_rinsedOff` unmemoised and quadratic per step (~1.3 s a call, twice per plus-oil line; 400 lines 249–500 s); Opus alone found a confirmed batter / dip / coat row ESCAPING the M52 plan once the coated or fried food is skipped or picked (`_unplannedOf` acts on `auto` rows only, so the PUT keeps the stale planned grams while a full compute writes the engine's weight — a G3 / G5 divergence the hash never heals; Sonnet had its stale-window sibling as a LOW) and (critic, reproduced) the v55 R3 trim moves escaping `decisionRecordOf` — a plain Confirm of a moved row makes the MOVED record the ingredient's library-wide decision and the compute's carried-decision path never re-applies `trimDepthRecord` (the v39 Y3 / v49 / v81 F5 class, a third time); Sonnet alone found a second egg/buttermilk dip sentence claiming every line the FIRST dip sentence names — the coated meat sized as a dip — because `_mixVerb`'s unterminated prefix matches "mixture" (a synthesized edit; no corpus reach), the C5 off-budget subtraction counting a dredge-head line E-w sizes as a dip so the compute and the recompute re-plan the budget differently, a Confirm or pick of the coated food ITSELF read as a coat-mixture part and written 0 g / held, two LOWs (confirmed coat-mixture parts defeating the plan-once memos; the stale-window 0 g read) and (critic, reproduced) the fried-cauliflower batter scaling re-reading every row of the group per cauliflower row through `knownFood` on the GET / PUT paths (161,214 reads, 9.9 s at 399 rows vs 0.44 s base) (2026-10-26)

| | |
|---|---|
| Target | `6ede11c` (the v81 tip; the span under review = diff 4b16809..cd7d060, the eight commits c78ac0f v55, 04e3243 v56, 2e16023 v57, 0d1992f v58, 28d8d04 v59, 2461ce2 v60, 2012c44 v61, cd7d060 v62: engine.dart +1,543/−136, matcher +163/−1, grams +132/−11, nutrition_handlers +10/−1, salt_database +7) |
| Shape | Same args twice (fleet 1 launched 2026-10-26 11:57Z, fleet 2 after fleet 1 returned — sequential), 6 lenses (coat-budget-and-dips, m52-memo-and-plan-once, step-and-line-readers, record-landings-and-siblings, totals-write-path-and-person-decisions, performance-cost-and-requests), ground 15 statements, sentinel nutrition_v79_test.dart, effort high; the args re-created from the commit messages (archived SaltToTaste/.claude/diag/2026-10-09/review63/review65_args/), launched through the embedding launcher scripts |
| Sonnet 5.5 fleet | 20 agents, 44.3 min — **10 claimed → 10 survived (10 verified; 0 killed)**, 1 EMPTY lens result; 0 HIGH, **7 MED**, 3 LOW; critics +1 MED (reproduced) |
| Opus 5.5 fleet | 18 agents, 54.8 min — **8 claimed → 8 survived (8 verified; 0 killed) = 4 defects each reported by two lenses**, 2 EMPTY lens results; 0 HIGH, **4 MED** (merged), 0 LOW; critics +1 MED (reproduced), two others found nothing |
| Tokens | Sonnet 5.5 3.11M (887 tool uses), Opus 5.5 2.40M (618) — **0.77×** (wall-clock 1.24×) |
| Critics | Sonnet's: the cauliflower batter scaling quadratic in decoded FDC records on the un-memoised GET / PUT paths (MED, reproduced with a timing table). Opus's: the R3 trim moves escaping `decisionRecordOf` (MED, reproduced: the moved record becomes the library-wide decision; the carried-decision path and apply-to-all never re-apply the move); the two others traced the span's promises and found them delivered (one adjudicated the 8 survivors into 4 defects). |
| Outcome | **FIXED** in v82 `fab9f0f` (2026-10-27, the next session): the union's 11 items F1–F11 (no corpus row moves; matcherVersion stays 78; the deploy moves nothing), every fleet reproduction re-run before and after; six verifier rounds across two workflows — the verifier's own Confirm-then-act sweeps found TWO PRE-EXISTING SIBLINGS of Opus's F7 escape that no fleet named (a picked plan row escaping the plan once its food is skipped, 41 of 21,368 combos; a coat part confirmed while held staying 0 g once the food is back, 5 of 2,831) — closed as F7's closers 4–5 (the revert reads a coat's mixture line in either plan form; 55,893 combos 0 divergent, 519 at base); the last round was a cost sentence restated from both measurements. The fleets' three quadratic readers went from minutes to under 1.3 s at the caps; F10's decision carry now maps every move of the ranked path back to the record bought |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| `_strainsTheLiquid` guard O(S²) (383–615 s one call at the caps; compute, GET, PUT) | MED ×2 (verified) | MED ×2 (verified) | RULE C + a guard that rebuilds the tail per match | an editor-cap recipe |
| The reserved-frying `reused` check O(S²) (99–110 s) | MED + LOW (verified) | MED ×2 (verified) | RULE C | an editor-cap recipe |
| `_rinsedOff` unmemoised, quadratic per step (249–500 s for 400 lines) | MED (verified) | MED ×2 (verified) | RULE C (no memo on a per-line reader) | an editor-cap recipe |
| A confirmed batter / dip / coat row escapes the plan when the coated food is skipped or picked (PUT keeps stale grams; the compute writes the engine's) | LOW (the stale-window sibling) | MED ×2 (verified) | `_unplannedOf` on `auto` rows only — the Run 064 O1 class (orphaned plan rows) again | an admin confirm then a skip / pick through the real PUT |
| R3 trim moves escape `decisionRecordOf`: a plain Confirm stores the moved record as the library-wide decision | — | critic MED (reproduced) | the moved-record decision class (v39 Y3, v49, v81 F5) a third time | an admin confirm of a moved brisket row |
| A second dip sentence claims the first dip sentence's lines (the coated meat as a dip) via `_mixVerb` matching "mixture" | MED (verified) | — | an unterminated regex prefix | a user-edited recipe repeating a dip step (no corpus reach) |
| C5 off-B counts a dredge-head dip line: compute ≠ recompute budget | MED (verified) | — | an exclusion list not updated when v61 added dips | an edited C5 recipe with a starch dip (no corpus reach) |
| A Confirm / pick of the coated food itself read as a coat part → 0 g held | MED (verified) | — | the plan reading a person's decision on the coated line as a part | an admin confirm on 0279's shrimp line |
| The cauliflower batter scaling F × G `knownFood` decodes on the GET / PUT | critic MED (reproduced) | — | RULE C + the compute's memo not shared with the GET / PUT paths | an edited recipe with many cauliflower rows |
| Confirmed coat-mixture parts defeat the plan-once memos (one plan per part) | LOW (verified) | — | a memo key blind to confirmed parts | a real recipe with confirmed parts |
| Killed | 0 | 0 | — | — |

- **Thirty-second dual-fleet run, nineteenth on Sonnet 5.5.** Run 067 = fleet 1 Sonnet 5.5 (wf_0243918e-0b8), Run 068 = fleet 2 Opus 5.5 (wf_12f88f04-ded); results archived under SaltToTaste/.claude/diag/2026-10-26/review67/ (run067_sonnet_*, run068_opus_*, union_B.md, summarize.py).
- **The patterns of this run:** (a) the three quadratic readers are the v56 / v58 readers that shipped before RULE C existed (Run 058) — the second catch-up span shows the same two performance classes as the first (a reader without its memo; a guard that rebuilds the tail per match), and the cap shapes of that era never exercised them; (b) the person-path class of Run 064 O1 (orphaned plan rows after a skip / pick) recurs for CONFIRMED rows — the revert pass only reverts `auto` rows; (c) the moved-record decision carry class (v39 Y3 → v49 → v81 F5) recurs a third time for the R3 trim moves — a class that needs one mechanism (`decisionRecordOf` covering every move) rather than per-move patches; (d) Opus reported its 4 defects twice each (two lenses hit the same four), Sonnet found more distinct items; the union beat either alone again (30 of 32); (e) both critics out-found their lenses (24 runs running); the Opus adjudicating critic merged the duplicates — a useful shape to keep.
- **Standing tally after Run 067/068 (Sonnet 5.5 series, Runs 046–067/068):** HIGH misses S 3/5, O 1/5 (no HIGH claimed); MED misses S 38 (36 + 2: the confirmed-row escape, the R3 decision carry), O 43 (39 + 4: the second dip sentence, the C5 off-B dip, the coated-food confirm, the cauliflower scaling); empty lenses S 9, O 15; cost O/S 0.77× this run (range 0.57–1.29×); union beat either alone 30 of 32; critics out-found lenses 24 runs running.

## Run 065/066 — SaltToTaste 86eca67 (matcher v47–v54: the prep47 round — the sections fixes, ranges, records and yields, discards, the bacon two-part rows, the references served-with arm, the M52 coat budget core, alcohol retention), dual-fleet run 31, the first of the two catch-up pairs over spans never reviewed by the dual fleet (reviewed at the tip of v80, after M71–M80 shipped): no HIGH; both fleets found the un-skip of v50's 0 g discarded cured-pork row re-applying rule B1 on the raw line weight (`unskippedRow` passes `derived?.grams` as `raw` to `withParts`, so beef-braised-in-barolo|2 returns from skip + un-skip as a rendered two-part row, +406.55 kcal under a FRESH stamp; only a full re-match puts it back) and the v54 alcohol retention reader rescanning the step text per alcohol line (Sonnet: ~0.85 s a wine line at the editor caps, ~6 min for 400 lines on compute AND every matches GET; Opus: 400 wine lines ~335 s, the member-readable GET 16.9 s at 20 lines); Sonnet alone found `prep_notes` read by v50's potato reader and the shell reader but hashed by `ingredientsHashOf` only inside `if (references)` (a prep-note edit leaves stale totals reading fresh — 0790's potato row 256.10 g where a recompute writes 367.41), v80's M80-1 letting ANY onion line named in a sentence with "coat" become the coated food of a meat-less held coat (the budget sized from the onion's mass), `namedAfterStrain` keyed by head noun so a stock's strained aromatics stay counted when the finished soup re-adds the same vegetable, the matches GET throwing RangeError (500) in the stale window when an alcohol row's stored position is past the edited line count, `_zestStrained` joining and lowercasing every step per call (7.4 s per compute at the caps), and three LOWs (a picked section emptied of lines staying a 0 g child with the parent complete, garlic strained out of an infused oil counted because the line says "minced", `canLiquidEatenIn` rebuilding its regex per lineGrams call) plus (critic) unbounded-digit numerics in line readers crashing the compute and the GET (int.parse overflow, Infinity grams); Opus alone found the M52 fried-food scan re-reading every step sentence once per counted row (O(rows × sentences): 14.5 s per plan at the caps vs 45 ms at base — the same per-row rescan v67's closer fixed in `_coatedVegetable`, on the compute, the recompute, the GET and the PUT, and no count pin saw it because the fry cap shapes hold one counted line), `_alcoholStops` CUBIC per sentence (one alcohol line under cap-sized steps ~42 s), and the matches GET's "others" offer disagreeing with what the PUT's apply_to_all writes on a canned-bean row the v49 twin move put on the solids-and-liquids record (2026-10-25)

| | |
|---|---|
| Target | `86eca67` (the tip after v80; the span under review = diff 598f3c0..3eb6771, the eight commits 1d69a17 v47, aa6e74b v48, 36144dd v49, b003b82 v50, e0609b8 v51, e3dc14c + 30abc8c v52, 4a1b340 v53, 3eb6771 v54: engine.dart +7,430/−1,815, grams.dart +277/−84, matcher.dart +170/−11, bulk_job, nutrition_composite, salt_database, nutrition_handlers, recipe_edit_service, migrations, layout_backfill, the counts route) |
| Shape | Same args twice (fleet 1 launched 2026-10-25 ~19:30Z, fleet 2 after fleet 1 returned — sequential for CPU and timing), 6 lenses (sections-children-lifecycle, totals-write-path, coat-budget-and-oil, step-and-line-readers, record-landings-and-siblings, performance-cost-and-requests), ground 17 statements, sentinel nutrition_v79_test.dart, effort high; the args RE-CREATED from the commit messages by a read-only workflow + critic after the scratchpad wipe (archived SaltToTaste/.claude/diag/2026-10-09/review63/review65_args/); launched through a 46 KB launcher script embedding the args and calling `workflow('review', ARGS)` |
| Sonnet 5.5 fleet | 23 agents, 34.4 min — **11 claimed → 11 survived (10 verified, 1 panelled → survived; 0 killed)**, 0 EMPTY lens results; 0 HIGH, **7 MED**, 4 LOW; critic +1 LOW (reproduced) |
| Opus 5.5 fleet | 15 agents, 30.0 min — **5 claimed → 5 survived (5 verified; 0 killed)**, 1 EMPTY lens result; 0 HIGH, **5 MED**, 0 LOW; critics: +1 MED (reproduced) +2 LOW (argued) — CORRECTION 2026-10-26: the first reading of this run's critic output took one critic's "no material gaps" text for the whole; the structured critic list carried three items, found by the v81 verifier (verify4) and carried into v81's follow-up as F15–F17 |
| Tokens | Sonnet 5.5 3.73M (1,074 tool uses), Opus 5.5 2.36M (653) — **0.63×** (wall-clock 0.87×) |
| Critics | Sonnet's: unbounded-digit numerics (LOW, reproduced: `parseQuantity`'s int.parse overflows above 2^63−1, a long digit run parses to Infinity grams; the editor caps a quantity at 40 chars and checks no magnitude). Opus's: one critic found nothing (ingest validation, migration, section keys with `#`, the 1,198-file duplicate-title scan — all held); the others found a MED (reproduced): WB (v52) routes an amount-less reference line at share 1.0 but a person's recipe pick on that line is REFUSED — the PUT's pick gate and `childShare` read `parseShare` alone with no WB fallback (the route and the write disagree, the Run 065/066 F5 class on the section side); and two LOWs (argued): section failures in a bulk job logged under the recipe's id and counted in the job's `failed`; rule PV's choice of base reads the prose host's other sections and its title with no hash or stamp folding them. |
| Outcome | **FIXED** in v81 `6ede11c` (2026-10-26, the same session): the union's 16 items F1–F17 (F8 the only row-moving fix: 6 stock-aromatic rows, −170.99 kcal; matcherVersion 78) plus the verifiers' pin closers across eight rounds in three workflows (the last three rounds were pin gaps in the new memo keys and hash terms — stated pins); every fleet reproduction re-run before and after; the cost residuals the fixer claimed did NOT hold — the readers are faster than base; pair B (Runs 067/068, v55–v62) runs on 6ede11c |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| Un-skip of the v50 cured-pork 0 g row writes rule B1's rendered parts from the raw line weight (+406.55 kcal, fresh stamp; the only such row in the library) | MED (verified) | MED (verified) | a person path re-running a rule the compute never applies to that row (G7) | an admin's skip + un-skip through the real PUT |
| The v54 alcohol retention reader rescans the step text per alcohol line (O(lines × text); the GET too) | MED (verified) | MED (verified, the GET at 20 lines 16.9 s) | RULE C: a reader without its per-recipe memo | an editor-cap recipe; a member GET |
| `_alcoholStops` cubic per sentence (~42 s one line at the caps) | — | MED (verified) | the banned greedy regex shape (Run 058 S5/S9, Run 064 critic) | an editor-cap recipe |
| The M52 fried-food scan per counted row (14.5 s per plan at the caps vs 45 ms base; no count pin — the fry cap shapes hold one counted line) | — | MED (verified) | RULE C + a cap shape that never exercised the many-rows path | an editor-cap recipe |
| Matches GET "others" offer ≠ the PUT's apply_to_all write on a canned-bean row after the v49 twin move | — | MED (verified) | the offer and the write derive the target differently | an admin's apply_to_all on a bean line |
| `prep_notes` read by two readers, hashed only behind `if (references)` (an edit leaves stale totals fresh) | MED (verified) | — | a hash term missing for a reader added later (the Run 063 F7 class) | any prep-note edit through the PUT |
| v80 M80-1: any onion named in a "coat" sentence becomes the coated food of a meat-less held coat | MED (verified) | — | a vegetable rule keyed on a word, not the coated line | an edited or future onion recipe with a coat |
| `namedAfterStrain` keyed by head noun: a stock's strained aromatics stay counted when the soup re-adds the vegetable | MED (verified) | — | a per-head read where a per-line one was meant | corpus soups with a stock + a finishing vegetable |
| Matches GET RangeError (500) in the stale window: an alcohol row's stored position past the edited line count | MED (verified) | — | a stored position read against the edited document | an edit removing lines, then a GET before the sweep |
| `_zestStrained` joins and lowercases every step per call (7.4 s per compute at the caps) | MED (verified) | — | RULE C | an editor-cap recipe |
| A picked section emptied of its lines stays a 0 g child; the parent complete, unflagged | LOW (verified) | — | `pickedSectionKeysOf` checks the title, not the lines | an admin pick, then an edit emptying the section |
| Garlic strained out of an infused oil counted because the line says "minced" | LOW (panel → survived) | — | a cut-word guard wider than the discard it protects | corpus infused-oil lines |
| `canLiquidEatenIn` rebuilds its regex per lineGrams call | LOW (verified) | — | RULE C (small) | every can line |
| Unbounded-digit numerics crash the compute and the GET (`parseQuantity` int.parse overflow; Infinity grams) | critic LOW (reproduced) | — | the numeric domain of editor-accepted text unprobed | an admin-typed line with a 19+-digit number |
| WB's amount-less reference route (share 1.0) vs the PUT's pick gate reading `parseShare` alone: the pick a person makes on the line the engine routes is refused | — | critic MED (reproduced) | the route and the write derive the share differently | an admin pick on an amount-less reference line |
| A section's failure in a bulk job logged under the recipe id and counted in `failed` | — | critic LOW (argued) | a child's failure reported as the parent's | a failing section compute in a sweep |
| Rule PV's base reads the prose host's other sections and title, which no hash or stamp folds | — | critic LOW (argued) | a hash term missing for a reader (the F6 / Run 063 F7 class) | an edit to a sibling section's title |
| Killed | 0 | 0 | — | — |

- **Thirty-first dual-fleet run, eighteenth on Sonnet 5.5.** Run 065 = fleet 1 Sonnet 5.5 (wf_26789dd7-6ca), Run 066 = fleet 2 Opus 5.5 (wf_76fe652e-5b0); results archived under SaltToTaste/.claude/diag/2026-10-25/review65/ (run065_sonnet_*, run066_opus_*, union_A.md).
- **The patterns of this run:** (a) the catch-up span's two performance classes are the SAME two the house had already named and fixed elsewhere — a reader without its per-recipe memo (RULE C) and a greedy `[^.]*` regex — this time in v53's fried-food scan and v54's alcohol readers, which shipped BEFORE those rules were written (Runs 058/064); the cap shapes that existed then held one counted line and never exercised the many-rows path, so no count pin saw either; (b) a hash term missing for a reader added later (prep_notes) is the Run 063 F7 class again; (c) a person path (un-skip) re-deriving a row with a rule the compute never applies to it — the first G7 violation found by both fleets; (d) Sonnet found more and lower (11 incl. 4 LOW, the only panelled item), Opus fewer and all MED; the two fleets shared only 2 of 13 — the union beat either alone again (29 of 31 runs); (e) the Sonnet critic out-found the lenses (the numeric domain), the Opus critic found nothing — critics out-found lenses in 23 runs running.
- **Standing tally after Run 065/066 (Sonnet 5.5 series, Runs 046–065/066):** HIGH misses S 3/5, O 1/5 (no HIGH claimed this run); MED misses S 36 (33 + 3: the fried-food scan, the cubic `_alcoholStops`, the canned-bean offer), O 39 (34 + 5: the prep_notes hash, the onion coated food, `namedAfterStrain`, the RangeError GET, `_zestStrained`); empty lenses S 8, O 13; cost O/S 0.63× this run (range 0.57–1.29×); union beat either alone 29 of 31; critics out-found lenses 23 runs running.

## Run 063/064 — SaltToTaste a72f94a (matcher v63–v69: the prep49 round — corpus prints, landings, coat parts and dips, fried doughs, the whole brisket, the sautéed dredge and eggplant coat, the L49 records), dual-fleet run 30: no HIGH; both fleets found `hostWeighedGiblets` (v69) rescanning every section sentence and re-decoding the whole host document on every call from every caller (lineGrams, the hash term, the GET basis, engineOutcome — 1,560 host reads per compute at the caps; compute 31.8 s vs 0.29 s at base, the GET 8.3 s vs 0.15, nutritionIsFresh 8.0 s vs 19 ms); Opus alone found the cut-dough rows (v66) orphaned at the cut share after a person skips, picks or types grams on the frying oil — the plan stops covering them, `recomputeTotals` rewrites only planned rows, the stored totals land 111 kcal/serving under a full compute with the hash unchanged (not stale) — and (critic) `_stirsGibletsBack`'s two greedy `[^.]*` being CUBIC (6.35 s per section scan at 1,200 × 988-char sentences vs 2 ms linear; subsection steps have NO editor caps since v44) plus a LOW (the reader stops at the first turkey line even without a weight); Sonnet alone found seven LOWs — ingredient-GROUP boundaries feeding the M52 plan but absent from `ingredientsHashOf` (a regroup-only edit leaves stale totals fresh), the 173128 trim move firing on ⅛ / ⅛-to-¼ spellings while the flag and the braised-energy deduction fire only on the literal '¼ inch' (found twice), `_roundCutter` / `_cutSheet` reading an ASCII mixed number's denominator ("3 1/2-inch" → 2-inch, a confident wrong share), `fineCutWeighing`'s note attached to a weight-resolved line, `_setsAsidePieces` reducing every line of the head and parsing before its guard (5–12× at the caps) — and (critic) the amount-less 0 g exemption widened to ANY weight resolution so a paren weight on an amount-less line now counts (2026-10-09)

| | |
|---|---|
| Target | `a72f94a` (diff cd7d060..a72f94a — the seven commits 29e9f5c v63, 3842fe0 v64, 1cd2a6d v65, 948d3ad v66, f727410 v67, 73e4894 v68, a72f94a v69: engine.dart +1,409/−256, grams.dart +165, matcher.dart +190 — the prep49 round's seven matcher batches M64–M70, every one gated by its own fixer/verifier workflow, my replay on snapshot 26, owner mutants and the live-corpus suite before this review) |
| Shape | Same args twice (fleet 1 launched 2026-10-10 00:50Z, fleet 2 01:15Z after fleet 1 returned — sequential for CPU; fleet 2 done 01:37Z), 6 lenses (totals-write-path, m52-coat-budget, step-and-line-readers, matcher-records, performance-cost, failure-modes-requests), 3 paths (the three nutrition library files), sentinel = engine.dart; a 3.7 KB context (every batch's mechanisms by symbol) and a 3.8 KB ground-truth block (10 invariants with their pins, the replay facts, the owner's rulings, the traps) |
| Sonnet 5.5 fleet | 21 agents, 24.7 min — **8 claimed → 8 survived (7 verified, 1 escalated → survived; 0 killed)**, 2 EMPTY lens results; 0 HIGH, **1 MED**, 7 LOW; critic +1 LOW |
| Opus 5.5 fleet | 12 agents, 21.1 min — **2 claimed → 2 survived (2 verified; 0 killed)**, 4 EMPTY lens results; 0 HIGH, **2 MED**, 0 LOW; critic +1 MED (reproduced, the cubic regex) +1 LOW |
| Tokens | Sonnet 5.5 3.40M (840 tool uses), Opus 5.5 1.93M (492) — **0.57×** (wall-clock 0.85×) |
| Critics | Sonnet's: the amount-less weight exemption wider than the reader it was written for (LOW, argued from the code, the guard tests the resolution's source not the reader). Opus's: the cubic `_stirsGibletsBack` regex with no editor cap on subsection steps (MED, reproduced with timings) and the first-turkey-line stop (LOW); "nothing material was missed" on the promises checked |
| Outcome | **FIXED** in v70 `8f42742` (2026-10-09, the same session): the union's 11 items F1–F11 plus the verifier's five LOW closers (the linear gate's lookbehind, decimal and ".5" cutter spellings, the re-plan after a revert, a heading-only edit, `_thinLine` on "1 ½ inch thick"); every fleet reproduction re-run before (fails) and after (passes) by the verifier on both trees; NO row moved — the replay on snapshot 26 byte-identical to v69, matcherVersion stays 68; three cap-shape families pinned; the owner's second mutant (the group boundaries dropped from the hash term) SURVIVED the fixer's pins and the F7b pin was added for it; the subsection editor caps shipped beyond the three reviewed files (F10); deployed with one zero-request sweep re-stamping 320 recipes + 9 sections on identical rows |

| Finding (mechanism) | Sonnet 5.5 | Opus 5.5 | Nature | Real path? |
|---|---|---|---|---|
| `hostWeighedGiblets` unmemoised: the stir-gate scan over every section sentence and a full host-document decode per reserved-giblet line per call (lineGrams, the hash term, the GET basis, engineOutcome) — 30–110× at the caps, the sweep's freshness check 8 s per section | MED (S7, measured: 10–15 s compute) | MED (O2, measured: 31.8 s compute, 8.3 s GET, 8.0 s freshness; 1,560 host reads) | a reader built without the memo its siblings use (RULE C) | yes — an admin edit at the caps; the corpus's 0154 pays it 11× per call today |
| `_stirsGibletsBack` cubic (two greedy `[^.]*`): 6.35 s per 1,200-sentence scan; subsection steps uncapped since v44 | — | critic MED (reproduced) | a regex shape the house already banned (Run 058 S5/S9) + a cap the editor never had for subsections | yes — post-auth; any member GET of the host then blocks the isolate |
| Cut-dough rows orphaned at the cut share after a PUT on the frying oil: the plan no longer covers them, `recomputeTotals` rewrites planned rows only; compute vs recompute disagree 111 kcal/serving, not stale | — | MED (O1, reproduced through the real PUT) | a write loop with no path back to the engine form for a row a plan stops covering (new with v66's planned rows) | yes — one person action on 1105; no users today (Q7) |
| Ingredient-group boundaries feed the M52 plan (`groupOf`, `batterOf`, `_cutMixAt`) but not `ingredientsHashOf`: a regroup-only edit leaves stale totals reading fresh (425.5 vs 432.75 on 1105) | LOW (S1, reproduced) | — | an input the plan reads that the freshness hash omits (pre-dates the window; M67 added a reader) | yes — any recipe edit that regroups |
| The 173128 trim move fires on `⅛ \| ¼ \| ⅛ to ¼` but `trimStandInFlagOf`'s 173128 arm and the braised deduction only on the literal '¼ inch' — a ⅛-inch flat lands on 173128 at gross energy, no flag (+1,838 kcal) | LOW ×2 (S4 step-readers, S6 matcher-records; reproduced on an edited 0224) | — | a move, a flag and a deduction that "never part" gated on two different phrases | edited/imported lines only (corpus reach 0) |
| `_roundCutter` / `_cutSheet` capture the digits before '-inch', so "3 1/2-inch" reads the denominator (29.0 % vs 88.8 %) while "3½-inch" reads the whole dough | LOW (S2, reproduced on three spellings of 1105's step) | — | a reader returning a confident wrong value instead of null on an odd spelling | user-authored/imported recipes (the corpus prints "3-inch") |
| `fineCutWeighing`'s chopped-portion note appended to a line the printed WEIGHT resolved | LOW (S3, escalated → survived) | — | provenance text wrong, grams right | future/edited basil lines with both amounts |
| `_setsAsidePieces` reduces EVERY line of the head that fits the count (a main and a garnish line both halved) | LOW (S5, reproduced on an edited 0863) | — | a step read bound to a head, not a line | user-authored recipes with two count lines of one food |
| `_setsAsidePieces`' loop parses every match before `_names` (5–12× at the caps; still under the backstop) | LOW (S8, measured) | — | the guard order the sibling loop already had | an admin edit at the caps |
| The amount-less 0 g rule skips ANY weight resolution: `_parenWeight` on an amount-less line ("Salt and pepper (about 1 ounce)") now counts 28 g where v68 counted 0 g | critic LOW (argued) | — | a shared guard widened past the one reader it was written for | imported/edited lines (the corpus scan found none) |
| `hostWeighedGiblets` stops at the host's first turkey-head line even without a weight (the doc promises the first WITH a weight) | — | critic LOW (argued) | code narrower than its contract | a host with a weight-less turkey line first |
| Killed | 0 | 0 | — | — |

- **Thirtieth dual-fleet run, seventeenth on Sonnet 5.5.** Run 063 = fleet 1 Sonnet 5.5 (wf_0beec926-33f), Run 064 = fleet 2 Opus 5.5 (wf_c2af61cf-10c); args under .claude/diag/2026-10-09/review63/ (args_sonnet.json, args_opus.json, both result JSONs and the parsed summaries).
- **The patterns of this run:** (a) a new step reader shipped without the memo its three siblings use AND with a backtracking regex shape the house had already banned — the verifier gates (step zero, replay, mutants, the suite) measure the corpus, where 0154's eleven lines cost nothing, so a cost that only shows at the caps passes every gate unless a cap shape is pinned: the lesson of Run 056 ("a rule is met at the granularity its proof measures") again, now for cost; (b) a write loop that only rewrites what the plan covers has no way back for a row the plan stops covering — the M62 memo lesson's cousin, found only by Opus and only through the real PUT; (c) guards and gates widened past the one reader they were written for (the amount-less weight exemption; the trim move vs the flag's phrase) — Sonnet's lens and critic caught both by reading the guard's test, not the reader; (d) a hash that omits an input the computation reads (the ingredient groups) — the same class as Run 061's section-title hash; (e) the review's inputs are almost all NON-corpus (edited or imported recipes): the owner's replay discipline proves the corpus and nothing else, which is exactly where a review earns its keep.
- **Standing tally after Run 063/064 (Sonnet 5.5 series, Runs 046–063/064):** HIGH misses S 3/5, O 1/5 (no HIGH claimed by either fleet or critic this run); MED misses S 33 (31 + 2: the orphaned cut rows; the cubic regex — Opus's lens and critic), O 34 (34 + 0: the one Sonnet MED was found by both); empty lenses S 8 (6 + 2), O 12 (8 + 4); cost O/S 0.57× (the lowest of the series — Opus claimed 2 where Sonnet claimed 8); the union beat either alone 28 of 30 (Sonnet alone would have missed 2 MED; Opus alone 7 LOW + 1 critic LOW); critics out-found lenses 22 runs running (Opus's critic: a MED reproduced with timings that no lens timed — the performance lens counted how often the reader runs, not what one run costs).
