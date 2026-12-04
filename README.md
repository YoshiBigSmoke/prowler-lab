# prowler-lab

Public lab repository for reproducing two Prowler bug reports. Branch protection settings are only visible to repository admins, so the configuration and the results are documented here.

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
