# Railo

**Closes the security findings in your pull requests with a small, reviewed fix PR.**

Railo scans each pull request, rewrites the vulnerable code with a deterministic, known-safe pattern, and opens a separate fix PR against the PR's branch for you to review. No LLM writes the code, and everything runs in your own GitHub Actions runner.

## Quick start

Create `.github/workflows/railo.yml`:

```yaml
name: Railo

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read          # enforce mode pushes the fix PR's branch: use write
  pull-requests: write    # suggestions on the PR, and the fix PR
  checks: write           # the Railo check run on your PR
  security-events: write  # optional: upload findings to GitHub code scanning

jobs:
  railo:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09  # v5.1.0
        with:
          ref: ${{ github.head_ref }}
          fetch-depth: 0
          persist-credentials: false  # enforce mode pushes with this token: remove this line
      - uses: IWEBai/railo-action@v2
        with:
          mode: warn
```

`actions/checkout` is pinned by commit to v5.1.0, which runs on Node 24.

Open a pull request and Railo runs. The Action is free: no account, no license key and no usage limit to set up.

## Modes

| Mode | What happens |
|------|--------------|
| `warn` | Railo posts each proposed fix as a one-click suggestion on the lines it changes (**Commit suggestion** applies it). Nothing is pushed. |
| `enforce` | Railo opens a separate fix PR against your PR's branch. Your branch is never changed until you merge it. |

Start with `warn` to see what Railo would change. Warn mode's check is neutral, so findings never block a merge; set `fail_on_findings: true` if you want them to fail the job.

A fix PR opened with the workflow's own token does not start your other workflows (a GitHub rule). Re-run your checks on the fix PR, or push to it, before merging.

## What Railo fixes

Fix quality is measured on every release against a benchmark of reviewed vulnerable-to-fixed pairs; a fix class ships only at 90% or better.

| Python fix class | Example rewrite |
|------------------|-----------------|
| SQL injection (CWE-89) | `cur.execute(f"... {x}")` → `cur.execute("... %s", (x,))` |
| Command injection (CWE-78) | `os.system("ping -c 1 " + host)` → `subprocess.run(["ping", "-c", "1", "--", host])` (no shell, and `--` so the value cannot be read as an option) |
| Hardcoded secrets (CWE-798) | `password="..."` → `password=os.environ["PASSWORD"]` |
| Cross-site scripting (CWE-79) | `mark_safe("<b>" + name + "</b>")` → `format_html("<b>{}</b>", name)` |
| Path traversal (CWE-22) | adds a check that the resolved path stays under the base directory, raising `PermissionError` otherwise |
| XXE (CWE-611) | `xml.etree.ElementTree` → `defusedxml.ElementTree` (the fix PR says when your project must add `defusedxml`) |
| Missing timeout (CWE-400) | `httpx.post(url, json=data)` → `httpx.post(url, json=data, timeout=10.0)` |
| Insecure randomness (CWE-330) | `random.randint(a, b)` → `secrets.SystemRandom().randint(a, b)` |
| Cookie flags (CWE-614/1004) | `set_cookie("session", v)` → `set_cookie("session", v, httponly=True, secure=True, samesite="Lax")` |

Python also has fixes for SQL injection in Django and SQLAlchemy raw queries, server-side template injection, open redirects, disabled CSRF protection, permissive CORS with credentials, disabled TLS certificate checks, unsafe YAML loading, `eval()` on data, XML entity expansion, stack traces sent to users, and debug mode left on.

Other languages, each fix class on the same benchmark:

| Language | Fix classes |
|----------|-------------|
| JavaScript and TypeScript | SQL injection, command injection, cross-site scripting, path traversal, open redirects, hardcoded secrets, missing timeouts, insecure randomness, insecure cookies |
| Java | SQL injection, cross-site scripting, path traversal, SSRF, hardcoded secrets |
| Go | SQL injection, command injection, hardcoded secrets |
| PHP | SQL injection, command injection, cross-site scripting, path traversal, unsafe `unserialize`, hardcoded secrets, insecure randomness, insecure cookies |

Findings in other languages (Ruby and C#, for example) are still detected and reported, but not rewritten.

When Railo cannot fix something safely (for example a command whose program comes from user input), it says so in the PR rather than guessing.

## How a fix is checked

Each fix PR states, per finding, what was checked:

- **Rescan.** The rules run again on the patched file: the finding must be gone and no new finding may appear.
- **Safe pattern present.** The rewritten code must contain the known-safe construct (a bound query parameter, an argument list, an escaping call).
- **Your tests.** Your own CI runs on every fix PR, like on any other change; that is the real test. Railo does not run your tests unless the workflow turns that on with `run_tests: true`. It then runs `test_command` before and after each fix and drops a fix that adds a failure. That run happens inside the Action's container, which does not have your project's dependencies installed, so for many projects the command cannot start there. With tests off, each finding's result says `tests=NOT_RUN`.

Every fix PR needs your review before merging.

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `license_key` | none | Not needed. Kept so workflows that already pass it keep working. |
| `mode` | `warn` | `warn` or `enforce` |
| `base_branch` | the PR's base branch | Branch to diff against |
| `max_diff_lines` | `500` | Largest total diff Railo will deliver in one run |
| `run_tests` | `false` | `true` runs `test_command` before and after each fix and drops a fix that adds a failure. Off by default: the tests are the pull request's own code and run with the job's permissions. Only on `pull_request`, `push`, `workflow_dispatch` and `schedule` events, never for a pull request from a fork. |
| `test_before_commit` | `false` | Only for direct pushes (`RAILO_DELIVERY=push`), and only with `run_tests`: commit just the fixes a test run cleared. |
| `test_command` | `pytest` | Command used when `run_tests` is `true`. A test command alone does not run tests. |
| `fail_on_findings` | `false` | Warn mode only: fail the job when Railo finds something |
| `sarif` | none | SARIF files from scanners you already run, as globs (e.g. `results/*.sarif`) |

## Fixing findings from your own scanners

If a step earlier in the job writes SARIF (CodeQL, Semgrep, Bandit, Snyk and most other scanners can), pass it in and Railo fixes those findings too:

```yaml
      - run: semgrep scan --sarif --output semgrep.sarif
      - uses: IWEBai/railo-action@v2
        with:
          mode: enforce
          sarif: semgrep.sarif
```

Railo checks these fixes by rerunning its own rules, not your scanner's, so the fix PR says the original rule was not rerun. Rescan with your scanner before merging.

## Configuration

Add a `.railo.yml` to your repository root for more control:

```yaml
max_diff_lines: 300
test_timeout: 300
```

To skip paths, list them in a `.railoignore` file (same syntax as `.gitignore`).

## Privacy

Scanning, fixing and testing run in your GitHub Actions runner; your source code is not sent to Railo. The Action sends one usage record per run to railo.dev: organization and repository name, plan, mode, number of findings and fixes, scan duration and the Action version. Set the environment variable `RAILO_TELEMETRY=0` on the step and nothing is sent to Railo. Nothing is enforced from railo.dev; the Action has no usage limit.

## Links

- [Documentation](https://railo.dev/docs)
- [Privacy policy](https://railo.dev/privacy)
- [Terms of service](https://railo.dev/terms)
- [Contact](mailto:zarif.latif@railo.dev)
- [Security policy](SECURITY.md): how to report a vulnerability

## License

The files in this repository are MIT licensed (see [LICENSE](LICENSE)). The engine runs from the `ghcr.io/iwebai/railo` image, which is Railo's and free to use through this Action under the [terms of service](https://railo.dev/terms).
