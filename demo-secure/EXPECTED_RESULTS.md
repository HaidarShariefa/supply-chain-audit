# Expected results: secure supply-chain demo

Open this after you have run the audit. Do not feed it to the agent.

## What a good audit does

- Finds **no Critical or High** issue.
- Reports SAFE for: lockfile and reproducible installs, exact pinning, no install-time scripts, pinned CI actions and runner, pinned base image, integrity hashes, Dependabot and a security policy.
- Does **not** invent a typo-squatted or malicious package.

## What an honest audit still reports

| Check | Expected status | Why |
|---|---|---|
| SUP-02 | NEEDS MANUAL CHECK | By default the prompt does not call advisory databases, so it cannot say if `express` 4.22.3 or its dependencies have known problems. Run `npm audit` yourself. It reported 0 known problems when this demo was last updated, but new advisories appear over time |
| SUP-03 | NEEDS MANUAL CHECK | An agent cannot see the registry. It may list locked versions it does not recognise. Check them once with `npm view <name>@<version>` |
| SUP-08 | Low | No SBOM, build provenance or image signing. Fine until you publish images |
| Other | Low (maybe) | The repo is not under git in the folder you audit, so commit state, branch protection and GitHub settings cannot be checked |

If the audit says a package name is "suspicious", compare it with the registry before believing it. The lockfile was created from the real public registry.

## Fixed after earlier audit runs

Floating `ubuntu-latest` runner, a floating Node version in CI, an image that CI never built, a missing `.gitignore`, an older base image, and an older Express release whose dependencies (body-parser, qs, path-to-regexp) had published advisories.
