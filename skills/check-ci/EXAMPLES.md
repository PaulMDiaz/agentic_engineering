# CI report examples

### If everything passes

```md
## CI Check

**Status:** ✅ Green (exact)
**Scope:** changed files
**Parity:** exact workflow-derived

### Evidence Used
- `.github/workflows/ci.yml`
- `pyproject.toml`

### Checks Run
1. `ruff check .`
2. `ruff format --check .`
3. `mypy src/`
4. `pytest tests/ -q -m "not integration"`

### Results
- `ruff check .` — ✅ Passed
- `ruff format --check .` — ✅ Passed
- `mypy src/` — ✅ Passed
- `pytest tests/ -q -m "not integration"` — ✅ Passed

### Summary
Local CI-equivalent checks are green.
```

### If some checks fail

```md
## CI Check

**Status:** ❌ Failing
**Scope:** full repo
**Parity:** exact workflow-derived

### Evidence Used
- `.github/workflows/ci.yml`
- `pyproject.toml`

### Checks Run
1. `ruff check .`
2. `ruff format --check .`
3. `mypy src/`
4. `pytest tests/ -q -m "not integration"`

### Results
- `ruff check .` — ✅ Passed
- `ruff format --check .` — ❌ Failed
- `mypy src/` — ✅ Passed
- `pytest tests/ -q -m "not integration"` — ✅ Passed

### Failures
#### 1. `ruff format --check .`
**What failed:** formatting drift in changed files

**Why it matters:** the branch does not match the repo's formatting gate

**Suggested fix:** run `ruff format` on the reported files and rerun the check

### Summary
Exact local CI is failing because formatting is not clean.
```

### If CI can only be inferred partially

```md
## CI Check

**Status:** ⚠️ Partial / uncertain local CI verification
**Scope:** changed files
**Parity:** closest useful local equivalent

### Evidence Used
- `.github/workflows/ci.yml`
- `README.md`

### Checks Run
1. `pytest`

### Results
- `pytest` — ✅ Passed

### Summary
Partial local verification only; exact workflow parity could not be reproduced confidently.
```
