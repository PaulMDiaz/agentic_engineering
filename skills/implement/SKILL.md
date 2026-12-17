---
name: implement
description: Execute a user-supplied or approved implementation plan, or coordinate changes requiring a material design decision, multiple behavior boundaries, or risk-driven staging. Use when explicitly requested; routine edits with a clear approach use direct execution and focused verification.
---

# Implement Skill

Use this workflow for approved plans, material design decisions, coordination across
behavior boundaries, staged risk management, or explicit requests. Handle routine changes
directly under the same scope and review rules.

Bounded workers follow their assigned paths, constraints, acceptance criteria and checks.
Self-review when assigned. Return results without delegating or claiming final acceptance.

### 1. Load relevant context

Apply current project standards. If shared guidance is missing, resolve
`CODING_STANDARDS.md` via the adjacent `.agentic-engineering-skill-source` root or
two levels above the resolved skill directory. Preserve project rules. Report any
unavailable required checks as incomplete.
Follow repository policy and use `load-second-brain` only to load missing relevant context.

### 2. Define the task

Apply the standards' Planning rules to the user request and established affected contracts.
Check callers, support policy and persisted data before changing compatibility behavior.
Resolve material scope or model choices with the user and retain all permission boundaries.

### 3. Plan proportionally
When executing a supplied or approved plan, follow its agreed scope and sequence. Do not create
a replacement plan or repeat settled decisions. Surface contradictions or new blockers instead.

Share a short plan when it helps coordinate work or resolve a material choice.
The orchestrator owns acceptance criteria, assignments, findings and final acceptance.
Identify contract owners and reusable functionality first. Delegate only for useful
independent progress or significant context savings. Keep coupled operations together.
Before launching a worker or reviewer, follow the Delegation context rules in
`CODING_STANDARDS.md` to choose sufficient context compatible with the tool contract and authorized
model and effort. When delegating, supply owned paths, acceptance criteria, relevant evidence,
constraints, and validation steps. Workers do not recursively orchestrate. Reuse their verified
results; inspect only the evidence needed to resolve uncertainty rather than repeating their
investigation.

When requirements change, redirect affected work and preserve valid progress. If a worker stalls,
obtain its exact state before taking over or reassigning; prevent overlapping mutations. Avoid
repeated status requests and unchanged checks. Use milestone reports or event-based waits.

For consequential changes, verify prerequisites and a recovery approach appropriate to the risk.
Use existing recovery mechanisms where sufficient; this assessment does not authorize building
additional infrastructure.

### 4. Implement incrementally
Apply the standards' Necessity checks while choosing the implementation. Verify each
increment against its acceptance criteria. Resolve supported in-scope simplifications
before handoff and recheck affected contracts. Report unrelated problems separately.

When adding or changing tests, use [test-audit](../test-audit/SKILL.md) in authoring mode
within this step. Reuse the current acceptance criteria, contract evidence, and validation;
do not produce a separate audit report. Test size is a prompt to inspect scope and setup,
not evidence that the implementation is overbuilt. Existing test remediation stays within
the requested change; broader audits and campaigns require their own scope.

When a changed file crosses about 500 lines, or an increment reaches about 1,000 added lines
across files, pause to reassess scope. Ask what can be removed while preserving required behavior
and established contracts. Report production and test additions separately at this checkpoint.
These are backstops, not targets or permission to overbuild below them. Keep one coherent change
reviewable; do not hide growth with file splits or offsetting unrelated deletions.

### 5. Verify
- Run the repo-defined checks that match the change, following the verification reuse rule in
  `CODING_STANDARDS.md`
- Prefer exact workflow-derived verification when the repo defines it clearly
- If full verification is not practical, run the closest honest subset and say what was and was not verified
- Confirm the implementation matches the stated acceptance criteria

Follow the review requirements in `CODING_STANDARDS.md`, including reviewer eligibility and
when focused validation or self-review is sufficient.

`auto-review` is a skill, not a request to spawn an agent. Give the chosen reviewer the diff,
acceptance criteria, relevant contracts, and validation results. Keep handoffs compact and reuse
passing checks. Review early when findings could prevent costly or irreversible mistakes;
review later fixes only where they affect behavior or evidence. Follow session model and effort
authorization before any new reviewer launch.

The reviewer checks scope, correctness, and acceptance coverage. Resolve material findings before
accepting the change; passing tests alone does not establish that added scope is necessary.
Apply the same scope limits to review fixes. A reviewer suggestion does not authorize expanding
the task: verify that it addresses a demonstrated defect, unnecessary scope, or required contract.
If two attempts fail to resolve the same finding, reconsider the approach instead of repeating it.

If required review is unavailable or incomplete, report the exact changes, validation results,
and outstanding review. Label the result awaiting review, not accepted. Self-review cannot replace a required
independent check.

### 6. Close out
Update affected public documentation and maintain durable knowledge under repository
policy. Apply the standards' prose rules to changed text before review.
Accept only after the requested behavior, validation and required review are complete.

Report the result and relevant verification briefly. Explain failed checks, unresolved choices,
material risks, or pending review when present. Do not narrate routine planning, delegation,
scope checks, or acceptance steps. Honor explicit requests for more detail.
