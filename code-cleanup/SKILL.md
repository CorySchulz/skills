---
name: code-cleanup
description: Quality-focused pass that makes code smaller, plainer and easier to change without changing what it does. Use this skill whenever the user asks to "clean up the code", "simplify this", "refactor for readability", "remove dead code", "reduce duplication", "make this more maintainable", "review the architecture", "are we using good patterns here", or asks for a "code cleanup", "simplification pass" or "quality pass", even when they don't say the word cleanup. Not for finding bugs or security issues; that is deep-review.
argument-hint: "[files, directories, 'recent changes', a branch, or 'report only']"
allowed-tools: Read, Grep, Glob, Edit, Write, Agent, Bash
---

# Code Cleanup

Make the code in scope smaller, plainer and easier to change, **without changing what it does**. The output is a set of small, behavior-preserving commits plus a short changelog, and a separate list of anything that needs a decision first.

Scope requested: $ARGUMENTS

If the scope includes "report only" (or "plan only", "don't change anything"), stop after Phase 3 and deliver the plan instead of commits.

## The one rule

**Every cleanup is a subtraction.** It deletes code, merges copies into one, removes a layer, or drops work done twice. When it's done there is less code and fewer ideas a reader has to hold in their head.

If a proposed change adds an abstraction, an interface, a config option, a base class, a factory, a registry, a "manager", a generic helper or a new file, and it does **not** replace two or more existing things that go away in the same commit, it is not a cleanup. Reject it, however elegant it sounds.

**The one exception: a helper that replaces a comment.** A function that is hard to follow is usually hard because it does several things in a row, and the author left comments marking where each one starts (`// validate the input`, `// build the query`). Pulling such a block into a function named for what the comment said is allowed, because the comment goes away and the reader holds fewer things at once. The test is strict:

- the block had a comment or an equally obvious seam (a blank line and a new set of variables);
- the new name says at least as much as the comment did;
- the helper has one caller, and the parent function now reads top to bottom without jumping around.

Splitting a function that already reads fine, or extracting a block nobody labeled, is not this exception. It's scattering, and it fails the rule.

**The maintainability test.** For every candidate, name the next likely change in this area and count the places it has to touch before and after. A cleanup that doesn't lower that count, or the number of ideas a reader needs to hold, is cosmetic, whatever it removes. This is the number that matters most in synthesis.

Good code here is boring code: direct calls, plain data, one obvious place for each idea, names that say what things are. The aim is a codebase that a new person (or a new agent) can read top to bottom and change safely a year from now.

## How this relates to deep-review and /simplify

`deep-review` and `code-cleanup` share their machinery: scope detection, agent fan-out, the Codex rules and Opus verification. Their goals are opposite.

| | deep-review | code-cleanup |
|---|---|---|
| Looks for | Bugs, security, risks, design flaws | Code that can be deleted, merged, flattened or made readable |
| A finding is | A failure scenario | A subtraction that preserves behavior |
| Verifier's job | Try to refute the bug | Prove nothing changes: every caller, every reference |
| Output | A report, no edits | Commits, a changelog, a "needs a decision" list |
| Success | Real bugs surfaced | Less code, fewer concepts, all tests green |

Bugs and security issues found during a cleanup are **never fixed in a cleanup commit**. Put them on a separate list at the end for `deep-review` or a fix. That keeps every cleanup commit safe to revert on its own, and keeps reviewers from drifting into bug-hunting, which is a different job with different machinery.

The built-in `/simplify` is the lightweight cousin. It runs four angle agents over the current diff only (reuse, simplification, efficiency, altitude), then fixes what they find in place: no evidence pack, no equivalence proof, no per-change commits, no architecture pass. Use it for a quick tidy of a small diff. Use this skill when the scope is a feature or larger, when the user wants the architecture and patterns looked at, or when the changes need to be provably safe. Its four angles are folded into "What qualifies" below, so nothing it catches is missed here.

## What qualifies

### Dead code
Functions, methods, exports, types, constants, routes, queries, flags, feature toggles, locale keys, CSS classes, fixtures and branches that nothing reaches.

```js
// before: the 'org' branch is unreachable since routes became site-only
function screenScope(route) {
  if (route.meta.org) return orgScope(route)   // no route sets meta.org any more
  return siteScope(route)
}
// after
function screenScope(route) {
  return siteScope(route)
}
```

