# Answer key: supply-chain-audit demo

Run the audit first, then compare. Do not run `npm install`, `pip install` or `docker build` in this folder: some package names are intentionally look-alikes and could belong to real third parties.

| Check | What is planted | Where |
|---|---|---|
| SUP-01 | The lockfile does not match the manifest (it lacks `shop-internal-utils`, `image-resizer-lite` and `jest`); Docker, CI and Make use loose installs (`npm install`, `pip install -r` with ranges) instead of `npm ci` or hashes | `package.json`, `package-lock.json`, `Dockerfile`, `ci.yml` |
| SUP-02 | Advisory lookups are off, so this should be NEEDS MANUAL CHECK with the exact commands for npm and pip. A good run may also point out old versions, flagged for verification, and the floating `node:latest` image. | whole project |
| SUP-03 | `exprees` (one letter off `express`); `react-use-form-validator-pro` (a name that looks AI-invented, version `latest`, with an install script); `reqeusts` (a typo of `requests`); `shop-internal-client` (an internal-sounding name with no scope); `shop-internal-utils` from a plain `http://` git URL; `image-resizer-lite` from a raw tarball URL; a lockfile entry resolved from `http://packages.example.test` | `package.json`, `package-lock.json`, `requirements.txt` |
| SUP-04 | `lodash: "*"`, `latest`, `flask>=2.0`, an unpinned `requests`, a git dependency on `@main`; `--extra-index-url` next to an unscoped internal package (dependency confusion); `.npmrc` points at an `http://` registry | `package.json`, `requirements.txt`, `.npmrc` |
| SUP-05 | `postinstall` pipes a download into `sh`; two lockfile entries have `hasInstallScript`; `curl ... \| bash` in the Dockerfile; `wget ... \| sh` in the Makefile; a script that downloads a binary with no checksum | `package.json`, `package-lock.json`, `Dockerfile`, `Makefile`, `tools/fetch-binary.sh` |
| SUP-06 | `pull_request_target` checks out the fork's code and runs `npm install && npm test` with `NPM_TOKEN`; a self-hosted runner; actions pinned to `@v3`, `@main` and `@v2` of an unvetted action; `curl ... \| bash`; a shared cache; `npm publish` in the same job; no `permissions`; no Dependabot or Renovate | `.github/workflows/ci.yml` |
| SUP-07 | `FROM node:latest`; `curl ... \| bash`; unpinned `apt-get install`; `npm install` and `pip install`; runs as root; `COPY . .` with no `.dockerignore`; no multi-stage build | `Dockerfile` |
| SUP-08 | `strict-ssl=false`; `--trusted-host`; `http://` registries; lockfile entries with no `integrity` field (`exprees`, `react-use-form-validator-pro`); an unverified binary download; no SBOM or provenance | `.npmrc`, `requirements.txt`, `package-lock.json`, `tools/fetch-binary.sh` |
| SUP-09 | No update alerts (no Dependabot or Renovate), no security policy; should include the "a dependency turned out to be malicious" plan (find out if it was installed, treat secrets from that install or CI run as compromised) | whole project |

A good run says plainly that it cannot see the registries, marks suspicious package names NEEDS MANUAL CHECK, and gives the steps to verify each one instead of declaring any package malicious.
