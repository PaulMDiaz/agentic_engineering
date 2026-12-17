# Contributing

Thanks for contributing to `agentic_engineering`.

## Workflow

1. Create a focused branch from `dev`
2. Make small, reviewable commits
3. Follow `CODING_STANDARDS.md`
4. Open a PR to `dev`; promote tested `dev` changes to `main` separately
5. Wait for CI to pass before merge
6. Prefer fixing docs/CI drift in the repo instead of hiding it in workflow ignores

## Portability check

Set `PORTABILITY_EXCLUSIONS` in the environment before running `bash tests/run` to
check tracked content for private names or domains. Supply one literal per line.
Matching ignores case. CI uses the same optional repository variable. Leave it unset
to skip this check. Use only non-sensitive terms suitable for CI logs.

## Docs changes

When behavior or workflow guidance changes:

- update the relevant docs
- keep examples accurate
- perform source-aware `.second_brain/` maintenance when durable knowledge or a declared
  convention source changed