Check the branch condition too: a condition that can't be true in practice is dead even when the code still compiles.

### Duplication that agrees
The same logic written in more than one place, where the copies currently agree. Merge them into the one module that owns the idea, and delete the rest.

```go
// before: four handlers each decide which theme serves a page
themeID := site.LiveThemeID
if preview != nil && preview.ThemeID != uuid.Nil { themeID = preview.ThemeID }
// ...repeated in host/page.go, host/asset.go, api/preview.go, worker/purge.go

// after: one function in the package that owns serving, called from all four
themeID := host.LiveTheme(site, preview)
```

Two copies that differ are not duplication until you know why they differ (see "Traps").

### Reinvention of something the codebase already has
New code that does what an existing helper, query or component already does, usually because the author didn't know it was there. Replace it with a call to the existing one and delete the copy. Never resolve this by writing a third, "better" version: the existing home wins unless it is itself a cleanup candidate.

### Derivable state
A field, variable or store entry that can always be computed from data that is already there: a `count` next to the list it counts, an `isEmpty` flag, a total that is summed on every write. Compute it where it's used and delete the stored copy. Two values that must agree are one more thing to keep in sync, and the stale one is a bug waiting to happen. A deliberate cache with a measured reason is the exception, and removing one is a decision, not a cleanup.

### Pass-through layers
Wrappers, adapters, helpers or interfaces that add a name but no behavior: a function that only calls another function with the same arguments, or an interface with exactly one implementation and no test double. Inline them.

```ts
// before
export function getSite(id: string) { return api.sites.get(id) }
// after: callers use api.sites.get(id) directly
```

### Work done twice
The same check, lookup, validation or conversion done at two layers. Keep it at the boundary that owns it and delete the other.

```go
// before: the resolver authorizes, then the service authorizes again
site, err := httpx.ResolveHandleOrID(r, p, store)   // checks scope
svc.Update(ctx, p, site, req)                        // checks the same scope
// after: the resolver only resolves; the service, which owns the rule, authorizes
```

### Special cases at the wrong altitude
The same special case handled by every caller (a nil check, a default, a unit conversion) when the thing they call could handle it once. Move it down into the mechanism that owns it and delete the copies above. A pile of special cases layered on shared code is a sign the shared code is doing too little.

```go
// before: every caller of Render guards against a missing layout
if page.Layout == "" { page.Layout = "default" }
html, err := Render(page)
// ...same guard in handler/page.go, handler/preview.go, worker/export.go

// after: Render applies the default; the three guards go away
html, err := Render(page)
```

This is the one place "make the general thing do more" is allowed, and only because it deletes more than it adds. If the mechanism gains a branch and no caller loses one, it's generalizing, and it fails the rule.

### Abstractions that never paid off
Options nobody sets, parameters every caller passes the same value for, generic types used with one type, plugin points with one plugin, strategy objects with one strategy, "future-proofing" for a future that didn't come. Collapse them to the one case that exists.

```js
// before
function formatPrice(amount, { currency = 'USD', locale = 'en-US', style = 'currency' } = {}) { ... }
// every call site: formatPrice(x)
// after
function formatPrice(amount) { ... }   // USD, en-US; add a parameter the day a caller needs one
```

### Stale words
Comments, docs, READMEs and planning cards that describe code that no longer exists or now works differently. Fix or delete them in the same commit as the code they describe. Planning cards in a `constellation/` folder are edited through the Constellation tools (`append_note`, `edit_section`), never by hand: a hand-edited card feeds bad data to every agent that loads the plan later.

### Tangled control flow
Deep nesting, flag variables and convoluted conditionals that a guard clause or an early return would make flat. Flatten in place first. If the function is still hard to follow afterwards, the one exception above applies: a helper per labeled block, named for what the label said.

```js
// before
function publish(site, theme) {
  if (site) {
    if (theme.status === 'ready') {
      // ...twenty lines...
    } else {
      throw new Error('theme not ready')
    }
  } else {
    throw new Error('no site')
  }
}
// after
function publish(site, theme) {
  if (!site) throw new Error('no site')
  if (theme.status !== 'ready') throw new Error('theme not ready')
  // ...twenty lines...
}
```

## What doesn't qualify

