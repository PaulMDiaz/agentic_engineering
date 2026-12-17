---
name: auto-review
description: Bounded implementation review for an orchestrator. Use for self-review or an independent check during implementation; check unnecessary scope, correctness, and acceptance without the human-facing PR review process.
---

# Auto review

The implementer or another eligible agent can use this skill. Follow `CODING_STANDARDS.md` and the caller
for whether independence is required; this skill does not request another agent. Re-read the
actual diff against the acceptance criteria, relevant contracts, and validation results. A recap
of implementation steps or passing tests is not a review.
Inspect the entire assigned diff and affected behavior using the supplied implementation context.
Do not delegate further or load the full-review workflow. PR feedback collection and formal
review ledgers are outside this skill's scope. The orchestrator owns acceptance.

If Necessity checks are missing, read that section of `CODING_STANDARDS.md` from the
root named by the adjacent `.agentic-engineering-skill-source` marker or two levels
above the resolved skill directory. Preserve project rules and disclose missing checks.

Apply the standards' Necessity checks to the assigned diff. Verify the evidence for
retaining custom behavior and compare plausible alternatives without editing the worktree.
Treat demonstrated maintenance costs as actionable even when automated checks pass.

Every addition needs a present requirement or established affected contract. Speculative reuse
and existing behavior alone do not justify abstractions or compatibility layers. Check supported
callers, support policy, and persisted-data contracts where relevant. Demonstrated unnecessary
scope blocks acceptance even when tests pass; unresolved necessity questions must be resolved.

Read applicable coding standards when not already available in current context. Check
correctness, acceptance coverage, and changed prose against those standards. Validate suspected issues against the source and affected callers. Reuse current
passing checks; run another only for a concrete uncertainty or an outstanding requirement.

For changed tests or coverage affected by production changes, use
[test-audit](../test-audit/SKILL.md) in audit mode as part of this review. Reuse current
evidence and return removal, consolidation, or rewrite recommendations in the findings below.
Keep this step read-only and bounded to the assigned change. Do not launch a separate audit
report, remediation pass, campaign, or nested review.

Identify the review as self-review or independent review. Return actionable findings with
location, evidence, consequence, and a scoped remedy. For excess
scope, identify what to remove or reuse and why required behavior remains satisfied. Combine
related findings and discard unsupported speculation. Keep each finding as short as the evidence
allows. State unresolved questions, incomplete necessity checks and other coverage gaps.
Name the scope and evidence used. Do not report a clean review with incomplete coverage.
