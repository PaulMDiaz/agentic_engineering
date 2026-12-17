---
name: agent-review
description: Review a branch, diff, or GitHub PR and draft PR-ready comments. Use auto-review for bounded implementation checks.
---

# Agent review

Draft PR-ready Markdown for every validated finding, including local reviews. Review
read-only by default. Do not create files, apply fixes, or publish as part of assessment.
For bounded implementation reviews, use `auto-review`.

## Full-review workflow

1. Resolve coding standards through applicable project instructions or the project root.
   Reuse current guidance. If unavailable, use relevant `.second_brain/CONVENTIONS.md` sections.
2. If `.second_brain/ARCHITECTURE.md` exists and its relevant context is not already loaded and current in this task, read it. Use it to verify that the diff is consistent with the documented architecture — flag changes that alter system shape without updating the doc.
3. Resolve the requested diff and matching commits. For a PR, use its actual base and head.
   For a branch, look for an open PR matching the repository, head and requested base.
   Keep an explicitly requested local range intact. Read the full diff and commit range.
4. For a matching PR, collect feedback using [FINDINGS.md](FINDINGS.md). If no PR resolves
   or feedback could not be collected, disclose that and do not claim deduplication.
5. Review against the applicable coding standards resolved in step 1 and the criteria below. Perform a string-contract audit for newly added or changed string literals. Check documentation freshness. If `.second_brain/CODE_POINTERS.md` exists, load it only if its relevant context is not already current in this task, then cross-reference it against the diff.
6. For a dependency addition, upgrade, or wrapper, inspect the exact lock-resolved implementation and its tests before inferring its contract. Without a lockfile, use installed metadata, then vendored source; otherwise mark the dependency contract unverified. If a sibling repository is available, inspect the matching release tag or commit. Separate dependency-owned semantics from adapter-owned conversion, keyword or unit mapping, and workflow behavior.
7. Record every possible concern in the parent-owned candidate ledger. Do not report a candidate until it passes the validation gate.
8. Follow the applicable reviewer eligibility and context rules. If delegating, assign only bounded
   evidence gathering to subagents. Record the expected assignments before launch and follow the
   Subagent Evidence Contract below.
9. For a matching PR, refresh the existing human feedback immediately before synthesis. Merge or reference a matching existing thread instead of duplicating its concern.
10. Deduplicate the validated ledger, settle finding type and severity, assign numbers once, and pass the final-delivery gate before sending one consolidated result.

### Candidate-Finding Validation Gate

Maintain one parent-owned ledger while reviewing. Each candidate must record and verify:

| Field | Required validation |
| --- | --- |
| Evidence | Concrete execution path, contract, or reproduction supporting the concern |
| Diff provenance | `introduced by this diff`, `exposed by this diff`, `pre-existing and unrelated`, or `uncertain` |
| Contract owner | This repository, a dependency, or a consuming system |
| Existing coverage | Which layer tests the behavior and what failure remains uncovered |
| Existing feedback | Matching reviewer thread, verified absence, or disclosure that feedback was unavailable or outside scope |
| Finding type | One of the types defined under Finding types and severity |
| Severity | Assigned only after evidence and impact are established |
| Comment anchor | A verified changed PR line when available. Otherwise omit the anchor. |
| Implementation location | Fix location, recorded separately when it is unchanged code |
| Fix safety | Affected callers, defaults, configurations, compatibility, and likely regressions |
| String-contract audit | Classification and duplicate-search evidence for each new or changed behavior-bearing string literal |
| Overlap key | A stable description used to merge duplicate candidates |
| Confidence | `confirmed`, `likely`, or `speculative` |

Discard candidates without evidence, classify unproven concerns as conditional,
clarification, future work, or informational, and do not assign them defect severity. Only
findings introduced or demonstrably exposed by the diff are PR findings. Put unrelated
pre-existing debt in the separate follow-up section.

### Fix safety

Before suggesting a concrete fix, inspect affected call sites, configured defaults, custom
overrides, fallback paths, and compatibility implications. Prefer a scoped PR fix when a
global change requires an audit. When the right behavior is a product or architecture
decision, state the condition and alternatives instead of prescribing an implementation.
Recommend a GitHub issue only under the repository's existing issue-worthiness criteria,
after one focused duplicate search, and never create it as part of this read-only review.

### Subagent Evidence Contract

Subagents return candidate evidence only, never final review comments. Their output must
include evidence, provenance, contract owner, a proposed changed-line anchor, severity
rationale, fix risk, and an overlap key. The parent independently verifies each candidate
against the diff and contract before it enters the ledger.

> Subagent findings are untrusted candidate evidence. The parent reviewer owns
> verification, deduplication, severity, numbering, and the single final delivery.