- **Cosmetic renames, reformatting and style preferences.** A linter's job, or nobody's. (A name that makes readers misread the code is different; see Perspective D.)
- **"This could be more generic / reusable / extensible."** Generalizing is adding.
- **Splitting a readable function** into many small ones. Length alone isn't a problem; scattering a story across helpers often is. The one exception covers functions that are hard to follow, not long ones.
- **New layers "for separation of concerns"** when the concern has one caller and fits on one screen.
- **Swapping one working pattern for another** you prefer (callbacks → events, classes → functions) without removing anything.
- **Behavior changes, however small**: error messages, ordering, logging, timing, defaults. Those are features or fixes, not cleanups.
- **Performance work that isn't duplication.** Running independent calls in parallel, moving work off a hot path, fixing a closure that pins memory. Those change timing or add code. Deleting a repeated query is a cleanup; parallelizing two different ones is a fix. Write the fixes down for the side list.
- **Bugs and security issues.** Write them down; don't fix them here.

## Over-engineering: what to look for, and what never to introduce

Agents, and Codex especially, tend to answer "make this cleaner" by building structure. Watch for these in the existing code (as things to remove) and in every proposal (as things to reject):

- An interface or abstract class with one implementation, created "for testability" when the tests don't use a double.
- A factory, builder, registry or dependency-injection container wrapping construction that is one line.
- A config option, environment variable or feature flag with one value ever used.
- A generic helper (`withRetry`, `safeCall`, `createHandler`) that wraps two call sites and hides what each one does.
- A "utils" or "common" module that collects unrelated functions so they have a home.
- Layers that convert the same data between near-identical shapes: DTO → model → view model → props, each with the same fields.
- Events or pub/sub used between two modules that could call each other directly.
- Error wrapping that adds no context (`fmt.Errorf("error: %w", err)`, `catch (e) { throw e }`).
- A state machine, plugin system or rules engine for a handful of fixed cases.

Three similar lines are better than a premature abstraction. A good abstraction is one you can delete by inlining it, and doing so makes the code **worse**. If inlining would make it better, inline it.

## Determine scope

Interpret the requested scope the same way `deep-review` does:

- **Files or directories**: those files and their immediate collaborators (callers, imports, interfaces they implement).
- **"recent work" / a branch**: the diff against the base branch (`git merge-base HEAD origin/<trunk>`; on release-branch repos the trunk is the current `release/x.y.z`), plus the files around it. Cleanups may touch surrounding code, but flag which ones are outside the diff.
- **"full project" / no arguments**: start from entry points and map the module graph, then work one subsystem at a time.

Skip generated and vendored code: `dist/`, `build/`, `node_modules/`, `vendor/`, lock files, generated query code (sqlc, protobuf), minified bundles. Clean up the **source** that generates them, then regenerate.

Read the project's CLAUDE.md, README and lint config first. "Simpler" means simpler **in this codebase's idiom**: a cleanup that makes one module look unlike its siblings is not a cleanup.

## Calibrate depth to scope

| Scope | Phase 1 map | Reviewers | Codex finders | Verification | Apply |
|---|---|---|---|---|---|
| **Small** (1–5 files) | Skip; read the files yourself | None. Work perspectives A–D yourself | Skip | You do the reference sweep. Opus for any deletion whose callers aren't obvious | One Opus agent with the approved list. A one-line change you can make yourself |
| **Medium** (a feature, a directory, a week of work) | One Sonnet agent per subsystem | One Opus agent per perspective, scoped to the area | C1 sweep | Every candidate, Opus | Codex or Opus, by fit |
| **Large** (a whole app or monorepo) | One Sonnet agent per subsystem | Every perspective × every subsystem | C1 sweep per subsystem, plus C2 tracing | Every candidate, Opus | One applier per subsystem, merged one at a time |

Many agents are fine and often right on a large scope. Give each agent a lens **and** a territory (e.g. "duplication in `server/internal/host` and `server/internal/api`"), so they don't all read the same files the same way. Eight agents on one file is waste: match the machinery to the job.

## Delegation model

| Job | Who | Model |
|---|---|---|
| Phase 1: map the code | subagents | `sonnet` (or `haiku` for pure search) |
| Phase 2: perspective reviewers | subagents, one per perspective × area | `opus` |
| Phase 2: mechanical finders | Codex | Codex |
| Synthesis: pick, merge, order | **you** | — |
| Phase 3: verify equivalence | subagents, one per candidate | **`opus`, always** |
| Phase 4: apply | Codex (backend, mechanical) or Opus (UI, taste) | — |
| Phase 5: diff review | subagent | `opus` |

