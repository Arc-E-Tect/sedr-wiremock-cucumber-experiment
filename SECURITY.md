# Security Policy

## Supported Versions

| Version | Supported |
| ------- | --------- |
| Latest  | Yes       |

Only the latest commit on `main` and on each protected `use_*` branch receives security fixes.

## Reporting a Vulnerability

Please do not report security vulnerabilities through public GitHub issues.

Instead, use GitHub private vulnerability reporting:
[Report a vulnerability](https://github.com/Arc-E-Tect/sedr-wiremock-cucumber-experiment/security/advisories/new)

You can expect an initial response within 5 business days.
After confirmation, a fix is released as soon as practical.
Reporters are credited in the fix's commit message unless they prefer to remain anonymous.

Please include as much detail as possible: the affected commit, steps to reproduce, and the potential impact.

## Security Practices

### Credentials

- No credentials of any kind are committed to this repository, test credentials included; see [ZERO_CREDENTIALS_POLICY.md](ZERO_CREDENTIALS_POLICY.md).
- GitHub secret scanning and push protection guard the repository server-side.
- Contributors install the repository's Git hooks with `./scripts/setup-hooks.sh`; they reject keystores and likely hardcoded secrets before a commit is made.

### Changes to the default branch

- Every change reaches `main` through a squash-merged pull request that needs an approving review from a code owner and a passing `build` check.
- Commits must be signed, and the history of `main` is linear.

### GitHub Actions

- Every external action is pinned to a full commit SHA, which GitHub enforces.
- Only GitHub-owned actions and actions from verified creators can run.
- The `GITHUB_TOKEN` is read-only by default; a job is granted more only when it needs it.
- Checkouts do not persist the token in the working copy, and pull requests never write the Gradle cache.
- Workflows from pull requests by outside contributors run only after a maintainer approves them.

### Dependencies

- Dependabot alerts report known vulnerabilities in dependencies, and Dependabot security updates open a pull request that fixes each one.
- Every push to `main` submits the resolved Gradle dependency graph, transitive dependencies included, so Dependabot sees what the build actually uses.
- Dependabot covers `main` only, so the protected `use_*` branches get a weekly OWASP dependency-check scan in `dependency-scan.yml`; a finding with a CVSS score of 9 or more fails a branch's scan.
- Dependencies are updated through pull requests.
