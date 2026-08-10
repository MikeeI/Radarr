# Issue, Comment, and Pull Request Format

## Authority

`AGENTS.md` owns project identity, fork intent, branch roles, repository rules, and approval scope.
`ISSUES.md` owns `Next finding ID` and provides the compact overview of every finding.
Each `issues/ISSUE-NNN.md` is authoritative for that finding's complete current state and evidence.
`skill-fork-contribution-tracking` owns the workflow connecting these files and upstream contribution work.
`skill-maintainer-communication` owns external research quality, tone, disclosure, and publication checks.
`skill-semantic-compression-3-0` owns meaning-preserving compression of tracking content.
Current upstream contribution guides, forms, and templates override the generic external shapes below.

- Investigate before drafting or implementing.
- Let the user choose Report or Pull request mode.
- Report mode permits issues and comments but no source implementation.
- Pull request mode authorizes only the implementation scope recorded for the finding.
- Apply the contribution decision tree below; never treat its order as publication authorization.
- Show the exact current external draft and target before publication.
- Publish externally only after the user approves that exact draft and target.
- Verify source claims against the current canonical upstream branch.
- Keep fork-only tracking content out of upstream contribution diffs.

## Evidence vocabulary

Use evidence labels at the claim they qualify:

- `[O]` Observed: reproduced behavior with command, version, environment, and result.
- `[S]` Source-proven: current control flow, API ownership, or deterministic data flow proves the claim.
- `[A]` Assumed: an unverified premise is required by the claim.
- `[N]` Not measured: performance, resource, frequency, or user impact lacks measurement.

Never use one entry-wide label to upgrade weaker claims.
Never convert `[S]` behavior into `[O]` impact.
Preserve exact paths, symbols, commands, outputs, URLs, revisions, dates, and external drafts.

## Finding IDs and duplicate prevention

- IDs use `ISSUE-NNN`, start at `ISSUE-001`, have at least three digits, and remain permanent.
- `Next finding ID: ISSUE-NNN` in `ISSUES.md` is the only allocator.
- Re-read the complete current `ISSUES.md` immediately before allocating.
- Search IDs, titles, symptoms, root causes, symbols, locations, and proposed owners across `issues/`.
- Read every plausible matching issue record completely.
- Update the existing record when it already owns the root cause.
- Allocate the current ID, create its issue file, add its index row, and increment the allocator in one change.
- Never reuse, renumber, or create subsystem-, status-, session-, or contribution-specific sequences.
- External numbers and URLs belong in `Location`; they never replace the internal ID.

Issue headings and filenames use:

```text
issues/ISSUE-NNN.md
# ISSUE-NNN — <area>: <specific problem>
```

## `ISSUES.md` projection

`ISSUES.md` provides overview, not the complete research record.
Active rows project ID, title, State, Mode, Target, Priority, `Resume/Index`, and Location.
Terminal rows project ID, title, State, Mode, Target, Priority, Disposition Outcome, and Location.

The issue file is authoritative when a row disagrees with it.
Correct both in the same task; never leave a known projection mismatch.
Move terminal findings to the terminal table without changing their ID or file.

## Issue record contract

Every issue file contains these fields in this order:

```text
State: Hold | Drafted | Implementing | Ready | Published | Closed | Rejected
Mode: Report | Pull request | Undecided
Target: New issue | Issue comment | New pull request | Pull request comment | Undecided
Location: <exact external URL | Not published.>
Priority: High | Medium | Low
Confidence: High | Medium | Low
Type: <correctness | reliability | performance | maintainability | API | UI | build | test | other exact family>
Created: <YYYY-MM-DD>
Updated: <YYYY-MM-DD>
Source: `upstream/<branch>@<commit>`
```

Every issue file contains these sections:

