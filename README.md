# Agentic Engineering

A reusable coding and agent-workflow playbook for Cursor, Codex, Claude-style entry
points, and other `AGENTS.md`-aware tools.

## What's included

- `CODING_STANDARDS.md` — portable engineering and workflow rules.
- `AGENTS.md` — repository-local guidance for Agentic Engineering itself.
- `AGENTS.local.md` — portable template rendered as shared guidance for Cursor, Codex, and
  Claude Code use.
- `CLAUDE.md` — compatibility shim that redirects to `AGENTS.md`.
- `SECOND_BRAIN.md` — directly copyable portable policy for repository-owned durable
  context.
- `AGENTS.second-brain.snippet.md` — merge-safe project guidance for second-brain adopters.
- `skills/` — reusable implementation, review, documentation, security, CI, and context
  workflows.
- `scripts/install` and `scripts/uninstall` — the complete workstation lifecycle for
  Cursor, Codex, and Claude Code skills and shared guidance.

## Workstation setup

See [Workstation Setup](docs/workstation-setup.md) for installation, synchronization, and
uninstallation instructions.

The recommended personal setup is `scripts/install --with-agents`. The flag enrolls the
clone as the shared-guidance source once; later plain installs and managed Git hooks remember
that choice. Run `scripts/install` without the flag when you want skills only.

Agentic Engineering is a complete independent distribution. Do not install it concurrently
with another playbook that manages the same shared guidance paths or skill names.

## Implementation and review

`AGENTS.local.md` defines model preferences and delegation based on useful progress or context
savings. Use `implement` for agreed plans, material design decisions, coordinated behavior changes,
or identified risks requiring staged execution. Clear, routine changes use direct execution.
`CODING_STANDARDS.md` defines review requirements for both paths. `auto-review` supports self-review or a check
by a non-author with fresh context. The skill does not launch reviewers.
`agent-review` drafts numbered, PR-ready comments for both branches and PRs. Local findings
use implementation locations when a changed line cannot be verified. Explicitly select the
comments to post or authorize all findings. The agent rechecks the diff and existing feedback
before posting. Review decisions require separate authorization.

Use the [necessity checks](CODING_STANDARDS.md#necessity-checks) during implementation
and review. Compare simpler alternatives against the actual contract, including partial
reuse. Inspect relevant warnings even on passing checks and report any gaps in coverage.
Keep optional improvements outside the change.

`CODING_STANDARDS.md` applies concise, durable writing to comments, repository docs, and
second-brain entries. Passing verification can be reused while its relevant inputs remain current.

The [GitHub posting policy](CODING_STANDARDS.md#github-posting) requires a disclosure on
each authorized post, comment, reply and review decision. Drafting grants no permission to post.

Before delegating, choose a self-contained handoff, selected history, or full history under
the coding standards' Delegation context rules. Check that the tool supports that context with
the authorized model and effort; inherited history does not establish cache or token-cost savings.

The [Test quality rules](CODING_STANDARDS.md#test-quality) and [required checklist](skills/test-audit/QUALITY.md) apply during test authoring and
both review workflows. New or changed tests matching a junk pattern require a named independent
contract or must be rewritten or omitted. Regression proof requires failure before the fix
and success afterward; blocked proof remains incomplete. Removal requires complete candidate
evidence, and distinct contracts stay covered.
Installed `test-audit` skills can resolve the checklist from their Agentic Engineering source through the
mirror's source marker or the resolved skill path, even without shared agent guidance.
If the source is unavailable, the quality assessment remains incomplete.
[`test-audit`](skills/test-audit/SKILL.md) supplies three modes. `implement` uses authoring
mode when writing tests; both review skills use bounded, read-only audit mode within their
existing findings. Direct authoring can use the same mode without invoking `implement`.
Request an audit to assess a module, or remediation to apply evidence-backed cleanup.
An explicitly requested subsystem-wide campaign records baseline results and per-test decisions,
then plans which suites preserve each contract before editing. Remediation requires independent
preservation review, mutation proof for coverage restored after review, and final subsystem checks.
Campaigns do not start automatically during implementation or review.

## Portable second-brain adoption

`SECOND_BRAIN.md` begins at the versioned `portable-v5` marker and has no dependency on
this repository after adoption. A repository adopting the framework owns and commits:

- `SECOND_BRAIN.md`
- the delimited primary-guidance section in `AGENTS.md`
- `.second_brain/ARCHITECTURE.md`
- `.second_brain/CODE_POINTERS.md`
- `.second_brain/CONVENTIONS.md`
- `.second_brain/DECISIONS.md`
- `.second_brain/DEFERRED.md`

Use `init-second-brain` to initialize or adopt existing committed knowledge. Use
`audit-second-brain` for full source verification, portable-baseline migrations, legacy
deferred-work migration, and confidence-gated conversion of code pointers to stable
symbols.

## Skills

| Skill | Description |
| --- | --- |
| agent-review | Review a branch or PR with validated, deduplicated findings |
| auto-review | Bounded implementation review for an orchestrator |
| audit-second-brain | Fully verify conventions and migrate portable second-brain policy |
| check-ci | Determine and run local CI-equivalent checks |
| diff-summary | Explain what a diff is trying to accomplish |
| git-recap | Summarize recent work from git history |
| grill-with-docs | Stress-test plans against code, project language, and docs |
| implement | Plan, implement, and verify non-trivial changes |
| init-second-brain | Initialize or adopt committed durable repository context |
| load-second-brain | Load only the repository context needed for a task |
| pr-review-triage | Convert GitHub review feedback into an implementation checklist |
| security-check | Perform an evidence-based security review |
| summarize-transcript | Summarize meeting transcripts, actions, and durable decisions |
| sync-second-brain | Sync `.second_brain/` through a dedicated worktree |
| test-audit | Guide test authoring, audit or remediate tests, and run scoped campaigns |
| unslop | Remove AI tells from agent-authored prose |
| update-second-brain | Maintain source-verified durable repository knowledge |

`unslop` is the default for original agent prose. It does not rewrite quotations, code,
commands, schemas, logs, or user-supplied copy unless the user asks.

## Second-brain maintenance

Second-brain upkeep is part of ordinary change-producing work. Convention sections declare
their repository-owned `Sources:` so agents update only guidance affected by a change.
`load-second-brain` performs a lightweight trust check; full audits handle legacy,
contradictory, or older-than-90-day guidance.

Read-only tasks report stale guidance without modifying it. Full audits advance
`last_full_audit` only when every convention section is verified or explicitly normative.
See [Second-Brain Workflow](docs/second-brain-hooks.md) for the complete contract.

## Philosophy

One versioned playbook, installed deliberately where it is the chosen distribution. The
public workstation interface is two scripts: install and uninstall. Cursor and Claude Code
skill sync rehomes links from older `agentic_engineering` checkouts and preserves unrelated
destinations. Codex treats a directory with the same name as an Agentic skill as
replaceable; uninstall and stale cleanup remove only mirrors marked as Agentic-managed.

## License

MIT
