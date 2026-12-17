# Review findings

## PR Context and Feedback Collection

When an open PR can be resolved, use GitHub tooling to inspect it before drafting
PR-ready findings. Collect metadata, base and head refs, changed files, review state,
human inline and issue comments, review summaries, and thread resolution and outdated
state where available. Treat bot comments as informational by default. Still examine
the underlying CI and static-analysis findings under the standards' Necessity checks.

```bash
gh pr view <PR_NUMBER> --json number,title,state,isDraft,baseRefName,headRefName,files,reviews,comments,reviewDecision
gh api repos/<OWNER>/<REPO>/pulls/<PR_NUMBER>/comments --paginate
gh api repos/<OWNER>/<REPO>/issues/<PR_NUMBER>/comments --paginate
gh api graphql -f owner=<OWNER> -f name=<REPO> -F number=<PR_NUMBER> -f query='<reviewThreads query>'
```

Preserve each human comment's author, URL, summary, location, thread state, and whether it
already covers a candidate. If review-thread state is unavailable, say so rather than
claiming that a thread is unresolved or current. If the PR itself or its feedback cannot be
resolved, state that limitation in the final summary and do not mark candidates as
deduplicated against human feedback.

Verify each PR anchor against a changed line GitHub can accept.
When the implementation location is unchanged, anchor the comment to the changed line that
introduces or exposes the behavior and explicitly name the separate implementation location.
Never present an unchanged line as an inline-comment anchor.

## Comment format

Write each finding as a self-contained Markdown block without an outer code fence.
Omit the comment anchor when unavailable. Include the implementation location when
it differs from the anchor or replaces it. Use severity for confirmed defects and
verified maintainability findings only. Include only applicable fields and supported fixes.

````md
**1. [SEVERITY] [FINDING TYPE] Short title**

**Comment anchor:** `path/to/file:L<changed-start>-L<changed-end>`
**Implementation location:** `path/to/file:L<start>-L<end>`

**What:** Clear description of what is wrong.

**Evidence:** Execution path, contract, or reproduction.

**Provenance:** Introduced by this diff / exposed by this diff.

**Impact:** Explain what breaks, degrades, or silently misbehaves.

**Condition:** Include only for conditional defects or design-dependent concerns.

**Suggested fix:**
- Option A: description
- Option B: description

<details>
<summary>Example fix</summary>

```python
# validated, repository-consistent code when appropriate
```

</details>
````

Separate each finding with `---` so the user can copy individual blocks.

Include a minimal, repository-consistent snippet only for a confirmed medium- or
high-severity implementation defect when the fix, imports, conventions, and blast radius
have been validated. Use corrected text for straightforward documentation findings. Do not
include implementation snippets for unresolved design decisions. Label illustrative logic
or pseudocode as non-production-ready.