- `Root`: one cause and the behavior it owns.
- `Reach and impact`: affected callers, users, states, frequency, and honest impact boundary.
- `Evidence`: exact source, reproduction, history, command, result, contract, or external evidence.
- `Prior art`: search coverage, relevant candidates, classifications, gaps, and target fit.
- `Direction`: smallest complete correction or ownership change.
- `Bounds`: behavior to preserve, compatibility limits, adoption cost, and excluded scope.
- `Verification`: narrowest checks that prove the proposed or implemented contract.
- `Missing`: exact publication evidence still unresolved, or `None.`.
- `Resume`: one next action and one observable completion condition, or `None.` for terminal work.

Use conditional sections only when applicable:

- `Bug reproduction` for an observed user-visible bug.
- `Performance evidence` for latency, throughput, allocation, I/O, or resource claims.
- `Shared change pressure` for duplication or ownership findings.
- `API and compatibility` for public, persisted, protocol, or migration boundaries.
- `Implementation` while Pull request mode is Implementing, Ready, Published, or Closed.
- `Draft` when an exact external issue, comment, or pull request draft exists.
- `Disposition` when upstream resolves, rejects, supersedes, merges, or closes the contribution.

## Lifecycle states

### Hold

Use Hold while any required publication evidence is missing.
Source-only claims, incomplete prior-art research, stale currentness, unverified reach, and unmeasured impact remain Hold.
`Missing` names every publication blocker; `Resume` names the single next action.

### Drafted

Use Drafted only after research, Mode, Target, and the exact external Draft are complete.
Drafted does not authorize publication.
Report mode normally moves from Drafted to Published after approved publication.
Pull request mode normally moves from Drafted to Implementing.

### Implementing

Use Implementing only for user-selected Pull request mode while the bounded source change is in progress.
Record branch, base revision, scope, commit state, push state, and focused checks under `Implementation`.

### Ready

Use Ready when the source change is complete, verified, committed, pushed, and ready for an upstream pull request.
The exact pull request Draft and Target must already exist.
Ready does not authorize publication.

### Published

Use Published only after an observable external issue, comment, or pull request exists.
Record its exact URL in `Location` immediately.
Preserve the exact published text under `Draft` or label a distinct `Published text` block when publication changed it.

### Closed

Use Closed when the external contribution or underlying problem reaches an observable terminal outcome.
Record outcome and evidence under `Disposition`; preserve the ID, history, exact location, and published text.

### Rejected

Use Rejected when investigation disproves the root cause or shows that the correction costs more than the evidenced problem.
Record the rejection evidence and retain it to prevent rediscovery.

## Required research

Before drafting or implementing:

1. Read `AGENTS.md`, `FORMAT.md`, the complete current `ISSUES.md`, and the selected issue record.
2. Confirm that no issue record owns the same observable problem or root cause.
3. Apply the complete current research contract from `skill-maintainer-communication`.
4. Record canonical upstream revision, search coverage, gaps, material candidates, classification, and target fit.
5. Verify source claims against canonical upstream, not only a personal or contribution branch.
6. Reproduce user-visible bugs before claiming `[O]` behavior.
7. Measure representative workloads before claiming meaningful performance value.
8. Inspect callers, compatibility, persistence, lifecycle, failure modes, and verification seams.
9. Label every material claim `[O]`, `[S]`, `[A]`, or `[N]` at its point of use.
10. Apply the contribution decision tree within the user's selected Mode.

A search result is only a candidate target.
A matching symbol, subsystem, or symptom does not establish common ownership.
Sibling-project behavior is a research lead and never proves target-project behavior.
Unread or unavailable plausible prior art keeps the finding on Hold.

## Finding quality gates

A finding survives only when all applicable gates pass:

- Current pain, risk, inconsistency, or repeated maintenance pressure is evidence-backed.
- One coherent root cause explains the reported behavior.
- Affected callers, users, states, or workflows are bounded and reachable.
- Existing capability does not already solve the problem.
- The proposed direction is smaller than the work, risk, or ambiguity it removes.
- Compatibility, migration, persistence, lifecycle, and verification costs are explicit.
- One focused observable check can verify the proposed contract.
- Source evidence is not inflated into observed user harm.