Always pin the model explicitly on every dispatch. You stay out of the editor except for one-line changes: the orchestrator's job is judgment, and an agent with the approved list makes a cleaner commit than a session that is also holding the whole review in its head.

Rules that do not bend:
1. **Reviewers propose, you decide.** Reviewers return candidates: location, what goes away, what replaces it if anything, rough lines removed, and the concrete cost of leaving it (what stays duplicated, what the next change has to touch). They don't decide what gets done.
2. **Never accept a candidate about code you haven't read.** Agent output tells you where to look, never what to conclude.
3. **The verifier is never the agent that proposed the candidate**, and never sees your reasoning for liking it.

## Phase 1: Map the code

For medium and large scopes, dispatch Sonnet agents (one per subsystem) to return **facts, not opinions**:

- **Structure**: modules, what each owns, who calls whom, entry points.
- **Conventions**: the CLAUDE.md, README and lint rules that bear on style and structure, quoted with `file:line`.
- **History**: for hot spots, `git log -L` / `git blame`. A block introduced by `fix: …` is load-bearing; a block introduced by `initial scaffold` may not be. Note any code whose last commit says "temporary", "compat", "migration" or "remove after".
- **Reference sweep**: symbols with zero or one reference, near-identical blocks (same shape, renamed variables), files imported from only one place.

This becomes the evidence pack every reviewer receives.

## Phase 2: Perspective reviewers

Dispatch in parallel, each pinned to `opus`, each with the evidence pack, its checklist and this skill's "The one rule", "What qualifies", "What doesn't qualify" and "Over-engineering" sections pasted in. Have each adapt to the language: unused exports in TS, interface-with-one-impl in Go, `**kwargs` pass-through in Python, needless `Box<dyn>` in Rust, and so on.

### Perspective A: Architecture and patterns (macro)
Zoom out and judge the shape of the system. The question is never "is this designed to grow?" It is "is this the smallest shape that does the job, and would the next change land in one place?"

- **Ownership.** Does each module own one coherent idea? Where does an idea live in two places, or two ideas share one place?
- **Dependency direction.** Do dependencies point one way? Look for cycles, a low-level module importing a high-level one, and a module reaching into another's internals instead of going through its interface.
- **Where state lives.** For each piece of state, who creates it, who mutates it, who reads it? State kept in two places that must agree, or mutated from outside the module that owns it, is a merge candidate.
- **Data shape.** Follow a value from the boundary to where it's used. Each time it changes shape (DTO → model → view model → props), ask whether the shape it arrived in would have done.
- **Side effects.** Are I/O and mutation separated from pure computation, or threaded through everything? Separation that removes duplicate I/O or lets a function drop a parameter is a cleanup; separation for its own sake is not.
- **Patterns.** Which are in use (stores, services, handlers, events, DI), and are they applied consistently? A pattern used once is a candidate to remove; a pattern used inconsistently is a candidate to make uniform **by deleting the odd ones out**, not by adding a framework.
- **Layers.** Between a request and the database (or a click and the store), does each layer do something?
- **The next feature.** Where would it slot in? If the answer is "in three places", there's duplication to merge.

Architecture findings often aren't mechanical. Ones that move a boundary between modules go to the **Needs a decision** list with a short write-up (what moves where, what it removes, what it risks). They don't go into commits without the user's approval.

### Perspective B: Duplication and dead code
- Every repeated block, query, validation, mapping or constant.
- New code that re-implements a helper, query or component the codebase already has. Grep the shared and utility modules and the files adjacent to the change, and name the existing one to call instead.
- Every symbol, route, query, flag, locale key and branch with no live reference.
- Parallel implementations of the same rule in two languages or packages (server and client, engine and server). Pick the owner.

### Perspective C: Simplicity and over-engineering
- Everything in the "Over-engineering" list above.
- Parameters, options and generics with one used value.
- State that is derivable from other state, and the same special case repeated across callers that the callee could own.
- Conversions between near-identical shapes.
- Error handling that wraps without adding context, or catches only to rethrow.
- Control flow that an early return would flatten.