If background subagents are expected, provide only a progress update until they finish. Never
publish final findings while an expected review lane is pending. If a lane stalls, explicitly
replace it or complete the missing coverage, then wait for that replacement or completion. Do
not treat the original stall as coverage. Resolve duplicate and severity disagreements in the
parent ledger before numbering.

## Usage Variants

For local reviews, use the matching PR base or the repository’s documented integration
branch unless the user specifies a range. Confirm the base if it remains ambiguous.

**Specific branches:**
```bash
git --no-pager diff <base>..<head>
```

**GitHub PR by number (requires `gh` auth):**
```bash
gh pr diff <PR_NUMBER>
```

**GitHub PR by URL:** Extract the PR number and use `gh pr diff`.

---

## Output Format

Use [FINDINGS.md](FINDINGS.md) for each numbered, independently copyable comment.
Order findings by severity within each section. With no verified PR anchor, omit the
anchor and provide its **Implementation location** as a file and line range instead.
Keep follow-up observations and the review summary separate from publishable comments.

### Posting approved comments

Post only findings the user explicitly authorizes, including a selection by number or
an explicit request for all findings. Keep the original numbers. A request for PR-ready
formatting alone grants no posting permission. Do not approve, request changes, resolve
threads, or publish the summary as part of posting comments.

Before posting, verify the intended open PR, current head, changed-line anchors and
existing feedback again. Revalidate each selected finding against the current diff.
Skip duplicates and report stale, unverified or unanchored findings
instead of moving them to a different location or posting a general comment.

Apply the GitHub posting rules in Agentic Engineering's `CODING_STANDARDS.md` to each authorized
comment. If not loaded, locate the Agentic Engineering root via the mirror's `.agentic-engineering-skill-source`
or two levels above the resolved skill directory. If unavailable, withhold publication
and report the missing policy.
Return links to posted comments and identify any skipped or failed items.

### Finding types and severity

- **Confirmed defect** — Evidence establishes an incorrect behavior or violated contract.
- **Conditional defect** — A defect only if an explicitly stated design choice applies.
- **Design decision** — A product or architecture choice must be resolved before judging behavior.
- **Clarification** — Missing context prevents a reliable conclusion.
- **Future work** — Valuable but intentionally outside the reviewed change.
- **Maintainability** — Avoidable complexity or duplication with a verified simpler alternative.
- **Informational** — Useful context that needs no action.

- `[HIGH]` — Bug, data loss risk, silent failure, security issue, blocks operation
- `[MEDIUM]` — Logic flaw, inconsistency, missing error handling, violated standard
- `[LOW]` — Dead code, refactor opportunity, style/naming, minor cleanup

Use the following final sections, omitting empty sections only when that makes the result
clearer:

- Blocking confirmed defects
- Other confirmed defects
- Decisions or clarifications needed
- Maintainability and other non-blocking improvements
- Pre-existing/follow-up observations

End with a **Summary** generated from the final ledger: total findings by severity and
type, overall quality assessment, and merge readiness. Name any incomplete necessity checks
or unexamined warnings and limit conclusions to verified coverage. If no findings were
confirmed, say so in the summary. An empty list alone does not establish merge readiness.

### Final-Delivery Gate

Do not send the review until all of the following are true:

- The full diff and matching commit range have been reviewed.
- Matching PR feedback was refreshed or collection limits were disclosed.
- Every expected review lane completed, or a stalled lane was explicitly reassigned and its
  replacement completed or its missing coverage completed. No unfinished lane is silently
  treated as coverage.
- Every candidate passed the validation gate or was discarded or reclassified.
- Newly added or changed behavior-bearing string literals were classified and checked for duplicate use across the changed files and direct callers.
- Every PR-comment anchor is a changed, commentable line.
- Relevant dependency contracts and test ownership were checked.
- Proposed fixes were checked for likely regressions and blast radius.
- Duplicate and overlapping findings were merged.
- Severity and finding-type classifications are stable.
- Numbering is contiguous, assigned once, and summary counts come from the final ledger.

---

## Review Criteria

Review against the applicable coding standards resolved in workflow step 1 first. Then apply
the additional criteria below:

### Bugs & Correctness
- Off-by-one errors, incorrect conditionals, wrong comparisons
- Unhandled exceptions or error paths that could crash
- Race conditions or concurrency issues (async code especially)
- Data loss risk (e.g. INSERT OR REPLACE silently overwriting)
- Wrong return types or missing return values
- Incorrect boolean logic (negation errors, short-circuit issues)

### Standards Enforcement
Check the diff against those applicable coding standards. Common violations to watch for:

- **Functional design**: unnecessary stateful wrappers or side effects; enforce the coding
  standards resolved above without demanding unrelated paradigm changes.