Reject findings based only on aesthetics, names, comments, TODOs, clone output, or generic best practice.
Reject broad cleanup, architecture campaigns, unmeasured performance claims, and speculative future use.
Use one issue record per independent root cause.

## Conditional evidence

### Bug reproduction

Observed bug claims require:

```text
Environment: <version, platform, deployment, relevant configuration>
Reproduction: <minimal deterministic steps>
Actual [O]: <observed result>
Expected: <contract-backed expected result>
```

Do not use a bug form for source-only maintainability concerns without reproduced behavior.

### Performance evidence

Meaningful performance claims require:

```text
Workload: <representative input and environment>
Baseline [O]: <command, measurements, and variance>
Candidate [O]: <command, measurements, and variance>
Guard [O]: <correctness-equivalence result>
Boundary [N|O]: <end-to-end impact and what remains unmeasured>
```

No representative measurement means no meaningful performance claim.

### Shared change pressure

Duplication or ownership findings require:

```text
Copies [S]: <count and exact live owners>
Pressure [S]: <one realistic reason the copies change together>
Drift [O|S|N]: <current divergence or honest absence>
Owner: <smallest coherent proposed owner>
Cost: <coupling and abstraction boundary>
```

Clone detectors, AST matches, text similarity, and shared names produce candidates only.
Framework wiring, DTO mirrors, provider boundaries, fixtures, migrations, generated code, and idioms are not findings by default.
Consolidation must be simpler than synchronized explicit code.

### API and compatibility

Public, persisted, protocol, or migration changes require:

```text
Callers [S]: <affected consumers>
Contract [S|O]: <current invariant>
Compatibility: <behavior that must remain>
Migration: <required action or None.>
```

## Contribution decision and target selection

Apply this decision tree:

1. Recommend a focused pull request when its implementation gate passes.
2. Otherwise recommend a comment when an existing thread owns the same problem or root cause.
3. Otherwise recommend a new issue when durable maintainer discussion is useful.
4. Otherwise keep the finding on Hold.

The decision recommends a shape; the user still selects Mode and approves publication.

### Focused pull request

The implementation gate requires:

- Pull request mode selected by the user;
- verified root cause, callers, failure modes, compatibility boundary, and bounded fix;
- no active implementation already owning the correction;
- focused checks covering every changed contract; and
- a contribution diff without fork-only tracking content.

A pull request may resolve or materially advance an existing issue without a duplicate issue.

### Existing issue comment

Comment only when the thread owns the same problem or root cause and new evidence advances diagnosis or resolution.
A useful comment adds a fact, reproduction, source anchor, measurement, verified fix, or necessary scoped question.
Similar symptoms alone do not justify a comment.
Use a distinct record for a distinct root cause.

### Existing pull request comment

Comment only when the current diff changes the exact lifecycle, function, invariant, or owner involved.
Add actionable evidence and state when it does not request scope expansion.
Never redirect an unrelated pull request.

### New issue

Open a new issue only when no thread owns the same problem or root cause and durable discussion is useful.
Use one issue per independent root cause.

### Hold without publication

Keep Hold while currentness, reach, prior art, impact, target, or correction value remains unresolved.
State the exact gap in `Missing` and the next bounded action in `Resume`.

## Resume contract

Every nonterminal record contains one index projection and one current continuation action:

```text
Index: <2–6 word action summary>
Next: <single bounded action>
Done when: <observable evidence that completes it>
```

`ISSUES.md/Next` must equal `Resume/Index` exactly.
Replace `Resume` after completing the action; do not accumulate a task log.
Re-check the source and external target before relying on a stale Resume action.
Terminal records use `Index: —`, `Next: None.`, and `Done when: None.`.

## Draft contract

[Showing lines 1-300 of 491. Use :301 to continue]