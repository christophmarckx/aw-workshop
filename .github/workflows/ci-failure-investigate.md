---
emoji: 🔍
description: Investigate CI workflow failures and create diagnostic issues
engine: claude
on:
  workflow_run:
    workflows: [CI]
    types: [completed]
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  actions: read
  issues: read
  pull-requests: read

tools:
  github:
    mode: gh-proxy
    toolsets: [default]

safe-outputs:
  create-issue:

---

# CI Failure Investigation

## Task

When the CI workflow completes with a "failure" conclusion on the main branch, investigate and report the failure.

### Investigation Steps

1. **Check workflow status**: Verify the workflow run completed with a failure conclusion. If it succeeded or is still running, call `noop`.

2. **Download and analyze logs**:
   - Use `gh run view <run-id> --log` to get the full workflow logs
   - Identify which job(s) failed
   - Extract the failing step name and error message

3. **Identify the root cause**:
   - Determine which test failed (look for test framework output like Jest, Node test runner assertions, etc.)
   - Read the failing test file from the repository
   - Read the corresponding source file under test
   - Trace the error to its root cause in the source code

4. **Search for existing issues**:
   - Construct a dedup-key: `incident:workflow_run:CI:<test-name>:<error-class>:<date>`
   - Use `gh issue list --state open --search "incident:workflow_run:CI"` to find existing open issues
   - If an issue already exists with the same dedup-key, call `noop` (do not create a duplicate)

5. **Create a diagnostic issue** (only if no matching issue exists):
   - Create the issue with:
     - **Title**: `CI failure: <short root cause description>` (e.g., "CI failure: calculator subtract function off-by-one error")
     - **Body** containing:
       - A one-paragraph diagnosis in plain English explaining the root cause
       - The relevant error log excerpt (trimmed to essential lines)
       - The file path and line number where the bug likely exists
       - A suggested fix as a code snippet showing the correction
       - A link to the failed workflow run

### Dedup Key

The dedup key is structured as: `incident:workflow_run:CI:<step-or-test-name>:<error-class>:<date>`

Examples:
- `incident:workflow_run:CI:calculator-test:assertion-error:2026-07-09`
- `incident:workflow_run:CI:test-job:type-error:2026-07-09`

Use a stable, normalized error signature (test name, assertion type, or error class) that represents the same root cause across multiple runs of the same failure.

## Safe Outputs

- Use `create-issue` with the dedup-key to avoid duplicate reports
- Use `noop` with a brief explanation when:
  - The workflow didn't fail
  - An issue for the same failure already exists
  - The logs cannot be accessed or analyzed
