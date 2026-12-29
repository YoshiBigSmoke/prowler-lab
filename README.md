# prowler-lab

Public lab repository for reproducing Prowler bug reports. Branch protection settings are only visible to repository admins, so the configuration and the results are documented here.

## 1. Classic branch protection that requires no status checks

- Issue: [prowler-cloud/prowler#13682](https://github.com/prowler-cloud/prowler/issues/13682)
- Fix: [prowler-cloud/prowler#13683](https://github.com/prowler-cloud/prowler/pull/13683)

`main` has classic branch protection with "Require status checks to pass" enabled and no check selected. This is what the API returns ([`evidence/status-checks-api.json`](evidence/status-checks-api.json)):

```json
{"strict": true, "contexts": [], "checks": []}
```

Reproduce:

```bash
prowler github --repository YoshiBigSmoke/prowler-lab --check repository_default_branch_status_checks_required
```

| Prowler | Result |
|---|---|
| `master` (`a38d6d62a`) | `PASS` Repository prowler-lab does enforce status checks. |
| #13683 | `FAIL` Repository prowler-lab does not enforce status checks. |
| #13683, with `contexts: ["ci/build"]` (control) | `PASS` Repository prowler-lab does enforce status checks. |

Raw outputs are in [`evidence/`](evidence/).

The same configuration as an active ruleset (a `required_status_checks` rule with an empty list) already reports `FAIL` on `master`.

### With a ruleset that is not active

- Test: [prowler-cloud/prowler#14202](https://github.com/prowler-cloud/prowler/pull/14202)

Same classic protection, plus a **disabled** ruleset on the default branch that requires `ci/build` ([`evidence/inactive-ruleset-api.json`](evidence/inactive-ruleset-api.json), [`evidence/inactive-ruleset-classic-api.json`](evidence/inactive-ruleset-classic-api.json)). The ruleset was temporary and has been removed. To reproduce, create it again and run the same command.

| Prowler | Result |
|---|---|
| Before #13683 | `PASS` Repository prowler-lab does enforce status checks. |
| `master` with #13683 | `FAIL` Repository prowler-lab has status checks configured in a ruleset, but the ruleset is not active. |

Raw output: [`evidence/inactive-ruleset-prowler.txt`](evidence/inactive-ruleset-prowler.txt).

## 2. zizmor line numbers and one FAIL per location

- Issue: [prowler-cloud/prowler#13681](https://github.com/prowler-cloud/prowler/issues/13681)
- Fix for points 1 and 2: [prowler-cloud/prowler#13684](https://github.com/prowler-cloud/prowler/pull/13684)

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) is **intentionally vulnerable** (template injection on line 10). GitHub Actions and Issues are disabled in this repository, so it never runs.

zizmor reports one finding on line 10 ([`evidence/zizmor-plain.txt`](evidence/zizmor-plain.txt)). The JSON output has three locations (`Hidden`, `Primary`, `Related`) with 0-based rows ([`evidence/zizmor.json`](evidence/zizmor.json)).

Reproduce:

```bash
prowler github --repository YoshiBigSmoke/prowler-lab --check githubactions_workflow_security_scan
```

| Prowler | Result |
|---|---|
| `master` (`a38d6d62a`) | 3 `FAIL`, at `lines 9-10`, `line 9` and `line 9`, all with the same finding UID |
| #13684 | 1 `FAIL` at `line 10` (the `Primary` location) |

Both runs used zizmor 1.32.0. Raw outputs are in [`evidence/`](evidence/).

## 3. zizmor and tokens in the environment

- Issue: [prowler-cloud/prowler#14204](https://github.com/prowler-cloud/prowler/issues/14204)

Prowler runs zizmor with the user's environment, and zizmor reads `GH_TOKEN` and `GITHUB_TOKEN` from it. The result of the scan depends on them.

```bash
export GITHUB_PERSONAL_ACCESS_TOKEN=<valid token>
env -u GH_TOKEN GITHUB_TOKEN=ghp_invalid000 prowler github --repository encode/httpx --check githubactions_workflow_security_scan
```

| Prowler | `GITHUB_TOKEN` | Result for `encode/httpx` |
|---|---|---|
| `master` (`6ed8922ee`) | not set | `FAIL` (16 found) |
| `master` (`6ed8922ee`) | invalid | `PASS` |
| zizmor run with `--offline` | invalid | `FAIL` (16 found) |

With an invalid token zizmor stops before auditing ([`evidence/zizmor-token-invalid-stderr.txt`](evidence/zizmor-token-invalid-stderr.txt)). Prowler output: [`evidence/zizmor-token-prowler-httpx.txt`](evidence/zizmor-token-prowler-httpx.txt).

Online audits only run with a valid token. [`repro/vulnerable-action.yml`](repro/vulnerable-action.yml) uses `actions/download-artifact` v4.1.2 (GHSA-cxww-7g56-2vh6); to try it, copy it to `.github/workflows/` in another directory and run zizmor there with and without `GH_TOKEN`. Results: [`evidence/zizmor-token-online-audits.txt`](evidence/zizmor-token-online-audits.txt).