### Perspective D: Consistency and readability
This is the readability perspective, so it runs on every medium and large scope. On small scopes, work it yourself.
- Places that do the same thing differently for no reason. Make the minority match the majority **only where that removes code or a concept**.
- Functions that are hard to follow. Flatten first (guard clauses, early returns). Where that isn't enough, propose the one exception: a helper per labeled block, and say what the label was.
- Names that mislead (a `get` that writes, a `user` that is an organization). Rename only when the name causes misreads, and only with every reference updated in the same commit.
- Comments that restate the code, or contradict it.

### Codex finders
Codex is good at exhaustive, mechanical sweeps and poor at structural judgment. Dispatch it read-only for:
- **C1, sweep**: unreferenced symbols, near-duplicate blocks, single-implementation interfaces, single-caller wrappers.
- **C2, targeted tracing** (after synthesis, when you can name a target, with `--effort xhigh`): "every reference to `X`, including by string name, reflection, templates, fixtures and tests". This is the best use of Codex in a cleanup.

Dispatch with the `codex:codex-rescue` subagent:

```
Agent(
  subagent_type: 'codex:codex-rescue',
  prompt: '--fresh --wait <task>. Read-only: do not modify, create or delete any file.'
)
```

- `--fresh` is required. Without it, parallel Codex agents can resume into each other's thread, and a C2 prompt phrased like "dig deeper into X" resumes the C1 thread on its own.
- The read-only sentence is required. The rescue subagent adds `--write` by default and only drops it when the prompt asks for read-only or review work.

**Never ask Codex how the code should be structured.** It answers with factories and layers. Strip any Codex recommendation that adds structure. If it found something real to delete, keep the deletion and write the change yourself.

## Traps (the cleanup version of "what not to report")

Warn every reviewer about these, and check each candidate against them yourself:

- **Looks dead, isn't.** Code reached by name, not by import: route tables, template names, string-keyed registries, reflection, dependency injection, CLI flags, cron and job kinds, database rows that name a handler, migrations, fixtures, feature flags flipped in another repo, public API or npm exports used by other packages. Search for the **string**, not just the symbol.
- **Looks duplicated, differs on purpose.** Two copies that are 95% alike usually differ in the 5% for a reason. Diff them line by line and check `git log -L` on each. A `fix:` on one copy means the difference is probably the point; merging them would reintroduce the bug in the other.
- **Compatibility paths.** Code that handles old data, old clients or a migration in progress. It may be removable, but only after confirming no such data or client remains. That's a decision, not a cleanup.
- **Test-only seams.** An interface with one production implementation and a test double is not over-engineering if the tests rely on it.
- **Intentional redundancy.** Defense-in-depth checks (a security check at both the edge and the service) may be deliberate. Look for a comment or a decision record before removing one.
- **Public surface.** Exported names in a published package are an API. Removing one is a breaking change, not a cleanup.
- **Looks like a readability win, is a scatter.** An extraction that leaves the reader jumping between the parent and three helpers to follow one story made the code worse. The one exception is for blocks the author already labeled, not for any long function.

## Synthesis (you)