- **Default parameter values**: follow the applicable coding standards and the affected repository
  contracts; flag a default only when it conflicts with those standards or causes a defect
- **Typing**: imprecise records or unnarrowed inputs where precise types are needed; follow
  repository model conventions without introducing duplicate representations.
- **Error handling**: bare `except Exception` in business logic (not outer loops), silent fallbacks returning fake defaults
- **Security clamping vs fallback**: ensure LLM output validation is kept (not a fallback)
- **`.env` handling**: reading `.env` directly instead of `os.environ`, `.env` missing from `.gitignore`
- **Secrets**: credentials hardcoded instead of env vars, secrets visible in logs/output
- **Scope and size**: use the thresholds and checkpoint process defined by `implement`. Inspect
  necessity, reuse, contracts, and acceptance coverage; do not recommend mechanical splitting
  solely to get under a line count.
- **Dependencies**: new deps added without health check justification
- **Docs**: behavior/API changes shipped without doc updates
- **Comments, docs, and knowledge entries**: enforce the Comments and Durable Prose
  section of `CODING_STANDARDS.md`, when present, or applicable fallback prose rules on added or changed text. Identify the specific non-durable reference, unsupported claim,
  repetition, or unclear wording and recommend a concise correction. Length alone is not a defect;
  preserve necessary technical detail and avoid unrelated prose cleanup.
- **String contracts**: classify every newly added or changed behavior-bearing string literal.
  - Display and diagnostic text may stay inline.
  - External API or persisted-schema keys may stay at their use site when that makes the contract clearer.
  - Repeated or cross-module control values must use a named constant, enum, literal type, or typed configuration.
  - Source-specific rules must live in explicit configuration, not generic workflow code.
  Search the changed files and their direct callers for duplicate literals before classifying a value as local.

If Necessity checks are missing, read that section of `CODING_STANDARDS.md` from the
root named by the adjacent `.agentic-engineering-skill-source` marker or two levels
above the resolved skill directory. Preserve project rules and disclose missing checks.

### Security
- Secrets or credentials in code (not env vars)
- Unsanitized input passed to shell, SQL, or eval
- Prompt injection risks (LLM inputs not delimited/validated)
- Overly broad permissions or access

### Inconsistencies
- Same config value defined in multiple places with different defaults
- Naming that contradicts behavior
- Type mismatches between definitions and usage
- Dead code that's defined but never wired in
- Config with env var placeholders that aren't interpolated at runtime

### Error Handling
- Bare `except Exception` that swallows errors silently (in business logic)
- Missing retry logic for transient failures (network, webhooks)
- No graceful shutdown / signal handling
- Startup failures that don't surface clearly

### Code Duplication & Refactoring Opportunities
Independently apply the standards' Necessity checks to the diff. Report demonstrated
maintenance costs as findings even when tests, lint and type checks pass. Show what
can be removed or reused and the evidence that behavior survives. Keep comparisons
read-only and avoid speculative abstractions.

- Repeated logic that could be a shared function when reuse fits the current contracts
- Inline constants that should be named for a current behavior-bearing contract
- Copy-pasted error handling that causes a current correctness or maintenance problem
- Functions doing too many things when that complexity affects correctness or acceptance
- Modules with tangled responsibilities when the diff makes the boundary affect behavior
- Overly complex conditionals that could be simplified without changing the contract
- Flag these as `[LOW]` unless the complexity is actively causing bugs or blocking changes (`[MEDIUM]`)

### Documentation Freshness
- **README.md** (root and any subdirectory READMEs): do the diff's changes make any README claims stale? New features not mentioned, removed features still listed, changed CLI flags, updated install steps, altered API surface. READMEs are the most neglected docs — check them explicitly.
- **ARCHITECTURE.md**: does the diff change system shape (new module, table, data flow) without updating `.second_brain/ARCHITECTURE.md`?
- **Other docs**: if the diff changes behavior that's documented in `docs/`, flag stale references.
- Flag as `[MEDIUM]` when the docs actively mislead (wrong commands, missing features), `[LOW]` for minor gaps.

### Architecture & Design
- Components instantiated but never used
- State split across in-memory and persistent store without sync
- Objects created but not persisted
- Config loaded but never passed to the component that needs it

### Tests

Use [test-audit](../test-audit/SKILL.md) in audit mode for changed tests and coverage affected
by production changes. Fold its candidate evidence into this review's existing ledger and
validation gate. Apply the normal provenance and severity rules to removal, consolidation,
or rewrite recommendations; keep unrelated existing test debt in follow-up observations.
Review remains read-only. Do not create a second audit report, remediate, start a campaign,
or invoke a nested review.

Also check for:

- Missing edge cases only when an affected contract or acceptance criterion requires them
- Fixtures that don't match production shapes
- No test for the happy path of a critical component
