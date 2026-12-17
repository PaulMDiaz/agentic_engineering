---
name: check-ci
description: Determine and run the local CI-equivalent checks for the current repo, then report results in a structured format. Use when the user asks to check CI, verify CI, reproduce GitHub Actions locally, or confirm whether a branch/PR is green before merge.
---

# Check CI

Determine and run the local CI-equivalent checks for the current repo, then report the outcome in a structured, merge-useful format.

## Process

### Step 1: Determine intended scope from the request

For a combined code review and CI request, also follow `agent-review`.

- Generic requests like **"check CI"** / **"verify CI"** → default to **changed-files-oriented** verification when the repo/workflow supports that interpretation.
- Explicit requests like **"full CI check"** / **"check full CI"** → run the **whole repo** CI-equivalent path.

If the repo/workflow does not provide a meaningful changed-files mode, say so explicitly and fall back to the smallest honest whole-repo local equivalent.

### Step 2: Determine changed-file context when needed

For changed-files-oriented verification, determine the changed set from the most relevant available context in this order:

1. open PR diff, if the review is clearly tied to a PR
2. branch diff against the likely base branch
3. local staged/unstaged working tree changes

If this cannot be determined confidently, say so and fall back to the smallest honest whole-repo check set.

### Step 3: Inspect repo evidence before choosing commands

Look for CI/task definitions in this order:

1. `.github/workflows/*.yml` / `.yaml`
2. `Makefile`, `justfile`, `Taskfile.yml`
3. `pyproject.toml`, `package.json`, `tox.ini`, `noxfile.py`
4. `scripts/` or documented CI wrapper commands
5. docs (`README.md`, `CONTRIBUTING.md`) only if the workflow/config is incomplete

Goal: infer the local CI-equivalent commands from the repo itself.

### Step 4: Choose the command set

Follow this priority:

1. **Exact workflow-derived commands**
   - If the workflow clearly defines runnable local equivalents, use those.
2. **Repo-defined task wrappers**
   - For example: `make lint`, `just test`, `tox -e py`, `npm run lint`
3. **Closest useful local equivalent**
   - Only if exact parity cannot be determined or reproduced locally.

Be explicit in the final output about whether the result is:
- **exact workflow-derived**, or
- **closest useful local equivalent**

### Step 5: Run the checks in workflow order

Run the derived commands in the same order the workflow implies.

Inspect relevant new warnings and annotations, including those on passing checks.
Separate job status from the impact of each finding. Identify unavailable evidence
and qualify the assessment when a warning could not be checked.

After a failure, continue independent checks. Mark blocked or uninterpretable checks as not run and explain the dependency.

### Step 6: Report in the required structure

Always use this structure.

## CI Check

**Status:** one of:
- `✅ Green (exact)`
- `✅ Green (best-effort)`
- `❌ Failing`
- `⚠️ Partial / uncertain local CI verification`

**Scope:** one of:
- `changed files`
- `full repo`

**Parity:** one of:
- `exact workflow-derived`
- `closest useful local equivalent`

### Evidence Used

List the files/sources used to infer CI, for example:
- `.github/workflows/ci.yml`
- `pyproject.toml`
- `Makefile`

### Checks Run

Numbered list of commands in execution order.

### Results

One line per command:
- ``command`` — ✅ Passed
- ``command`` — ❌ Failed
- ``command`` — ⏭️ Not run

### Failures

Only include this section if something failed.

For each failure, use:

#### 1. `command`
**What failed:** short explanation

**Why it matters:** why this blocks local CI / merge confidence

**Suggested fix:** the most direct next step

Number failures in the order they were encountered.

### Summary

End with a concise bottom line:
- exact local CI is green, or
- exact local CI is failing, or
- best-effort local CI is green but parity is not exact, or
- partial/uncertain verification only

## Green/Red Rules

### Green
Call the result **✅ Green** only when:
- all chosen checks passed, and
- parity is correctly labeled.

If exact workflow parity was possible and passed:
- `Status: ✅ Green (exact)`
- `Parity: exact workflow-derived`

If exact parity was not possible, but the best inferred checks all passed:
- still allow green, but make it explicit:
  - `Status: ✅ Green (best-effort)`
  - `Parity: closest useful local equivalent`

### Failing
Call the result **❌ Failing** when one or more checks fail.

### Partial / uncertain
Use **⚠️ Partial / uncertain local CI verification** when:
- the repo’s CI cannot be determined confidently,
- a major required check could not be run locally,
- or parity is too unclear to claim a trustworthy green/red result.

## Guidance

- Do not invent commands that are not grounded in repo evidence.
- Prefer clarity over pretending certainty.
- If changed-files-only verification is not well-defined for the repo, say so plainly.
- If GitHub Actions is red but local CI is green, note that this may indicate workflow mismatch, environment drift, or provider-specific issues.
- This skill checks and reports CI state; it does not modify code or fix failures unless the user explicitly asks.

See [sample reports](EXAMPLES.md) if the output format is unclear.