When reviewers return:
1. Merge duplicates. Two perspectives flagging the same code is corroboration.
2. Open the cited code for every candidate you keep.
3. Throw out anything that adds structure without removing more, anything in "What doesn't qualify", and anything that hits a trap.
4. Rate each survivor:
   - **Payoff**: run the maintainability test. How many places does the next likely change touch before and after? Then lines removed and concepts removed.
   - **Effort**: *Trivial* (a few lines, one file), *Contained* (one or two functions, callers unaffected), *Refactor* (several files or a changed signature: mechanical but it spreads), *Needs a decision* (moves a boundary, or the right shape isn't obvious).
5. Order: high payoff and low effort first. **Needs a decision** items go to their own list and are not applied without the user's go-ahead.

Payoff is decided here and only here. The verifier in Phase 3 is not asked whether a change is worth doing; mixing that into its score would let enthusiasm for a big win paper over a reference it couldn't trace.

## Phase 3: Verify equivalence

One Opus agent per candidate, in parallel. Give it the candidate (what goes away, what replaces it), the files and the repo, but **not your reasoning for liking it**. Ask it to **prove the change preserves behavior**, or show that it doesn't:

- List every reference: imports, call sites, and string or name references (routes, templates, registries, fixtures, tests, docs, other packages in the repo).
- For merges: diff the copies and explain every difference. Is each difference dead, or does it matter?
- For removed layers or checks: show that the remaining layer does everything the removed one did, on every path.
- For extractions under the one exception: confirm the block was labeled, the helper has one caller, the name says at least what the label said, and the parent now reads top to bottom.
- Name the tests that cover the behavior. If none do, say so.

Score 0–100 for "this change preserves behavior", and nothing else:

- **0**: it changes behavior, or the code is reached in a way the candidate missed.
- **25**: probably equivalent, but at least one reference or difference couldn't be accounted for.
- **50**: equivalent on every path traced, but some path couldn't be fully traced (dynamic dispatch, string-keyed lookup, another package) or no test covers the behavior.
- **75**: equivalent, every reference accounted for, and either a test covers it or the diff is checkable by reading.
- **100**: certain. Every reference accounted for, tests cover the behavior, and the diff can be checked by eye.

Gate: apply **≥ 75**. **50–74** only if the change is Trivial **and** you close the gap yourself (trace the untraced path, or run the test). **Codex-sourced** candidates need **≥ 90**, because Codex over-claims. Anything below is dropped. Dropped means dropped: don't mention it in passing, and don't re-scope it to sneak it back in.

A verifier that finds the code **is** reached, or the copies differ on purpose, may have found a bug or an undocumented rule. Note that on the bug list or as a comment-worthy fact. Don't act on it in this pass.

## Phase 4: Apply

On a branch (or worktree) off the trunk, never the trunk itself. On release-branch repos that means a `feat/cleanup-<area>` branch off the current `release/x.y.z`, with a PR back into it; never `main`. Create the branch or worktree **before** dispatching the applier, since Codex works in whatever directory it is handed.

- **One commit per cleanup**, with a message that says what went away and why it's safe (e.g. "server: one theme lookup (host.LiveTheme) replaces four copies").
- Update the comments, docs and planning cards that describe the changed code in the same commit (cards through the Constellation tools).
- Regenerate generated code after changing its source (queries, schemas).
- After each commit, or each small group of related Trivial commits, run the tests for the affected packages. Run the full suite, build and typecheck at the end.
- A cleanup that breaks a test is reverted, not "fixed forward". A broken test means the equivalence proof was wrong.

Use Codex for mechanical backend work (deletions, merges, Go and SQL) and Opus for anything where taste matters (UI components, CSS, naming across a public surface). Codex appliers go through the rescue subagent with `--fresh --wait` and the write default left on. Give the applier the exact list of approved cleanups and nothing else. Tell it: no additional changes, no new helpers beyond those listed, no renames beyond those listed.

## Phase 5: Review the diff

One Opus agent reviews the combined diff with one question: **did any behavior change?** Secondary checks:
- Was anything added that isn't on the approved list?
- Did a "merge" introduce a new abstraction rather than reuse an existing home?
- Did an extraction add more than it removed, or leave the parent harder to follow than before?
- Are there stale comments or docs left pointing at the old code?

The diff should be mostly red. If the added lines approach the removed lines, look hard at why.

## Report

Keep it short. Sections:

1. **Changelog**: one plain-language line per cleanup, with its commit. Group by area.
2. **Net change**: lines removed vs added, files deleted, concepts removed (e.g. "four theme-lookup copies → one"), and for the biggest items what the next change in that area now touches.
3. **Needs a decision**: architecture moves and anything else that changes a boundary. For each: what moves where, what it removes, what it risks, the effort. Phrase it as a choice for the user.
4. **Bugs, security and performance issues found along the way** (if any): location and the failure scenario or the wasted work, flagged for `deep-review` or a fix. Not fixed here.
5. **Test results**: what ran and that it passed (or what failed, verbatim).

Skip a section with nothing in it. A short report on clean code is a successful cleanup. Never invent work to fill the template.

## Principles

- **Subtract.** If you can't say what goes away, it isn't a cleanup.
- **Same behavior, less code.** Equivalence is proven, not felt.
- **One home per idea.** When two places know the same thing, one of them should stop knowing it.
- **Readability is checkable.** A helper replaces a label; a flattening removes nesting. If you can't point at what the reader no longer has to hold, it's taste, not cleanup.
- **Boring beats clever.** Direct calls, plain data, obvious names.
- **The codebase's idiom wins.** Simpler means simpler here, not simpler in your favorite style.
- **Small, revertible steps.** One idea per commit.
- **Decisions are the user's.** Mechanical subtractions can be done; boundary moves get proposed.
